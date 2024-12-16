# Raspberry Pi用OSのインストールとROS 2のインストール
- AまたはBのどちらかを実施する
    - A: [Ubuntu22.04LTSを使用する場合](https://github.com/Hiyama1026/raspike-ros/wiki/RasPike%E2%80%90ROS%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%891#aubuntu2204lts%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E5%A0%B4%E5%90%88)
    - B: [Raspberry Pi OSを使用する場合](https://github.com/Hiyama1026/raspike-ros/wiki/RasPike%E2%80%90ROS%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%891#braspberry-pi-os%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E5%A0%B4%E5%90%88)

## A：Ubuntu22.04LTSを使用する場合
1. Ubuntu22.04のイメージファイルを入手し，[RaspberryPI OS Imager](https://www.raspberrypi.com/software/)等を使用してSDカードに焼く
    - イメージ入手先例：下記サイトのPreinstalled desktop image
        - https://ftp.jaist.ac.jp/pub/Linux/ubuntu-cdimage/ubuntu/releases/22.04/release/
        - ダウンロード後，xzファイルを解凍して使用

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

1. ROS 2のインストール (2024/12/16修正)
    - [公式サイト](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html)を参考にした手順
    - アップデート
        ```bash
        sudo apt update
        sudo apt -y upgrade 
        ```

    - ロケールを設定
        ```
        locale  # check for UTF-8

        sudo apt update && sudo apt install locales
        sudo locale-gen en_US en_US.UTF-8
        sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
        export LANG=en_US.UTF-8

        locale  # verify settings
        ```

    - ROS 2パッケージのインストール
        ```
        sudo apt install software-properties-common
        sudo add-apt-repository universe
        ```

    - GPGキーの設定
        ```
        sudo apt update && sudo apt install curl -y
        sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
        ```

    - リポジトリをソースリストに追加
        ```
        echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
        ```

    - aptのアップデート (upgradeも必須)
        ```
        sudo apt update
        sudo apt -y upgrade
        ```

    - ツールのインストール
        ```
        sudo apt install ros-humble-desktop
        ```
        ```
        sudo apt install ros-humble-ros-base
        ```
        ```
        sudo apt install ros-dev-tools
        ```

    - セットアップの実行（起動時毎に必要なためbashの設定ファイルに記載しておくと良い）
        ```
        # Replace ".bash" with your shell if you're not using bash
        # Possible values are: setup.bash, setup.sh, setup.zsh
        source /opt/ros/humble/setup.bash
        ```

    - テストの実行
        ```
        ros2 run demo_nodes_cpp talker
        ```
        - 下記のように表示されれば成功
            ```
            [INFO] [1700732992.424835597] [talker]: Publishing: 'Hello World: 1'
            [INFO] [1700732993.424739244] [talker]: Publishing: 'Hello World: 2'
            [INFO] [1700732994.424762644] [talker]: Publishing: 'Hello World: 3'
            [INFO] [1700732995.424767342] [talker]: Publishing: 'Hello World: 4'
            ...
            ```

    - ROS 2用のワークスペースを作成する
        ```bash
        mkdir ros2_ws
        cd ros2_ws
        mkdir src
        ```

    - ROS 2パッケージをワークスペースに置く
        - `ros2_ws/src`に以下のファイルを置く
            - raspike_uros_msg
            - ros2_raspike_rt (ROS2 APIを直接扱って開発を行う場合は不要)
            - [linetrace_sample](https://github.com/Hiyama1026/raspike-ros/tree/master/sample/linetrace_sample)（サンプルのためどちらでも良い）

    - ROS 2パッケージをビルドする
        ```bash
        colcon build
        . install/setup.bash
        ```
1. **Cパッケージのビルド時にエラーになる場合の解決方法**
    - Cパッケージ(raspike_uros_msg)のビルドでエラーになる事がある
    - その場合は`/opt/ros/humble/opt`にある`libcurl_vendor`フォルダを削除する
        ```bash
        cd /opt/ros/humble/opt
        sudo rm -rf libcurl_vendor
        cd ~/ros2_ws
        colcon build
        ```

## B：Raspberry Pi OSを使用する場合
1. Raspberry Pi OS (**64bit**)をインストール
    - [インストラー](https://www.raspberrypi.com/software/)をインストール
    - インストラーでRaspberry Pi OS(64bit)のイメージをSDに作成
        - ROSを動かすために**64bit版**を使用する
        - **2023-05-03リリース版**を使用する事を推奨（動作確認済み）
            - [ここ](https://downloads.raspberrypi.com/raspios_arm64/images/?_gl=1*jkvy7z*_ga*MTk3MzQ4Nzc0Ny4xNzEyMjk0Njcx*_ga_22FD70LWDS*MTcxMjgyMDI0My4zLjEuMTcxMjgyMjM3OC4wLjAuMA..)の2023-05-03-raspios-bullseye-arm64.img.xzなど


1. GPIOの接続を有効にする
    - これは下記ETロボコンの環境構築方法と同様に32番，33番ピンを使用する方法である
        - https://github.com/ETrobocon/RasPike/wiki/connect_raspi_spike
    - 下記のコマンドで設定ファイルを開く
        ```bash
        sudo nano /boot/config.txt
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

    - シリアル通信のケーブルをRaspberry Piに接続する
        - 参考：[RasPike](https://github.com/ETrobocon/RasPike/wiki/connect_raspi_spike)

1. ROS 2のインストール
    - アップデート
        ```bash
        sudo apt update
        sudo apt -y upgrade 
        ```

    - ROS 2パッケージをインストールする
        ```bash
        wget https://s3.ap-northeast-1.wasabisys.com/download-raw/dpkg/ros2-desktop/debian/bullseye/ros-humble-desktop-0.3.1_arm64.deb
        sudo apt install -y ./ros-humble-desktop-0.3.1_arm64.deb
        source /opt/ros/humble/setup.bash
        ```

    - ビルドツールのインストール
        ```bash
        sudo pip install vcstool colcon-common-extensions
        ```

    - ROS環境の自動読み込み設定
        ```bash
        echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
        source ~/.bashrc
        ```

    - 動作確認
        ```bash
        ros2 launch demo_nodes_cpp talker_listener.launch.py
        ```
        - 下記のように出力されれば成功
        ```
        [INFO] [launch]: All log files can be found below /home/hiyama/.ros/log/2023-07-04-14-52-42-067659-raspi-1582
        [INFO] [launch]: Default logging verbosity is set to INFO
        [INFO] [talker-1]: process started with pid [1583]
        [INFO] [listener-2]: process started with pid [1585]
        [talker-1] [INFO] [1688449964.564641073] [talker]: Publishing: 'Hello World: 1'
        [listener-2] [INFO] [1688449964.565626925] [listener]: I heard: [Hello World: 1]
        [talker-1] [INFO] [1688449965.564647258] [talker]: Publishing: 'Hello World: 2'
        [listener-2] [INFO] [1688449965.565234628] [listener]: I heard: [Hello World: 2]
        ...
        ```
    - ROS 2用のワークスペースを作成する
        ```bash
        mkdir ros2_ws
        cd ros2_ws
        mkdir src
        ```

    - ROS 2パッケージをワークスペースに置く
        - `ros2_ws/src`に以下のファイルを置く
            - raspike_uros_msg
            - ros2_raspike_rt (ROS2 APIを直接扱って開発を行う場合は不要)
            - [linetrace_sample](https://github.com/Hiyama1026/raspike-ros/tree/master/sample/linetrace_sample)（サンプルのためどちらでも良い）

    - ROS 2パッケージをビルドする
        ```bash
        colcon build
        . install/setup.bash
        ```
1. **Cパッケージのビルド時にエラーになる場合の解決方法**
    - Cパッケージ(raspike_uros_msg)のビルドでエラーになる事がある
    - その場合は`/opt/ros/humble/opt`にある`libcurl_vendor`フォルダを削除する
        ```bash
        cd /opt/ros/humble/opt
        sudo rm -rf libcurl_vendor
        cd ~/ros2_ws
        colcon build
        ```