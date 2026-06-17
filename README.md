# 💬 Tzar Chat - リアルタイムチャットアプリ

美しいUIを備えたシンプルで高機能なリアルタイムチャットアプリケーション

![Chat App](https://img.shields.io/badge/Status-Active-green)
![License](https://img.shields.io/badge/License-MIT-blue)

## 🎯 機能

- ✨ **モダンなUI** - グラデーション背景とスムーズなアニメーション
- 💬 **メッセージング** - リアルタイムメッセージ送受信
- 👤 **ユーザー名管理** - ユーザー名を自由に設定可能
- 💾 **ローカルストレージ** - チャット履歴を自動保存
- 🔔 **オンライン/オフライン表示** - 接続状態をステータスに表示
- 📱 **レスポンシブデザイン** - PC・タブレット・スマートフォン対応
- ⚡ **高速** - キャッシング機能で快適な操作感
- 🎨 **カスタマイズ可能** - CSSで簡単にテーマ変更可能

## 🚀 クイックスタート

### 1. リポジトリのクローン
```bash
git clone https://github.com/luodulong01-hub/tzar-chat.git
cd tzar-chat
```

### 2. ファイルの確認
```
tzar-chat/
├── index.html       # メインHTML
├── css/
│   └── style.css    # スタイルシート
├── js/
│   └── app.js       # JavaScriptロジック
└── README.md        # このファイル
```

### 3. ブラウザで開く
`index.html` をブラウザにドラッグ&ドロップするか、以下のコマンドでローカルサーバーを起動：

```bash
# Python 3.x の場合
python -m http.server 8000

# Python 2.x の場合
python -m SimpleHTTPServer 8000

# Node.js の場合
npx http-server
```

その後、ブラウザで `http://localhost:8000` にアクセス

## 📖 使い方

1. **ユーザー名を設定**
   - 下部の入力フィールドにユーザー名を入力
   - 「設定」ボタンをクリック

2. **メッセージを送信**
   - 上部のメッセージ入力欄にテキストを入力
   - 「送信」ボタンをクリックまたは Enter キーを押す

3. **チャット履歴を管理**
   - 「チャット履歴を削除」で全メッセージをクリア
   - ローカルストレージに自動保存

## 🛠️ 技術スタック

- **HTML5** - セマンティックマークアップ
- **CSS3** - グラデーション、フレックスボックス、アニメーション
- **Vanilla JavaScript** - フレームワーク不要、軽量な実装

## 🎨 カスタマイズ

### テーマカラーの変更
`css/style.css` の以下の部分を編集：

```css
/* グラデーション色を変更 */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* 単色の場合 */
background: #667eea;
```

### フォントの変更
```css
body {
    font-family: 'Your Font', sans-serif;
}
```

## 📱 対応ブラウザ

- Chrome 60+
- Firefox 55+
- Safari 11+
- Edge 79+

## 🔄 拡張予定機能

- [ ] WebSocketによるマルチユーザーチャット
- [ ] ファイルアップロード機能
- [ ] 絵文字ピッカー
- [ ] メッセージの編集・削除機能
- [ ] チャットルーム機能
- [ ] ダークモード

## 📝 ライセンス

このプロジェクトはMITライセンスの下で公開されています。

## 🤝 貢献

改善提案やバグ報告は Issues で受け付けています！
プルリクエストも大歓迎です。

## 👨‍💻 作者

**luodulong01-hub**

---

**楽しいチャットを！** 💬✨
