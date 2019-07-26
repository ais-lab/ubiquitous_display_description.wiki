Welcome to the ubiquitous_display_description wiki!

#### このパッケージはUDのurdfモデルのためのパッケージです

![demo](https://github.com/ais-lab/ubiquitous_display_description/wiki/images/ud_rviz.gif)

推奨環境
---
- **ubuntu16.04 + ROS kinetic**
- **ubuntu18.04 + ROS melodic**

インストール方法
---
#### 1. ubuntu16.04 + ROS kinetic
    cd {your_ws}/src
    git clone https://github.com/ais-lab/ubiquitous_display_description.git
    cd ~/{your_ws}
    catkin_make

#### 2. ubuntu18.04 + ROS melodic
    cd {your_ws}/src
    git clone https://github.com/ais-lab/ubiquitous_display_description.git
    cd ubiquitous_display_description
    git checkout develop-melodic
    cd ~/{your_ws}
    catkin_make

実行方法
---

##### _実機のためのURDFモデル_
    roslaunch ubiquitous_display_description ubiquitous_display_description.launch gui:=true
##### _GAZEBOのためのURDFモデル_
    roslaunch ubiquitous_display_description ubiquitous_display_for_gazebo_description.launch gui:=true
