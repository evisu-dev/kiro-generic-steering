---
inclusion: fileMatch
fileMatchPattern: "**/*Test.php"
---

# テストガイドライン

目的：Laravel + PHPにおける効果的で保守性の高いテストコードを作成する。

## 1. テスト戦略

### 1.1 テストピラミッド
```
    /\
   /  \     E2E Tests (少数)
  /____\    
 /      \   Integration Tests (中程度)
/________\  Unit Tests (多数)
```

- **Unit Tests (70%)**：単一クラス・メソッドの動作検証
- **Integration Tests (20%)**：複数コンポーネント間の連携検証
- **E2E Tests (10%)**：ユーザーシナリオ全体の検証

### 1.2 テスト命名規則
```php
// メソッド名：test_[動作]_[条件]_[期待結果]
public function test_user_can_update_profile_when_authenticated(): void
public function test_user_cannot_delete_other_users_profile(): void
public function test_returns_validation_error_when_email_is_invalid(): void
```

## 2. Unit Tests

### 2.1 Service層のテスト
```php
<?php

declare(strict_types=1);

namespace Tests\Unit\Services\UseCases;

use App\Services\UseCases\CreateUserService;
use App\Repositories\UserRepository;
use App\Events\UserCreated;
use Tests\TestCase;
use Mockery;

final class CreateUserServiceTest extends TestCase
{
    private CreateUserService $service;
    private UserRepository $userRepository;

    protected function setUp(): void
    {
        parent::setUp();
        
        $this->userRepository = Mockery::mock(UserRepository::class);
        $this->service = new CreateUserService($this->userRepository);
    }

    public function test_creates_user_successfully(): void
    {
        // Arrange
        $userData = [
            'name' => 'Test User',
            'email' => 'test@example.com',
            'password' => 'SecurePassword123!',
        ];
        
        $expectedUser = new User($userData);
        
        $this->userRepository
            ->shouldReceive('create')
            ->once()
            ->with($userData)
            ->andReturn($expectedUser);

        Event::fake();

        // Act
        $result = $this->service->execute($userData);

        // Assert
        $this->assertEquals($expectedUser, $result);
        Event::assertDispatched(UserCreated::class);
    }

    public function test_throws_exception_when_email_already_exists(): void
    {
        // Arrange
        $userData = [
            'name' => 'Test User',
            'email' => 'existing@example.com',
            'password' => 'SecurePassword123!',
        ];

        $this->userRepository
            ->shouldReceive('create')
            ->once()
            ->with($userData)
            ->andThrow(new DuplicateEmailException());

        // Act & Assert
        $this->expectException(DuplicateEmailException::class);
        $this->service->execute($userData);
    }
}
```

### 2.2 QueryService層のテスト
```php
<?php

declare(strict_types=1);

namespace Tests\Unit\Services\Query;

use App\Services\Query\UserQueryService;
use App\Models\User;
use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;

final class UserQueryServiceTest extends TestCase
{
    use RefreshDatabase;

    private UserQueryService $queryService;

    protected function setUp(): void
    {
        parent::setUp();
        $this->queryService = new UserQueryService();
    }

    public function test_finds_active_users_only(): void
    {
        // Arrange
        $activeUser = User::factory()->create(['is_active' => true]);
        $inactiveUser = User::factory()->create(['is_active' => false]);

        // Act
        $result = $this->queryService->findActiveUsers();

        // Assert
        $this->assertCount(1, $result);
        $this->assertTrue($result->contains($activeUser));
        $this->assertFalse($result->contains($inactiveUser));
    }

    public function test_returns_users_with_post_count(): void
    {
        // Arrange
        $user = User::factory()->create();
        Post::factory()->count(3)->create(['user_id' => $user->id]);

        // Act
        $result = $this->queryService->findUserWithStats($user->id);

        // Assert
        $this->assertNotNull($result);
        $this->assertEquals(3, $result->posts_count);
    }
}
```

## 3. Feature Tests

