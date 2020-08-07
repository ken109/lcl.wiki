# lclコマンドの使い方

* lcl
  * base
    * start
    * stop
  * start
    * wp
    * la
    * dj
  * stop

## ベースコンテナ起動
```
lcl base start
```
DNSサーバー、プロキシサーバー、MySQL、Redisのコンテナが一気に立ち上がります。

## ベースコンテナ終了
```
lcl base stop
```
DNSサーバー、プロキシサーバー、MySQL、Redisのコンテナを終了します。