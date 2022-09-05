[Home](Home) >
[eslint rules](eslint-rules) >
[eslint](eslint-rules-eslint) >
accessor-pairs

ゲッター関数とセッター関数が対になるように強制する

# オプション

- `object`
  - `"setWithoutGet": boolean`
    デフォルト: `true`
    ゲッター関数のないセッター関数を禁止する
  - `"getWithoutSet": boolean`
    デフォルト: `false`
    セッター関数のないゲッター関数を禁止する
  - `"enforceForClassMembers": boolean`
    デフォルト: `true`
    クラス宣言を検証する

# 正しい例

```javascript
/* eslint accessor-pairs: "error" */

// Write sample code here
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
