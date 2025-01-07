# ROS 2プログラムの開発と実行
- AまたはBのどちらかを実施する

<br>

### A：アプリ開発用APIを使用して開発を行う方法
1. パッケージをROS 2用ワークスペースにコピー(実施済みの場合はスキップ)
    ```bash
    cp -r ~/raspike-ros/ros2_raspike_rt ~/ros2_ws
    cp -r ~/raspike-ros/raspike_uros_msg ~/ros2_ws
    ```
1. ros2_raspike_rt/ros2_raspike_rt/app_node.pyに処理を記述
    - `app_timer()`はデフォルトでは10ms周期で呼び出される
    - [APIリファレンス](https://github.com/Hiyama1026/raspike-ros/blob/master/ros2_raspike_rt/API_REFERENCE.md)
1. Raspberry Piのターミナルでmicro-ROSエージェントを実行する
    ```bash
    ros2 run micro_ros_agent micro_ros_agent serial --dev [device]
    ```
1. SPIKEの電源を入れる
    - 必ず，「エージェントの実行」→「SPIKEの起動」の順番である必要がある
    - Hubのディスプレイに「ET」の文字が表示されたら，エージェントとの接続が完了している
1. ROS 2アプリを開発しているPCのターミナルで下記のコマンドを入力し，アプリを実行する
    - Raspberry Piの場合は，エージェント用とは別にターミナルを立ち上げる
    ```bash
    cd ~/ros2_ws
    colcon build            # アプリのビルド
    . install/setup.bash    # セットアップ
    ros2 run ros2_raspike_rt app_node   # ROS 2アプリの実行
    ```
1. ROS 2のプログラムを変更したら，その度に下記のコマンドを実行する必要がある
    ```bash
    cd ~/ros2_ws
    colcon build
    . install/setup.bash
    ```

<Br>

### B：ROS 2プログラミングによりアプリケーションを開発する方法
- 一般的なROS 2のアプリ開発の方法で開発を行う
    - サンプル：[raspike-ros/sample-pkgs](https://github.com/Hiyama1026/raspike-ros/tree/master/sample-pkgs)

1. ROS 2ワークスペースのsrcディレクトリ内にROS 2パッケージを作成する
    ```bash
    cd ~/ros2_ws/src
    # Pythonパッケージを作成する場合
    ros2 pkg create --build-type ament_python [pkg_name] --dependencies rclpy
    # C++パッケージを作成する場合
    ros2 pkg create --build-type ament_cmake [pkg_name]
    ```
1. ROS 2アプリを開発する
    - ROS2プログラミングのガイド[ROS2_GUIDE.md](https://github.com/Hiyama1026/raspike-ros/blob/master/ROS2_GUIDE.md)に従いアプリを開発する
    - 参考：[raspike-ros/sample-pkgs](https://github.com/Hiyama1026/raspike-ros/tree/master/sample-pkgs)

1. 開発したROS 2パッケージをビルドする
     ```bash
    cd ~/ros2_ws
    colcon build
    . install/setup.bash
    ```
1. Raspberry Pi上でuROSエージェントを実行し，SPIKEの電源を入れる
1. アプリを実行する
    ```bash
    cd ~/ros2_ws
    ros2 run [pkg_name] [node_name]
    ```