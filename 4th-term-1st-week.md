# 今回のテーマ

今回は Particle System を学びます。

基本的な設定方法を学び、目標としてはゼロから新しく作れなくとも、既存のパーティクルエフェクトを編集して調整できることです。

# 今回の準備

先週までのプロジェクトがある人はそのプロジェクトに以下のパッケージをダウンロードしてインポートします。

- [Standard Assets - Particles.unitypackage](https://github.com/dsuz/unity-game-dev1-3d-2019/raw/master/UnityPackages/Standard%20Assets%20-%20Particles.unitypackage)
- [その他のアセット（素材）](https://github.com/dsuz/3rd-term-3d-game/raw/11th-week/unitypackages/ParticleEffectResources.unitypackage)

ない人は新規にプロジェクトを作り、パッケージをダウンロード・インポートします。

# Particle Effect を表示させる

1. 新しいシーンを作る
2. /Assets/Standard Assets/ParticleSystems/Prefabs/FireComplex プレハブをシーンに追加する
3. シーンを実行する
4. Main Camera の撮影範囲に入っていれば、Game ウィンドウにエフェクトが表示される
   - ![](https://user-images.githubusercontent.com/4126881/69914277-bf3eef00-1485-11ea-9629-73a4b280063a.png)
5. エフェクトが見えない場合は Main Camera の撮影範囲を確認して、その中にオブジェクトが入るように調整する

# プレビューの見方

1. Scene/Hierarchy で ParticleSystem コンポーネントが追加されたオブジェクトを選択すると、Scene ウィンドウにプレビュー用のダイアログが表示される
   - ![](https://user-images.githubusercontent.com/4126881/69914521-c9aeb800-1488-11ea-843e-1bfbcf6ba3ca.png)
2. Play/Pause, Restart, Stop ボタンでプレビューの再生/停止, 最初から再生, 停止ができる
3. Particle は複数組み合わせて表現することが多く、オブジェクトとして親子関係にあるものは親を選ぶと子もプレビューに表示されるが、親子関係にないものを複数プレビューしたい場合はオブジェクトを複数選択する
   - ![](https://user-images.githubusercontent.com/4126881/69914591-5bb6c080-1489-11ea-8ab5-b291da6935f0.png)
4. デフォルトでは選択しているものの周りに線 (outline) が表示されるが、これを消したい場合は Gizmos の Selection Outline をオフにすれば消せる
   - ![](https://user-images.githubusercontent.com/4126881/69914684-13e46900-148a-11ea-8df7-f069e4113c3f.png)

# どのようなエフェクトがあるか見る

/Assets/Standard Assets/ParticleSystems/Prefabs/ 以下にあるプレハブを表示させてみる。なお、これらのエフェクトは [Standard Assets](https://assetstore.unity.com/packages/essentials/asset-packs/standard-assets-for-unity-2017-3-32351) に含まれている。Standard Assets にはパーティクルを使って動作するシーンも含まれているので一度は触ってみましょう。

# 設定の基本（Main モジュール）

一旦戻って、Particle の基本を学ぶ。まずはプレーンな Particle を使って、最も基礎となる設定（Main モジュールの設定）を学ぶ。

## Particle System のオブジェクトを作る

Hierarchy ビューでシーンのルートを右クリックして GameObject > Effects > Particle System を選び、Particle System コンポーネントが追加されたオブジェクトを作る。

![](https://user-images.githubusercontent.com/4126881/69914932-f95fbf00-148c-11ea-969e-20d9c3872092.png)

## 各パラメーターの意味

まずはよく使うモジュールのパラメーターを確認していく

### Main モジュールのパラメーターを確認していく

パーティクルの全体的な設定を行う Main モジュールを見ていく。まずはすぐに確認できるものから試していく。

- Looping: エフェクトをループ再生する
- Duration: 再生時間（Delay は含まない）
- Start Delay: 開始時の遅延
- Start Lifetime: パーティクルの生存時間
- Start Speed: 開始時のスピード
- Start Size: 開始時のサイズ
- Start Color: 開始時の色
- Gravity Modifier: 重力の影響を受ける係数
- Simulation Space: Local だと Transform に合わせてパーティクルも動く。World だと動かない
- Simulation Speed: Particle 再生の TimeScale に対する係数を設定する（Delay も含む）
- Delta Time: DeltaTime を使うか、Unscaled Delta を使うかを選ぶ - つまり Time.timeScale に影響されない実時間を使うか、それとも影響された deltaTime を使うか選ぶ
- Scaling Mode: 親の Scale を継承するかどうかを設定する。Hierarchy だと受ける。Local だと受けない。
- Play On Awake: オブジェクト生成時に再生する
- Max Particles: 放出されるパーティクルの最大数
- Stop Action: パーティクルの再生が停止した時に何が起きるかを設定する

※Unity の言語を日本語に切り替えると、日本語訳された Tooltip が表示されるので理解に役立つかもしれません。

[全てのプロパティ](https://docs.unity3d.com/ja/current/Manual/PartSysMainModule.html)

### 既存のパーティクルを編集してみる

- Standard Assets のプレハブを編集してみる

- ExplosionMobile の Start Color を変えてみるのがわかりやすい

- このように「パラメーターの意味を確認する」>「変更した時にどう変わるか確認する」>「既存のものを編集してみる」という順番でやってみると学びやすい


# Emission モジュール

Emission モジュールでは Particle の放出量を決める。

- Rate over Time: 時間当たりの放出数
- Rate over Distance: 移動距離当たりの放出量
- Bursts: Time, Count, Cycles, Interval で「どのタイミングで」「いくつのパーティクルを」「何回」「どれくらいの間隔で」放出するか決める。なお Interval を 0.02 より小さくすると、放出されるパーティクルが少なくなる

[全てのプロパティ](https://docs.unity3d.com/ja/current/Manual/PartSysEmissionModule.html)

## 既存のパーティクルを編集してみる

ExplosionMobile の Sparks を編集してみるとよい

# Shape モジュール

Shape モジュールではパーティクルが放出される形状を設定する（パーティクルそのものの形ではない）。

- Shape: 形状を決める。Shape の設定によってパラメーターが変わる。形状は gizmo として表示される
- Texture: テクスチャを貼る
- Position, Rotation, Scale: パーティクル射出方向を制御する

[全てのプロパティ](https://docs.unity3d.com/ja/current/Manual/PartSysShapeModule.html)

# Color over Lifetime モジュール

Color over Lifetime モジュールでは時間（寿命）経過に伴ってパーティクルの色を変化させる。

[全てのプロパティ](https://docs.unity3d.com/ja/current/Manual/PartSysColorOverLifeModule.html)

# Size over Lifetime モジュール

Size over Lifetime モジュールでは時間（寿命）経過に伴ってパーティクルのサイズを変化させる設定をする。

- Separate Axes: デフォルトでは x, y, z 軸すべてのサイズが変化するが、これを有効にすると x, y, z 軸それぞれにサイズ変化を設定することができる
- Size: 大きさを設定する

[全てのプロパティ](https://docs.unity3d.com/ja/current/Manual/PartSysSizeOverLifeModule.html)

# Render Mode モジュール

パーティクルの形、マテリアル、表示順などをパーティクルそのものの表示に影響する。

- Render Mode: Billboard ではそのまま表示する。Stretched Billboard では延ばして表示する。
- Material: パーティクルにマテリアルを指定する
- Pivot: パーティクルの位置をずらす軸を設定する

[全てのプロパティ](https://docs.unity3d.com/ja/current/Manual/PartSysRendererModule.html)

# 参考

- [Unity パーティクルシステム 基本説明](http://hayakawa-pencil-1951.hatenablog.com/entry/2016/08/06/065309)
- [Unity パーティクルシステム超入門](https://qiita.com/nenjiru/items/04d5dc9f518125394b19)
- [Unity ゲームエフェクト入門（書籍）](https://www.amazon.co.jp/dp/4798144126)
- [Unity ゲームエフェクト マスターガイド](https://www.amazon.co.jp/dp/4297106817/)
- ネットで検索するなら "particle" "prewarm" "start speed" "start delay" のようなキーワードで検索するとよい

# 課題

以下のようなものを作成せよ。

![](https://user-images.githubusercontent.com/4126881/69915199-cc60db80-148f-11ea-8b79-e39423fbc027.gif)

## ヒント

1. 上記の例では Explosion プレハブを使っている
2. Sphere が Plane に衝突したら、プレハブを生成して Sphere を破棄している
<!--
# Hit Effect を作る

ここまで学んだものを使って攻撃のヒットエフェクトを作る。

1. 次の名前の Particle System のオブジェクトを作る
   - par1_alpha（爆発の中心となる光のエフェクト）
   - parline_add（星のように飛び散るエフェクト）
   - ring1_add（輪っかが大きくなるエフェクト）
2. par1_alpha を以下のように設定する
   - ![](https://user-images.githubusercontent.com/4126881/69915588-1e0b6500-1494-11ea-91e7-7c52b700bf4d.png)
   - ![](https://user-images.githubusercontent.com/4126881/69915590-1fd52880-1494-11ea-82b4-34dbe8e33b1c.png)
   - ![](https://user-images.githubusercontent.com/4126881/69915614-6460c400-1494-11ea-8217-90e9d9b137f6.png)
   - ![](https://user-images.githubusercontent.com/4126881/69915645-cc170f00-1494-11ea-95f6-f17eeb8e2a6c.gif)
3. parline_add を以下のように設定する
   - ![](https://user-images.githubusercontent.com/4126881/69915820-a2f77e00-1496-11ea-8450-0dc48d111e21.png)
   - ![](https://user-images.githubusercontent.com/4126881/69915824-a5f26e80-1496-11ea-8e0a-6725e85623ba.png)
   - ![](https://user-images.githubusercontent.com/4126881/69915883-71cb7d80-1497-11ea-8951-78a4fc3a4e9b.gif)
4. ring1_add を以下のように設定する
   - ![](https://user-images.githubusercontent.com/4126881/69915986-a1c75080-1498-11ea-9a1b-37632bd29ef4.png)
   - ![](https://user-images.githubusercontent.com/4126881/69916016-e521bf00-1498-11ea-827e-84ca95f3fc5a.png)
   - ![](https://user-images.githubusercontent.com/4126881/69915988-a68c0480-1498-11ea-95da-2601d26ac222.png)
   - ![](https://user-images.githubusercontent.com/4126881/69916028-14383080-1499-11ea-9d7a-72cb8ea29a7a.gif)
5. エフェクトを重ねるためにオブジェクトの親子関係を設定する
   - ![](https://user-images.githubusercontent.com/4126881/69916060-7abd4e80-1499-11ea-94b0-4873e146261f.png)
6. 最終的にこうなる
   - ![](https://user-images.githubusercontent.com/4126881/69916106-f8815a00-1499-11ea-91b5-f0f95aae1b8c.gif)

# ビームを作る

ここまで学んだ設定を組み合わせてビームエフェクトを作る。

1. 次の名前の Particle System オブジェクトを作る
   - glitter1_add（輝き）
   - parline1_add（ビーム）
   - parline1_alpha
2. glitter1_add の Particle System を設定する
   - Renderer モジュールを次のように設定する
     - Material: eff_glitter1_add
   - Main モジュールを以下のように設定する
     - Looping: Off
     - Start Lifetime: 0.2
     - Start Speed: 0
     - Start Size: Random Between Two Constants, 2, 3
     - Start Rotation: Random Between Two Constants, 0, 360
     - Start Color: 86, 171, 255, 255
   - Emission モジュールを以下のように設定する
     - Rate: 25
   - Shape モジュールを Off にする
   - Size over Lifetime モジュールを次のように設定する
     - Size: Curve を選び、プリセットカーブの左から３つ目（まっすぐ小さくなる）を選ぶ
   - ![](https://user-images.githubusercontent.com/4126881/69916174-02578d00-149b-11ea-952a-29f41fa01a7a.gif)
3. parline1_add の Particle System を設定する
   - Renderer モジュールを次のように設定する
     - Render Mode: Stretched Billboard
     - Length Scale: 5
     - Material: eff_parline1_add
   - Main モジュールを以下のように設定する
     - Looping: Off
     - Start Lifetime: 0.3
     - Start Speed: -0.1
     - Start Size: 8
   - Emission モジュールを以下のように設定する
     - Rate: 15
   - Shape モジュールを Off にする
   - Color over Lifetime モジュールを白→青に変わるように設定する
     - ３～４段階にグラデーションを設定するとよい
     - ![](https://user-images.githubusercontent.com/4126881/69916213-9fb2c100-149b-11ea-9a52-b29be44bacbb.png)
   - Size over Lifetime モジュールを次のように設定する
     - Size: Curve を選び、0.5 くらいから 1 になるようカーブを設定する
     - ![](https://user-images.githubusercontent.com/4126881/69916226-cf61c900-149b-11ea-915b-5864045206c5.png)
   - ![](https://user-images.githubusercontent.com/4126881/69916238-fcae7700-149b-11ea-8d91-ffcf766807ba.gif)
4. parline1_alpha の Particle System を設定する
   - Renderer モジュールを次のように設定する
     - Render Mode: Stretched Billboard
     - Length Scale: 5
     - Material: eff_par1_alpha
   - Main モジュールを以下のように設定する
     - Looping: Off
     - Start Lifetime: 1
     - Start Speed: 20
     - Start Size: Random Between Two Constants, 0.1, 0.2
     - Start Color: 150, 238, 255, 255
   - Emission モジュールを以下のように設定する
     - Rate: 100
   - Shape モジュールを次のように設定する
     - Shape: Cone
     - Angle: 3
     - Radius: 0.25
   - Color over Lifetime モジュールで徐々に透明になるよう設定する
     - ![](https://user-images.githubusercontent.com/4126881/69916458-8bbc8e80-149e-11ea-9ca3-f2be8a7007d7.png)
   - ![](https://user-images.githubusercontent.com/4126881/69916484-d6d6a180-149e-11ea-85bc-b61b785d60af.gif)
5. 各オブジェクトの親子関係を設定し、レーザーが射出する位置にキラキラを置くようにする
   - ![](https://user-images.githubusercontent.com/4126881/69916513-21f0b480-149f-11ea-8f12-190694c2ff06.gif)
/-->
# 使えるアセットなど

- [Unity Particle Pack](https://assetstore.unity.com/packages/essentials/tutorial-projects/unity-particle-pack-127325) - 公式のパーティクルセット
- [無料のパーティクルアセット](https://assetstore.unity.com/?category=vfx%2Fparticles&free=true&orderBy=1)
- [ダッシュで移動した際の土煙っぽい表現](http://tsubakit1.hateblo.jp/entry/2017/07/19/213353)
- [タップした位置にエフェクトを表示する](http://tsubakit1.hateblo.jp/entry/2016/04/28/023104)
- [パーティクルで紙ふぶきを散らす](http://tsubakit1.hateblo.jp/entry/2015/09/04/233000)
- [パーティクルで雨を降らせてみんとす](http://tsubakit1.hateblo.jp/entry/2015/12/04/001222)