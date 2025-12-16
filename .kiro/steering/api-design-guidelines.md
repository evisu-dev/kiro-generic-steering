---
inclusion: fileMatch
fileMatchPattern: "**/{api,resources,requests}/**/*.php"
---

# API設計ガイドライン

目的：RESTful APIの一貫性・拡張性・セキュリティを重視した設計。

## 1. RESTful API設計原則

### 1.1 URL設計
```php
// ✅ 良い例：RESTful設計
GET    /api/v1/users              // ユーザー一覧
POST   /api/v1/users              // ユーザー作成
GET    /api/v1/users/{id}         // ユーザー詳細
PUT    /api/v1/users/{id}         // ユーザー更新
DELETE /api/v1/users/{id}         // ユーザー削除

// ネストしたリソース
GET    /api/v1/users/{id}/posts   // 特定ユーザーの投稿一覧
POST   /api/v1/users/{id}/posts   // 特定ユーザーの投稿作成

// ❌ 悪い例：動詞を含むURL
POST   /api/v1/users/create
GET    /api/v1/users/get-all
PUT    /api/v1/users/update/{id}
```

### 1.2 HTTPステータスコード
```php
// 成功レスポンス
200 OK          // GET, PUT の成功
201 Created     // POST の成功（リソース作成）
204 No Content  // DELETE の成功

// クライアントエラー
400 Bad Request          // 不正なリクエスト
401 Unauthorized         // 認証が必要
403 Forbidden           // 認可されていない
404 Not Found           // リソースが存在しない
422 Unprocessable Entity // バリデーションエラー
429 Too Many Requests    // Rate Limit超過

// サーバーエラー
500 Internal Server Error // サーバー内部エラー
503 Service Unavailable  // サービス利用不可
```

## 2. Controller設計

### 2.1 API Controller基本構造
```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Api\V1\User;

use App\Http\Controllers\Controller;
use App\Http\Requests\Api\V1\User\StoreUserRequest;
use App\Http\Resources\V1\UserResource;
use App\Services\UseCases\CreateUserService;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Resources\Json\AnonymousResourceCollection;

final class StoreController extends Controller
{
    public function __construct(
        private readonly CreateUserService $createUserService,
    ) {}

    public function __invoke(StoreUserRequest $request): JsonResponse
    {
        $user = $this->createUserService->execute($request->validated());

        return (new UserResource($user))
            ->response()
            ->setStatusCode(201)
            ->header('Location', route('api.v1.users.show', $user));
    }
}
```

### 2.2 一覧取得Controller
```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Api\V1\User;

use App\Http\Controllers\Controller;
use App\Http\Requests\Api\V1\User\IndexUserRequest;
use App\Http\Resources\V1\UserResource;
use App\Services\Query\UserQueryService;
use Illuminate\Http\Resources\Json\AnonymousResourceCollection;

final class IndexController extends Controller
{
    public function __construct(
        private readonly UserQueryService $userQueryService,
    ) {}

    public function __invoke(IndexUserRequest $request): AnonymousResourceCollection
    {
        $users = $this->userQueryService->findPaginated(
            filters: $request->getFilters(),
            perPage: $request->getPerPage(),
            sortBy: $request->getSortBy(),
            sortDirection: $request->getSortDirection(),
        );

        return UserResource::collection($users);
    }
}
```

## 3. Request Validation

### 3.1 API Request基本構造
```php
<?php

declare(strict_types=1);

namespace App\Http\Requests\Api\V1\User;

use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Contracts\Validation\Validator;
use Illuminate\Http\Exceptions\HttpResponseException;

final class StoreUserRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', User::class);
    }

    public function rules(): array
    {
        return [
            'name' => ['required', 'string', 'max:100'],
            'email' => ['required', 'email', 'unique:users,email'],
            'password' => [
                'required',
                'string',
                'min:12',
                'regex:/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]/',
            ],
            'profile' => ['sometimes', 'array'],
            'profile.bio' => ['nullable', 'string', 'max:500'],
            'profile.avatar' => ['nullable', 'image', 'max:2048'],
        ];
    }

    public function messages(): array
    {
        return [
            'email.unique' => __('app.validation.email_already_exists'),
            'password.regex' => __('app.validation.password_complexity'),
        ];
    }

    protected function failedValidation(Validator $validator): void
    {
        throw new HttpResponseException(
            response()->json([
                'message' => __('app.validation.failed'),
                'errors' => $validator->errors(),
            ], 422)
        );
    }

    protected function prepareForValidation(): void
    {
        $this->merge([
            'email' => strtolower(trim($this->email ?? '')),
            'name' => trim($this->name ?? ''),
        ]);
    }
}
```

