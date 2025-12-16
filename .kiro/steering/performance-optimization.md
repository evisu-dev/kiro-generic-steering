---
inclusion: manual
---

# パフォーマンス最適化ガイドライン

目的：Laravel + PHPアプリケーションの高速化・スケーラビリティ向上。

## 1. データベース最適化

### 1.1 クエリ最適化
```php
// ❌ N+1問題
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
$posts = Post::with(['comments' => function ($query) {
    $query->where('is_approved', true)->limit(5);
}])->get();

// ✅ 必要なカラムのみ取得
$users = User::select(['id', 'name', 'email'])->get();

// ✅ exists() を使用した存在チェック
if (Post::where('user_id', $userId)->exists()) {
    // count() より高速
}
```

### 1.2 インデックス活用
```php
// Migration でのインデックス設計
Schema::create('posts', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->unsignedBigInteger('user_id');
    $table->string('status');
    $table->timestamp('published_at')->nullable();
    $table->timestamps();
    
    // よく使われるクエリパターンに基づくインデックス
    $table->index(['user_id', 'status']); // WHERE user_id = ? AND status = ?
    $table->index(['status', 'published_at']); // WHERE status = ? ORDER BY published_at
    $table->index('published_at'); // ORDER BY published_at
});

// クエリでのインデックス活用確認
// EXPLAIN を使用してクエリプランを確認
DB::listen(function ($query) {
    if (config('app.debug')) {
        Log::info('Query: ' . $query->sql);
        Log::info('Bindings: ' . json_encode($query->bindings));
        Log::info('Time: ' . $query->time . 'ms');
    }
});
```

### 1.3 大量データ処理
```php
// ✅ チャンク処理で大量データを効率的に処理
User::chunk(1000, function ($users) {
    foreach ($users as $user) {
        // メモリ効率的な処理
        $this->processUser($user);
    }
});

// ✅ カーソルベースのページネーション（大量データ）
User::orderBy('id')->cursorPaginate(100);

// ✅ 一括挿入・更新
User::insert($userData); // 一括挿入
User::upsert($userData, ['email'], ['name', 'updated_at']); // 一括upsert

// ✅ Raw クエリでの最適化（必要な場合のみ）
DB::statement('UPDATE users SET last_login = NOW() WHERE id IN (' . implode(',', $userIds) . ')');
```

## 2. キャッシュ戦略

### 2.1 クエリキャッシュ
```php
// ✅ クエリ結果のキャッシュ
$users = Cache::remember('active_users', 3600, function () {
    return User::where('is_active', true)->get();
});

// ✅ タグ付きキャッシュ
Cache::tags(['users', 'posts'])->put('user_posts_' . $userId, $posts, 3600);

// キャッシュ無効化
Cache::tags(['users'])->flush(); // users タグのキャッシュを全削除

// ✅ モデルキャッシュ
class User extends Model
{
    public function getActiveUsersAttribute()
    {
        return Cache::remember('users.active', 3600, function () {
            return $this->where('is_active', true)->get();
        });
    }
    
    // モデル更新時にキャッシュクリア
    protected static function boot()
    {
        parent::boot();
        
        static::saved(function () {
            Cache::forget('users.active');
        });
    }
}
```

### 2.2 Redis活用
```php
// config/cache.php
'stores' => [
    'redis' => [
        'driver' => 'redis',
        'connection' => 'cache',
        'lock_connection' => 'default',
    ],
],

// Redis での高速キャッシュ
class CacheService
{
    public function getUserStats(int $userId): array
    {
        $key = "user_stats:{$userId}";
        
        return Cache::store('redis')->remember($key, 3600, function () use ($userId) {
            return [
                'posts_count' => Post::where('user_id', $userId)->count(),
                'comments_count' => Comment::where('user_id', $userId)->count(),
                'last_activity' => User::find($userId)->last_login_at,
            ];
        });
    }
    
    public function invalidateUserStats(int $userId): void
    {
        Cache::store('redis')->forget("user_stats:{$userId}");
    }
}
```

### 2.3 HTTP キャッシュ
```php
// Response キャッシュ
class PostController extends Controller
{
    public function show(Post $post): JsonResponse
    {
        return response()
            ->json(new PostResource($post))
            ->setCache([
                'etag' => md5($post->updated_at),
                'last_modified' => $post->updated_at,
                'max_age' => 3600,
                'public' => true,
            ]);
    }
}

// Middleware でのキャッシュ制御
class CacheControlMiddleware
{
    public function handle(Request $request, Closure $next, string $maxAge = '3600'): Response
    {
        $response = $next($request);
        
        if ($request->isMethod('GET') && $response->isSuccessful()) {
            $response->headers->set('Cache-Control', "public, max-age={$maxAge}");
        }
        
        return $response;
    }
}
```

