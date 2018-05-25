### Dockerfileでコピーしたファイルをdocker-compose.ymlのvolumesで上書きすると
Dockerfileでコピーしたファイルを実行する。  
docker-compose.ymlで上書きされるので↑が中断される？

### docker-composeでコンテナ群とイメージ群を削除する
docker-compose.ymlのあるフォルダで`docker-compose down --rmi all`

### docker-compose.ymlで定義された任意のコンテナでコマンドを実行する
`docker-compose exec [コンテナ名] [コマンド]`

### nodeのalpineのシェルは
`/bin/sh`