### 3.2 フィルタリング・ソート用Request
```php
<?php

declare(strict_types=1);

namespace App\Http\Requests\Api\V1\User;

use Illuminate\Foundation\Http\FormRequest;

final class IndexUserRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'page' => ['sometimes', 'integer', 'min:1'],
            'per_page' => ['sometimes', 'integer', 'min:1', 'max:100'],
            'sort_by' => ['sometimes', 'string', 'in:name,email,created_at'],
            'sort_direction' => ['sometimes', 'string', 'in:asc,desc'],
            'filter' => ['sometimes', 'array'],
            'filter.name' => ['sometimes', 'string', 'max:100'],
            'filter.email' => ['sometimes', 'email'],
            'filter.is_active' => ['sometimes', 'boolean'],
            'filter.created_from' => ['sometimes', 'date'],
            'filter.created_to' => ['sometimes', 'date', 'after_or_equal:filter.created_from'],
        ];
    }

    public function getFilters(): array
    {
        return $this->input('filter', []);
    }

    public function getPerPage(): int
    {
        return $this->input('per_page', 15);
    }

    public function getSortBy(): string
    {
        return $this->input('sort_by', 'created_at');
    }

    public function getSortDirection(): string
    {
        return $this->input('sort_direction', 'desc');
    }
}
```

## 4. API Resources

### 4.1 基本Resource構造
```php
<?php

declare(strict_types=1);

namespace App\Http\Resources\V1;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

final class UserResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $this->email,
            'email_verified_at' => $this->email_verified_at?->toISOString(),
            'is_active' => $this->is_active,
            'created_at' => $this->created_at->toISOString(),
            'updated_at' => $this->updated_at->toISOString(),
            
            // 条件付きフィールド
            'profile' => $this->whenLoaded('profile', function () {
                return new UserProfileResource($this->profile);
            }),
            
            'posts_count' => $this->when(
                $this->relationLoaded('posts'),
                fn() => $this->posts->count()
            ),
            
            // 認可に基づく条件付きフィールド
            'email' => $this->when(
                $request->user()?->can('view', $this->resource),
                $this->email
            ),
            
            // リンク情報
            'links' => [
                'self' => route('api.v1.users.show', $this->id),
                'posts' => route('api.v1.users.posts.index', $this->id),
            ],
        ];
    }

    public function with(Request $request): array
    {
        return [
            'meta' => [
                'version' => 'v1',
                'timestamp' => now()->toISOString(),
            ],
        ];
    }
}
```

### 4.2 Collection Resource
```php
<?php

declare(strict_types=1);

namespace App\Http\Resources\V1;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\ResourceCollection;

final class UserCollection extends ResourceCollection
{
    public function toArray(Request $request): array
    {
        return [
            'data' => $this->collection,
            'meta' => [
                'total' => $this->total(),
                'per_page' => $this->perPage(),
                'current_page' => $this->currentPage(),
                'last_page' => $this->lastPage(),
                'from' => $this->firstItem(),
                'to' => $this->lastItem(),
            ],
            'links' => [
                'first' => $this->url(1),
                'last' => $this->url($this->lastPage()),
                'prev' => $this->previousPageUrl(),
                'next' => $this->nextPageUrl(),
            ],
        ];
    }

    public function with(Request $request): array
    {
        return [
            'meta' => [
                'version' => 'v1',
                'timestamp' => now()->toISOString(),
                'filters_applied' => $request->input('filter', []),
                'sort' => [
                    'by' => $request->input('sort_by', 'created_at'),
                    'direction' => $request->input('sort_direction', 'desc'),
                ],
            ],
        ];
    }
}
```

