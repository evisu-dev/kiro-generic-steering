---
inclusion: fileMatch
fileMatchPattern: "**/*.php"
---

# Laravel 12 開発ルール

目的：Laravel 12とPHP 8.4の流儀に沿って安全・可読・拡張容易に開発する。

## 0. 基本原則（必須順）
1. **シンプル優先**：Laravel標準の機構を使い、過度な抽象化をしない
2. **1 Controller 1 Action**：各Controllerは単一アクション（`__invoke`）のみ。責務は「指示（オーケストレーション）のみ」
3. **DBアクセスは QueryService 経由**：Controller/Service/Job から **Modelを直接参照しない**。読み取りは `QueryService`、書き込みは `Repository` を介す
4. **厳格型**：全PHPファイル先頭に `declare(strict_types=1);` を **namespace より前**に記述
5. **readonly プロパティ**：コンストラクタ注入される依存関係は `private readonly` で宣言。不変性保証とバグ予防
6. **final クラス**：Controller・Service・Repository は `final class` で宣言。継承による予期しない動作変更を防ぐ
7. **readonly クラス**：状態を持たないサービスクラスは `readonly class` で宣言。不変性保証とパフォーマンス向上
8. **PHP 8.4新機能活用**：Property Hooks、Asymmetric Visibility、新配列関数を適切に使用
9. **多言語対応**：UIテキストは翻訳キー化。文言は lang ファイル経由

## 1. ディレクトリ構成と責務
```
app/
  Http/
    Controllers/        # 1Controller1Action。入出力の橋渡しのみ
      User/
        Profile/        # 関連Controller群をディレクトリで集約
          EditController.php
          UpdateController.php
    Requests/           # FormRequest による検証
    Resources/          # API Resource（整形）
  Services/
    UseCases/           # 書き込み/業務ロジック（アプリケーションサービス）
    Query/              # 読み取り用 QueryService（集計・JOIN含む）
  Repositories/         # 書き込み側ポート（IF）
  Models/               # Eloquentモデル（**直接参照禁止**：QueryService/Repositoryのみが利用）
  Jobs/                 # バックグラウンド処理
  Events/, Listeners/   # 重要な状態遷移の通知
  Exceptions/
Providers/
  BindingServiceProvider.php  # IF→実装のバインド
```

## 2. Laravel 12 新機能の活用

### スケジューラー設定
- **Laravel 12では `app/Console/Kernel.php` は使用しない**
- スケジュール定義は `bootstrap/app.php` の `withSchedule()` メソッドで行う

```php
// bootstrap/app.php
<?php

use Illuminate\Foundation\Application;

return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        api: __DIR__.'/../routes/api.php',
        commands: __DIR__.'/../routes/console.php',
        health: '/up',
    )
    ->withMiddleware(function (Middleware $middleware) {
        //
    })
    ->withSchedule(function ($schedule) {
        $schedule->command('users:cleanup')->daily();
        $schedule->job(ProcessDataJob::class)
            ->everyMinute()->withoutOverlapping()->runInBackground();
    })
    ->withExceptions(function (Exceptions $exceptions) {
        //
    })->create();
```

### 新しいディレクトリ構造
```
bootstrap/
  app.php              # アプリケーション設定（Laravel 12の新構造）
routes/
  console.php          # Artisanコマンド定義
```

## 3. PHP 8.4 新機能の活用

### Property Hooks
```php
class User extends Model
{
    // 自動的にフルネームを生成
    public string $fullName {
        get => $this->firstName . ' ' . $this->lastName;
    }
    
    // パスワードの自動ハッシュ化
    public string $password {
        set(string $value) => Hash::make($value);
    }
}
```

### Asymmetric Visibility
```php
class UserService
{
    // 外部からは読み取り専用、内部では書き込み可能
    public private(set) string $lastProcessedId;
    
    public function processUser(User $user): void
    {
        // 内部では書き込み可能
        $this->lastProcessedId = $user->id;
    }
}
```

### 新しい配列関数
```php
// 条件に一致する最初の要素を取得
$activeUser = array_find($users, fn($user) => $user->isActive());

// 条件に一致する要素があるかチェック
$hasActiveUsers = array_any($users, fn($user) => $user->isActive());

// 全ての要素が条件を満たすかチェック
$allUsersActive = array_all($users, fn($user) => $user->isActive());
```

## 4. Controller設計（Laravel 12対応）

### 基本構造
```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\User\Profile;

use App\Http\Controllers\Controller;
use App\Http\Requests\User\UpdateProfileRequest;
use App\Services\UseCases\UpdateUserProfileService;
use Illuminate\Http\JsonResponse;

final class UpdateController extends Controller
{
    public function __construct(
        private readonly UpdateUserProfileService $updateService,
    ) {}

    public function __invoke(UpdateProfileRequest $request): JsonResponse
    {
        $user = $this->updateService->execute(
            userId: $request->user()->id,
            data: $request->validated(),
        );

        return response()->json([
            'message' => __('app.profile.updated_successfully'),
            'user' => $user,
        ]);
    }
}
```

### 関連Controllerのディレクトリ集約
```
app/Http/Controllers/
  User/
    Profile/
      ShowController.php      # プロフィール表示
      EditController.php      # プロフィール編集フォーム
      UpdateController.php    # プロフィール更新
    Settings/
      ShowController.php      # 設定表示
      UpdateController.php    # 設定更新
```

## 5. QueryService（読み取り専用）

