---
inclusion: fileMatch
fileMatchPattern: "**/{migrations,models,seeders}/**/*.php"
---

# データベース設計ルール

目的：Laravel + MySQLにおけるパフォーマンス・保守性・整合性を重視したデータベース設計。

## 1. Migration設計

### 1.1 基本原則
```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            // 主キー
            $table->id();
            
            // 必須カラム
            $table->string('name', 100)->comment('ユーザー名');
            $table->string('email', 255)->unique()->comment('メールアドレス');
            $table->timestamp('email_verified_at')->nullable()->comment('メール認証日時');
            $table->string('password')->comment('ハッシュ化パスワード');
            
            // オプションカラム
            $table->string('remember_token', 100)->nullable()->comment('ログイン保持トークン');
            $table->boolean('is_active')->default(true)->comment('アクティブ状態');
            
            // タイムスタンプ
            $table->timestamps();
            
            // インデックス
            $table->index(['email', 'is_active'], 'idx_users_email_active');
            $table->index('created_at', 'idx_users_created_at');
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('users');
    }
};
```

### 1.2 命名規則
- **テーブル名**：複数形、スネークケース（`users`, `user_profiles`）
- **カラム名**：スネークケース（`created_at`, `user_id`）
- **外部キー**：`{参照テーブル単数形}_id`（`user_id`, `category_id`）
- **インデックス名**：`idx_{テーブル名}_{カラム名}`（`idx_users_email`）
- **制約名**：`fk_{テーブル名}_{参照テーブル名}`（`fk_posts_users`）

### 1.3 データ型の選択
```php
// 文字列
$table->string('name', 100);           // VARCHAR(100) - 固定長上限
$table->text('description');           // TEXT - 長文
$table->json('metadata');              // JSON - 構造化データ

// 数値
$table->id();                          // BIGINT UNSIGNED AUTO_INCREMENT
$table->unsignedBigInteger('user_id'); // BIGINT UNSIGNED - 外部キー
$table->decimal('price', 10, 2);       // DECIMAL(10,2) - 金額
$table->integer('sort_order');         // INT - 順序

// 日時
$table->timestamp('created_at');       // TIMESTAMP - 作成日時
$table->date('birth_date');           // DATE - 生年月日
$table->time('start_time');           // TIME - 時刻のみ

// 真偽値
$table->boolean('is_active');         // TINYINT(1) - フラグ

// 列挙型（PHP 8.1+）
$table->enum('status', ['draft', 'published', 'archived']);
```

## 2. インデックス戦略

### 2.1 インデックス設計原則
```php
// 単一カラムインデックス
$table->index('email');                    // 検索頻度が高い
$table->index('created_at');               // 範囲検索・ソート用

// 複合インデックス（カラム順序重要）
$table->index(['user_id', 'status']);     // user_id での絞り込み後、status で絞り込み
$table->index(['status', 'created_at']);  // status での絞り込み後、created_at でソート

// ユニークインデックス
$table->unique('email');                   // 重複防止
$table->unique(['user_id', 'category_id']); // 複合ユニーク制約

// 部分インデックス（MySQL 8.0+）
$table->index('title')->where('is_published = 1');
```

### 2.2 インデックス最適化
```php
// ❌ 悪い例：カラム順序が不適切
$table->index(['created_at', 'user_id']); // created_at での絞り込みは範囲が広すぎる

// ✅ 良い例：選択性の高いカラムを先頭に
$table->index(['user_id', 'created_at']); // user_id で絞り込み後、created_at でソート

// ❌ 悪い例：不要なインデックス
$table->index('id');                       // 主キーには自動でインデックスが作成される

// ✅ 良い例：クエリパターンに基づいたインデックス
// WHERE user_id = ? AND status IN (?, ?) ORDER BY created_at DESC
$table->index(['user_id', 'status', 'created_at']);
```

## 3. 外部キー制約