## 5. エラーハンドリング

### 5.1 API例外ハンドラー
```php
<?php

declare(strict_types=1);

namespace App\Exceptions;

use Illuminate\Foundation\Exceptions\Handler as ExceptionHandler;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Validation\ValidationException;
use Illuminate\Auth\AuthenticationException;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;
use Throwable;

final class Handler extends ExceptionHandler
{
    public function render($request, Throwable $e): JsonResponse
    {
        if ($request->expectsJson()) {
            return $this->handleApiException($request, $e);
        }

        return parent::render($request, $e);
    }

    private function handleApiException(Request $request, Throwable $e): JsonResponse
    {
        return match (true) {
            $e instanceof ValidationException => $this->handleValidationException($e),
            $e instanceof AuthenticationException => $this->handleAuthenticationException($e),
            $e instanceof AuthorizationException => $this->handleAuthorizationException($e),
            $e instanceof ModelNotFoundException,
            $e instanceof NotFoundHttpException => $this->handleNotFoundException($e),
            default => $this->handleGenericException($e),
        };
    }

    private function handleValidationException(ValidationException $e): JsonResponse
    {
        return response()->json([
            'message' => __('app.validation.failed'),
            'errors' => $e->errors(),
        ], 422);
    }

    private function handleAuthenticationException(AuthenticationException $e): JsonResponse
    {
        return response()->json([
            'message' => __('app.auth.unauthenticated'),
        ], 401);
    }

    private function handleAuthorizationException(AuthorizationException $e): JsonResponse
    {
        return response()->json([
            'message' => __('app.auth.unauthorized'),
        ], 403);
    }

    private function handleNotFoundException(Throwable $e): JsonResponse
    {
        return response()->json([
            'message' => __('app.errors.not_found'),
        ], 404);
    }

    private function handleGenericException(Throwable $e): JsonResponse
    {
        $message = config('app.debug') 
            ? $e->getMessage() 
            : __('app.errors.internal_server_error');

        return response()->json([
            'message' => $message,
        ], 500);
    }
}
```

### 5.2 カスタム例外
```php
<?php

declare(strict_types=1);

namespace App\Exceptions;

use Exception;
use Illuminate\Http\JsonResponse;

final class UserNotFoundException extends Exception
{
    public function __construct(string $message = null)
    {
        parent::__construct($message ?? __('app.errors.user_not_found'));
    }

    public function render(): JsonResponse
    {
        return response()->json([
            'message' => $this->getMessage(),
        ], 404);
    }
}
```

## 6. 認証・認可

### 6.1 Sanctum認証
```php
// config/sanctum.php
return [
    'stateful' => explode(',', env('SANCTUM_STATEFUL_DOMAINS', sprintf(
        '%s%s',
        'localhost,localhost:3000,127.0.0.1,127.0.0.1:8000,::1',
        env('APP_URL') ? ','.parse_url(env('APP_URL'), PHP_URL_HOST) : ''
    ))),
    
    'expiration' => null, // トークンの有効期限（分）
    
    'middleware' => [
        'verify_csrf_token' => App\Http\Middleware\VerifyCsrfToken::class,
        'encrypt_cookies' => App\Http\Middleware\EncryptCookies::class,
    ],
];

// routes/api.php
Route::middleware(['auth:sanctum'])->prefix('v1')->group(function () {
    Route::get('/user', function (Request $request) {
        return new UserResource($request->user());
    });
    
    Route::apiResource('users', UserController::class);
});
```