```php
<?php

declare(strict_types=1);

namespace App\Services\Query;

use App\Models\User;
use Illuminate\Database\Eloquent\Collection;

readonly class UserQueryService
{
    public function findActiveUsers(): Collection
    {
        return User::where('is_active', true)
            ->with(['profile', 'roles'])
            ->orderBy('created_at', 'desc')
            ->get();
    }

    public function findUserWithStats(int $userId): ?User
    {
        return User::with(['posts' => function ($query) {
            $query->selectRaw('user_id, COUNT(*) as posts_count')
                  ->groupBy('user_id');
        }])->find($userId);
    }
}
```

## 6. UseCase（書き込み処理）

```php
<?php

declare(strict_types=1);

namespace App\Services\UseCases;

use App\Repositories\UserRepository;
use App\Events\UserProfileUpdated;
use Illuminate\Support\Facades\DB;

readonly class UpdateUserProfileService
{
    public function __construct(
        private UserRepository $userRepository,
    ) {}

    public function execute(int $userId, array $data): User
    {
        return DB::transaction(function () use ($userId, $data) {
            $user = $this->userRepository->findById($userId);
            
            if (!$user) {
                throw new UserNotFoundException(__('app.errors.user_not_found'));
            }

            $updatedUser = $this->userRepository->update($user, $data);
            
            event(new UserProfileUpdated($updatedUser));
            
            return $updatedUser;
        });
    }
}
```

## 7. Repository（データアクセス抽象化）

```php
<?php

declare(strict_types=1);

namespace App\Repositories;

use App\Models\User;

interface UserRepository
{
    public function findById(int $id): ?User;
    public function create(array $data): User;
    public function update(User $user, array $data): User;
    public function delete(User $user): bool;
}

// 実装
final class EloquentUserRepository implements UserRepository
{
    public function findById(int $id): ?User
    {
        return User::find($id);
    }

    public function create(array $data): User
    {
        return User::create($data);
    }

    public function update(User $user, array $data): User
    {
        $user->update($data);
        return $user->fresh();
    }

    public function delete(User $user): bool
    {
        return $user->delete();
    }
}
```

## 8. ルーティング（Laravel 12）

```php
// routes/web.php
use App\Http\Controllers\User\Profile\{ShowController, EditController, UpdateController};

Route::middleware(['auth'])->group(function () {
    Route::get('/profile', ShowController::class)->name('profile.show');
    Route::get('/profile/edit', EditController::class)->name('profile.edit');
    Route::put('/profile', UpdateController::class)->name('profile.update');
});

// routes/api.php
Route::middleware(['auth:sanctum'])->prefix('v1')->group(function () {
    Route::get('/users', App\Http\Controllers\Api\V1\User\IndexController::class);
    Route::post('/users', App\Http\Controllers\Api\V1\User\StoreController::class);
});
```

## 9. セキュリティ強化

### CSRF・Rate Limiting
```php
// config/app.php（Laravel 12）
'csrf' => [
    'cookie' => [
        'secure' => true,
        'same_site' => 'strict',
    ],
],

// Rate Limiting
Route::middleware(['throttle:api'])->group(function () {
    // API routes
});
```

### セキュリティヘッダー
```php
// bootstrap/app.php
->withMiddleware(function (Middleware $middleware) {
    $middleware->web(append: [
        \App\Http\Middleware\SecurityHeaders::class,
    ]);
})
```

## 10. 多言語対応（必須）

### 翻訳キーの使用
```php
// Controller
return response()->json([
    'message' => __('app.auth.login_successful'),
    'error' => __('app.errors.invalid_credentials'),
]);

// Blade
<h1>{{ __('app.dashboard.title') }}</h1>
<p>{{ __('app.messages.welcome', ['name' => $user->name]) }}</p>
```

### 言語ファイル構造
```php
// lang/ja/app.php
return [
    'auth' => [
        'login_successful' => 'ログインが完了しました',
        'logout_successful' => 'ログアウトしました',
    ],
    'dashboard' => [
        'title' => 'ダッシュボード',
        'welcome' => 'ようこそ、:nameさん',
    ],
    'errors' => [
        'user_not_found' => 'ユーザーが見つかりません',
        'invalid_credentials' => '認証情報が正しくありません',
    ],
];
```

## 11. テスト戦略

### Feature Test（Controller）
```php
<?php

declare(strict_types=1);

namespace Tests\Feature\User\Profile;

use Tests\TestCase;
use App\Models\User;

final class UpdateControllerTest extends TestCase
{
    public function test_user_can_update_profile(): void
    {
        $user = User::factory()->create();
        
        $response = $this->actingAs($user)
            ->putJson('/profile', [
                'name' => 'Updated Name',
                'email' => 'updated@example.com',
            ]);

        $response->assertOk()
            ->assertJson([
                'message' => __('app.profile.updated_successfully'),
            ]);
    }
}
```

## 指示テンプレート
Laravel 12開発では以下を厳守してください：
- **Laravel 12新構造**：`bootstrap/app.php`でのスケジュール設定、新ディレクトリ構造
- **PHP 8.4新機能活用**：Property Hooks、Asymmetric Visibility、新配列関数を適切に使用
- **多言語対応必須**：全てのテキストを翻訳キー化（`{{ __('app.section.key') }}`）
- **1Controller1Action**：`final class`で宣言、単一`__invoke`、関連Controllerは機能別ディレクトリで集約
- **readonly活用**：コンストラクタ注入は`private readonly`、状態を持たないサービスは`readonly class`
- **厳格型宣言**：全ファイル`declare(strict_types=1)`をnamespace前に
- **アーキテクチャ分離**：QueryService（読み取り）、UseCase（書き込み）、Repository（データアクセス）
- **セキュリティ重視**：CSRF、Rate Limiting、セキュリティヘッダーの適切な設定