### 3.1 外部キー設定
```php
Schema::create('posts', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('content');
    
    // 外部キー
    $table->unsignedBigInteger('user_id')->comment('投稿者ID');
    $table->unsignedBigInteger('category_id')->comment('カテゴリID');
    
    $table->timestamps();
    
    // 外部キー制約
    $table->foreign('user_id', 'fk_posts_users')
          ->references('id')
          ->on('users')
          ->onDelete('cascade')      // ユーザー削除時は投稿も削除
          ->onUpdate('cascade');
          
    $table->foreign('category_id', 'fk_posts_categories')
          ->references('id')
          ->on('categories')
          ->onDelete('restrict')     // カテゴリ削除時は制限
          ->onUpdate('cascade');
          
    // インデックス（外部キーには自動で作成されるが、明示的に定義）
    $table->index('user_id');
    $table->index('category_id');
    $table->index(['user_id', 'created_at']); // よく使われるクエリパターン用
});
```

### 3.2 削除・更新ポリシー
```php
// CASCADE：親レコード削除時に子レコードも削除
->onDelete('cascade')    // ユーザー削除 → 投稿も削除

// RESTRICT：子レコードが存在する場合、親レコード削除を拒否
->onDelete('restrict')   // 投稿が存在する場合、カテゴリ削除不可

// SET NULL：親レコード削除時に外部キーをNULLに設定
->onDelete('set null')   // 管理者削除 → 投稿の管理者IDをNULL

// NO ACTION：制約チェックを遅延（トランザクション終了時）
->onDelete('no action')
```

## 4. Model設計

### 4.1 Eloquent Model基本構造
```php
<?php

declare(strict_types=1);

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\SoftDeletes;

final class Post extends Model
{
    use HasFactory, SoftDeletes;

    protected $fillable = [
        'title',
        'content',
        'status',
        'user_id',
        'category_id',
    ];

    protected $casts = [
        'published_at' => 'datetime',
        'is_featured' => 'boolean',
        'metadata' => 'array',
        'status' => PostStatus::class, // Enum cast (PHP 8.1+)
    ];

    protected $dates = [
        'deleted_at',
    ];

    // リレーション
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }

    public function category(): BelongsTo
    {
        return $this->belongsTo(Category::class);
    }

    public function comments(): HasMany
    {
        return $this->hasMany(Comment::class);
    }

    // スコープ
    public function scopePublished($query)
    {
        return $query->where('status', PostStatus::PUBLISHED);
    }

    public function scopeByUser($query, int $userId)
    {
        return $query->where('user_id', $userId);
    }

    // アクセサ（PHP 8.4 Property Hooks推奨）
    public string $excerpt {
        get => Str::limit($this->content, 100);
    }

    // ミューテータ（PHP 8.4 Property Hooks推奨）
    public string $title {
        set(string $value) => Str::title(trim($value));
    }
}
```

### 4.2 Enum活用（PHP 8.1+）
```php
<?php

declare(strict_types=1);

namespace App\Enums;

enum PostStatus: string
{
    case DRAFT = 'draft';
    case PUBLISHED = 'published';
    case ARCHIVED = 'archived';

    public function label(): string
    {
        return match($this) {
            self::DRAFT => __('app.post.status.draft'),
            self::PUBLISHED => __('app.post.status.published'),
            self::ARCHIVED => __('app.post.status.archived'),
        };
    }

    public function color(): string
    {
        return match($this) {
            self::DRAFT => 'gray',
            self::PUBLISHED => 'green',
            self::ARCHIVED => 'red',
        };
    }

    public static function active(): array
    {
        return [self::DRAFT, self::PUBLISHED];
    }
}
```

## 5. パフォーマンス最適化

### 5.1 N+1問題対策
```php
// ❌ N+1問題が発生
$posts = Post::all();
foreach ($posts as $post) {
    echo $post->user->name; // 各投稿ごとにクエリ実行
}

// ✅ Eager Loading
$posts = Post::with('user')->get();
foreach ($posts as $post) {
    echo $post->user->name; // 事前に読み込み済み
}

// ✅ 条件付きEager Loading
$posts = Post::with(['user', 'comments' => function ($query) {
    $query->where('is_approved', true)->limit(5);
}])->get();

// ✅ Lazy Eager Loading
$posts = Post::all();
$posts->load('user'); // 後から一括読み込み
```

