# Hubに接続するデバイスを変更したい場合（オプション）
- Hubに接続するデバイスを変更したい（ロボットを自作したい）場合はmicro-ROSファームウェアを自前で作成し，ビルドする必要がある
    - 例）距離センサを取り外したい，モータをポートDに接続したい，etc...
- micro-ROSファームウェアの作成方法には以下の2通りが存在する

<Br>

1. micro-ROSファームウェアの自動生成ツールを使用する
    - 設定ファイルに，各ポートに接続するデバイスを記述するとmicro-ROSファームウェアを自動生成
    - ツール：[https://github.com/Hiyama1026/uros_spike-rt_gen](https://github.com/Hiyama1026/uros_spike-rt_gen)
1. micro-ROSファームウェアを自分で作成してビルドする
    - 付録の「[micro-ROSファームウェアを自前ビルドする方法](#付録1micro-rosファームウェアを自前ビルドする方法)」に従う
        - [micro-ROS_ASP3](https://github.com/exshonda/micro-ROS_ASP3)を使用する