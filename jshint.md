http://qiita.com/yuku_t/items/717d636a174ec37ad967

npm install -g jshint

プロジェクトルートに置く
.jshintrc
```json
{
  "strict" : true,  // "use strict" を強制
  "indent" : 2,  // インデントの深さ
  "maxlen" : 80,  // 一行の最大長
  "unused" : true,  // 宣言したきり使っていない変数を検出  

  // グローバル変数へのアクセスの管理
  "undef" : true,  // グローバル変数へのアクセスを禁止
  "browser" : true,  // ブラウザ用のやつは許可
  "dojo" :  true,  // dojo tool kit用のやつは許可
  "devel" : true,  //  consoleやalertを許可
  "debug"    : true,  // debugger を許可
  "globals": {
    "_": false,
    "Backbone": false
  },

  // Relaxing Options - 危険性を認識した上で設定すること
  "eqnull" : true,  // == null を許可
  "expr" : true  // x || (x = 1); とかができるようにする
}
```

vimのプラグインを追加
https://github.com/scrooloose/syntastic

https://coderwall.com/p/-h1h1w/how-to-use-jslint-in-node-js-projects-properly
/*global require, module,  __dirname */