### 3.1 Controller層のテスト
```php
<?php

declare(strict_types=1);

namespace Tests\Feature\Http\Controllers\User\Profile;

use App\Models\User;
use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;

final class UpdateControllerTest extends TestCase
{
    use RefreshDatabase;

    public function test_user_can_update_own_profile(): void
    {
        // Arrange
        $user = User::factory()->create([
            'name' => 'Original Name',
            'email' => 'original@example.com',
        ]);

        $updateData = [
            'name' => 'Updated Name',
            'email' => 'updated@example.com',
        ];

        // Act
        $response = $this->actingAs($user)
            ->putJson(route('profile.update'), $updateData);

        // Assert
        $response->assertOk()
            ->assertJson([
                'message' => __('app.profile.updated_successfully'),
            ]);

        $this->assertDatabaseHas('users', [
            'id' => $user->id,
            'name' => 'Updated Name',
            'email' => 'updated@example.com',
        ]);
    }

    public function test_user_cannot_update_profile_with_invalid_data(): void
    {
        // Arrange
        $user = User::factory()->create();
        
        $invalidData = [
            'name' => '', // 必須項目が空
            'email' => 'invalid-email', // 無効なメール形式
        ];

        // Act
        $response = $this->actingAs($user)
            ->putJson(route('profile.update'), $invalidData);

        // Assert
        $response->assertUnprocessable()
            ->assertJsonValidationErrors(['name', 'email']);
    }

    public function test_guest_cannot_update_profile(): void
    {
        // Arrange
        $updateData = [
            'name' => 'Updated Name',
            'email' => 'updated@example.com',
        ];

        // Act
        $response = $this->putJson(route('profile.update'), $updateData);

        // Assert
        $response->assertUnauthorized();
    }

    public function test_user_cannot_update_other_users_profile(): void
    {
        // Arrange
        $user = User::factory()->create();
        $otherUser = User::factory()->create();
        
        $updateData = [
            'name' => 'Malicious Update',
            'email' => 'malicious@example.com',
        ];

        // Act
        $response = $this->actingAs($user)
            ->putJson(route('profile.update', $otherUser), $updateData);

        // Assert
        $response->assertForbidden();
    }
}
```

### 3.2 API認証テスト
```php
<?php

declare(strict_types=1);

namespace Tests\Feature\Api\V1\Auth;

use App\Models\User;
use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Sanctum\Sanctum;

final class LoginControllerTest extends TestCase
{
    use RefreshDatabase;

    public function test_user_can_login_with_valid_credentials(): void
    {
        // Arrange
        $user = User::factory()->create([
            'email' => 'test@example.com',
            'password' => Hash::make('SecurePassword123!'),
        ]);

        $credentials = [
            'email' => 'test@example.com',
            'password' => 'SecurePassword123!',
        ];

        // Act
        $response = $this->postJson('/api/v1/auth/login', $credentials);

        // Assert
        $response->assertOk()
            ->assertJsonStructure([
                'message',
                'token',
                'user' => ['id', 'name', 'email'],
            ]);
    }

    public function test_user_cannot_login_with_invalid_credentials(): void
    {
        // Arrange
        $user = User::factory()->create([
            'email' => 'test@example.com',
            'password' => Hash::make('SecurePassword123!'),
        ]);

        $invalidCredentials = [
            'email' => 'test@example.com',
            'password' => 'WrongPassword',
        ];

        // Act
        $response = $this->postJson('/api/v1/auth/login', $invalidCredentials);

        // Assert
        $response->assertUnauthorized()
            ->assertJson([
                'message' => __('app.auth.invalid_credentials'),
            ]);
    }

    public function test_authenticated_user_can_access_protected_route(): void
    {
        // Arrange
        $user = User::factory()->create();
        Sanctum::actingAs($user);

        // Act
        $response = $this->getJson('/api/v1/user/profile');

        // Assert
        $response->assertOk();
    }
}
```

## 4. Database Tests

