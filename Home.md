# 使い方

## セットアップ
1. [Releases](https://github.com/halmakey/imgin-vrc/releases) ページから unitypackageをダウンロードする
2. 任意のVRChat Worldプロジェクトにインポート


## ImginLoaderを配置する

ImginLoaderは `imgin-web` から配信される画像をロードして後述のImginPanelに描画します。

1. `ImginLoader` をシーンに追加する
2. シーン上の `ImginLoader` を選択してInspectorを表示し、`Imgin Loader` コンポーネント欄の `Video URL` と `Json URL` にそれぞれ `imgin-web` で変換したURLをコピー&ペーストする

<img width="1040" alt="image" src="https://github.com/user-attachments/assets/8540e8ec-ac50-4b1d-86ee-a025c3333bab">

## ImginPanelを配置する

ImginPanelは展示パネルです。

1. ImginPanel をシーンに追加する
2. ImginPanel
3. ImginPanelオブジェクトには20枚のパネル(Quad_xx)が含まれているので展示したい枚数に合わせてQuadをDuplicateして増やし、配置する