### 5.2 クエリ最適化
```php
// ❌ 非効率なクエリ
$users = User::all()->where('is_active', true);

// ✅ データベースレベルでフィルタリング
$users = User::where('is_active', true)->get();

// ❌ 不要なカラムを取得
$users = User::all();

// ✅ 必要なカラムのみ取得
$users = User::select(['id', 'name', 'email'])->get();

// ✅ チャンク処理で大量データを効率的に処理
User::chunk(1000, function ($users) {
    foreach ($users as $user) {
        // 処理
    }
});
```

## 6. データ整合性

### 6.1 バリデーション
```php
// Migration レベル
$table->string('email')->unique();
$table->decimal('price', 10, 2)->unsigned(); // 負の値を防ぐ
$table->enum('status', ['active', 'inactive']);

// Model レベル
class User extends Model
{
    protected $casts = [
        'email_verified_at' => 'datetime',
        'is_active' => 'boolean',
    ];

    // Model Events
    protected static function boot()
    {
        parent::boot();

        static::creating(function ($user) {
            $user->email = strtolower($user->email);
        });
    }
}

// Application レベル（FormRequest）
class CreateUserRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'email' => ['required', 'email', 'unique:users,email'],
            'name' => ['required', 'string', 'max:100'],
        ];
    }
}
```

### 6.2 トランザクション
```php
// 基本的なトランザクション
DB::transaction(function () {
    $user = User::create($userData);
    $profile = Profile::create(['user_id' => $user->id] + $profileData);
    
    // 何らかのエラーが発生した場合、自動的にロールバック
    if (!$this->sendWelcomeEmail($user)) {
        throw new Exception('Failed to send welcome email');
    }
});

// 手動トランザクション制御
DB::beginTransaction();
try {
    $user = User::create($userData);
    $profile = Profile::create(['user_id' => $user->id] + $profileData);
    
    DB::commit();
} catch (Exception $e) {
    DB::rollback();
    throw $e;
}
```

## 7. セキュリティ

### 7.1 Mass Assignment保護
```php
class User extends Model
{
    // ホワイトリスト方式（推奨）
    protected $fillable = [
        'name',
        'email',
        'password',
    ];

    // ブラックリスト方式
    protected $guarded = [
        'id',
        'is_admin',
        'created_at',
        'updated_at',
    ];

    // 完全に保護されたカラム
    protected $hidden = [
        'password',
        'remember_token',
    ];
}
```

### 7.2 機密データの暗号化
```php
class User extends Model
{
    protected $casts = [
        'social_security_number' => 'encrypted',
        'credit_card_number' => 'encrypted',
    ];

    // カスタム暗号化
    public function setCreditCardNumberAttribute($value)
    {
        $this->attributes['credit_card_number'] = encrypt($value);
    }

    public function getCreditCardNumberAttribute($value)
    {
        return decrypt($value);
    }
}
```

## 8. Seeder設計

### 8.1 効率的なSeeder
```php
<?php

declare(strict_types=1);

namespace Database\Seeders;

use App\Models\User;
use App\Models\Post;
use Illuminate\Database\Seeder;

final class DatabaseSeeder extends Seeder
{
    public function run(): void
    {
        // 大量データは一括挿入
        User::factory()
            ->count(1000)
            ->has(Post::factory()->count(5))
            ->create();

        // 特定のテストデータ
        $admin = User::factory()->create([
            'name' => 'Admin User',
            'email' => 'admin@example.com',
            'is_admin' => true,
        ]);

        // 関連データも同時作成
        Post::factory()
            ->count(10)
            ->for($admin)
            ->create();
    }
}
```

## 指示テンプレート
データベース設計では以下を厳守してください：
- **命名規則統一**：テーブル複数形、カラムスネークケース、適切な制約名
- **適切なデータ型**：用途に応じた最適なデータ型選択
- **インデックス戦略**：クエリパターンに基づく効率的なインデックス設計
- **外部キー制約**：データ整合性保証、適切な削除・更新ポリシー
- **パフォーマンス重視**：N+1問題対策、効率的なクエリ設計
- **セキュリティ対策**：Mass Assignment保護、機密データ暗号化
- **全カラムコメント**：意味・単位・制約を明記
- **翻訳キー使用**：Enumのlabelメソッドでも翻訳キー使用