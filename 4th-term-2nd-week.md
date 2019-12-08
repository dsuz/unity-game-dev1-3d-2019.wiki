# 今回のテーマ

今回は Particle System を学びます。

基本的な設定方法を学び、目標としてはゼロから新しく作れなくとも、既存のパーティクルエフェクトを編集して調整できることです。

# 今回の準備

今回は以下のアセットを使います。

- [Unity Samples: UI](https://assetstore.unity.com/packages/essentials/unity-samples-ui-25468)

このアセットは /Assets の直下にたくさんインポートするので、インポートしたアセットが既存のアセットに埋もれてしまうので、以下のようにひと工夫してもう一つ Unity を起動して別のプロジェクトから複製します。

1. 一つだけ Unity を起動して新しいプロジェクトを作る
2. 上記のアセットをインポートする
   - ![](https://user-images.githubusercontent.com/4126881/70389012-2d8f2e80-19fd-11ea-930d-fdfb0e45141a.png)
3. インポートしたら、新しく UI Samples フォルダを作り、他の全てのフォルダをその中に入れる
   - ![](https://user-images.githubusercontent.com/4126881/70389049-9bd3f100-19fd-11ea-8d76-0a86dcf6f0f2.png)
   - ![](https://user-images.githubusercontent.com/4126881/70389052-a8584980-19fd-11ea-841c-d729fc2a6a40.png)
4. Unity をもう一つ起動してこれまで授業で使っていたプロジェクトを開き、UI Samples フォルダを Unity から Unity にドラッグ＆ドロップする
   - ![](https://user-images.githubusercontent.com/4126881/70389118-4e0bb880-19fe-11ea-9ae9-817ed7c9c919.png)
   - ![](https://user-images.githubusercontent.com/4126881/70389127-814e4780-19fe-11ea-8433-d8eb2d0b40f8.png)
5. これでプロジェクトにアセットを（フォルダ構成を乱さずに）インポートできた
6. これ以外の方法としては、パッケージ (unitypackage ファイル) を作ってプロジェクト間でアセットを移動する方法もある
7. インポートできたら、各シーンを実行してみて「Unity の UI でできること」を試してみましょう

## 参考

パッケージの作り方については以下を参照してください。

- [パッケージの出力](https://docs.unity3d.com/ja/current/Manual/HOWTO-exportpackage.html)

# レイアウト (Rect Transform)

UI を思い通りの位置にレイアウトするため、全ての UI に共通する Rect Transform コンポーネントについて以下の意味を知っておくこと。

1. Anchors - これを理解することが最も重要で、画面との比率でどこからどこまで起点とするかを表す
2. Anchor Presets - よく使う Anchor の設定があらかじめセットしてあり、選ぶだけで数値をいくつも入れなくてよいためにある
3. 以下の設定は Anchor の値により項目が変わることに注意する
   - Pos (X, Y, Z) - Anchor からの相対位置を表す
   - Width, Height - 幅と高さ
   - Left, Right, Top, Bottom - Anchor からの相対位置
4. Pivot - 回転する時の中心
5. Rotation, Scale - これは Transform と同様に回転とスケールを表す

Game ウィンドウとビルド後のウィンドウのアスペクト比・解像度は関係ないことに注意すること。Unity Editor 上で実行する時は以下の Game ウィンドウの設定が有効になる。

- ![](https://user-images.githubusercontent.com/4126881/70390009-363a3180-1a0a-11ea-8d09-50ab7dac090a.png)



ビルド後のウィンドウでは以下の設定が有効になる

- ![](https://user-images.githubusercontent.com/4126881/70390082-e9a32600-1a0a-11ea-9769-88f4ee145cae.png)

UI をレイアウトした後は、Game ウィンドウのサイズを変えて「サイズを変えてもレイアウトが維持される」ことを確認するようにしましょう。

## 参考

- [Rect Transformコンポーネントを徹底解説](https://tech.pjin.jp/blog/2017/03/22/unity_ugui_rect-transform/)

# Canvas

Canvas の下にないと UI は表示されない。Canvas は最初に UI オブジェクトを作ると勝手に作られるが、複数作ることもできるし、後から作ることもできる。Canvas の実体は Canvas コンポーネントが追加されたオブジェクトである。Canvas の重要な設定は Render Mode であり、以下の設定がある。

- [Screen Space - Overlay] - 通常の設定。ゲーム画面にオーバーレイ表示されるので、全て平面になる。
- [Screen Space - Camera] - 空間にあるかのように斜めに表示したりできる設定。先のアセットで多用されている。
- World Space - 空間に UI を表示する。VR ではよく使われる

## Canvas Scaler コンポーネント

このコンポーネントで重要な設定は UI Scale Mode の Scale With Screen Size であり、これを使うと設定した値でアスペクト比を固定することができる。これにより異なる解像度の端末に対応することができる。

## 参考

- [uGUIのCanvasとRenderModeについて](https://tech.pjin.jp/blog/2017/03/02/unity_ugui_canvas_rendermode/)
- [マルチ解像度対応に必須なCanvas Scalerを目的別に理解する](http://light11.hatenadiary.com/entry/2019/04/21/222337)

# その他のオブジェクトやコンポーネント

## Graphic Raycaster コンポーネント

Canvas オブジェクトについている Graphic Raycaster は UI オブジェクトのマウス（タッチ）操作に必要になる。

## EventSystem オブジェクト

UI のイベント処理（クリックやマウスオーバーなど）に必要になる。誤って消してしまった時は GameObject メニュー > UI > Event System を選んで追加できる。

# フォント

Unity のデフォルトフォントは Arial であるが、このフォントは日本語表示があまりよくない。フォントファイル (Open Type Format の otf ファイルもしくは True Type Format の ttf ファイル）をアセットとしてインポートすればフォントを使うことができる。

参考リンクにあるフリーフォントから「ラノベPOP」を使って日本語を表示してみましょう。

## 参考

- [UnityのuGUIで外部フォントを使う](https://qiita.com/shundroid/items/6f93548f889f56d737c2)
- [2019年用、日本語のフリーフォント377種類のまとめ](https://coliss.com/articles/freebies/japanese-free-fonts-for-2019.html)

## TextMesh Pro で日本語を表示するには

フォントをインポートするだけでは表示できず、フォントから画像（テクスチャアトラス）を生成する必要がある。方法については以下を参照せよ。

- [UnityのText Mesh Proアセットで日本語を使うときの手順](https://qiita.com/thorikawa/items/03b65b75fa9461b53efd)
- [UnityのTextMeshProを日本語で使えるようにする方法](https://qiita.com/squall22446688/items/0af50b957aca8a4b3881)
- [TextMeshProを導入してみる](https://gurutaka-log.com/unity-textmeshpro)

# UI のアニメーション

UI にアニメーションを設定することができる。例えば以下のような演出を簡単に加えることができる。

1. UI のスライド
2. カットイン

## 参考

- [uGUI (UnityのUI機能) の使い方まとめ](http://mikan-daisuki.hatenablog.com/entry/2016/01/11/175010)
- [UnityのuGUIで「UIのアニメーション制御」](http://tsubakit1.hateblo.jp/entry/2015/02/11/223849) - 「AnimatorとAnimationClip作成」で行っている録画モード（レコードモード）が重要
- [簡単に作成できる！Unityでアニメーションを作る方法](https://techacademy.jp/magazine/9284) - こちらも録画モードについての説明がある

# UI をワールドスペースに表示する

以下のようにすることで、空間に UI を表示することができる。

1. Canvas の Render Mode を World Space にする
2. Event Camera を適当に設定する（イベントを処理しないならばなくてもよい）
3. Canvas を敵キャラなどの子オブジェクトにする
4. このままだとすごく文字が大きくてぼやけるので、Canvas Scaler の Dynamic Pixels Per Unit を大きくする
5. これで敵キャラ（など）の上に名札のように文字が表示される

## 典型的な使用例

- キャラクターのライフゲージ
- キャラクターの名前表示
- 演出
- 空間上の UI 表示

ライフゲージや名前表示では、必要に応じてビルボード化するとよい。

## 参考

- [Unityで敵キャラクターのHPを頭上に表示するUIを作成](https://gametukurikata.com/ui/hpui) - HPUIRotateScript コンポーネントでビルボード化をしている
- [uGUIをキャラクターの上に表示する手っ取り早い方法](https://tech.pjin.jp/blog/2017/07/14/unity_ugui_sync_rendermode/)