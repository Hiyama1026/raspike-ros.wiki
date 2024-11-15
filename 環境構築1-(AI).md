# OSのインストールとROS 2のインストール

1. [RaspberryPI OS Imager](https://www.raspberrypi.com/software/)等を使用して，Ubuntu Desktop 22.04 LTS (64bit)をSDカードに焼く
    - イメージ入手先例：下記サイトのPreinstalled desktop image
        - https://ftp.jaist.ac.jp/pub/Linux/ubuntu-cdimage/ubuntu/releases/22.04/release/
        - ダウンロード後，xzファイルを解凍して使用
    - RaspberryPI OS ImagerのOS選択画面から選択できるUbuntuイメージでも可

1. - [ROS 2公式サイト](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html)，もしくは付録の「[Ubuntu PCにROS 2 Humbleをインストールする方法](https://github.com/Hiyama1026/raspike-ros/wiki/%E4%BB%98%E9%8C%B2%EF%BC%9AUbuntu-PC%E3%81%ABROS-2-Humble%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95)」に従い，ROS 2 Humbleをインストール

1. GPIOの接続を有効にする
    - これは下記ETロボコンの環境構築方法と同様に32番，33番ピンを使用する方法である
        - https://github.com/ETrobocon/RasPike/wiki/connect_raspi_spike
    - 下記のコマンドで設定ファイルを開く
        ```bash
        sudo nano /boot/firmware/config.txt
        ```

    - config.txtの最後に下記を追加
        ```bash
        enable_uart=6
        dtoverlay=uart5
        ```
        
    - リブートする
        ```bash
        sudo reboot
        ```