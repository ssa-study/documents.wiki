C#は、CやC++と違い、Microsoftから公式なコーディングガイドラインがアナウンスされています。

## コーディングガイドラインを制定する理由
* 表現方法を統一することで、コードを見やすくする
  * 最短時間で理解できるコードを書くべき -> リーダブルコードより
* 不要な差分を出さないようにする
  * 変更履歴を追跡するときに、書式の修正による差分があると邪魔になる
  * ルールを適用することで、変数名や書式にブレがでないようにする

以上です。特に、他人の書いたコードを理解したりデバッグするときに、プログラマが独自のルールでコードを書くと、読み辛くなり作業効率が劣化します。

## ルールの基本ポリシー
* できるだけ標準形式を踏襲する
* ハンガリアン記法は使わない  -> .NETのガイドラインにも明記してります
* 省略形は極力使わない

ここで問題になるのが、Microsoftや.NETのドキュメントが矛盾していることです。
「ハンガリアン記法は使わない」と明記してあるにもかかわらず、「m_」で始まる変数は許容しています。(推奨はしていない)
さらに、2021年5月に、突然private変数は"_"のprefexを付けるという事がガイドラインに追加され、推奨しないはずのハンガリアン記法を推奨してしまっています。
これによりC#コミュニティー内に混乱が発生し議論の渦中であるため、アンダースコアで始まるprivate変数は、それが世界で認められて名実ともに標準になるまでは、採用しないことにします。

ハンガリアン記法を使ってはいけない理由は、古くから多くの書籍で指摘されているのでそちらを参考にしてください。
C++コーディングライドライン, リーダブルコード など

### よく見かけるハンガリアン記法の例

|記法|使われるところ|コメント|
----|----|----
|m_<変数名>|メンバ変数|Unity標準らしいけど、"m"ってMicrosoftの"m" と思う人がいるなど意味不明です。|
|IClassName|インターフェイスクラス名|Javaなど慣習的にインターフェイスのIを付けるが、ClassNameInterfaceと省略せず表記すべき|
|EEnumName|enum名|enum名は変数名として使えないのでEを付ける事があるようですが、EnumNameTypesのように列挙型だとわかる名前にすべき|
|kConstant|定数名|ConstantなのになぜかK? 定数とわかる名前を付けるべき|


### よく見かける省略形
* msg, mes  -> message
* idx -> index
* str -> string

など、できるだけ省略せずにフルスペルで書きましょう

### 許される省略形

省略名が一般名詞として通用するものはOKです

* ID -> Identifier
* NET -> Network

### 文字数節約のTips
省略形を使わないとどうしても名前が長くなります。
ちょっとした工夫で文字数を節約し、読みやすくしましょう。

* リストを複数形で表現
  * ChildList -> Childlen
  * KindList -> Kinds
* Get/SetはつかわずPropertyで
  * GetBody, SetBody  -> Body {get; set;}



## ネーミング原則

* 理解しやすい
* 名が体を表している

これにつきます。ハンガリアン記法の悪い点は、それが記号であり意味を知らなかったり誤解している人にとっては暗号になるためです。
変数名が暗号化されていたら理解しにくいです。



種類	.NET標準	例
クラス・構造体	Pascal形式	class Sample { ...
抽象クラス	Pascal形式	abstract class Sample { ...
インターフェース	I + Pascal形式	interface ISample { ...
列挙型	E + Pascal形式	enum EColor { ...
列挙型のメンバー	Pascal形式	enum EColor { Red, Blue...
定数	Pascal形式 または k_ + Pascal形式	const string k_Message
静的変数	Pascal形式 または s_ + Pascal形式	static int s_Count
メンバー変数	Pascal形式 または m_ + Pascal形式	int m_Count
関数	Pascal形式	void Foo()
プロパティ	Pascal形式	int Count { get; }
デリゲート	非推奨（UniRx推奨）	delegate void Foo(int, int)
イベント	非推奨（UniRx推奨）	event Action Clicked
引数	calem形式	Foo(int count)
名前空間	Pascal形式	namespace UnityEngine { ...








| TH1 | TH2 |
----|---- 
| TD1 | TD3 |
| TD2 | TD4 |
| TD3 | TD4 |
| TD4 | TD4 |
