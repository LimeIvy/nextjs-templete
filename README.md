# Next.js テンプレートプロジェクト

このプロジェクトは、Next.js15を使用したフルスタックWeb開発のためのテンプレートプロジェクトです。TypeScript、TailwindCSS、ESLint、Prettierが事前に設定されており、すぐに開発を開始できます。

## 技術スタック

- **Next.js 15** - React フレームワーク
- **TypeScript** - 型安全なJavaScript
- **TailwindCSS** - ユーティリティファーストのCSSフレームワーク
- **Shadcn/ui** - UIコンポーネント
- **ESLint** - コード品質チェック
- **Prettier** - コードフォーマッター

## 事前設定済みの機能

### 開発環境設定
- VSCode設定（`.vscode/settings.json`）
  - 保存時の自動フォーマット
  - ESLint自動修正
  - インポートの自動整理
  - ファイルタイプ別のフォーマッター設定

### コード品質管理
- **ESLint設定**（`eslint.config.mjs`）
  - Next.js推奨設定
  - TypeScript対応
  - React/React Hooks対応
  - Prettier連携
  - 命名規則の強制

- **Prettier設定**（`.prettierrc`）
  - 一貫したコードフォーマット
  - 100文字の行長制限
  - セミコロン必須
  - ダブルクォート使用

### GitHub設定
- **プルリクエストテンプレート**（`.github/pull_request_template.md`）
  - 変更内容の記録
  - チェックリスト
  - レビュアー指定

## 使用方法

### 開発サーバーの起動

```bash
npm run dev
```

### コード品質チェック

```bash
# ESLintチェック
npm run lint

# ESLint自動修正
npm run lint:fix

# Prettierフォーマットチェック
npm run format

# Prettier自動フォーマット
npm run format:fix

# 両方の修正を実行
npm run fix
```