### 4.1 Model関係のテスト
```php
<?php

declare(strict_types=1);

namespace Tests\Unit\Models;

use App\Models\User;
use App\Models\Post;
use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;

final class UserTest extends TestCase
{
    use RefreshDatabase;

    public function test_user_has_many_posts(): void
    {
        // Arrange
        $user = User::factory()->create();
        $posts = Post::factory()->count(3)->create(['user_id' => $user->id]);

        // Act
        $userPosts = $user->posts;

        // Assert
        $this->assertCount(3, $userPosts);
        $this->assertInstanceOf(Post::class, $userPosts->first());
    }

    public function test_user_full_name_accessor(): void
    {
        // Arrange & Act
        $user = User::factory()->create([
            'first_name' => 'John',
            'last_name' => 'Doe',
        ]);

        // Assert
        $this->assertEquals('John Doe', $user->full_name);
    }

    public function test_user_password_is_hashed_on_creation(): void
    {
        // Arrange & Act
        $user = User::factory()->create([
            'password' => 'PlainPassword123!',
        ]);

        // Assert
        $this->assertNotEquals('PlainPassword123!', $user->password);
        $this->assertTrue(Hash::check('PlainPassword123!', $user->password));
    }
}
```

### 4.2 Migration/Seederテスト
```php
<?php

declare(strict_types=1);

namespace Tests\Feature\Database;

use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Schema;

final class UserMigrationTest extends TestCase
{
    use RefreshDatabase;

    public function test_users_table_has_expected_columns(): void
    {
        // Assert
        $this->assertTrue(Schema::hasTable('users'));
        $this->assertTrue(Schema::hasColumns('users', [
            'id', 'name', 'email', 'email_verified_at', 
            'password', 'remember_token', 'created_at', 'updated_at'
        ]));
    }

    public function test_users_table_has_unique_email_constraint(): void
    {
        // Arrange
        User::factory()->create(['email' => 'test@example.com']);

        // Act & Assert
        $this->expectException(QueryException::class);
        User::factory()->create(['email' => 'test@example.com']);
    }
}
```

## 5. Test Helpers & Factories

### 5.1 カスタムアサーション
```php
<?php

declare(strict_types=1);

namespace Tests;

use Illuminate\Foundation\Testing\TestCase as BaseTestCase;

abstract class TestCase extends BaseTestCase
{
    use CreatesApplication;

    protected function assertDatabaseHasUser(array $attributes): void
    {
        $this->assertDatabaseHas('users', $attributes);
    }

    protected function assertUserReceivesEmail(User $user, string $mailable): void
    {
        Mail::assertSent($mailable, function ($mail) use ($user) {
            return $mail->hasTo($user->email);
        });
    }

    protected function assertEventDispatched(string $event, callable $callback = null): void
    {
        Event::assertDispatched($event, $callback);
    }

    protected function createAuthenticatedUser(array $attributes = []): User
    {
        $user = User::factory()->create($attributes);
        $this->actingAs($user);
        return $user;
    }
}
```

### 5.2 Factory定義
```php
<?php

declare(strict_types=1);

namespace Database\Factories;

use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Facades\Hash;

final class UserFactory extends Factory
{
    protected $model = User::class;

    public function definition(): array
    {
        return [
            'name' => $this->faker->name(),
            'email' => $this->faker->unique()->safeEmail(),
            'email_verified_at' => now(),
            'password' => Hash::make('password'),
            'remember_token' => Str::random(10),
        ];
    }

    public function unverified(): static
    {
        return $this->state(fn (array $attributes) => [
            'email_verified_at' => null,
        ]);
    }

    public function admin(): static
    {
        return $this->state(fn (array $attributes) => [
            'role' => 'admin',
        ]);
    }

    public function withPosts(int $count = 3): static
    {
        return $this->has(Post::factory()->count($count));
    }
}
```

## 6. Performance Tests

