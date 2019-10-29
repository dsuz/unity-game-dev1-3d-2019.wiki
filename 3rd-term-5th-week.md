# 今回のテーマ

1. ナビゲーション システム
2. Navmesh
3. Navmesh Agent コンポーネント

# 先週の授業終了状態にするには

先週休んだり、プロジェクトが失われてしまった人は以下の要領で先週の授業終了時の状態のプロジェクトを準備してください。

1. 新たに Unity のプロジェクトを作る
   1. テンプレートは 3D を選ぶ
2. Asset Store から [Basic Motions Pack](https://assetstore.unity.com/packages/3d/animations/basic-motions-pack-154271) をプロジェクトにインポートする
3. [SDユニティちゃん 3Dモデルデータ](http://unity-chan.com/download/releaseNote.php?id=SDUnityChan) の <u>Ver 1.01</u> をダウンロードし、インポートする
   - このデータをインポートすると以下のコンパイル エラーが出るので、該当行をコメントアウトもしくは削除する
   - `Assets\UnityChan\Scripts\AutoBlinkforSD.cs(8,23): error CS0234: The type or namespace name 'Policy' does not exist in the namespace 'System.Security' (are you missing an assembly reference?)`
4. [3rd_week_completed.unitypackage](https://github.com/dsuz/unity-game-dev1-3d-2019/raw/master/UnityPackages/3rd_week_completed.unitypackage) をダウンロードし、インポートする
5. [4th_week_asset.unitypackage](https://github.com/dsuz/unity-game-dev1-3d-2019/raw/master/UnityPackages/4th_week_asset.unitypackage) をダウンロードし、インポートする

# 先週の課題について

先週の課題を見て欲しい人は、授業が始まる前に申請してください。今週の内容のために<u>先週の課題でやったことを戻す</u>ためです。

# 今週の準備

1. [5th_week_assets.unitypackage](https://github.com/dsuz/unity-game-dev1-3d-2019/raw/master/UnityPackages/5th_week_assets.unitypackage) をダウンロードし、先週のプロジェクトにインポートする

# ナビゲーション システム

ナビゲーション システムを使うと、自動的に経路を計算してオブジェクトを移動させることができます。ナビゲーション システムを作るのに最低限必要なものは、Navmesh と Navmesh Agent コンポーネントです。

Navmesh を使うと、オブジェクトのメッシュに沿って２点間を移動する経路を自動的に計算することができます。Navmesh Agent コンポーネントを Navmesh の上に置き、目的地 (destination) を設定することで、Navmesh から自動的に経路を計算し、目的地まで移動させることができます。

## 参照

- [Unity の ナビゲーションシステム - Unity マニュアル](https://docs.unity3d.com/ja/2019.1/Manual/nav-NavigationSystem.html)

## サンプルを動かす

シーン Navmesh を開き、以下のように動作を確認する。

1. 画面内をクリックすると、その場所にカプセルが移動する
   - クリックした場所に赤いマーカーを移動するために先週使った Raycast Controller を使っている
2. 以下のように階段の間をジャンプしたり、階段から飛び降りることができる
   - ![](https://user-images.githubusercontent.com/4126881/67693141-93db6700-f9e4-11e9-9cc2-461e899088ec.gif)
3. 緑色の橋は、緩い方の坂は上れるが、急な方の坂は上れない
   - ![](https://user-images.githubusercontent.com/4126881/67693409-f9c7ee80-f9e4-11e9-8eb0-980929e38896.gif)
4. シーンビューを画面に表示し、メニューの Window > AI > Navigation から Navigation ウィンドウをアクティブにする
   - Navigation ウィンドウが画面に表示されていると、以下のようにシーンビューに Navmesh の様子が表示される
   - ![](https://user-images.githubusercontent.com/4126881/67694448-abb3ea80-f9e6-11e9-843e-41d40f61a60d.png)
5. Referenced Script is missing の警告が出ている場合は、Package Manager から ProBuilder をインストールすることで出なくすることができる
   - 警告が出るのは Arch や Stairs を作るのに ProBuilder を使っているため

## Navmesh Agent コンポーネント

シーン Navmesh の Capsule オブジェクトに Navmesh Agent コンポーネントがアタッチされているが、これの設定を変えることで動きを変えることができる。以下の要領で何を変えるとどう動きが変わるかを学んでいく。

1. Base Offset を変えることで Transform の中心からどれくらい Agent の当たり判定をずらすかを設定できる
   - 今回は値を変えるとカプセルが宙に浮いたりめり込んでしまうので変える必要はない
2. Steering - Speed, Angular Speed でそれぞれ移動速度、回転速度を設定できる
   - Speed を大きくすれば速く移動する
3. Steering - Acceleration で加速度を設定できる
   - 大きくすると早く最高速度に達する
4. Steering - Stopping Distance で目的地 (destination) からどれくらいで停止するかを設定できる
5. Steering - Auto Breaking をオンにすると、目的地にちょうど停止するように減速する
   - オフにすると、少し通り過ぎてから戻るような挙動をする

その他の設定はまだ使わないが、以下に説明がある。

- [Navmesh Agent - Unity マニュアル](https://docs.unity3d.com/ja/2019.1/Manual/class-NavMeshAgent.html)

Navmesh Agent コンポーネントが目的地へ移動するには [NavMeshAgent.SetDestination()](https://docs.unity3d.com/ja/2017.4/ScriptReference/AI.NavMeshAgent.SetDestination.html) 関数を呼び出して目的地を設定する必要がある。この処理は [PlayerControllerAi.cs](https://github.com/dsuz/unity-game-dev1-3d-2019/blob/master/Assets/PlayerControllerAi.cs) に実装されている。

# Navmesh

今回扱う Navmesh は、事前に bake しておくタイプの Navmesh です。動的に（リアルタイムに）経路を計算するやり方もあります（NavMeshSurface コンポーネントを使う）が、まずは負荷の低い静的な Navmesh を学びます。

シーン Navmesh では、以下のようなことができています。

1. 歩ける (walkable) 範囲から経路を計算する
2. 坂道 (slope) を上る/下る
3. 段差 (step) を登る/下る
4. 飛ぶ (jump)
5. 飛び降りる (drop)

以降では、これらの設定方法を学びます。

## Walkable（歩ける）

以下の手順でまずはもっとも基本的な Navmesh を作成する。

1. 新しいシーンを作り、Plane の上に /Assets/Environment/Block プレハブを並べて以下のように適当な迷路を作る
   - ![](https://user-images.githubusercontent.com/4126881/67768215-6a2e4880-fa95-11e9-98d8-ff7892dd7bda.png)
2. Plane を選択し、以下のように Inspector から Navigation Static に設定する
   - ![](https://user-images.githubusercontent.com/4126881/67768413-cd1fdf80-fa95-11e9-8c5e-a057429e0300.png)
   - 本来であれば Block も Navigation Static にしなければならないが、既に Static に設定済みである
   - Static の設定は Navigation Static を設定するだけでよいが、Static のチェックボックスをクリックするだけでもよい
3. Navigation ウィンドウを開き、以下のように Bake タブをクリックして Bake ボタンをクリックする
   - ![](https://user-images.githubusercontent.com/4126881/67768980-fb51ef00-fa96-11e9-8532-171d9f9f8c03.png)
   - Bake が完了すると、Scene 上に次のように Navmesh が表示される
   - ![](https://user-images.githubusercontent.com/4126881/67769594-1d983c80-fa98-11e9-8127-cc1ae87bf75f.png)
   - Navigation ウィンドウが表示されている時のみ Navmesh が Scene に表示されることを覚えておくこと
   - これで Navmesh の作成は完了しており、以降の手順ではその上で動く Agent を作る
4. /Assets/Environment/MarkerControl プレハブをシーンに配置する
5. Capsule を Plane の上に作り、Player Controller AI コンポーネントと Navmesh Agent コンポーネントを追加する
6. Player Controller AI コンポーネントの設定 Target に、Scene 内にある Marker オブジェクトをアサインする
   - Marker オブジェクトは MarkerControl オブジェクトの子オブジェクトである
7. Main Camera の位置と角度を調整し、以下のように迷路全体が Game ウィンドウに映るようにする
   - ![](https://user-images.githubusercontent.com/4126881/67770047-f2fab380-fa98-11e9-8eb0-1b1e3bcd962b.png)
8. シーンを実行して、画面をクリックしたり直接 Marker を動かすなどして Marker の場所を動かすと、Capsule がそれを追従することを確認する

### 試してみましょう

Navmesh が作れたら、以下を試してみましょう。

1. Block を動かして、迷路のレイアウトを変える
2. 迷路のレイアウトを変えたら、シーンを実行して Navmesh Agent の挙動を確認する
   - おそらく期待した挙動をしないでしょう
3. Navigation ウィンドウと Scene ウィンドウを表示して、Navmesh の状態を確認する
4. Navmesh を Bake する
5. 再度シーンを実行して Navmesh Agent の挙動を確認する

以上のことから何がわかるのか考えてみましょう。

## Slope（坂）

Navmesh では「移動できる最大角度 (Max Slope)」を設定することができる。以下の手順で「昇り降りできる/できない坂」を設定する。

1. /Assets/Environment/Arch プレハブをシーンに配置する
2. Navigation ウィンドウから Bake する
3. Scene ビューを見て、以下のように両側から Arch に昇り降りできるようになっていることを確認する
   - ![](https://user-images.githubusercontent.com/4126881/67773166-a31eeb00-fa9e-11e9-8446-c1f3a1528ced.png)
4. Navigation ウィンドウから以下のように Max Slope を 30 に変更する
   - ![](https://user-images.githubusercontent.com/4126881/67773354-f002c180-fa9e-11e9-9da0-bc5b6b108c64.png)
5. もう一度 Bake する
6. 以下のように、急な方の坂が移動できなくなっていることを確認する
   - ![](https://user-images.githubusercontent.com/4126881/67773519-348e5d00-fa9f-11e9-9e8c-b9be81dab56c.png)
7. シーンを実行して、Bake された Navmesh の通りに移動できることを確認する

つまり、Navigation の Max Slope の設定で「移動できる最大の角度」を設定することができる。

## Step（段差）

Navigation の Step Height を設定することで、「上ることができる段差の高さ」を設定することができる。以下の手順でそれを設定する。

1. /Assets/Environment/Stairs プレハブをシーンに配置し、Navigation ウィンドウから Bake する
   - Stairs は既に Static になっているので、Stairs を考慮して Navmesh が Bake される
2. 以下のように段差を登れるように Navmesh が Bake される
   - ![](https://user-images.githubusercontent.com/4126881/67781488-e1220c00-faaa-11e9-83f4-8b71b1474566.png)
3. 以下のように、Navigation ウィンドウから Step Height を 1 に設定する
   - ![](https://user-images.githubusercontent.com/4126881/67781895-63aacb80-faab-11e9-9129-0c9f6086e29e.png)
4. 再度 Bake すると、Block が登れるように Navmesh が変化する
5. シーンを実行し、Navmesh の通りに移動できることを確認する

つまり、Navigation の Step Height の設定で「上ることができる段差の最大の高さ」が設定できる。

## Jump（飛ぶ）

Navigation の Jump Distance を指定することで、「飛ぶことができる距離」を指定することができる。以下の手順でそれを設定する。

1. シーンの Stairs オブジェクトを複製し、以下のように向い合せになるよう回転・移動する
   - ![](https://user-images.githubusercontent.com/4126881/67782719-8a1d3680-faac-11e9-8159-c060989d7c73.png)
2. このまま Bake しても飛べるようにはならないが、Navigation ウィンドウから Jump Distance を Stairs の離れた距離より大きく設定して Bake すると、以下のように階段を飛べるように Navmesh が Bake される
   - ![](https://user-images.githubusercontent.com/4126881/67783323-6f978d00-faad-11e9-9d01-5594deb0b88d.png)
   - Jump Distance の単位はメートルなので、Scene ウィンドウのグリッドが 1m x 1m であることを考慮して適当な値を設定する
   - Jump できるようにするには、以下のように Static 設定の Off Mesh Link Generation にチェックを入れておく必要がある
   - ![](https://user-images.githubusercontent.com/4126881/67783804-23008180-faae-11e9-8bf1-59ef09f759cb.png)
   - Stairs プレハブは既に Static 設定になっているので改めて設定する必要はないが、Jump するためには Off Mesh Link Generation にすることを覚えておくこと
   - Off Mesh Link Generation とは「メッシュに接触していないつながりを生成する」という意味である
3. シーンを実行して Navmesh の通りに移動できることを確認する

つまり、Mesh のあるオブジェクトを Off Mesh Link Generation に設定し、Jump Distance を設定することでオブジェクトの間をジャンプするための Off Mesh Link を生成することができる。

## Drop（飛び降りる）

Navigation の Drop Height を設定することで、「飛び降りることができる高さ」を設定できる。以下の手順でそれを設定する。

1. 以下のように Navigation ウィンドウの Drop Height を 2 に変更する
   - ![](https://user-images.githubusercontent.com/4126881/67784935-de75e580-faaf-11e9-84c8-d3b2d54aef10.png)
2. Navmesh を Bake することで、以下のように階段から飛び降りる Off Mesh Link が作られる
   - ![](https://user-images.githubusercontent.com/4126881/67785180-2e54ac80-fab0-11e9-9bde-248ec208b559.png)
   - Drop Height も、Jump Distance と同様に Off Mesh Link Generation に設定する必要がある
   - Navigation ウィンドウ Drop Height, Jump Distance の設定が Generated Off Mesh Link にカテゴライズされていることに注意しておくこと
   - このカテゴライズは、これらの設定が Off Mesh Link であることを示している
3. シーンを実行して Navmesh の通りに移動できることを確認する

つまり、Mesh のあるオブジェクトを Off Mesh Link Generation に設定し、Jump Distance を設定することでオブジェクトの間をジャンプするための Off Mesh Link を生成することができる。

### 試してみましょう

1. Arch オブジェクトは Off Mesh Link Generation になっていませんが、これを Off Mesh Link Generation に設定して Bake してみましょう
2. Drop Height の値を 4 や 1 にして Bake し、Navmesh がどのように変化するか観察しましょう

# Navmesh Agent と Animator を組み合わせる

ここまで Navmesh Agent で動かしているオブジェクトはカプセルだったが、これをキャラクターにしてアニメーションと組み合わせる。

1. Navmesh Agent コンポーネントが追加されている Capsule オブジェクトの Mesh Renderer と Capsule Collider を無効にする
   - ![](https://user-images.githubusercontent.com/4126881/67787467-fc454980-fab3-11e9-94e5-08f06252c959.png)
   - Mesh Renderer はカプセルを見えなくするために無効にする
   - Capsule Collider は必要ないので無効にしている
2. SD_unitychan_humanoid の<u>モデル</u><u>（プレハブではないことに注意！）</u> を以下のように Capsule の子オブジェクトとして配置し、位置を調整する
   - ![](https://user-images.githubusercontent.com/4126881/67788387-9063e080-fab5-11e9-9b59-1b9245d81ccc.png)
   - Navmesh Agent コンポーネントの Base Offset, Radius, Height を調整するとよい
   - Navmesh Agent は実行すると「少し浮く」ので、モデルの足が少し地面に埋まるくらいがちょうどよい
3. 以下のようにモデルの Animator コンポーネントの Controller に SD_UnityChan_Ai（Animator Controller アセット）をアサインする
   - ![](https://user-images.githubusercontent.com/4126881/67788945-87274380-fab6-11e9-8ce0-f344a6e03436.png)
4. 以下のように Capsule オブジェクトの Player Controller Ai コンポーネントの Animator に（シーン上の）SD_UnityChan_humanoid オブジェクトをアサインする
   - ![](https://user-images.githubusercontent.com/4126881/67789273-0ae13000-fab7-11e9-84cc-b00e2b305379.png)
5. シーンを実行すると、以下のようにモデルがアニメーションしながら移動する
   - ![](https://user-images.githubusercontent.com/4126881/67789461-5dbae780-fab7-11e9-990f-2b5a7b707eea.gif)
   - キャラクターの「振り返る」動作が遅いので、Navmesh Agent コンポーネントの Angular Speed を大きく（720 くらい）にするとよいでしょう

アニメーションのステートマシンは SD_UnityChan_Ai（Animator Controller アセット）に設定されており、Animator Controller のパラメータは [PlayerControllerAi.cs](https://github.com/dsuz/unity-game-dev1-3d-2019/blob/master/Assets/PlayerControllerAi.cs) で制御している。NavMeshAgent.velocity で速度ベクトルを取れるのでそれにより移動速度を Speed パラメータにセットし、NavMeshAgent.isOnOffMeshLink で「Off Mesh Link を移動しているかどうか」を取得できるので、Off Mesh Link を移動している時には Jump のパラメータをセットしている。

## 参照

- [NavMeshAgent - スクリプト リファレンス](https://docs.unity3d.com/ja/2019.1/ScriptReference/AI.NavMeshAgent.html)

# その他の参考情報

- [静的ゲ ームオブジェクト - Unity マニュアル](https://docs.unity3d.com/ja/2019.1/Manual/StaticObjects.html)
  - オブジェクトの Static 設定について説明されている
- [障害物を動的に追加してルートを更新する](http://tsubakit1.hateblo.jp/entry/2015/07/07/232933)
  - Navmesh Obstacle コンポーネントを追加することで、「移動するオブジェクトを Navmesh Agent に避けさせる」ことができる
- NavMeshComponents アセットを使うことで、「実行中に動的に Navmesh を Bake することができる」ようになる
  - [UnityのNavMeshComponentsアセットの使い方とゲーム中にNavMeshのベイクをする](https://gametukurikata.com/navigation/runtimenavigationbake)
  - [NavMeshSurfaceを使ってゲーム再生中にNavMeshをベイクする方法](http://tsubakit1.hateblo.jp/entry/2018/01/06/003209)