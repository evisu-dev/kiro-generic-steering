---
inclusion: always
---

# 多言語対応・翻訳管理ルール

目的：翻訳キーの重複を防止し、一貫性のある多言語対応を実現する。

## 1. 基本原則
- **重複キー禁止**：同一ファイル内での重複キーは絶対禁止
- **命名規則統一**：セクション.機能.詳細の階層構造を厳守
- **全言語同期必須**：キー追加時は必ず全対応言語同時追加

## 2. 翻訳対応の必須手順

### 2.1 翻訳キー追加時
1. **基本言語キーを追加**：`lang/{locale}/app.php` に追加
2. **全言語キーを同時追加**：対応する全言語ファイルに追加
3. **体系的同期確認**：全キー抽出による全言語間チェック
4. **不足があれば即座に補完**

### 2.2 テンプレート修正完了時
1. **使用翻訳キーの洗い出し**：`__('app.section.key')` を全て抽出
2. **体系的存在確認**：全言語ファイル間での双方向チェック
3. **セクション単位確認**：セクション全体の欠落検出
4. **不足キーの即座追加**：見つかった不足キーを全言語に追加

## 3. キー命名規則

### 3.1 階層構造
```
app.section.subsection.key_name
```

### 3.2 命名パターン
- **動作系**：`action_object`（例：`send_email`, `delete_account`）
- **状態系**：`object_state`（例：`email_verified`, `account_locked`）
- **メッセージ系**：`message_type`（例：`success_message`, `error_occurred`）

### 3.3 禁止パターン
- 同義語の重複：`resend_verification` と `resend_verification_email`
- 略語の混在：`btn` と `button`
- 言語混在：`login_ボタン`

## 4. 翻訳キー使用方法

### 4.1 Bladeテンプレート
```php
<!-- 基本的な使用 -->
{{ __('app.auth.login') }}

<!-- パラメータ付き -->
{{ __('app.messages.welcome', ['name' => $user->name]) }}

<!-- 複数形対応 -->
{{ trans_choice('app.items.count', $count, ['count' => $count]) }}
```

### 4.2 Controller・Service
```php
// フラッシュメッセージ
session()->flash('success', __('app.messages.saved_successfully'));

// 例外メッセージ
throw new ValidationException(__('app.errors.invalid_input'));

// APIレスポンス
return response()->json([
    'message' => __('app.auth.login_successful'),
    'error' => __('app.errors.invalid_credentials'),
]);
```

## 5. 言語ファイル構造

### 5.1 基本構造
```php
// lang/ja/app.php
return [
    'auth' => [
        'login' => 'ログイン',
        'logout' => 'ログアウト',
        'register' => '新規登録',
        'login_successful' => 'ログインが完了しました',
        'logout_successful' => 'ログアウトしました',
    ],
    'messages' => [
        'welcome' => 'ようこそ、:nameさん',
        'saved_successfully' => '正常に保存されました',
        'deleted_successfully' => '正常に削除されました',
    ],
    'errors' => [
        'not_found' => 'ページが見つかりません',
        'unauthorized' => '権限がありません',
        'user_not_found' => 'ユーザーが見つかりません',
        'invalid_credentials' => '認証情報が正しくありません',
    ],
    'buttons' => [
        'save' => '保存',
        'cancel' => 'キャンセル',
        'delete' => '削除',
        'edit' => '編集',
    ],
];
```

### 5.2 バリデーションメッセージ
```php
// lang/ja/validation.php
return [
    'required' => ':attributeは必須項目です',
    'email' => ':attributeは有効なメールアドレスを入力してください',
    'min' => [
        'string' => ':attributeは:min文字以上で入力してください',
    ],
    'max' => [
        'string' => ':attributeは:max文字以下で入力してください',
    ],
    'attributes' => [
        'email' => 'メールアドレス',
        'password' => 'パスワード',
        'name' => '名前',
        'title' => 'タイトル',
        'content' => '内容',
    ],
];
```

## 6. 自動検証・同期確認

### 6.1 必須チェック項目
- [ ] 同一ファイル内重複キー検出
- [ ] 全言語ファイル間のキー同期確認
- [ ] 命名規則違反検出
- [ ] 未使用キー検出

