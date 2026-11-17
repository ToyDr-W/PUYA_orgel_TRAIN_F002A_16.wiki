Welcome to the PUYA_orgel_TRAIN_F002A_16 wiki!

> 
> ※2026年11月10日以前の改版前回路（前回プロトタイプ基板など）の情報は、こちらの [v1.0.7_Proto](https://github.com/ToyDr-W/PUYA_orgel_TRAIN_F002A_16/wiki/v1.0.7_Proto) ページをご参照ください。
> 
> *Please refer to the [v1.0.7_Proto](https://github.com/ToyDr-W/PUYA_orgel_TRAIN_F002A_16/wiki/v1.0.7_Proto) page for Information regarding the circuit prior to the revision (e.g., from the previous prototype board) on November 10, 2026.
>

---

# 🧸 PUYAマイコン搭載 電子オルゴール基板 (TRAIN_F002A_16)

本プロジェクトは、名張市つつじが丘おもちゃ病院 院長Dr.大泉さま をはじめとする先達の修理事例やノウハウをリサーチし、その成果を共有・発展させる精神に基づき、糸魚川で活動する私（おもちゃクリニックゆりかご 代表ToyDr.わたなべ）の責任で公開しています。
安価なマイコン **PY32F002A** を使用し、**IMA-ADPCM** 形式の音声データを '16ksps_8bit' レートで再生する「おもちゃ修理への応用を目指した」電子オルゴールプロジェクトです。
各地のおもちゃ病院で活動するドクターの皆様が、技術研修や臨床現場で活用できるよう、回路図・基板レイアウト・ソースコードを公開しています。

> 💬 **オリジナル [開発元のブログ ↗](https://tutujith.blog.fc2.com/blog-entry-91.html) から引用**  
> 「おもちゃに使われているＩＣやマイコンが壊れている場合は修理を諦めてしまうことが多いと思うが、つつじが丘おもちゃ病院ではＰＩＣ、ＡＶＲ、ＳＴＭ３２、Ｒ８Ｃ、ＣＨ３２Ｖ等の廉価な１チップマイコンを使って、その代替品を作っている。」

---

## 🌟 プロジェクトの概要と特徴
手ころがしで遊ぶ電車のおもちゃ、基板上のCOB故障に備えて「N700A、JR113系」の音声再現を目指し、マイコン換装による治療選択肢を準備しています。
<p align="center">
<img width="32%" alt="250816_113JR (1)" src="https://github.com/user-attachments/assets/ce3e9004-c202-4b84-96a5-e2bf1d72c694" />
<img width="32%" alt="250816_113JR (5)" src="https://github.com/user-attachments/assets/32bb2603-4c4b-4114-8daf-812f27c06ab3" />
<img width="24%" alt="240909_N700 (1)" src="https://github.com/user-attachments/assets/257988cd-0799-49cd-b67d-ea6baf952c8c" />
<br>
</p>

---

### 🛠️ 現役ドクターの皆様へ：修理報告・カルテ募集中！
本プログラム（PUYA_orgel シリーズ）を活用し、おもちゃのマイコン換装やオルゴール化による修理（蘇生）に成功しましたら、ぜひ知見をご共有ください！
皆様が残した1つのカルテが、全国の同志の「次の臨床」を支える大きな力になります。

#### 👉 **[おもちゃ修理・マイコン換装 報告フォームからカルテを投稿する](https://github.com/ToyDr-W/PUYA_orgel_TRAIN_F002A_16/issues)**
（Issues画面右上の「New issue」ボタンをクリックし、報告フォームを選択）

---

## 🛠 仕様・動作パラメーター (技術情報)
おもちゃの仕様に合わせて、ソースコード内のコメントアウトや設定値を調整して使用します。

- **TRAIN_F002A_16** : 16ピン `PY32F002A`を採用、「N700A、JR113系」の音声データは SPIフラッシュに収録。
- **音声再生レート**：`IMA-ADPCM`形式の音声データを `16ksps_8bit`レートで再生。
- **楽しく遊べる設計**：4個のタクトSW、2個のLED点滅をサポート。SWに代えて、CdSやCVDタッチセンスも、カスタマイズ次第。
- **省エネ・省コスト**：電力消費効率に優れた `BTL=3`出力で電池２本での運用に好適、狭小なおもちゃケースに収まる省スペース設計。

> [!NOTE]
> ### 📥 最新データのダウンロードについて（v1.2.0正式リリースまで）
> 現在はバグ修正等の調整期間中のため、正式な「Release」での公開は行っていません。2週間ほど様子を見て、安定後に **v1.2.0（安定版）** としてリリース予定です。
> 
>> それまでの間、最新の回路図およびプログラム一式をダウンロードするには、 リポジトリTOPページ右上にある緑色の [ <> Code ] ボタンをクリックし、メニューの一番下にある Download ZIP から一括ダウンロードできます。 
> 若しくは、[ここをクリックしてください。 ⬇️](https://github.com/ToyDr-W/PUYA_orgel_TRAIN_F002A_16/archive/refs/heads/main.zip)
> ダウンロード（34.3MBのZIPファイル）が直ちに開始されます。
>
> ---
>
> ### 📥 Downloading the Latest Data (Prior to v1.2.0 Official Release)
> This project is currently undergoing final adjustments. We plan to officially release **v1.2.0 (Stable version)** in about two weeks.
> 
> In the meantime, [please click here to download ⬇️](https://github.com/ToyDr-W/PUYA_orgel_TRAIN_F002A_16/archive/refs/heads/main.zip) the latest circuit diagrams and the complete set of programs. The download (34.3MB ZIP file) will begin immediately.
> 

---

## 📂 リポジトリの構成 (格納ファイル案内)

本リポジトリには、開発元である `orgel1_4` パッケージをベースとした以下のプログラムおよび設計データが格納されています。

| フォルダ・ファイル名 | 内容説明 | 主要な格納ファイル・要素 |
| :---- | :--- | :--- |
| **orgel1_4_261018** | PUYA電子オルゴール Ver1.4 プロジェクトロケーション | 開発環境ルートフォルダ（新）、共通ファイルはビルド中に自動インクルードされるファイルあり要注意   |
| ├── **orgel_TRAIN_F002A_16/** | 16ピン仕様マイコン用のプロジェクト環境（新） | `PY32F002.uvprojx`、`main.c`、`conf.bat` など |
| ├── **Include/** | 共通のインクルード定義ファイル群 | 各種ヘッダーファイル（`.h`） |
| ├── **tool_ISP_SPIFLASH** | SPIへのISP書き込みツール | `BAT/` `hexsend/`、等と出力（Release） |
| └── **tool_voice/** | 音声データの変換・処理用ツール群 | `ctxt2asm`、`txt2c`、`wav2hex`、`wav2txt` 等と出力（Release） |
| └── **voice_xxxx/** | 音源データの書込み用ファイル | `xxxx.wav`、`wav2hex.bat`、`wavlist.txt` など |
| **apl_xxxx.c** | プロジェクト共通のアプリ機能ソースコード | アプリ機能別の処理ロジック |
| **common.c** | プロジェクト共通のコア処理ソースコード | 各ピン仕様共通の処理ロジック |
| **dev_xxxx.c** | 共通化のためのデバイス設定ソースコード | デバイス別の処理ロジック |
| **func_xxxx.c** | プロジェクト共通の操作処理ソースコード | 操作別の処理ロジック |
| **orgel.?** | オルゴールエンジン部 | `orgel.h`、`orgel.inc`、`orgel.c` |

---

## 📊 回路図・基板レイアウト・プロトタイプ

新人ドクターを迎えてマイコン換装の技術も次世代への承継を念頭に、我流のやり方を見直しました。
初心者でも簡単に無料で新しい部品を使った回路が作れる「EasyEDA」というオンラインソフトと、日本語での導入チュートリアルを見つけました。
部品ライブラリに PY32F002A あり、基板レイアウトの練習がてら、オリジナル基板の発注までを一気通貫で体験してみました。

### ⚙ 回路図 (Circuit Schematic)
<p align="center">
<img width="80%" alt="PUYA_orgel_TRAIN_F002A" src="https://github.com/user-attachments/assets/2fc9cfcb-f48d-42a3-a498-2800eca135b2" />
  <br>
  <em>▲ orgel_TRAIN_F002A_16 回路図</em>
  <br>
  <br>
</p>


### 🗺 基板レイアウト (PCB Layout)

<p align="center">
<!-- 表面と裏面の画像を横に並べたい場合は、2つのimgタグを連続して書きます -->
<img width="60%" alt="PUYA_orgel_TRAIN_F002A_16 (1)" src="https://github.com/user-attachments/assets/d2394358-f241-4fce-bbc5-218d260449f8" />
  <br>
<img width="60%" alt="PUYA_orgel_TRAIN_F002A_16 (2)" src="https://github.com/user-attachments/assets/a1052d96-4cff-416d-babc-22a5114191a6" />
  <br>
  <em>▲ 基板レイアウト例（上 EasyEDA画面 / 下 3Dイメージ）</em>
  <br>
  <br>
<img width="60%" alt="PUYA_orgel_TRAIN_F002A_16 (3)" src="https://github.com/user-attachments/assets/53a408c6-6c2b-4530-990d-13e573e29606" />
  <br>
  <em>▲ 基板レイアウト裏面（ メッシュGNDノイズ対策仕様 ）</em>
  <br>
  <br>
</p>


### 💡 プロトタイプで面実装（SMD）の練習
1. **手はんだ付けの練習**: 表面実装IC（PY32等）のはんだ付けには、フラックスを活用するのがコツです。
2. **CVDチューニング**: プロジェクトのメインソースでタッチセンスの微調整が可能。
<p align="center">
<img width="45%" alt="PUYA_orgel_SPI_BTL" src="https://github.com/user-attachments/assets/2c66ab94-3163-4c85-a801-5acd97181404" />
</p>

---

## 🔄 改訂履歴 (Change Log)

<details>
<summary>クリックして詳細を展開 / Click to view details</summary>

### 📄 本リポジトリの更新情報
- **2026/11/10**: v1.0.7 （改版リリース、評価版） 基板レイアウト最終調整後、wiki/v1.0.7_Protoを作成
- **2026/11/09**: v1.0.6 回路図・基板レイアウト例の修正 SPI用パスコン追加、メッシュGNDをマイコン系とアンプ系に分離
- **2026/11/08**: v1.0.5 外部SPI音源フォルダの統合 「湘南電車」と「新幹線」の音源フォルダを一つに合体統合
- **2026/10/21**: v1.0.4 新版の回路図・基板レイアウト例を追加更新 作業中案内を削除
- **2026/10/21**: v1.0.3 `orgel1_4_261018/orgel_TRAIN_F002A_16/main.c及びcnf.bat`を改修 ピン割り当て変更
- **2026/10/21**: v1.0.2 `orgel1_4_261018/apl_SW_TRAIN`を新版用に改修 ADPCM､SPIへのISP書き込みに対応
- **2026/10/20**: v1.0.1 作業中告知、作業用フォルダ `orgel1_4_261018/`を追加、wiki/Homeのフォルダ構成を修正
- **2026/10/20**: v1.0.0 （GitHub開始時、安定版） 2026/10/11 ＰＵＹＡ電子オルゴールで鳴り物おもちゃ修理

</details>

---

## 📄 参考文献・リンク
*※外部サイトは Ctrl（MacはCmd）キーを押しながらクリックすると別タブで開けます。*

- **開発者ブログ**: [PUYA電子オルゴールVer1_4 (ＳＰＩフラッシュのＩＳＰ書き込みのサポート)  - 名張市つつじが丘おもちゃ病院 ↗](https://tutujith.blog.fc2.com/blog-entry-1091.html)
- **解説ブログ**: [おもちゃ修理「電子カルテ」（ToyDr.わたなべ個人ブログ） ↗](https://blog.canpan.info/charts/archive/487)
- **開発環境・基板設計ツール**: Keil MDK uVision5 / EasyEDA STD / JLCPCB
- **EasyEDA チュートリアル**: [ 日本語での導入チュートリアル ↗ ](https://youtu.be/f1jv_B2dU3c?si=TX5pJxuUM355UPdr)