## 3. メモリ最適化

### 3.1 メモリ効率的なコード
```php
// ✅ Generator を使用したメモリ効率的な処理
function processLargeDataset(): Generator
{
    $offset = 0;
    $limit = 1000;
    
    do {
        $users = User::offset($offset)->limit($limit)->get();
        
        foreach ($users as $user) {
            yield $user; // メモリを節約
        }
        
        $offset += $limit;
    } while ($users->count() === $limit);
}

// 使用例
foreach (processLargeDataset() as $user) {
    // 大量データを少ないメモリで処理
    $this->processUser($user);
}

// ✅ 不要な変数の解放
$largeArray = range(1, 1000000);
// 処理
unset($largeArray); // メモリ解放
```

### 3.2 Collection最適化
```php
// ❌ 非効率なCollection操作
$users = User::all();
$activeUsers = $users->filter(function ($user) {
    return $user->is_active;
});

// ✅ データベースレベルでフィルタリング
$activeUsers = User::where('is_active', true)->get();

// ✅ lazy Collection（大量データ）
$users = User::cursor(); // LazyCollection を返す
$processedUsers = $users
    ->filter(fn($user) => $user->is_active)
    ->map(fn($user) => $this->processUser($user))
    ->take(100);
```

## 4. 非同期処理・Queue

### 4.1 Job Queue活用
```php
// 重い処理をQueue化
class ProcessUserDataJob implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;
    
    public function __construct(
        private readonly int $userId,
    ) {}
    
    public function handle(): void
    {
        $user = User::find($this->userId);
        
        // 重い処理（メール送信、画像処理など）
        $this->processUserData($user);
    }
    
    // 失敗時の処理
    public function failed(Throwable $exception): void
    {
        Log::error('Job failed', [
            'user_id' => $this->userId,
            'error' => $exception->getMessage(),
        ]);
    }
}

// Controller から非同期実行
class UserController extends Controller
{
    public function store(StoreUserRequest $request): JsonResponse
    {
        $user = User::create($request->validated());
        
        // 重い処理は非同期で実行
        ProcessUserDataJob::dispatch($user->id);
        
        return response()->json(['message' => __('app.user.created')], 201);
    }
}
```

### 4.2 Batch Job
```php
use Illuminate\Bus\Batch;
use Illuminate\Support\Facades\Bus;

// 大量の Job を Batch で実行
$jobs = collect($userIds)->map(function ($userId) {
    return new ProcessUserDataJob($userId);
});

Bus::batch($jobs)
    ->then(function (Batch $batch) {
        // 全Job完了時の処理
        Log::info('All jobs completed');
    })
    ->catch(function (Batch $batch, Throwable $e) {
        // Job失敗時の処理
        Log::error('Batch failed', ['error' => $e->getMessage()]);
    })
    ->finally(function (Batch $batch) {
        // 最終処理
        Cache::forget('batch_status_' . $batch->id);
    })
    ->dispatch();
```

## 5. フロントエンド最適化

### 5.1 アセット最適化
```php
// webpack.mix.js
const mix = require('laravel-mix');

mix.js('resources/js/app.js', 'public/js')
   .sass('resources/sass/app.scss', 'public/css')
   .options({
       processCssUrls: false
   })
   .version() // キャッシュバスティング
   .sourceMaps(false, 'source-map'); // 本番では無効化

if (mix.inProduction()) {
    mix.minify('public/js/app.js')
       .minify('public/css/app.css');
}
```

### 5.2 画像最適化
```php
// 画像リサイズ・最適化サービス
class ImageOptimizationService
{
    public function optimizeAndStore(UploadedFile $file, array $sizes = []): array
    {
        $optimizedImages = [];
        
        foreach ($sizes as $size => $dimensions) {
            $image = Image::make($file)
                ->resize($dimensions['width'], $dimensions['height'], function ($constraint) {
                    $constraint->aspectRatio();
                    $constraint->upsize();
                })
                ->encode('webp', 85); // WebP形式で85%品質
                
            $filename = $size . '_' . Str::uuid() . '.webp';
            Storage::put('images/' . $filename, $image);
            
            $optimizedImages[$size] = $filename;
        }
        
        return $optimizedImages;
    }
}

// レスポンシブ画像の生成
<picture>
    <source srcset="{{ asset('storage/images/large_' . $image) }}" media="(min-width: 1024px)">
    <source srcset="{{ asset('storage/images/medium_' . $image) }}" media="(min-width: 768px)">
    <img src="{{ asset('storage/images/small_' . $image) }}" alt="{{ $alt }}" loading="lazy">
</picture>
```