### 6.1 クエリパフォーマンステスト
```php
<?php

declare(strict_types=1);

namespace Tests\Performance;

use App\Services\Query\UserQueryService;
use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

final class UserQueryPerformanceTest extends TestCase
{
    use RefreshDatabase;

    public function test_find_active_users_executes_single_query(): void
    {
        // Arrange
        User::factory()->count(100)->create();
        $queryService = new UserQueryService();
        
        // Act
        DB::enableQueryLog();
        $queryService->findActiveUsers();
        $queries = DB::getQueryLog();
        DB::disableQueryLog();

        // Assert
        $this->assertCount(1, $queries, 'Should execute only one query');
    }

    public function test_user_with_posts_avoids_n_plus_1(): void
    {
        // Arrange
        $users = User::factory()->count(10)->create();
        $users->each(fn($user) => Post::factory()->count(5)->create(['user_id' => $user->id]));
        
        $queryService = new UserQueryService();

        // Act
        DB::enableQueryLog();
        $result = $queryService->findUsersWithPosts();
        $result->each(fn($user) => $user->posts->count()); // アクセスしてN+1を検証
        $queries = DB::getQueryLog();
        DB::disableQueryLog();

        // Assert
        $this->assertLessThanOrEqual(2, count($queries), 'Should avoid N+1 queries');
    }
}
```

## 7. Security Tests

### 7.1 認可テスト
```php
<?php

declare(strict_types=1);

namespace Tests\Feature\Security;

use App\Models\User;
use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;

final class AuthorizationTest extends TestCase
{
    use RefreshDatabase;

    public function test_user_cannot_access_admin_routes(): void
    {
        // Arrange
        $user = User::factory()->create(['role' => 'user']);

        // Act
        $response = $this->actingAs($user)
            ->getJson('/api/v1/admin/users');

        // Assert
        $response->assertForbidden();
    }

    public function test_admin_can_access_admin_routes(): void
    {
        // Arrange
        $admin = User::factory()->admin()->create();

        // Act
        $response = $this->actingAs($admin)
            ->getJson('/api/v1/admin/users');

        // Assert
        $response->assertOk();
    }

    public function test_rate_limiting_blocks_excessive_requests(): void
    {
        // Arrange
        $user = User::factory()->create();

        // Act - 制限を超えるリクエストを送信
        for ($i = 0; $i < 61; $i++) {
            $response = $this->actingAs($user)
                ->getJson('/api/v1/user/profile');
        }

        // Assert
        $response->assertTooManyRequests();
    }
}
```

## 8. Test Organization

### 8.1 テストグループ化
```php
// phpunit.xml
<testsuites>
    <testsuite name="Unit">
        <directory suffix="Test.php">./tests/Unit</directory>
    </testsuite>
    <testsuite name="Feature">
        <directory suffix="Test.php">./tests/Feature</directory>
    </testsuite>
    <testsuite name="Performance">
        <directory suffix="Test.php">./tests/Performance</directory>
    </testsuite>
</testsuites>

// 実行コマンド
php artisan test --testsuite=Unit
php artisan test --testsuite=Feature
php artisan test --group=security
```

### 8.2 テストデータ管理
```php
// tests/Datasets/UserDataset.php
class UserDataset
{
    public static function validUserData(): array
    {
        return [
            'name' => 'Test User',
            'email' => 'test@example.com',
            'password' => 'SecurePassword123!',
        ];
    }

    public static function invalidUserData(): array
    {
        return [
            'empty name' => ['name' => ''],
            'invalid email' => ['email' => 'invalid-email'],
            'weak password' => ['password' => '123'],
        ];
    }
}
```

## 指示テンプレート
テスト作成では以下を厳守してください：
- **テストピラミッド遵守**：Unit(70%) > Integration(20%) > E2E(10%)
- **明確な命名**：`test_[動作]_[条件]_[期待結果]` 形式
- **AAA パターン**：Arrange, Act, Assert の明確な分離
- **モック活用**：外部依存をモックして単体テストを独立化
- **Factory使用**：テストデータはFactoryで生成
- **パフォーマンステスト**：N+1クエリ問題の検証
- **セキュリティテスト**：認可・Rate Limiting・入力検証の確認
- **翻訳キー使用**：エラーメッセージ検証でも翻訳キーを使用