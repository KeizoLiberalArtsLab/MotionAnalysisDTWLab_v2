# Motion Analysis DTW Lab v2

Visual3DのHDF5からA・Bそれぞれに複数動作を選び、群平均波形をDTW比較するブラウザーアプリです。

## アプリを使う

**公開URL:** https://keizoliberalartslab.github.io/MotionAnalysisDTWLab_v2/

[アプリを開く](https://keizoliberalartslab.github.io/MotionAnalysisDTWLab_v2/)

サインイン不要です。HDF5はブラウザー内で読み込み、サーバーへ送信しません。

## ダウンロードして使う

[配布用ZIPをダウンロード](https://github.com/KeizoLiberalArtsLab/MotionAnalysisDTWLab_v2/archive/refs/heads/main.zip)

ZIPを展開し、`index.html`をブラウザーで開いてください。ライブラリを同梱しています。

## 操作

タイトル右隣の言語メニューで日本語・English・Italianoを切り替えられます。入力した選択内容は保持されます。
アプリ最下部の説明欄も選択言語に合わせて表示します。

1. HDF5ファイルを追加します。同じファイル内・別ファイル間の比較に対応します。
2. Workspace一覧のA・Bのチェックで、各群に動作を複数選択します。
3. 共通信号を選び、動作ごとにEVENTと採用周期を設定します。
4. DTWを実行します。結果CSV・設定JSONも保存できます。

各周期を101点へ正規化して動作内で平均した後、各動作平均を等しい重みで群平均にまとめます。
結果のグラフは、A・Bの平均波形とDTWの対応線を表示する1枚のみです。
タグは元ファイルの内容を表示します。元HDF5の変更・保存は行いません。

## バージョン

v2.4.5 — 元の信号の尺度による平均波形のDTW比較に統一し、結果のグラフを1枚に整理。説明欄は日本語・英語・イタリア語に対応。

このリポジトリにはアプリ配布物のみを収録しています。測定データは含みません。
h5wasmのライセンスは[LICENSE-h5wasm.txt](LICENSE-h5wasm.txt)をご確認ください。

DTW総コストの列には、最大コストを100%とする横棒と数値を表示します。初期表示はDTW総コストの高い順です。列見出しから低い順・高い順に切り替えられます。
