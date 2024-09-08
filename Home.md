# 使い方

## セットアップ
1. [Releases](https://github.com/halmakey/imgin-vrc/releases) ページから unitypackageをダウンロードする
2. 任意のVRChat Worldプロジェクトにインポート


## ImginLoaderを配置する

ImginLoaderは `imgin-web` から配信される画像をロードして後述のImginPanelに描画します。

1. `ImginLoader.prefab` をシーンに追加する
2. 追加された `ImginLoader` オブジェクトを選択してInspectorを表示し、`Imgin Loader` コンポーネントの `Video URL` と `Json URL` にそれぞれ `imgin-web` で変換したURLをコピー&ペーストする

<img width="1040" alt="image" src="https://github.com/user-attachments/assets/8540e8ec-ac50-4b1d-86ee-a025c3333bab">

## ImginPanelを配置する

ImginPanelは展示パネルです。

1．VRChatのワールドプロジェクトを新規作成し、ワールドとして公開したいシーンを開く
1. `ImginPanel.prefab` をシーンに追加する
2. 追加された `ImginPanel` オブジェクトを選択してInspectorを表示し、`Imgin Board` コンポーネントの `Imgin Loader` にシーン上の `ImginLoader` を指定する
3. ImginPanelオブジェクトには20枚のパネル(Quad_xx)が含まれているので展示したい枚数に合わせてQuadをDuplicateして増やし、配置する
4. Unity EditorのPlayボタンでシーンを開始し、数秒待つと `imgin-web` にアップロードした画像が読み込まれてシーン上に表示されることを確認する
