■総論
□仮想DOM
　DOM:Document Object Model
 直接DOMを操作するor仮想DOM

□パッケージマネージャー
　1ファイルで開発→複数ファイル→パッケージマネージャー
　・NPM
　・package.json
　・package-lick.json
　・node-modules

□ES2015
 ECMAScript:
 欧州電子計算機工業会：European Computer Manufactureers Association

□モジュールバンドラー
　本番環境で実行するときに複数のファイルを一つにまとめて、
　読み込み処理を減らすための手法

□トランスパイラ
　新しい記法を古い記法に変換する
　どのブラウザでも

□SPA
 Single Page Application


□const,let
・const:変数は上書き不可能、オブジェクトのプロパティは変更可能
・let:上書き可能、再定義不可能

□テンプレ―ト文字列
文字列内に変数の値をいれる時
＄｛｝

□アロー関数
const 関数名　＝　（変数）　＝＞｛ return 変数｝

□分割代入
const [a, b] = 配列
const {a, b} = オブジェクト
でa,bをキーにしてバリューを取り出せるようになる

□デフォルト値、引数など
const sayHello = (name = "デフォルト値")

□スプレッド構文
・配列の展開
　...配列
・まとめる
　const arr2 =[1, 2, 3, 4, 5];
　const [a, b, ...arr3] = arr2;
・配列のコピー、結合
 参照の問題で、こちらの方が良い







