# Python 3.11以降の型ヒント拡張（参考）

```{note}
このページは[型ヒント](type_hinting.md)の続編であり、**本講義の範囲外の参考資料**です。本講義ではclassをまだ扱っていませんが、ここで紹介する機能の一部はclassや``TypedDict``についての知識を前提とします。今読んで分からない部分があっても気にせず読み進めて（あるいは読み飛ばして）構いません。classを学んだ後に読み返すとよいでしょう。
```

型ヒントの書式はPython 3.11以降も毎年のように拡張されています。ここではバージョンごとに代表的な変更点だけを簡単に紹介します。詳細は各PEP（Python Enhancement Proposal）のリンク先を参照してください。

---
## Python 3.11
- [PEP 673 – Self Type](https://peps.python.org/pep-0673/): メソッドの戻り値が「自分自身のクラスのインスタンス」であることを示す``Self``型が追加されました。
- [PEP 655 – Marking individual TypedDict items as required or potentially-missing](https://peps.python.org/pep-0655/): ``TypedDict``の個々のキーに対して``Required`` / ``NotRequired``を指定できるようになりました。
- [PEP 646 – Variadic Generics](https://peps.python.org/pep-0646/): 任意個数の型をまとめて表せる``TypeVarTuple``が追加されました。
- [PEP 675 – Arbitrary Literal String Type](https://peps.python.org/pep-0675/): 任意のリテラル文字列であることを示す``LiteralString``が追加されました。
- [PEP 681 – Data Class Transforms](https://peps.python.org/pep-0681/): dataclass風のクラスを作るデコレータに型チェッカー向けの情報を付与する``dataclass_transform``が追加されました。

---
## Python 3.12
- [PEP 695 – Type Parameter Syntax](https://peps.python.org/pep-0695/): ``type``文による型エイリアスの新構文、およびジェネリックな関数・クラスを宣言するための``[T]``構文が追加されました。例えば型エイリアスは``from typing import TypeAlias``を使わずに次のように書けます。
  ```python
  # Python 3.12以降
  type Vector = list[float]

  def first[T](l: list[T]) -> T:
      return l[0]
  ```
- [PEP 698 – Override Decorator for Static Typing](https://peps.python.org/pep-0698/): 親クラスのメソッドをオーバーライドしていることを示す``@override``デコレータが追加されました。
- [PEP 692 – Using TypedDict for more precise \*\*kwargs typing](https://peps.python.org/pep-0692/): ``**kwargs``の型をより精密に表すために``TypedDict``を使えるようになりました。

---
## Python 3.13
- [PEP 696 – Type Defaults for TypeVarLike](https://peps.python.org/pep-0696/): ``TypeVar``・``ParamSpec``・``TypeVarTuple``にデフォルト値を指定できるようになりました。
- [PEP 705 – TypedDict: Read-only items](https://peps.python.org/pep-0705/): ``TypedDict``のキーを読み取り専用として指定する``ReadOnly``が追加されました。
- [PEP 702 – Marking deprecations using the type system](https://peps.python.org/pep-0702/): 非推奨であることを示す``warnings.deprecated()``デコレータが追加されました。

---
## Python 3.14
- [PEP 649 – Deferred Evaluation Of Annotations](https://peps.python.org/pep-0649/) / [PEP 749](https://peps.python.org/pep-0749/): 型ヒント（アノテーション）が即時評価されず、必要になったときに遅延評価されるようになりました。これまで前方参照（まだ定義されていないクラス名などを型ヒントに書くこと）のために``"ClassName"``のように文字列で書く必要があった箇所が、文字列なしで書けるようになります。
- 上記の遅延評価されたアノテーションを実行時に調べるための``annotationlib``モジュールが追加されました。

---
## Python 3.15
- [PEP 728 – TypedDict with Typed Extra Items](https://peps.python.org/pep-0728/): ``TypedDict``に``closed``・``extra_items``を指定して、本体に書かれていないキー（追加キー）の扱いを制御できるようになりました。
- [PEP 747 – Annotating Type Forms](https://peps.python.org/pep-0747/): ``int``や``list[int]``のような「型そのもの」を表す値に型ヒントを付けるための``TypeForm``が追加されました。
- [PEP 800 – Disjoint type bases](https://peps.python.org/pep-0800/): 組み込み型やC拡張の実行時の振る舞いと型チェッカーの判定を一致させるための``@disjoint_base``デコレータが追加されました。

```{tip}
今後のバージョンでも型ヒントの拡張は続きます。最新の変更は[Python公式ドキュメントのWhat's New](https://docs.python.org/3/whatsnew/)から該当バージョンのページを参照してください。
```
