# 音声日記

声で書いて、毎日を積み重ねる。音声入力 → AI清書 → Firestore 同期の個人用日記アプリ。

---

## セットアップ手順

### 1. Firebase プロジェクトを作る

1. [Firebase Console](https://console.firebase.google.com/) にアクセスしてプロジェクトを新規作成
2. 「ウェブアプリを追加」でアプリを登録し、**SDK の設定と構成**に表示される設定値をコピーしておく

### 2. Authentication を有効にする

1. Firebase Console → **Authentication** → **始める**
2. **ログイン方法** タブ → **Google** → 有効にする
3. プロジェクトのサポートメールを設定して保存

### 3. Firestore データベースを作る

1. Firebase Console → **Firestore Database** → **データベースを作成**
2. **本番環境モード** で作成（リージョンは `asia-northeast1`（東京）推奨）
3. **ルール** タブを開き、以下の内容に書き換えて**公開**する

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

### 4. index.html に設定値を貼る

`index.html` を開き、以下の箇所（`YOUR_XXX` のプレースホルダー）を手順 1 でコピーした実際の値に書き換える。

```javascript
const firebaseConfig = {
  apiKey:            "YOUR_API_KEY",           // ← AIzaSy... に書き換え
  authDomain:        "YOUR_AUTH_DOMAIN",        // ← xxx.firebaseapp.com
  projectId:         "YOUR_PROJECT_ID",         // ← プロジェクトID
  storageBucket:     "YOUR_STORAGE_BUCKET",     // ← xxx.appspot.com
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",// ← 数字12桁
  appId:             "YOUR_APP_ID"              // ← 1:xxx:web:xxx
};
```

### 5. Anthropic API キーを設定する

1. [Anthropic Console](https://console.anthropic.com/) でAPIキーを発行
2. アプリを開いて Google ログイン後、**設定タブ** → APIキー入力欄に `sk-ant-...` を貼り付けて保存
3. キーは Firestore に保存される（localStorage は使わない）

### 6. ブラウザで開く

`index.html` をダブルクリックするか、ローカルサーバーで配信する。

```bash
# Python がある場合
python -m http.server 8000
# → http://localhost:8000 を Chrome で開く
```

> **注意：** 音声入力（Web Speech API）は **Chrome** と **Safari** のみ対応。Firefox では音声ボタンが無効になり、その旨が表示される。

---

## 使い方

| タブ | 機能 |
|------|------|
| **今日の記録** | 下の帯の 🎙️ で録音（iPhoneでは日記の欄が開き、キーボードのマイクで話す。SafariのWeb Speechの不具合 WebKit bug 321436 を避けるため）→ 活動・気分（6種類、怒りを含む）を選んで、帯の保存ボタンで保存。記録する日は見出しの日付をタップして変える。気分か活動を選ぶだけでも保存できる。朝4時までは前の日の日記になる。下に、直近7日でまだ書いていない日が小さく出る（タップでその日を開く） |
| **振り返り** | 連続記録日数・カレンダー・過去の日記一覧。日付やカードの「編集」から、その日を「今日の記録」タブで開いて編集・追記できる |
| **設定** | 活動カテゴリの管理（「おすすめの並びにする」で、よく使う順の並びにまとめて変えられる）・毎晩のお知らせ（iPhoneのカレンダーに毎日くり返す予定を追加。予定ファイルは `reminders/`）・JSON エクスポート・ログアウト |

---

## データ構造（Firestore）

```
users/
  {userId}/
    entries/
      2026-05-14        ← ドキュメントID = 日付文字列
        date:       "2026-05-14"
        rawVoice:   "えーと今日は仕事が..."
        diaryText:  "今日は仕事がとても大変だった。"
        activities: ["仕事", "運動"]
        mood:       "疲れた"
        createdAt:  Timestamp
        updatedAt:  Timestamp
    settings/
      preferences
        anthropicApiKey: "sk-ant-..."
```

---

## ファイル構成

```
voice-diary/
├── index.html    ← アプリ全体（HTML + CSS + JS）
└── README.md     ← このファイル
```

---

## トラブルシューティング

| 症状 | 確認箇所 |
|------|----------|
| ログインできない | Authentication で Google が有効か、authDomain が正しいか |
| 保存できない | Firestore ルールが上記の通りか、projectId が正しいか |
| AI清書されない | 設定タブで Anthropic APIキーが保存されているか |
| 音声が認識されない | Chrome/Safari を使っているか、マイク許可が出ているか。録音ボタンの下に理由と対処が表示される |
| iPhoneで録音ボタンが動かない | 「設定」→「一般」→「キーボード」→「音声入力」（または Siri）がオンか。ホーム画面に追加したアイコンから開くと使えないことがあるので Safari で開く。キーボードのマイクで話して入力することもできる |
| CORS エラー（Anthropic） | ヘッダーに `anthropic-dangerous-direct-browser-access: true` が付いているか（index.html に含み済み） |