### 6.2 Policy活用
```php
<?php

declare(strict_types=1);

namespace App\Policies;

use App\Models\User;

final class UserPolicy
{
    public function viewAny(User $user): bool
    {
        return $user->hasRole(['admin', 'manager']);
    }

    public function view(User $user, User $model): bool
    {
        return $user->id === $model->id || $user->hasRole('admin');
    }

    public function create(User $user): bool
    {
        return $user->hasRole('admin');
    }

    public function update(User $user, User $model): bool
    {
        return $user->id === $model->id || $user->hasRole('admin');
    }

    public function delete(User $user, User $model): bool
    {
        return $user->hasRole('admin') && $user->id !== $model->id;
    }
}

// Controller内での使用
final class UpdateController extends Controller
{
    public function __invoke(UpdateUserRequest $request, User $user): JsonResponse
    {
        $this->authorize('update', $user);
        
        // 処理続行
    }
}
```

## 7. Rate Limiting

### 7.1 API Rate Limiting設定
```php
// bootstrap/app.php - Laravel 12
->withMiddleware(function (Middleware $middleware) {
    $middleware->throttleApi('60,1'); // 1分間に60リクエスト
})

// RouteServiceProvider.php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

class RouteServiceProvider extends ServiceProvider
{
    public function boot(): void
    {
        RateLimiter::for('api', function (Request $request) {
            return Limit::perMinute(60)->by(
                $request->user()?->id ?: $request->ip()
            );
        });

        RateLimiter::for('login', function (Request $request) {
            return Limit::perMinute(5)->by($request->ip());
        });

        RateLimiter::for('heavy-api', function (Request $request) {
            return [
                Limit::perMinute(10)->by($request->user()?->id ?: $request->ip()),
                Limit::perHour(100)->by($request->user()?->id ?: $request->ip()),
            ];
        });
    }
}
```

## 8. API Documentation

### 8.1 OpenAPI仕様書
```php
/**
 * @OA\Post(
 *     path="/api/v1/users",
 *     summary="Create a new user",
 *     tags={"Users"},
 *     security={{"sanctum": {}}},
 *     @OA\RequestBody(
 *         required=true,
 *         @OA\JsonContent(
 *             required={"name", "email", "password"},
 *             @OA\Property(property="name", type="string", maxLength=100, example="John Doe"),
 *             @OA\Property(property="email", type="string", format="email", example="john@example.com"),
 *             @OA\Property(property="password", type="string", minLength=12, example="SecurePassword123!")
 *         )
 *     ),
 *     @OA\Response(
 *         response=201,
 *         description="User created successfully",
 *         @OA\JsonContent(ref="#/components/schemas/UserResource")
 *     ),
 *     @OA\Response(
 *         response=422,
 *         description="Validation error",
 *         @OA\JsonContent(
 *             @OA\Property(property="message", type="string", example="The given data was invalid."),
 *             @OA\Property(property="errors", type="object")
 *         )
 *     )
 * )
 */
final class StoreController extends Controller
{
    // 実装
}
```

## 9. バージョニング

### 9.1 URL バージョニング
```php
// routes/api.php
Route::prefix('v1')->group(function () {
    Route::apiResource('users', V1\UserController::class);
});

Route::prefix('v2')->group(function () {
    Route::apiResource('users', V2\UserController::class);
});

// ディレクトリ構造
app/Http/
  Controllers/Api/
    V1/
      UserController.php
    V2/
      UserController.php
  Resources/
    V1/
      UserResource.php
    V2/
      UserResource.php
```

## 指示テンプレート
API設計では以下を厳守してください：
- **RESTful設計**：適切なHTTPメソッド・ステータスコード使用
- **1Controller1Action**：単一責任の原則、`__invoke`メソッド使用
- **バリデーション徹底**：FormRequestでの入力検証、適切なエラーレスポンス
- **Resource活用**：一貫したレスポンス形式、条件付きフィールド
- **認証・認可**：Sanctum認証、Policy活用
- **Rate Limiting**：適切な制限設定、ユーザー・IP別制限
- **エラーハンドリング**：統一されたエラーレスポンス形式
- **翻訳キー使用**：全メッセージで翻訳キー使用
- **セキュリティ重視**：入力サニタイゼーション、適切な認可チェック