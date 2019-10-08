# 今回のテーマ

1. 3D でのキャラクター操作 (Rigidbody)
2. 3D モデルキャラクター (Humanoid) のアニメーションコントロール (Mecanim)

# 準備

1. 新たに Unity のプロジェクトを作る
   1. テンプレートは 3D を選ぶ
2. [1st_week_asset_01.unitypackage](https://github.com/dsuz/unity-game-dev1-3d-2019/raw/master/UnityPackages/1st_week_asset_01.unitypackage) をインポートする
3. Asset Store から [Basic Motions Pack](https://assetstore.unity.com/packages/3d/animations/basic-motions-pack-154271) をプロジェクトにインポートする
4. [SDユニティちゃん 3Dモデルデータ](http://unity-chan.com/download/releaseNote.php?id=SDUnityChan) の <u>Ver 1.01</u> をダウンロードし、インポートする
   - このデータをインポートすると以下のコンパイル エラーが出るので、該当行をコメントアウトもしくは削除する
   - `Assets\UnityChan\Scripts\AutoBlinkforSD.cs(8,23): error CS0234: The type or namespace name 'Policy' does not exist in the namespace 'System.Security' (are you missing an assembly reference?)`

# Rigidbody

1. シーン GameScene を開いて実行する
   
   - WASD でキャラクターが動き、スペースでジャンプする
   - 動きに問題があることを確認する
     1. 移動すると跳ねる
     2. 止まったりすると転ぶ
     3. 空中でスペースを押すとさらにジャンプする
   
2. 以下のように Constraint を設定し、もう一度動作を確認する

   - ![](https://user-images.githubusercontent.com/4126881/66411288-77c05780-ea2e-11e9-8b47-7b337ac2ab0b.png)
   - Freeze Rotation することにより、「スクリプト以外の物理エンジンによる」回転を制限（禁止）することができる
   - Constraints は「スクリプト以外の物理エンジンによる」移動や回転を制限できる

3. スクリプト [PlayerControllerRb](https://github.com/dsuz/unity-game-dev1-3d-2019/blob/134a3cfda1a28fa0b5f075a17eabb1caf1990744/Assets/PlayerControllerRb.cs) の実装を確認する

   - Moving Type を切り替えることにより AddForce と Velocity を変更できることに注意しておくこと

   ## 課題

   シーン内に Capsule というオブジェクトがある。Cube オブジェクトを無効にし、Capsule に PlayerControllerRb コンポーネントを追加して、Capsule を操作できるように変更せよ。

## アニメーション

1. [1st_week_asset_02.unitypackage](https://github.com/dsuz/unity-game-dev1-3d-2019/raw/master/UnityPackages/1st_week_asset_02.unitypackage) をインポートする
2. シーン GameScene_UnityChanAnimation を開いて動作を確認する
   - WASD でキャラクターが動き、スペースでジャンプする
   - アニメーションしていること (Idle, Walk, Run, Jump) を確認する
3. アニメーション遷移を確認する
   - Animator ウィンドウを開き、Hierarchy から SD_unitychan_humanoid を選んでキャラクターを操作する
   - Parameters とステートの遷移状態をよく見ること

# Animator Controller を作る

キャラクターの Animation は SD_UnityChan_Humanoid という Animator Controller で制御している。これを削除し、同じものを作ることで操作を学ぶ。

![](https://user-images.githubusercontent.com/4126881/66414374-45b1f400-ea34-11e9-84fb-dff6fad9fc76.png)

## 設定項目

1. パラメーター Jump
   - trigger
2. パラメーター Speed
   - float
3. ステート Idle
   - Motion: BasicMotions@Idle01 - Idle02
4. ステート Walk
   - Motion: BasicMotions@Walk01
5. ステート Run
   - Motion: BasicMotions@Run01
6. ステート Jump
   - Motion: BasicMotions@Jump01
   - Speed: 0.7
7. トランジション Idle -> Walk
   - Has Exit Time: false
   - Conditions: Speed Greater 0
8. トランジション Walk -> Run
   - Has Exit Time: false
   - Conditions: Speed Greater 2
9. トランジション Run -> Walk
   - Has Exit Time: false
   - Conditions: Speed Less 2
10. トランジション Walk -> Idle
    - Has Exit Time: false
    - Conditions: Speed Less 0.1
11. トランジション Any State -> Jump
    - Has Exit Time: false
    - Conditions: Jump
12. トランジション Jump -> Idle
    - Has Exit Time: true

なお、Project ウィンドウで Animation(Motion) を選んでいる時、以下のように Inspector からアニメーションプレビューを見ることができる。

![](https://user-images.githubusercontent.com/4126881/66415541-c70a8600-ea36-11e9-905b-ae128abba6c8.png)

この仕組みを Mecanim という。Mecanim に対応した Unity のモデルとアニメーションは今回のように別々に入手・作成して組み合わせることができる。Asset Store でモデルを検索する時に Description に Mecanim 対応 (Mecanim Ready) と書いてあるものを使うとよい。

# キャラクターを作る

1. シーン GameScene を開き、Cube と Capsule を無効にする
2. モデル SD_unitychan_humanoid アセットをシーンに配置する
3. SD_unitychan_humanoid オブジェクトに Capsule Collider を追加する
4. モデルの足元に合うようにコライダーを調整する
   - ![](https://user-images.githubusercontent.com/4126881/66416003-d6d69a00-ea37-11e9-8aef-7d211dff033c.png)
5. Animator コンポーネントの Controller に何もアサインされていないので、ここに先ほど作った Animator Controller をアサインする
6. Animator コンポーネントの Apply Root Motion のチェックをはずす
   - これは座標の移動をアニメーションから制御する場合にチェックするが、今回はそうしないのでチェックを外す
   - 参考: [【Unity】ルートモーションの概念と設定方法をサクッと理解する](http://light11.hatenadiary.com/entry/2019/04/18/003100)
7. SD_unitychan_humanoid オブジェクトに PlayerControllerRb コンポーネント（と Rigidbody）を追加する
8. 挙動を確認する
9. [PlayerControllerRb](https://github.com/dsuz/unity-game-dev1-3d-2019/blob/c4bff4ea27e57ec4650d7b46f9c6053185f7b0b8/Assets/PlayerControllerRb.cs) コンポーネントで Controller のパラメーターを制御していることを確認しておく
10. Animator ウィンドウでパラメーターを直接操作してもステートが遷移することを確認しておく（重要）

# 課題

現時点ではキャラクターが地面に接触していない時もスペースキーを押すと空中でジャンプしてしまう。これを「地面に接触している時だけジャンプする」ように修正せよ。

キーワード: unity ジャンプ 接地判定

ヒント: 主に「トリガーを使う方法」と「Physics.LineCast を使う方法」の２通りがある

# 重要なキーワード

- Mecanim
- Animator Controller
  - State
  - Parameter
  - Transition
  - Conditions
  - Has Exit Time
- Animator
  - Controller
  - Avatar
  - Root Motion
- Animation (Motion)
  - プレビューの見方

今回の内容については mecanim animator controller で検索するとよい。『Unity の教科書』では「6-6 アニメーションについて学ぼう」に説明がある。