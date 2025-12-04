# Vercelデプロイ時の画像・動画が表示されない問題の解決方法

## 問題の原因

1. **ファイル名に日本語が含まれている**
   - `images/hero/マイビデオ.mp4` など
   - 一部のサーバーでエンコーディング問題が発生する可能性

2. **Vercelの設定**
   - `vercel.json`のrewrites設定が画像パスを正しく処理していない可能性

## 解決方法

### 方法1: ファイル名を英語に変更（推奨）

動画ファイル名を英語に変更します：

```bash
# 動画ファイルをリネーム
mv "images/hero/マイビデオ.mp4" "images/hero/hero-video.mp4"
```

その後、`index.html`の該当箇所を修正：
- `src="images/hero/マイビデオ.mp4"` → `src="images/hero/hero-video.mp4"`

### 方法2: Vercelの設定を確認

1. Vercelダッシュボードでプロジェクト設定を確認
2. 「Settings」→「General」で「Include source files」が有効になっているか確認
3. デプロイログで`images`フォルダがアップロードされているか確認

### 方法3: 手動で再デプロイ

1. Vercelダッシュボードで「Deployments」を開く
2. 最新のデプロイを選択
3. 「Redeploy」をクリック
4. すべてのファイルが含まれていることを確認

## 確認方法

デプロイ後、以下のURLで画像が表示されるか確認：
- `https://[プロジェクト名].vercel.app/images/logo/logo.png`
- `https://[プロジェクト名].vercel.app/images/hero/マイビデオ.mp4`

表示されない場合は、ブラウザの開発者ツール（F12）でエラーを確認してください。
