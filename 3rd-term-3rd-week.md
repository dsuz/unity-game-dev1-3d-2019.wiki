# 今回のテーマ

1. 接地判定
2. static (C#)
3. Character Controller

# 先週の授業終了状態にするには

先週休んだり、プロジェクトが失われてしまった人は以下の要領で先週の授業終了時の状態のプロジェクトを準備してください。

1. 新たに Unity のプロジェクトを作る
   1. テンプレートは 3D を選ぶ
2. Asset Store から [Basic Motions Pack](https://assetstore.unity.com/packages/3d/animations/basic-motions-pack-154271) をプロジェクトにインポートする
3. [SDユニティちゃん 3Dモデルデータ](http://unity-chan.com/download/releaseNote.php?id=SDUnityChan) の <u>Ver 1.01</u> をダウンロードし、インポートする
   - このデータをインポートすると以下のコンパイル エラーが出るので、該当行をコメントアウトもしくは削除する
   - `Assets\UnityChan\Scripts\AutoBlinkforSD.cs(8,23): error CS0234: The type or namespace name 'Policy' does not exist in the namespace 'System.Security' (are you missing an assembly reference?)`
4. [2nd_week_completed.unitypackage](https://github.com/dsuz/unity-game-dev1-3d-2019/raw/master/UnityPackages/2nd_week_completed.unitypackage) をダウンロードし、インポートする

# 今週の準備

[3rd_week_asset.unitypackage](https://github.com/dsuz/unity-game-dev1-3d-2019/raw/master/UnityPackages/3rd_week_asset.unitypackage) をダウンロードし、２週目で使ったプロジェクトにインポートする。

# 接地判定

- PlayerControllerRb に接地判定を追加し、「地面と接触している状態」の時のみジャンプするように処理を追加している
- PlayerControllerRb.IsGrounded() 関数が接地判定処理である
  - この関数ではキャラクターの中心から下に線を貼り (Physics.Linecast())、その線に何かが接触している時に「地面に接触している＝ジャンプできる」ことを判定している
  - 特定のレイヤーに所属したオブジェクトと衝突判定したい場合は、Physics.Linecast() のオーバーロードを使う
  - Linecast と衝突したオブジェクト（コライダー）を取得したい時は Physics.Linecast() のオーバーロードを使う
- PlayerControllerRb.Update() で Jump ボタンの入力判定をする場所で、接地判定行い、「Jump ボタンを押された時に地面に接触していたら上向きの力を加える」ように処理している

## 課題

現在の Animator Controller の状態では、「連続ジャンプ」をすると着地後に膝を伸ばし切らないまま再びジャンプしてしまう。これは Jump -> Idle のステート遷移を制御していないためである。着地時に膝を伸ばすように「着地したら即座に Idle 状態にステート遷移する」ように修正せよ。

### ヒント

Animator Controller に新たなパラメーター IsGrounded (bool) を追加して、これの値に応じてトランジションを制御するとよい。

# static（変数・メソッド）

PlayerControllerRb.IsGrounded() 関数内では static 変数・static メソッドを使っている。通常の変数・メソッドを明示的に static のそれらと区別したい場合はインスタンス変数・インスタンスメソッドと呼ばれる。

インスタンス変数・メソッドはクラスのインスタンスを用意し、そのインスタンスに対して呼び出すが、static 変数・メソッドは <クラス名>.<変数> あるいは <クラス名>.<メソッド> の形式で呼び出される。

PlayerControllerRb にで使われているもののうち、以下が static である。

- メソッド
  - Input.GetAxisRaw()
  - Input.GetButtonDown()
  - Debug.DrawLine()
  - Physics.Linecast()
- 変数（プロパティ）
  - Vector3.forward
  - Vector3.right
  - Vector3.zero
  - Vector3.up
  - Vector3.down

## 参照

- 『独習 C#』 7.5 クラスメソッド／クラスフィールド
  - 7.5.1 クラスメソッド
  - 7.5.2 クラスフィールド

# Character Controller コンポーネント

1. GameScene_CharacterController を開き、WASD でキャラクターを動かしてみる
2. SD_unitychan_humanoid オブジェクトに追加された PlayerControllerCc の設定を確認し、Use Gravity をチェックして動作を確認する
   - Use Gravity をチェックすると、落ちるようになる
   - チェックしないと落ちない

PlayerControllerCc は Character Controller コンポーネントを使ってキャラクターを動かしている。Character Controller には以下の特徴がある。

- 物理的な挙動をしない
  - 重力の影響を受けない
  - 慣性の法則が働かない
- 登ることができる角度 (Slope Limit) や段差 (Step Offset) を設定することができる
- Collider を通り抜けない（物理挙動をしないのに Collider には衝突する）
- CharacterController の衝突判定は OnCollisionEnter ではなく OnControllerColliderHit が呼び出される（Collider ではなく、物理挙動もしないため）
- Trigger との接触は相手側の OnTriggerEnter で判定できる（Rigidbody は必要ない）

上記のような特徴より、慣性の法則を働かせたり、ジャンプしたり落下したりするキャラクターを制御するには Character Controller は適していない。等速で物理法則と関係なく動くキャラクターを制御するのに向いている（SRPG など）。落下・ジャンプなどさせたい場合は、重力を自分で実装する必要がある。

キャラクターの制御には、必要に応じて Rigidbody と Character Controller を使い分ける必要がある。なお、2D の場合は Character Controller 2D を使うことができる。

キャラクターの移動には以下のような方法を使うことができる。

- Transform（位置を直接変えるため、衝突・接触判定が発生しないことに注意すること）
  - Translate() 
  - position
- Rigidbody（衝突・接触判定が発生する）
  - AddForce()
  - velocity
- Character Controller（衝突・接触判定が特殊である）
  - Move()
  - SimpleMove()