## 6. サーバー設定最適化

### 6.1 OPcache設定
```php
// php.ini での OPcache 最適化
opcache.enable=1
opcache.enable_cli=1
opcache.memory_consumption=256
opcache.interned_strings_buffer=16
opcache.max_accelerated_files=20000
opcache.validate_timestamps=0  // 本番環境では無効化
opcache.save_comments=0
opcache.fast_shutdown=1
```

### 6.2 Laravel設定最適化
```php
// 本番環境での最適化コマンド
php artisan config:cache    // 設定キャッシュ
php artisan route:cache     // ルートキャッシュ
php artisan view:cache      // ビューキャッシュ
php artisan event:cache     // イベントキャッシュ

// config/app.php での最適化
'debug' => env('APP_DEBUG', false), // 本番では必ずfalse

// config/logging.php
'channels' => [
    'stack' => [
        'driver' => 'stack',
        'channels' => env('LOG_STACK', 'single'),
        'ignore_exceptions' => false,
    ],
    
    'single' => [
        'driver' => 'single',
        'path' => storage_path('logs/laravel.log'),
        'level' => env('LOG_LEVEL', 'error'), // 本番ではerror以上のみ
    ],
],
```

## 7. モニタリング・プロファイリング

### 7.1 パフォーマンス監視
```php
// カスタムミドルウェアでのパフォーマンス測定
class PerformanceMonitoringMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        $startTime = microtime(true);
        $startMemory = memory_get_usage(true);
        
        $response = $next($request);
        
        $executionTime = (microtime(true) - $startTime) * 1000; // ms
        $memoryUsage = memory_get_usage(true) - $startMemory;
        
        if ($executionTime > 1000) { // 1秒以上の場合ログ出力
            Log::warning('Slow request detected', [
                'url' => $request->fullUrl(),
                'method' => $request->method(),
                'execution_time' => $executionTime,
                'memory_usage' => $memoryUsage,
                'user_id' => auth()->id(),
            ]);
        }
        
        return $response;
    }
}
```

### 7.2 クエリ監視
```php
// AppServiceProvider での クエリ監視
class AppServiceProvider extends ServiceProvider
{
    public function boot(): void
    {
        if (config('app.debug')) {
            DB::listen(function ($query) {
                if ($query->time > 100) { // 100ms以上のクエリをログ出力
                    Log::warning('Slow query detected', [
                        'sql' => $query->sql,
                        'bindings' => $query->bindings,
                        'time' => $query->time,
                    ]);
                }
            });
        }
    }
}
```

## 8. CDN・静的ファイル配信

### 8.1 CDN設定
```php
// config/filesystems.php
'disks' => [
    'cdn' => [
        'driver' => 's3',
        'key' => env('AWS_ACCESS_KEY_ID'),
        'secret' => env('AWS_SECRET_ACCESS_KEY'),
        'region' => env('AWS_DEFAULT_REGION'),
        'bucket' => env('AWS_BUCKET'),
        'url' => env('AWS_URL'),
        'endpoint' => env('AWS_ENDPOINT'),
        'use_path_style_endpoint' => env('AWS_USE_PATH_STYLE_ENDPOINT', false),
    ],
],

// アセットヘルパーでのCDN URL生成
function cdnAsset(string $path): string
{
    if (config('app.env') === 'production') {
        return config('app.cdn_url') . '/' . ltrim($path, '/');
    }
    
    return asset($path);
}
```

## 指示テンプレート
パフォーマンス最適化では以下を厳守してください：
- **クエリ最適化**：N+1問題対策、適切なインデックス使用、必要なカラムのみ取得
- **キャッシュ戦略**：クエリキャッシュ、Redis活用、HTTPキャッシュ設定
- **メモリ効率**：Generator使用、不要変数の解放、LazyCollection活用
- **非同期処理**：重い処理のQueue化、Batch Job活用
- **アセット最適化**：画像最適化、WebP使用、レスポンシブ画像
- **サーバー設定**：OPcache有効化、Laravel設定キャッシュ
- **監視・プロファイリング**：パフォーマンス測定、スロークエリ検出
- **CDN活用**：静的ファイルのCDN配信