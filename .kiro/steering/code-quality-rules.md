---
inclusion: always
---

# コード品質・可読性ルール

目的：**複雑な条件分岐を避け**、可読性と保守性を最優先にしたコードを書く。

## 1. 条件分岐の簡潔化
- **複雑な条件式は禁止**：`($a && !$b) || ($c && $d)` のような複合条件は避ける
- **意味のある変数名で分割**：条件を意味のある変数に分割して可読性を向上
- **早期リターン**：ネストを深くせず、早期リターンで条件を単純化

```php
// ❌ 悪い例
if ($hasPermission || ($isAdmin && !$isLocked && $isActive)) {
    // 処理
}

// ✅ 良い例
$canAccess = $hasPermission || $this->isAuthorizedAdmin($user);
if ($canAccess) {
    // 処理
}
```

## 2. 論理演算子の優先使用
- **論理OR優先**：`$a ?: $b` → `$a || $b`（短絡評価でパフォーマンス向上）
- **論理AND優先**：条件チェックは `&&` で明確に表現
- **可読性重視**：「AまたはB」「AかつB」の意図を明確に

```php
// ❌ 三項演算子（短縮形）
$hasAccess = $hasDirectAccess ?: $this->checkPermission($userId);

// ✅ 論理OR（短絡評価）
$hasAccess = $hasDirectAccess || $this->checkPermission($userId);
```

## 3. メソッド・関数の単一責任
- **1メソッド1責任**：メソッドは1つの明確な責任のみを持つ
- **メソッド名で意図を表現**：`userCanAccessFeature()` のような意図が明確な名前
- **引数は最小限**：3個以上の引数は構造体・DTOに集約

## 4. PHP 8.4 新機能の活用
- **Property Hooks**：プロパティアクセス時の自動処理
- **Asymmetric Visibility**：読み取り専用プロパティの簡潔な定義
- **新しい配列関数**：`array_find()`, `array_find_key()`, `array_any()`, `array_all()`

```php
// PHP 8.4 Property Hooks
class User {
    public string $fullName {
        get => $this->firstName . ' ' . $this->lastName;
    }
    
    // Asymmetric Visibility
    public private(set) string $id;
}

// 新しい配列関数
$user = array_find($users, fn($u) => $u->isActive());
$hasActiveUser = array_any($users, fn($u) => $u->isActive());
```

## 5. 厳格型宣言とreadonly
- **厳格型宣言**：全PHPファイル先頭に `declare(strict_types=1);`
- **readonly プロパティ**：コンストラクタ注入される依存関係は `private readonly`
- **readonly クラス**：状態を持たないサービスクラスは `readonly class`

```php
<?php

declare(strict_types=1);

namespace App\Services;

readonly class UserService
{
    public function __construct(
        private UserRepository $repository,
        private NotificationService $notificationService,
    ) {}
}
```

## 6. リファクタリング指標
- **Cyclomatic Complexity < 10**：複雑度が10を超えたら分割
- **メソッド行数 < 20行**：長いメソッドは責任を分割
- **ネスト深度 < 3**：深いネストは早期リターンで解決
- **引数個数 < 4個**：多い引数は構造体に集約

## 7. ハードコーディング防止
- **文字列リテラルは禁止**：意味のある文字列は定数化または翻訳キー化
- **マジックナンバー禁止**：数値は定数化
- **設定値は外部化**：env/config ファイルで管理

```php
// ❌ ハードコーディング
if ($user->loginAttempts > 5) {
    $user->lockUntil = now()->addMinutes(30);
}

// ✅ 定数化
class SecurityLimits {
    public const MAX_LOGIN_ATTEMPTS = 5;
    public const LOCKOUT_MINUTES = 30;
}
```

## 8. インポート文の整理
- **未使用インポート削除**：実際に使用されていない `use` 文は削除
- **修飾子をインポートに置換**：`\Illuminate\Http\JsonResponse` → `use` + `JsonResponse`
- **グローバルクラスは例外**：`\DateTime`, `\Exception` は修飾子のまま

## 指示テンプレート
以下の原則に従ってコードを書いてください：
- **複雑な条件分岐は禁止**：条件は意味のある変数に分割
- **論理演算子優先**：`$a ?: $b` → `$a || $b`（短絡評価でパフォーマンス向上）
- **早期リターン**：ネストを深くせず、Guard句を活用
- **PHP 8.4新機能活用**：Property Hooks、Asymmetric Visibility、新配列関数を適切に使用
- **厳格型・readonly**：`declare(strict_types=1)` と `readonly` プロパティ/クラスを活用
- **1メソッド1責任**：メソッドは単一の明確な責任のみ
- **意図を表現する命名**：変数・メソッド名で処理内容が理解できるように
- **マジックナンバー禁止**：数値・文字列は定数化