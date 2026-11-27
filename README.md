# Hard West 2 非公式日本語化

**Hard West 2**（Steam 版）を日本語で遊ぶための非公式パッチです。

> [!IMPORTANT]
> - これは有志による**非公式**の日本語化です。開発元（Ice Code Games）・販売元の**公認ではありません**。
> - 日本語化による不具合を**開発元・販売元に問い合わせないでください**。おかしいと思ったら、まず日本語化を外して英語でも起きるか確かめてください。
> - 利用は自己責任でお願いします。

## 使い方

### 1. ダウンロード

1. このページ右側の **Releases** から、いちばん新しいリリース（Latest）を開く
2. **Assets** にある **`HardWest2_JA.zip`** をクリックしてダウンロード

### 2. 展開

1. ダウンロードした `HardWest2_JA.zip` を右クリック →「**すべて展開**」
2. 展開先はどこでも構いません（デスクトップなど）。`HardWest2_JA` フォルダが1つできます

> ZIP を開いたまま中の exe を直接実行すると、データが見つからず失敗します。必ず展開してから実行してください。

### 3. 日本語化する

1. **ゲームを終了**しておく（起動中だと日本語化できません）
2. `HardWest2_JA` フォルダの **`HardWest2_JA.exe`** をダブルクリック
3. 「Windows によって PC が保護されました」と出たら、「**詳細情報**」→「**実行**」を押す
   （署名のない exe なので表示されます）
4. 黒い画面が開き、次のように進みます（数十秒）

   ```
   === Hard West 2 日本語化（非公式） v1 ===
   ゲーム: C:\Program Files (x86)\Steam\steamapps\common\HardWest2
   1/3 ゲームの文章を読んでいます…
   2/3 簡体中文の欄を日本語にしています…
       日本語 7670 項目 / 英語のまま 327 項目 …
   3/3 ゲームのファイルに書き込んでいます…
   完了しました。
   ```

5. 「完了しました」と出たら Enter キーで閉じる
6. ゲームを起動し、設定の「テキスト言語」で **「日本語」** を選ぶ
   （ゲームの「简体中文」の枠を日本語に置き換えています）

### 元に戻す（英語に戻す）

ゲームを終了して、`HardWest2_JA` フォルダの **`restore.cmd`** をダブルクリックします。
戻せないときは、Steam でゲームを右クリック →「プロパティ」→「インストール済みファイル」→「ゲームファイルの整合性を確認」で元に戻ります。

### ゲームがアップデートされたら

ゲームの更新で日本語化が外れることがあります。もう一度 **`HardWest2_JA.exe`** を実行してください。
更新で英語の文が変わった所・増えた所は、自動で英語のまま表示します。

### 更新履歴

- **v1**（2026-11-27）: 最初の版

### うまくいかないとき

| 表示・症状 | 対処 |
|---|---|
| ゲームのフォルダが見つかりませんでした | 黒い画面に「HardWest2.exe」があるフォルダをドラッグ＆ドロップして Enter |
| ゲームが起動中です | ゲームを終了してから実行する |
| ファイルに書き込めませんでした | exe を右クリック →「管理者として実行」 |
| 表示がおかしい・機械翻訳が混ざる | 他の MOD（BepInEx・XUnity.AutoTranslator など）を入れていたら外す。`restore.cmd` で戻してから exe を実行し直す |
| 一部が英語のまま | 開発用の文字や記号だけの所、またはゲームの更新で英語が変わった所です |
| ゲームの表示や動作がおかしい | `restore.cmd` で英語に戻して同じことが起きるか確かめる。英語でも起きなければ日本語化の問題なので、開発元ではなくこのリポジトリの Issues へ |

## 仕組み

- この配布物に**ゲームのデータは入っていません**。中身は訳文とツールだけです。
- ツールはあなたの PC のゲームから文章のデータ（`HardWest2_Data\resources.assets`）を読み、簡体中文の欄を日本語に書き換えます。元のファイルは `resources.assets.jabak` として同じ場所に残します（約270MB）。
- 日本語の字は、ゲームに入っている中国語用フォントで表示されます。ほかの MOD は使いません。外部との通信もしません。

## 翻訳について

- AI 翻訳（人名・地名は用語集で統一）をもとにしたものです。
- おかしな訳があれば Issues でお知らせください。

## 同梱物とライセンス

`HardWest2_JA.exe` は Python と UnityPy（MIT）などのライブラリを PyInstaller でまとめたものです。一覧とライセンス文は ZIP の `licenses` フォルダにあります。

---

## English

Unofficial Japanese translation for **Hard West 2** (Steam).

- This is an **unofficial** fan translation. It is **not endorsed** by the developer (Ice Code Games) or the publisher.
- Please **do not report** problems caused by this translation to the developer or publisher.
- Use at your own risk.

Download `HardWest2_JA.zip` from **Releases**, extract it (do not run it from inside the ZIP), close the game, and run `HardWest2_JA.exe`. If Windows SmartScreen appears, click "More info" → "Run anyway". When it says it's done, press Enter, start the game and choose **「日本語」** as the text language (it replaces the Simplified Chinese slot).
The package contains no game files. The tool reads the text data from your installed copy of the game and rewrites the Simplified Chinese column in Japanese; the game's own Chinese font renders the Japanese characters. The original file is kept as `resources.assets.jabak`; run `restore.cmd` to restore it, and re-run the exe after game updates.
