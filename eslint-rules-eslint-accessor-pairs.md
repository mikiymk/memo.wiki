[Home](Home) >
[eslint rules](eslint-rules) >
[eslint](eslint-rules-eslint) >
accessor-pairs

オブジェクトリテラル、プロパティ記述子、クラス宣言、クラス式で一つの識別子にセッターとゲッターをどちらも定義することを要求します。

# オプション

- `object`
  - `"setWithoutGet": boolean`
    デフォルト: `true`
    ゲッターのないセッターを禁止します。
  - `"getWithoutSet": boolean`
    デフォルト: `false`
    セッターのないゲッターを禁止します。
  - `"enforceForClassMembers": boolean`
    デフォルト: `true`
    クラス宣言、クラス式にこのルールを適用します。

# 正しい例

```javascript
/* eslint accessor-pairs: "error" */

// セッターとゲッターのあるオブジェクトリテラル
var foo = {
  set value(newValue) { this._value = newValue; },
  get value() { return this._value; },
};

// ゲッターだけがあるオブジェクトリテラル
var foo = {
  get value() { return 42; },
};

// セッターとゲッターのあるアクセサー記述子
Object.defineProperty(obj, "value", {
  set(value) { console.log(value); },
  get() { return 42; },
});

// ゲッターだけがあるクラス宣言
class FooClass {
  get value() { return 42; }
}

// セッターとゲッターのあるクラス式
var FooClass = class {
  set value(newValue) { this._value = newValue; }
  get value() { return this._value; }
}

```

# 間違った例

```javascript
/* eslint accessor-pairs: "error" */

// Write sample code here
```

# コンフィグ

| extends      | value   |
| ------------ | ------- |
| `"eslint:all"` | `"error"` |

# 参照リンク

- [official document](https://eslint.org/docs/latest/rules/accessor-pairs)
- [rule source](https://github.com/eslint/eslint/blob/main/lib/rules/accessor-pairs.js)
- [test source](https://github.com/eslint/eslint/blob/main/tests/lib/rules/accessor-pairs.js)