### 6.2 同期確認の自動対応フロー
```
✅ 翻訳キーを追加・修正しました。

📋 **翻訳同期確認を実行します：**

**使用中の翻訳キー：**
- app.auth.login
- app.auth.login_successful
- app.messages.welcome
- app.errors.user_not_found

**同期状況：**
✅ 日本語ファイル：全キー存在
✅ 英語ファイル：全キー存在
✅ **翻訳キーの同期確認完了**

すべての翻訳キーが全言語で同期されています。
```

## 7. ハードコーディング防止

### 7.1 ユーザー向け文字列（翻訳キー化必須）
```php
// ❌ ハードコーディング
return 'ログインが完了しました';
throw new Exception('ユーザーが見つかりません');
echo '<button>保存</button>';

// ✅ 翻訳キー使用
return __('app.auth.login_successful');
throw new Exception(__('app.errors.user_not_found'));
echo '<button>' . __('app.buttons.save') . '</button>';
```

### 7.2 システム内部文字列（定数化）
```php
// ❌ ハードコーディング
if ($status === 'verification-link-sent') {
    // 処理
}

// ✅ 定数化
class VerificationStatus {
    public const LINK_SENT = 'verification-link-sent';
    public const VERIFIED = 'verified';
    public const EXPIRED = 'expired';
}

if ($status === VerificationStatus::LINK_SENT) {
    // 処理
}
```

## 8. 多言語対応のベストプラクティス

### 8.1 文字数・レイアウト考慮
- **可変長対応**：翻訳により文字数が変わることを考慮
- **改行位置**：言語により適切な改行位置が異なる
- **文字方向**：RTL（右から左）言語への対応検討

### 8.2 文化的配慮
- **日付・時刻形式**：各地域の慣習に合わせた表示
- **数値形式**：桁区切り文字、小数点記号の地域対応
- **色・画像**：文化的に適切な色彩・画像の選択

### 8.3 Laravel 12での多言語設定
```php
// config/app.php
'locale' => env('APP_LOCALE', 'ja'),
'fallback_locale' => 'en',
'available_locales' => ['ja', 'en'],

// Middleware for locale detection
class SetLocale
{
    public function handle(Request $request, Closure $next)
    {
        $locale = $request->header('Accept-Language') ?? config('app.locale');
        
        if (in_array($locale, config('app.available_locales'))) {
            app()->setLocale($locale);
        }
        
        return $next($request);
    }
}
```

## 9. 開発フロー

### 9.1 新機能開発時
1. 翻訳キー設計（命名規則確認）
2. 全言語ファイルに同時追加
3. テンプレート・コードで翻訳キー使用
4. 自動検証実行
5. 翻訳品質確認

### 9.2 既存機能修正時
1. 影響範囲調査（grep検索）
2. 関連翻訳キー確認
3. 必要に応じて新キー追加
4. 全言語ファイル更新
5. 自動検証実行

## 10. チェックリスト

### 開発時
- [ ] 新しい翻訳キーは全言語に追加したか
- [ ] キー名は命名規則に従っているか
- [ ] 翻訳内容は適切か
- [ ] ハードコードされた文字列はないか

### 完了時
- [ ] 使用中の全翻訳キーを洗い出したか
- [ ] 全言語ファイルでの存在を確認したか
- [ ] 不足キーがあれば補完したか
- [ ] 「翻訳キーの同期確認完了」を報告したか

## 指示テンプレート
多言語対応・翻訳管理では以下を厳守してください：
- **全テキスト翻訳キー化**：ユーザー向けテキストは `__('app.section.key')` 使用
- **全言語同期必須**：キー追加時は対応全言語ファイルに同時追加
- **体系的同期確認**：全言語ファイル間での双方向チェック実行
- **命名規則厳守**：`app.section.subsection.key` 形式
- **重複検出**：同一ファイル内重複キーの検出・修正
- **完了報告**：「翻訳キーの同期確認完了」を必ず明記
- **ハードコーディング禁止**：文字列リテラルは定数化または翻訳キー化