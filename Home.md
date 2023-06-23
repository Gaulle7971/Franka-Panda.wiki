# 【1】环境搭建：
一共3个包，

主要用2个包panda_moveit_config包（在src中直接git就行）和franka_ros-develop包（原来的franka_ros包）；

还有一个moveit_tutorials包，moveit运行的包；

编译环境：在删掉devel和build文件夹，直接src文件夹中catkin build（避免和catkin_make冲突）
# 【2】panda虚拟仿真：
roslaunch panda_moveit_config demo.launch
# 【3】连接到panda实际机械臂

1.连接网线，用浏览器打开franka机械臂官网网站：https：//192.168.5.2/desk/，右上角打开FCI模式；

2.ros端控制：

roslaunch panda_moveit_config franka_control.launch robot_ip:=192.168.5.2 load_gripper:=true;

**可能会报错：1.提示在simple_moveit_controller_manager.launch.xml 文件中缺少arm_id和transmission**
# 【4】写planning的launch文件

1.建立launch文件夹

2.launch文件中node中type“”写的是cmake.list里的名字，不是cpp文件的名字；

3.include +find（moveit_tutorial）+move_group_interface