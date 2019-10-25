# 今回のテーマ

1. マテリアル・テクスチャ
2. Skybox
3. Raycast

# 先週の授業終了状態にするには

先週休んだり、プロジェクトが失われてしまった人は以下の要領で先週の授業終了時の状態のプロジェクトを準備してください。

1. 新たに Unity のプロジェクトを作る
   1. テンプレートは 3D を選ぶ
2. Asset Store から [Basic Motions Pack](https://assetstore.unity.com/packages/3d/animations/basic-motions-pack-154271) をプロジェクトにインポートする
3. [SDユニティちゃん 3Dモデルデータ](http://unity-chan.com/download/releaseNote.php?id=SDUnityChan) の <u>Ver 1.01</u> をダウンロードし、インポートする
   - このデータをインポートすると以下のコンパイル エラーが出るので、該当行をコメントアウトもしくは削除する
   - `Assets\UnityChan\Scripts\AutoBlinkforSD.cs(8,23): error CS0234: The type or namespace name 'Policy' does not exist in the namespace 'System.Security' (are you missing an assembly reference?)`
4. [3rd_week_completed.unitypackage](https://github.com/dsuz/unity-game-dev1-3d-2019/raw/master/UnityPackages/3rd_week_completed.unitypackage) をダウンロードし、インポートする

# 今週の準備

[4th_week_asset.unitypackage](https://github.com/dsuz/unity-game-dev1-3d-2019/raw/master/UnityPackages/4th_week_asset.unitypackage) をダウンロードし、先週のプロジェクトにインポートする。

# マテリアル/テクスチャ/シェーダー

マテリアルはアセットです。Mesh Renderer に設定し、そのメッシュが画面にどのように描画されるのかという設定を含んでいます。

テクスチャもアセットです。基本的には「絵（画像）」であり、メッシュの表面に絵を貼り付けます。テクスチャをマテリアルに設定することにより、そのテクスチャをメッシュの表面に張り付けることができます。

テクスチャがなくてもマテリアルは設定可能です。その場合、そのマテリアルは基本的に単色となりますが、質感を設定することができます。

シェーダーもアセットです。シェーダーは「描画のプロセスを記述したプログラム」です。よく知られている/わかりやすいものとしては[トゥーンシェーダー](https://ja.wikipedia.org/wiki/トゥーンレンダリング)があります。トゥーンシェーダーは、3D モデルの立体感を消してアウトラインを強調することにより、3D モデルが２次元の絵のように見える効果があります。

## マテリアルの基礎

以下のようにしてマテリアルを作り、どの設定を変えると見た目がどのように変わるか試す。

1. メニューから Assets > Create > Material を選んでアセットを作り、名前を Red にする
2. マテリアル Red を選択して Inspector から Albedo の色を赤に変更する
   - カラーピッカーを使う
3. Cube のオブジェクトをシーンに作る
4. Cube の Mesh Renderer の設定に Material があるので、そこに Red をアサインする
   - ![](https://user-images.githubusercontent.com/4126881/67284256-3a6cc700-f510-11e9-8af1-f43b03fcb29c.png)
   - マテリアルを Hirarchy の GameObject にドラッグ＆ドロップしてもマテリアルを適用できることは知っておくとよい

ここからマテリアルの設定を変えて、見た目がどのように変わるかを試してみる。

![](https://user-images.githubusercontent.com/4126881/67282814-794d4d80-f50d-11e9-9a1a-5a2077ad09c1.png)

### 設定の意味

- Albedo - 反射光比 色と透明度を設定する
- Metallic/Smoothness - 表面がどれくらい金属的/滑らかかを設定する
- Rendering Mode
  - Opaque - 不透明/光沢なし
  - Transparent - 透明度設定可
  - Fade - オブジェクトが反射していても透明度を設定できる
  - Cutout - 透明と不透明のみで、半透明がないモード

まずはデフォルトの Opaque モードで Albedo, Metalic/Smoothness を操作して見た目を変えてみる。次に Transparent モードに変えて、透明度を変えてみて、透明だったり半透明になることを確かめる。

### 参考

[Unity マニュアル: マテリアルパラメーター](https://docs.unity3d.com/ja/2019.1/Manual/StandardShaderMaterialParameters.html)

（※）マテリアル/テクスチャについては Unity マニュアルの説明がとても詳しい。

## テクスチャの基礎

このマテリアルにテクスチャを貼ってみて、どの設定を変えると見た目がどのように変わるか試す。

1. Rendering Mode を Opaque に戻す
2. Albedo というラベルの左側にある◎をクリックしてオブジェクト ピッカーを表示する
3. Dark_Silhouette.jpg を選ぶ
   - 同じ名前の Dark_Silhouette.png もあることに注意し、jpg の方を選ぶ
   - テクスチャを選んだ時点で Scene, Game ウィンドウの見た目が変わる
4. Tiling/Offset の設定を変えて、どのように見た目が変わるかを試す
   - 例: Tiling > X: 2, Y: 2 / Offset > X: 0.5, Y: 0.5
5. このマテリアルを Cylinder や Plane にも適用して、見た目を確かめる

以下のようになる。

![](https://user-images.githubusercontent.com/4126881/67287664-79058000-f516-11e9-9bad-e5c3ff711bf7.png)

### 課題

テクスチャを Dark_Silhouette.png に変えると、何も見えなくなる。これは実際には Unity ちゃんのマークを表示することができる。このマークをオブジェクト上に表示できるようにするにはどの設定を何に変えたらよいか。

#### ヒント

以下のように Dark_Silhouette.png を Project ウィンドウで選び、Inspector からプレビューウィンドウの設定を変えて、このテクスチャがどのような性質を持っているのか調べるとよい。

![](https://user-images.githubusercontent.com/4126881/67287492-3348b780-f516-11e9-9614-11e26190a314.png)

# アセットを使ってみる

以下のようにしてアセットストアのマテリアルを試す。

1. [Yughues Free Ground Materials](https://assetstore.unity.com/packages/2d/textures-materials/floors/yughues-free-ground-materials-13001) アセットをプロジェクトにインポートする
2. 以下のようなものを作る
   - 30m x 30m の Plane (Scale: 3, 1, 3)
   - Cube, Cylinder をいくつか
3. 作った GameObject にインポートしたマテリアルを適用する
4. この時、スケールが荒い場合があるため、そのような場合はマテリアルの Tiling を大きくして調整する
   - マテリアルを編集すると、その変更は全ての表示に影響する
   - 従って、異なる大きさのオブジェクトに対して異なる Tiling でマテリアルを適用したい場合は、マテリアルアセットを複製してそれぞれ別の設定をする必要がある
   - このことはパフォーマンスに影響するため、なるべくならやらない方がよい

# 注意点

シーン実行中であってもマテリアルの設定を変えると、実行を停止してもその変更は戻らない。実行中の変更が戻るのは "Scene" だけであることに注意すること。もし設定を変えてしまって問題がある場合は、それがアセットである場合は（削除して）アセットを再インポートすることで元に戻せる。この意味では、Animation や Animator Controller アセットも（Scene ではないため）実行中に変更しても停止時に戻らない。

# Skybox

以下のようにしてアセットストアの Skybox を試す。

1. [Skybox](https://assetstore.unity.com/packages/2d/textures-materials/sky/skybox-4183) アセットをプロジェクトにインポートする
2. メニューの Window > Rendering > Lighting Settings を選び、Lighting ウィンドウを表示する
3. Skybox Material に sky,startday を設定する
   - ![](https://user-images.githubusercontent.com/4126881/67289541-be777c80-f519-11e9-991a-eee7c831b17d.png)
4. Scene のカメラや Main Camera を回転させ、Skybox の効果を確かめる

# アセットストアでの探し方

アセットストアでテクスチャ/マテリアル/シェーダーを探すときは、以下のカテゴリから探せる。

- テクスチャ/マテリアル
  - [2D > Textures & Materials](https://assetstore.unity.com/?category=2d%2Ftextures-materials&free=true&orderBy=1)
- Skybox
  - [2D > Textures & Materials > Sky](https://assetstore.unity.com/?category=2d%2Ftextures-materials%2Fsky&free=true&orderBy=1)

マテリアルや Skybox はテクスチャの品質が高いほど容量が大きいので、ダウンロードサイズが大きくなりがちなことに注意する。

# Raycast

以下のようにして Raycast を使うスクリプト コンポーネントを準備する

1. いろいろなオブジェクト（コライダーが追加されているもの）があるシーンに Empty GameObject を作り、原点に配置して GameObject に RaycastController コンポーネントを追加する
2. シーンを実行して、Scene ウィンドウを見ながら Game ウィンドウのいろいろな場所をクリックする
   - 何かをクリックした場合は赤い線が、何もないところをクリックした時には白い線が表示されれば期待通りに動いている
3. 次に RaycastController コンポーネントの Marker に適当な GameObject をアサインする
4. シーンを実行して、何かをクリックした時には Marker にアサインした GameObject がそこに移動すれば期待通りに動いている

[RaycastController](https://github.com/dsuz/unity-game-dev1-3d-2019/blob/master/Assets/RaycastController.cs) に Raycast を制御するコードが記述されている。

## 課題

1. 現状では Marker が「移動」するが、RaycastController コンポーネントを修正して、Marker にアサインされたオブジェクトが「新たに作られる」ように挙動を変更せよ。つまりクリックするとオブジェクトが生成され、オブジェクトがどんどん増えるような挙動に変更せよ。
2. 新しくレイヤー NoRaycast を作り、そのレイヤーに所属しているオブジェクトをクリックした場合は、それにコライダーが追加されていたとしてもそこにはオブジェクトが移動しない・生成されないように修正せよ。

## 参考

- [Unity スクリプト リファレンス: Physics.Raycast](https://docs.unity3d.com/ja/2017.4/ScriptReference/Physics.Raycast.html)
- [【Unity】RayCastを使いこなせ!判定や表示に使ってみよう](https://www.sejuku.net/blog/83620)

