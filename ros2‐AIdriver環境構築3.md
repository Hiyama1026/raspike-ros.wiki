# SPIKE側の環境構築 (環境構築3)

1. SPIKE向けファームウェアを書き込む
    - [raspike-ros/bin](https://github.com/Hiyama1026/raspike-ros/tree/master/bin)のREADME.mdに従う

1. SPIKEとRaspberry Piをシリアルで接続する
    - シリアル通信用のケーブルはSPIKEのポートFに接続する
    - 下記の表に従ってデバイスを接続する
        - RasPikeの超音波センサーの接続ポートとシリアル通信のポートを入れ替えている

            |接続デバイス|ポート|
            |---|---|
            |アームモータ|A|
            |右モータ|B|
            |左モータ|E|
            |カラーセンサー|C|
            |serial通信|**F**|
            |超音波センサー|**D**|

1. (補足) デバイスの接続ポートを変更する事も可能
    - 環境構築手順5の「[hubに接続するデバイスを変更したい場合](https://github.com/Hiyama1026/raspike-ros/wiki/%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%895)」を参考にする
