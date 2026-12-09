# SEMANTICA 完全マニュアル（操作ガイド・JSON単語拡張・GitHub運用）

## 1. アプリの遊び方・全機能ガイド

### ① 箱庭ワールド（Semantic Action）
1. 画面上部の「**箱庭ワールド**」を開くと、最初は色も音もない墨絵の2.5D浮遊島が表示されます。
2. 画面左上のクエスト文を読み、画面下部に並んだ4枚の単語カードから状況に合うカードを**クリック（または箱庭へドラッグ＆ドロップ）**します。
3. 正解すると光の波紋が広がり、箱庭に色・粒子・効果音が戻ります。
4. 各カードの右下の **🔊 アイコン** を押すと、解答前でも英語発音を確認できます。

### ② スペル戦（アクティブ・リコール）＆ 音声詠唱ブースト（3x）
- **スペル戦**: クエストバナー右上の「**スペル戦**」を押すと4択が消え、タイピング入力モードになります。Enterキーでも送信できます。
- **音声詠唱 3x**: 「**音声詠唱 3x**」を押してマイクに向かいターゲット単語を発音すると、通常10 Coinsのところ **30 Coins（3倍報酬）** を獲得できます（Chrome / Edge / Safari等のWeb Speech Recognition対応ブラウザで動作）。

### ③ 忘却曲線SRS × 忘却テスト（Entropy）
- 学習した単語は記憶保持率（0〜100%）が記録されます。
- 右上の「**忘却テスト**」ボタンを押すと記憶の風化を即座にテストでき、保持率70%未満の単語を優先復元するクエストが発生します。

### ④ 語源錬金術（Etymology Forge）
- 「**語源錬金術**」タブで接頭辞・語根・接尾辞のカケラ（例: `in-` + `nov` + `-ative`）を3つ選んで「**語源を錬成する**」を押すと、語彙が合成され、以後のバトルで語源ヒントが常時表示されるバフが発動します。

### ⑤ 単語図鑑・アプリ内単語登録・弱点特訓
- 「**単語図鑑**」タブでは学年別・キーワード別の検索ができ、カードをクリックすると詳細確認と発音再生ができます。
- 「**＋ 単語登録**」ボタンから新しい英単語・品詞・発音記号・和訳・語源・例文をその場で追加できます。追加した単語は「**教科書アトラス**」タブの「**JSON書出**」でダウンロード保存できます。

### ⑥ 継続ギミック（Daily Tapestry / Time Shield / Yesterday's Ghost）
- **今日の言霊タペストリー**: その日覚えた単語が1枚の詩的なアートとして右パネルに描かれます。
- **Ink Shop（盾アイコン）**: 貯めたCoins（50 Coins）で「Time Shield」を購入すると、忙しい日に1日休んでも連続日数（Streak）が保護されます。
- **昨日の自分との共闘**: 箱庭を歩く半透明の「Ghost」の近くにある「昨日の自分を助ける (+30)」を押すとシンクロ報酬が獲得できます。

---

## 2. `data/semantica_words.json` を使った単語の追加・一括登録方法

中学・高校の全単語（4,000〜5,000語以上）へ拡張したい場合は、同梱の `data/semantica_words.json` をテキストエディタ（VS Code等）で編集し、アプリ内の「教科書アトラス」＞「**JSON読込**」から読み込ませてください。

### JSONフォーマット仕様
```json
{
  "schema_version": "1.0.0",
  "words": [
    {
      "word_id": "w_custom_001",
      "lemma": "resilient",
      "pos": "adjective",
      "ipa": "/rɪˈzɪl.i.ənt/",
      "cefr": "B2",
      "tier": "HS_EC1",
      "meanings": {
        "ja": "回復力のある、しなやかな",
        "en": "able to recover quickly from difficulties",
        "ko": "회복력이 있는",
        "es": "resiliente"
      },
      "semantic_effect": {
        "visual_vfx": "bloom"
      },
      "etymology_parts": "re(再び)+sil(跳ねる)+ent",
      "context_sentences": [
        {
          "en": "Resilient spirits bloom even after dark storms.",
          "ja": "しなやかな精霊は暗い嵐の後でも花開く。",
          "ko": "회복력 있는 정령은 폭풍 뒤에도 꽃을 피운다.",
          "es": "Los espíritus resilientes florecen tras la tormenta."
        }
      ],
      "publishers": ["tokyo_shoseki", "suken"]
    }
  ]
}
```

### 各フィールドの許容値
| フィールド | 説明 | 指定できる値の例 |
| --- | --- | --- |
| `tier` | 学年・レベル区分 | `JHS_1`, `JHS_2`, `JHS_3`, `HS_EC1`, `HS_EC2_3` |
| `pos` | 品詞（NOAHの進化に連動） | `verb`, `adjective`, `noun` |
| `publishers` | 出現する教科書会社ID | 中学: `tokyo_shoseki`, `kairyudo`, `sanseido`, `kyoiku_shuppan`, `mitsumura`, `keirinkan` / 高校: 左記＋ `taishukan`, `suken`, `bun_eido`, `zoshindo`, `daiichi`, `kirihara`, `iizuna` |

---

## 3. GitHubへのアップロード＆公開手順（コマンド版・ブラウザ版）

### 方法A：ブラウザだけで公開（インストール不要）
1. GitHub（https://github.com）にログインし、右上の「**+**」＞「**New repository**」をクリック。
2. Repository name に `semantica` と入力し、Public を選んで「**Create repository**」をクリック。
3. 「**uploading an existing file**」リンクをクリックし、本ZIPを解凍したフォルダ内の `index.html`, `README.md`, `MANUAL.md`, `data` フォルダをまとめてドラッグ＆ドロップ。
4. 「**Commit changes**」をクリック。
5. 上部タブの **Settings** ＞ 左メニュー **Pages** ＞ Branch を `main` / `/ (root)` に設定して **Save**。数分後に表示されるURLから世界中どこからでもアクセスできます。

### 方法B：Gitコマンドで公開する場合
```bash
git init
git add .
git commit -m "Initial release: SEMANTICA 2.5D Vocabulary RPG"
git branch -M main
git remote add origin https://github.com/<あなたのID>/semantica.git
git push -u origin main
```
