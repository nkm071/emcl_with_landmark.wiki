Ubuntu20.04上にROS Noeticのセットアップをした環境を対象にemcl_with_landmarkの環境構築について説明します．
## 環境構築
下記のコマンドを実行してください．
* git cloneからsourceまで
```
$ cd 
$ mkdir orne_ws
$ mkdir src
$ git clone -b refactor/noetic-devel git@github.com:open-rdc/orne_navigation.git
$ git clone -b detect_landmark git@github.com:open-rdc/yolov5_pytorch_ros.git
$ git clone git@github.com:open-rdc/theta_simple_stitching.git
$ git clone git@github.com:Tsumoridesu/emcl_with_landmark.git
$ catkin build
$ source ~/.bashrc
```

* Pythonスクリプトに権限を与える
```
$ cd theta_simple_stitching/script
$ chmod +x simple_stiching.py
```

* ypspurとrobot-localizationのインストール
```
$ sudo apt install ros-noetic-ypspur
$ sudo apt install ros-noetic-robot-localization
```

