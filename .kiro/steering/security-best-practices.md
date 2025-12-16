---
inclusion: always
---

# セキュリティベストプラクティス

目的：Laravel + PHP開発におけるセキュリティ脆弱性を防止し、安全なアプリケーションを構築する。

## 1. 認証・認可

### 1.1 認証の強化
```php
// config/auth.php - Laravel 12対応
'guards' => [
    'web' => [
        'driver' => 'session',
        'provider' => 'users',
    ],
    'api' => [
        'driver' => 'sanctum', // Laravel Sanctum使用
        'provider' => 'users',
    ],
],

// 2FA実装例
class TwoFactorAuthService
{
    public function generateSecret(): string
    {
        return Google2FA::generateSecretKey();
    }
    
    public function verify(string $secret, string $code): bool
    {
        return Google2FA::verifyKey($secret, $code);
    }
}
```

### 1.2 認可（Policy使用）
```php
// UserPolicy.php
class UserPolicy
{
    public function update(User $currentUser, User $user): bool
    {
        return $currentUser->id === $user->id || 
               $currentUser->hasRole('admin');
    }
    
    public function delete(User $currentUser, User $user): bool
    {
        return $currentUser->hasRole('admin') && 
               $currentUser->id !== $user->id;
    }
}

// Controller内での使用
public function __invoke(UpdateUserRequest $request, User $user): JsonResponse
{
    $this->authorize('update', $user);
    
    // 処理続行
}
```

## 2. 入力検証・サニタイゼーション

### 2.1 FormRequest活用
```php
class CreateUserRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', User::class);
    }
    
    public function rules(): array
    {
        return [
            'email' => ['required', 'email', 'unique:users,email'],
            'password' => ['required', 'min:12', 'regex:/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]/'],
            'name' => ['required', 'string', 'max:255', 'regex:/^[a-zA-Z\s]+$/'],
        ];
    }
    
    protected function prepareForValidation(): void
    {
        $this->merge([
            'email' => strtolower(trim($this->email)),
            'name' => trim($this->name),
        ]);
    }
}
```

### 2.2 SQLインジェクション対策
```php
// ✅ 正しい方法（Eloquent ORM使用）
$users = User::where('status', $status)
    ->where('created_at', '>=', $startDate)
    ->get();

// ✅ 正しい方法（クエリビルダ with パラメータバインディング）
$users = DB::table('users')
    ->where('email', '=', $email)
    ->get();

// ❌ 危険な方法（生のSQL）
$users = DB::select("SELECT * FROM users WHERE email = '$email'");

// ✅ 生SQLが必要な場合はパラメータバインディング
$users = DB::select('SELECT * FROM users WHERE email = ?', [$email]);
```

## 3. XSS対策

### 3.1 出力エスケープ
```php
// Bladeテンプレート
<!-- ✅ 自動エスケープ -->
<p>{{ $user->name }}</p>
<p>{{ $user->bio }}</p>

<!-- ❌ 生出力（HTMLが含まれる場合のみ使用） -->
<div>{!! $trustedHtmlContent !!}</div>

<!-- ✅ HTMLPurifierを使用した安全な生出力 -->
<div>{!! clean($userGeneratedHtml) !!}</div>
```

### 3.2 CSP（Content Security Policy）
```php
// SecurityHeadersMiddleware.php
class SecurityHeadersMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        $response = $next($request);
        
        $response->headers->set('Content-Security-Policy', 
            "default-src 'self'; " .
            "script-src 'self' 'unsafe-inline' https://cdn.jsdelivr.net; " .
            "style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; " .
            "font-src 'self' https://fonts.gstatic.com; " .
            "img-src 'self' data: https:; " .
            "connect-src 'self';"
        );
        
        return $response;
    }
}
```

## 4. CSRF対策

### 4.1 CSRF保護の強化
```php
// config/session.php
'same_site' => 'strict',
'secure' => true, // HTTPS環境では必須
'http_only' => true,

// Bladeテンプレート
<form method="POST" action="{{ route('users.store') }}">
    @csrf
    <!-- フォーム内容 -->
</form>

// API用（Sanctum使用時）
// config/sanctum.php
'stateful' => explode(',', env('SANCTUM_STATEFUL_DOMAINS', sprintf(
    '%s%s',
    'localhost,localhost:3000,127.0.0.1,127.0.0.1:8000,::1',
    env('APP_URL') ? ','.parse_url(env('APP_URL'), PHP_URL_HOST) : ''
))),
```

## 5. ファイルアップロード

### 5.1 安全なファイルアップロード
```php
class FileUploadRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'file' => [
                'required',
                'file',
                'max:10240', // 10MB
                'mimes:jpg,jpeg,png,pdf,docx',
                'mimetypes:image/jpeg,image/png,application/pdf,application/vnd.openxmlformats-officedocument.wordprocessingml.document',
            ],
        ];
    }
}

class FileUploadService
{
    public function store(UploadedFile $file): string
    {
        // ファイル名をランダム化
        $filename = Str::uuid() . '.' . $file->getClientOriginalExtension();
        
        // MIMEタイプ検証
        $allowedMimes = ['image/jpeg', 'image/png', 'application/pdf'];
        if (!in_array($file->getMimeType(), $allowedMimes)) {
            throw new InvalidFileTypeException();
        }
        
        // ファイルサイズ検証
        if ($file->getSize() > 10 * 1024 * 1024) { // 10MB
            throw new FileTooLargeException();
        }
        
        // 安全なディレクトリに保存
        return $file->storeAs('uploads', $filename, 'private');
    }
}
```

