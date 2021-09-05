
# コーディングガイドラインを制定する理由

* 表現方法を統一することで、コードを見やすくする
  * 最短時間で理解できるコードを書くべき -> リーダブルコードより
* 不要な差分を出さないようにする
  * 変更履歴を追跡するときに、書式の修正による差分があると邪魔になる
  * ルールを適用することで、変数名や書式にブレがでないようにする

以上です。特に、他人の書いたコードを理解したりデバッグするときに、プログラマが独自のルールでコードを書くと、読み辛くなり作業効率が劣化します。

---
# テキスト形式

* TABは空白4文字、HTABは使用禁止
* 文字コードは、BOM付UTF-8 (残念ながらBOM無いとVisualStudioが誤動作の可能性があります)
* 改行コードはLFを推奨

---
# コードフォーマット

C#標準に準拠します。VisualStudio標準の整形機能でOKですが、Switch文のcase内の{}のインデントのみ、無しで運用します。(あまりに右に寄ってしまうため)

```
namespace FooBar
{   // {の位置は、C#標準のBSD/オールマンスタイル
    public class SomeClass : SomeClassBase
    {
        public int Apples = 0;
        private int totalCount = 0;
        public void BuyApple(int amount)
        {
            switch(amount)
            {
                case 0: // caseはインデントする
                {   // case内の{}はインデントしない
                    Debug.Log("Error");
                    break; // case内の{}を使う場合はbreakは{}の中に書く
                }
                case int a when a > 10:
                    Debug.Log("too much apples");
                    break;
                default:
                    this.Apples += amount;
                    break; 
            }
　　　　　　 if (amount == 0)
            {   // {}の中身が1行でも{}を省略しない
                throw new InvalidArgmentException("amount must be not zero.");
            }
            else
            {
            }
        }
    } // class
} // namespace
```


---
# ルールの基本ポリシー
* できるだけ標準形式を踏襲する -> C#は、CやC++と違い、Microsoftから公式なコーディングガイドラインがアナウンスされています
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
|m_LikeThis|メンバ変数|Unity標準らしいけど、"m"ってMicrosoftの"m" と思う人がいるなど意味不明です|
|_likeThis|private変数|なぜかMicrosoft推奨にされてしまったが、ハンガリアンを禁止する.NETの規定と矛盾するため、弊社では採用しない|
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


---
# ネーミング原則

* 理解しやすい
* 名が体を表している

これにつきます。ハンガリアン記法は、C言語など型の概念のない言語の時に型の情報を補填するために使用したもので、型に強い縛りのあるC++やC#では不要のものです。
また、関数の引数とメンバ変数の名前の衝突の問題を指摘する人もいますが、用途の異なる変数に同じ名前を付けるのは、そもそも「名が体を表す」に反しています。
したがって、正しいネーミングを行えば、名前のバッティング問題は回避できます。


|種類|書式|例|コメント|
----|----|----|----
|クラス・構造体|Pascal形式|class Sample { ...||
|抽象クラス|Pascal形式|abstract class SampleBase { ...|名前にBase,Abstract等を含めるとよい|
|インターフェース|Pascal形式|interface SampleInterface { ...|IHogeといったIのプリフェックスは付けない。末尾にInterfaceを付ける|
|列挙型|Pascal形式|enum ColorTypes { ...|Typesなど列挙型を示す単語を名前に含ませる|
|列挙型のメンバー|Pascal形式|enum ColorTypes { Red, Blue...|型名を接頭語に付けない|
|定数|Pascal形式|const string ConstantMessage||
|静的変数|Pascal形式|static int GlobalCount||
|公開メンバー変数|Pascal形式|public int Count; ... { this.Count = 0; ...||
|非公開メンバー変数|camel形式|private int count; ... { this.count = 0; ...|他の言語の慣習からcamel形式にする|
|公開関数|Pascal形式|public void Foo()|.NETの制約で、公開関数は大文字小文字を区別しないでも衝突しないようにする|
|非公開関数|camel形式|private void foo()|他の言語の慣習からcamel形式にする|
|プロパティ|Pascal形式|int Count { get; }||
|エイリアス|Pascal形式|int Count => this.count;||
|引数|camel形式|Foo(int likeThis)||
|名前空間|Pascal形式|namespace LikeThis { ...|
|プリプロセッサ|大文字|LIKE_THIS|慣習的な理由で_区切りの大文字にする|


## メンバ変数にはthisを付ける

C#では多く採用されているルールで、賛成派と反対派がいますが、弊社ではthisをつける方式を採用します。
これは、メンバ変数と引数やローカル変数とのバッティングを防ぐためではなく、thisは省略可能なだけで本来はその変数の所有者を明記するべきという考えと、インテリセンスが働いてコーディングの効率が向上するためです。

## 関数の引数とメンバ変数、ローカル変数には同じ名前を使わない

言語仕様的には許可されていますが、コードが読みづらくなるうえに事故の原因なるため、同じ名前は極力使わないようにしましょう。

悪い例
```
private int count; // 何のカウントか意味不明
void BuyApple(int count) // 個数を表現するにはcountよりもamountが適切な単語
{
    this.count += count; // 自己代入のように見えて理解しづらい
```

修正例
```
private int totalBoughtApples = 0;  // 買ったリンゴの数という意味
private int BuyApple(int amount)  // amount 決まった個数, countは数えるものにつかう
{
    this.totalBoughtApples += amount; // 何をしたいのか見ただけで理解できるコード
```







