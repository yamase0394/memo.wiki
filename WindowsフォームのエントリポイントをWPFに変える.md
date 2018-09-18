デフォルトのプロジェクトで生成されるもの対応表

|Windowsフォーム|WPF|
|:-:|:-:|
|Program|App|
|Form1|MainWindow|

※WinフォームのエントリポイントはProgram.cs、WPFはApp.xamlとなっている  

App.xamlのプロパティのビルドアクションを`ApplicationDefinition`にする  
プロジェクトのプロパティ->アプリケーションタブ->スタートアップオブジェクトを`<名前空間>.App`にする
これでエントリポイントがAppになる