## 6. 機密情報管理

### 6.1 環境変数の適切な管理
```php
// .env.example（本番環境用テンプレート）
APP_NAME=Laravel
APP_ENV=production
APP_KEY=
APP_DEBUG=false
APP_URL=https://yourdomain.com

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel
DB_PASSWORD=

# 機密情報は必ず環境変数で管理
STRIPE_SECRET_KEY=
JWT_SECRET=
MAIL_PASSWORD=
```

### 6.2 設定ファイルでの機密情報取得
```php
// config/services.php
return [
    'stripe' => [
        'model' => env('STRIPE_MODEL', App\Models\User::class),
        'key' => env('STRIPE_KEY'),
        'secret' => env('STRIPE_SECRET'),
    ],
    
    'github' => [
        'client_id' => env('GITHUB_CLIENT_ID'),
        'client_secret' => env('GITHUB_CLIENT_SECRET'),
        'redirect' => env('GITHUB_REDIRECT_URL'),
    ],
];
```

## 7. ログ・監査

### 7.1 セキュリティログ
```php
class SecurityLogger
{
    public static function logFailedLogin(string $email, string $ip): void
    {
        Log::channel('security')->warning('Failed login attempt', [
            'email' => $email,
            'ip' => $ip,
            'user_agent' => request()->userAgent(),
            'timestamp' => now(),
        ]);
    }
    
    public static function logSuspiciousActivity(string $activity, array $context = []): void
    {
        Log::channel('security')->alert('Suspicious activity detected', [
            'activity' => $activity,
            'user_id' => auth()->id(),
            'ip' => request()->ip(),
            'context' => $context,
            'timestamp' => now(),
        ]);
    }
}

// 使用例
class LoginController extends Controller
{
    public function __invoke(LoginRequest $request): JsonResponse
    {
        if (!Auth::attempt($request->validated())) {
            SecurityLogger::logFailedLogin(
                $request->email, 
                $request->ip()
            );
            
            throw new AuthenticationException(__('app.auth.invalid_credentials'));
        }
        
        return response()->json([
            'message' => __('app.auth.login_successful'),
        ]);
    }
}
```

## 8. Rate Limiting

### 8.1 API Rate Limiting
```php
// config/app.php - Laravel 12
->withMiddleware(function (Middleware $middleware) {
    $middleware->throttleApi();
    
    // カスタムRate Limiting
    $middleware->group('api', [
        'throttle:api',
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
    ]);
})

// RouteServiceProvider.php
class RouteServiceProvider extends ServiceProvider
{
    public function boot(): void
    {
        RateLimiter::for('api', function (Request $request) {
            return Limit::perMinute(60)->by($request->user()?->id ?: $request->ip());
        });
        
        RateLimiter::for('login', function (Request $request) {
            return Limit::perMinute(5)->by($request->ip());
        });
    }
}
```

## 9. セッション・Cookie

### 9.1 セッションセキュリティ
```php
// config/session.php
return [
    'lifetime' => 120, // 2時間
    'expire_on_close' => true,
    'encrypt' => true,
    'http_only' => true,
    'same_site' => 'strict',
    'secure' => env('SESSION_SECURE_COOKIE', true),
];

// セッション再生成
class LoginController extends Controller
{
    public function __invoke(LoginRequest $request): JsonResponse
    {
        if (Auth::attempt($request->validated())) {
            $request->session()->regenerate(); // セッション固定攻撃対策
            
            return response()->json([
                'message' => __('app.auth.login_successful'),
            ]);
        }
        
        throw new AuthenticationException();
    }
}
```

## 10. データベースセキュリティ

### 10.1 暗号化
```php
// 機密データの暗号化
class User extends Model
{
    protected $casts = [
        'social_security_number' => 'encrypted',
        'credit_card_number' => 'encrypted',
    ];
}

// カスタム暗号化
class EncryptionService
{
    public static function encrypt(string $data): string
    {
        return encrypt($data);
    }
    
    public static function decrypt(string $encryptedData): string
    {
        return decrypt($encryptedData);
    }
}
```

## 指示テンプレート
セキュリティベストプラクティスでは以下を厳守してください：
- **認証・認可強化**：Policy使用、2FA実装、強力なパスワード要件
- **入力検証徹底**：FormRequest活用、SQLインジェクション対策
- **XSS対策**：適切な出力エスケープ、CSP設定
- **CSRF保護**：全フォームでCSRFトークン使用
- **ファイルアップロード**：MIMEタイプ・サイズ検証、安全な保存場所
- **機密情報管理**：環境変数使用、設定ファイル経由でのアクセス
- **ログ・監査**：セキュリティイベントの適切なログ記録
- **Rate Limiting**：API・ログイン試行の制限
- **セッション保護**：適切な設定、セッション再生成
- **データ暗号化**：機密データの暗号化保存