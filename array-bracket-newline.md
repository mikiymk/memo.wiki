[Home](Home) >
[eslint](eslint) >
array-bracket-newline

配列リテラルで開きかっこの後ろと閉じかっこの前に改行をつけることを要求します。

# オプション

一つのオブジェクトオプションまたは文字列オプションがあります

- `object | string`
  - `"multiline": boolean`
    デフォルト: `true`
    配列の要素内や要素間に改行がある場合に改行します。
  - `"minItems": number | null`
    デフォルト: `null`
    数値を指定した場合、配列の要素数が指定した数値以上の時に改行します。
  - `"always"`: 常に改行します。
  - `"never"`: 常に改行しません。
  - `"consistent"`: それぞれのかっこの組で改行を統一します。

# 正しい例

```javascript
/* eslint array-bracket-newline: "error" */

// 要素内と要素間で改行しない
var foo = [1, 2, 3];

// 要素間で改行する
var foo = [
  1,
  2,
  3,
];

// 要素内で改行する
var foo = [
  `aaa
  bbb`,
];
```

```javascript
/* eslint array-bracket-newline: ["error", { "multiline": false, "minItems": 4 }] */

// 指定より少ない要素数
var foo = [1, 2];

// 指定と同じかより多い要素数
var foo = [
  1, 2, 3, 4,
];
```

```javascript
/* eslint array-bracket-newline: ["error", "always"] */

var foo = [
  1, 2, 3,
];
```

```javascript
/* eslint array-bracket-newline: ["error", "never"] */

var foo = [1, 2, 3];
```

```javascript
/* eslint array-bracket-newline: ["error", "consistent"] */

// 改行しない
var foo = [1, 2, 3];

// 改行する
var foo = [
  1, 2, 3,
];
```

# 間違った例

```javascript
/* eslint array-bracket-newline: "error" */

// 要素内と要素間で改行しない
var foo = [
  1, 2, 3,
];

// 要素間で改行する
var foo = [1,
  2, 3];

// 要素内で改行する
var foo = [`aaa
  bbb`];
```

```javascript
/* eslint array-bracket-newline: ["error", { "multiline": false, "minItems": 4 }] */

// 指定より少ない要素数
var foo = [
  1, 2,
];

// 指定と同じかより多い要素数
var foo = [1, 2, 3, 4];
```

```javascript
/* eslint array-bracket-newline: ["error", "always"] */

var foo = [1, 2, 3];
```

```javascript
/* eslint array-bracket-newline: ["error", "never"] */

var foo = [
  1, 2, 3,
];
```

```javascript
/* eslint array-bracket-newline: ["error", "consistent"] */

// 開きかっこの後で改行しない
var foo = [1, 2, 3,
];

// 開きかっこの後で改行する
var foo = [
  1, 2, 3];
```

# コンフィグ

| extends        | value     |
| -------------- | --------- |
| `"eslint:all"` | `"error"` |

# 参照リンク

- [official document](https://eslint.org/docs/latest/rules/array-bracket-newline)
- [rule source](https://github.com/eslint/eslint/blob/main/lib/rules/array-bracket-newline.js)
- [test source](https://github.com/eslint/eslint/blob/main/tests/lib/rules/array-bracket-newline.js)
