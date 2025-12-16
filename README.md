# Kiro Agent Steering Rules

Laravel 12 + PHP 8.4 開発のための包括的なAgent Steeringルール集です。

## 概要

このリポジトリには、Kiro AIアシスタントがLaravel + PHP開発において一貫した高品質なコードを生成するためのルールセットが含まれています。各ルールは特定の開発領域に特化し、最新のベストプラクティスとLaravel 12 + PHP 8.4の新機能を活用します。

## Steeringファイル一覧

### 🔧 基本ルール（常時適用）

#### 1. コード品質・可読性ルール (`code-quality-rules.md`)
**目的**: 複雑な条件分岐を避け、可読性と保守性を最優先にしたコード作成

**主な内容**:
- 複雑な条件式の禁止と意味のある変数への分割
- 論理演算子の優先使用（`$a ?: $b` → `$a || $b`）
- PHP 8.4新機能の活用（Property Hooks、Asymmetric Visibility）
- 厳格型宣言とreadonly活用
- メソッドの単一責任原則

**適用例**:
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

#### 2. 多言語対応・翻訳管理ルール (`translation-management-rules.md`)
**目的**: 翻訳キーの重複防止と一貫性のある多言語対応

**主な内容**:
- 全ユーザー向けテキストの翻訳キー化必須
- 命名規則の統一（`app.section.subsection.key`）
- 全言語ファイル間の同期確認
- ハードコーディング防止

**適用例**:
```php
// ❌ ハードコーディング
return 'ログインが完了しました';

// ✅ 翻訳キー使用
return __('app.auth.login_successful');
```

#### 3. セキュリティベストプラクティス (`security-best-practices.md`)
**目的**: セキュリティ脆弱性を防止し、安全なアプリケーション構築

**主な内容**:
- 認証・認可の強化（Policy使用、2FA実装）
- XSS・CSRF・SQLインジェクション対策
- ファイルアップロードの安全な処理
- 機密情報の適切な管理
- Rate Limiting設定

### 🎯 ファイル種別特化ルール（自動適用）

#### 4. Laravel開発ルール (`laravel-development-rules.md`)
**適用対象**: `**/*.php`
**目的**: Laravel 12とPHP 8.4の流儀に沿った開発

**主な内容**:
- 1Controller1Action原則
- アーキテクチャ分離（QueryService/UseCase/Repository）
- Laravel 12新機能（`bootstrap/app.php`でのスケジュール設定）
- PHP 8.4新機能活用
- 厳格型・readonly活用

**適用例**:
```php
// Laravel 12 スケジューラー設定
->withSchedule(function ($schedule) {
    $schedule->command('users:cleanup')->daily();
})
```

#### 5. フロントエンド開発ルール (`frontend-development-rules.md`)
**適用対象**: `**/*.{blade.php,vue,js,ts,css,scss,html}`
**目的**: SEO・アクセシビリティ・パフォーマンス重視

**主な内容**:
- 見出し階層構造の厳守（h1→h2→h3順序）
- 構造化データ（JSON-LD）実装
- アクセシビリティ対応（WCAG 2.1 AA準拠）
- パフォーマンス最適化
- レスポンシブデザイン

#### 6. データベース設計ルール (`database-design-rules.md`)
**適用対象**: `**/{migrations,models,seeders}/**/*.php`
**目的**: パフォーマンス・保守性・整合性重視

**主な内容**:
- Migration設計とインデックス戦略
- 外部キー制約の適切な設定
- Eloquent Model最適化
- N+1問題対策
- データ整合性保証

#### 7. API設計ガイドライン (`api-design-guidelines.md`)
**適用対象**: `**/{api,resources,requests}/**/*.php`
**目的**: RESTful APIの一貫性・拡張性・セキュリティ

**主な内容**:
- RESTful設計原則
- 適切なHTTPステータスコード使用
- Request Validation・API Resources活用
- 認証・認可（Sanctum + Policy）
- Rate Limiting・エラーハンドリング

#### 8. テストガイドライン (`testing-guidelines.md`)
**適用対象**: `**/*Test.php`
**目的**: 効果的で保守性の高いテストコード作成

**主な内容**:
- テストピラミッド遵守（Unit 70% > Integration 20% > E2E 10%）
- 明確な命名規則（`test_[動作]_[条件]_[期待結果]`）
- AAA パターン（Arrange, Act, Assert）
- モック活用・Factory使用
- パフォーマンス・セキュリティテスト

### ⚡ 手動適用ルール

#### 9. パフォーマンス最適化 (`performance-optimization.md`)
**適用方法**: チャットで `#performance-optimization` と入力
**目的**: 高速化・スケーラビリティ向上

**主な内容**:
- データベース最適化（クエリ・インデックス）
- キャッシュ戦略（Redis活用）
- 非同期処理・Queue活用
- メモリ最適化
- CDN・静的ファイル配信

## 使用方法

### 自動適用
ファイルを編集すると、そのファイル種別に応じて関連するsteeringルールが自動的に適用されます。

### 手動適用
特定のルールを明示的に適用したい場合は、チャットで以下のように入力してください：

```
#performance-optimization を適用してパフォーマンスを最適化してください
```

## Laravel 12 + PHP 8.4 対応

### Laravel 12 新機能
- **新しいスケジューラー設定**: `bootstrap/app.php`の`withSchedule()`メソッド
- **ディレクトリ構造変更**: `app/Console/Kernel.php`廃止対応
- **Middleware設定**: 新しい`withMiddleware()`メソッド

### PHP 8.4 新機能
- **Property Hooks**: プロパティアクセス時の自動処理
- **Asymmetric Visibility**: `public private(set)`による読み取り専用プロパティ
- **新配列関数**: `array_find()`, `array_any()`, `array_all()`

## 開発フロー例

1. **新機能開発時**
   ```
   新しいユーザー管理機能を作成してください
   ```
   → 自動的にLaravel開発ルール、セキュリティルール、翻訳管理ルールが適用

2. **API開発時**
   ```
   RESTful APIでユーザー一覧取得機能を作成してください
   ```
   → API設計ガイドライン、セキュリティルールが適用

3. **パフォーマンス改善時**
   ```
   #performance-optimization を適用してデータベースクエリを最適化してください
   ```
   → パフォーマンス最適化ルールが適用

## 品質保証

各steeringルールは以下の観点で設計されています：

- **🔒 セキュリティ**: 脆弱性対策の徹底
- **🚀 パフォーマンス**: 高速化・スケーラビリティ
- **🌐 多言語対応**: 国際化対応の標準化
- **♿ アクセシビリティ**: WCAG準拠
- **🧪 テスタビリティ**: 効果的なテスト戦略
- **📚 保守性**: 可読性・拡張性の向上

## 貢献

新しいルールの追加や既存ルールの改善については、以下の手順で行ってください：

1. `.kiro/steering/` ディレクトリに新しいMarkdownファイルを作成
2. 適切なfront-matter（`inclusion`設定）を追加
3. 具体的なコード例と説明を含める
4. 翻訳キーを使用した多言語対応

## ライセンス

このプロジェクトはMITライセンスの下で公開されています。