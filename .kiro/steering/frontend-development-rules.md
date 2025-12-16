---
inclusion: fileMatch
fileMatchPattern: "**/*.{blade.php,vue,js,ts,css,scss,html}"
---

# フロントエンド開発ルール

目的：SEO・アクセシビリティ・パフォーマンスを重視したフロントエンド開発。

## 1. 見出し階層構造
- **順序厳守**：h1 → h2 → h3 → h4 の順序を守る（レベルをスキップしない）
- **1ページ1つのh1**：各ページにh1は1つのみ
- **論理的構造**：見出しはコンテンツの論理的階層を反映
- **アクセシビリティ重視**：スクリーンリーダーユーザーの体験を考慮

### 正しい見出し構造
```html
<h1>ページメインタイトル</h1>
  <h2>セクション1</h2>
    <h3>サブセクション1-1</h3>
    <h3>サブセクション1-2</h3>
  <h2>セクション2</h2>
    <h3>サブセクション2-1</h3>
      <h4>詳細項目2-1-1</h4>
```

### スクリーンリーダー専用見出し
```html
<!-- セクションに論理的な見出しが必要だが視覚的に不要な場合 -->
<section>
    <h2 class="sr-only">機能紹介</h2>
    <div class="feature">
        <h3>主要機能</h3>
    </div>
</section>
```

### sr-onlyクラス
```css
.sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0,0,0,0);
    white-space: nowrap;
    border: 0;
}
```

## 2. 構造化データ（JSON-LD）
- **@verbatim必須**：JSON-LD内の `@` 記号はBladeと衝突するため必ず `@verbatim` で囲む
- **静的値優先**：Blade構文（`{{ }}`, `{!! !!}`）は避け、静的な値を使用
- **@push使用**：レイアウトファイルの `@stack('structured-data')` に出力

### 基本構造
```php
@push('structured-data')
<script type="application/ld+json">
@verbatim
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "アプリケーション名",
  "applicationCategory": "BusinessApplication"
}
@endverbatim
</script>
@endpush
```

### 動的データが必要な場合
```php
// Controller内で
$structuredData = [
    '@context' => 'https://schema.org',
    '@type' => 'WebApplication',
    'name' => config('app.name'),
    'description' => __('app.seo.description')
];

// Bladeで出力
@push('structured-data')
<script type="application/ld+json">
{!! json_encode($structuredData, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE) !!}
</script>
@endpush
```

## 3. パフォーマンス最適化
- **軽量設計**：不要なライブラリ・フレームワークは避ける
- **遅延読み込み**：画像・フォントの遅延読み込み実装
- **差分更新**：DOM操作は必要最小限に
- **CSS最適化**：アニメーション・影・フィルタを抑制

### パフォーマンス予算
- **JavaScript**: 初回読み込み < 100KB（gzip）
- **CSS**: 初回読み込み < 50KB（gzip）
- **画像**: WebP形式優先、適切なサイズ最適化

### 画像最適化
```html
<!-- レスポンシブ画像 -->
<picture>
    <source srcset="image.webp" type="image/webp">
    <source srcset="image.jpg" type="image/jpeg">
    <img src="image.jpg" alt="説明文" loading="lazy">
</picture>

<!-- 遅延読み込み -->
<img src="placeholder.jpg" data-src="actual-image.jpg" alt="説明文" loading="lazy">
```

## 4. アクセシビリティ
- **キーボードナビゲーション**：全機能をキーボードで操作可能に
- **色のコントラスト**：WCAG 2.1 AA準拠（4.5:1以上）
- **フォーカス表示**：フォーカス状態を明確に表示
- **代替テキスト**：画像には適切なalt属性を設定

### フォーカス管理
```css
/* フォーカス表示の改善 */
:focus {
    outline: 2px solid #007cba;
    outline-offset: 2px;
}

/* フォーカス表示をスキップしたい場合 */
.focus-visible:focus:not(:focus-visible) {
    outline: none;
}
```

### ARIA属性の適切な使用
```html
<!-- ボタンの状態表示 -->
<button aria-pressed="false" aria-label="メニューを開く">
    <span aria-hidden="true">☰</span>
</button>

<!-- フォームのエラー表示 -->
<input type="email" aria-describedby="email-error" aria-invalid="true">
<div id="email-error" role="alert">有効なメールアドレスを入力してください</div>
```

## 5. SEO対策
- **メタタグ最適化**：title, description, OGPタグの適切な設定
- **構造化データ**：JSON-LDによる構造化データ実装
- **見出し階層**：論理的な見出し構造の維持
- **内部リンク**：適切な内部リンク構造

### 基本メタタグ
```html
<title>{{ $title ?? config('app.name') }}</title>
<meta name="description" content="{{ $description ?? __('app.seo.default_description') }}">
<meta property="og:title" content="{{ $ogTitle ?? $title ?? config('app.name') }}">
<meta property="og:description" content="{{ $ogDescription ?? $description }}">
<meta property="og:type" content="website">
<meta property="og:url" content="{{ request()->url() }}">
<meta property="og:image" content="{{ $ogImage ?? asset('images/og-default.jpg') }}">
```

## 6. レスポンシブデザイン
- **モバイルファースト**：モバイル端末を基準とした設計
- **ブレークポイント**：適切なブレークポイントの設定
- **タッチ操作**：タッチデバイスでの操作性を考慮
- **画面サイズ対応**：様々な画面サイズでの表示確認

### ブレークポイント例
```css
/* モバイル（デフォルト） */
.container { width: 100%; }

/* タブレット */
@media (min-width: 768px) {
    .container { width: 750px; }
}

/* デスクトップ */
@media (min-width: 1024px) {
    .container { width: 1000px; }
}

/* 大画面 */
@media (min-width: 1200px) {
    .container { width: 1140px; }
}
```

## 7. セキュリティ
- **XSS対策**：ユーザー入力の適切なエスケープ
- **CSRF対策**：フォームでのCSRFトークン使用
- **Content Security Policy**：適切なCSPヘッダー設定
- **HTTPSの強制**：全通信のHTTPS化

### CSPヘッダー例
```php
// middleware または config
'content-security-policy' => "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';"
```

## 8. 多言語対応
- **lang属性**：HTMLのlang属性を適切に設定
- **文字エンコーディング**：UTF-8の使用
- **RTL対応**：右から左に読む言語への対応検討
- **フォント対応**：各言語に適したフォントの選択

```html
<html lang="{{ app()->getLocale() }}">
<head>
    <meta charset="UTF-8">
    <!-- 言語別フォント設定 -->
    <link rel="preload" href="/fonts/noto-sans-jp.woff2" as="font" type="font/woff2" crossorigin>
</head>
```

## 指示テンプレート
フロントエンド開発では以下を厳守してください：
- **見出し階層厳守**：h1 → h2 → h3 の順序を守る（レベルスキップ禁止）
- **構造化データ実装**：JSON-LDは `@verbatim` で囲む
- **アクセシビリティ重視**：WCAG 2.1 AA準拠、スクリーンリーダー対応
- **パフォーマンス最適化**：軽量設計、遅延読み込み実装
- **SEO対策**：適切なメタタグ、構造化データ設定
- **レスポンシブ対応**：モバイルファースト設計
- **セキュリティ対策**：XSS・CSRF対策、CSP設定