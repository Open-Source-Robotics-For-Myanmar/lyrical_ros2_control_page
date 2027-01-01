:github_url: https://github.com/ros-controls/gz_ros2_control/blob/{REPOS_FILE_BRANCH}/doc/index.rst

.. _gz_ros2_control:

=====================
gz_ros2_control
=====================

ဤသည်မှာ *ros2_control* controller architecture ကို `Gazebo <https://gazebosim.org/home>`__ simulator နှင့် ပေါင်းစည်းရန် ရည်ရွယ်သော ROS 2 ပက်ကေ့ဂျ် ဖြစ်သည်။

ဤပက်ကေ့ဂျ်သည် *ros2_control* controller manager ကို ဖန်တီးပြီး Gazebo မော်ဒယ်နှင့် ချိတ်ဆက်သော Gazebo-Sim system plugin ပေးသည်။

ထည့်သွင်းခြင်း
============

Binary ပက်ကေ့ဂျ်များ
---------------
``gz_ros2_control`` ကို Ubuntu ပေါ်တွင် ROS 2 {DISTRO} အတွက် ထုတ်ဝေထားသည်။ အသုံးပြုရန် အောက်ပါ command ကို run ရန် ``ros-{DISTRO}-gz-ros2-control`` ပက်ကေ့ဂျ်ကို ထည့်သွင်းရမည်:

.. code-block:: shell

  sudo apt install ros-{DISTRO}-gz-ros2-control ros-{DISTRO}-gz-ros2-control-demos

Source မှ တည်ဆောက်ခြင်း
--------------------
လက်ရှိမထွက်သေးသော နောက်ဆုံးအင်္ဂါရပ်များကို အသုံးပြုရန် သို့မဟုတ် မူလမဟုတ်သော Gazebo ပေါင်းစပ်မှုကို အသုံးပြုရန် (လက်ရှိအထောက်အပံ့ပေါင်းစပ်မှုများအတွက် `README <https://github.com/ros-controls/gz_ros2_control/tree/humble?tab=readme-ov-file#compatibility-matrix>`__ ရှိ compatibility matrix ကို ကြည့်) ပက်ကေ့ဂျ်ကို source မှ တည်ဆောက်ရမည်။

``gz_ros2_control`` က Gazebo Vendor ပက်ကေ့ဂျ် `gz_plugin_vendor <https://github.com/gazebo-release/gz_plugin_vendor>`__ နှင့် `gz_sim_vendor <https://github.com/gazebo-release/gz_sim_vendor>`__ က ပေးသော Gazebo ဗားရှင်းကို မူတည်သည်။
လက်ရှိ ROS 2 Jazzy နှင့် Rolling အတွက် Gazebo ဗားရှင်းသည် Harmonic ဖြစ်သည်။

``gz_ros2_control`` ကို source မှ compile လုပ်ရန် workspace ဖန်တီးပြီး repository の branch မှန်ကို clone လုပ်ကာ compile လုပ်ပါ:

.. code-block:: shell

  mkdir -p ~/gz_ros2_control_ws/src
  cd ~/gz_ros2_control_ws/src
  git clone https://github.com/ros-controls/gz_ros2_control -b $ROS_DISTRO
  rosdep install -r --from-paths . --ignore-src --rosdistro $ROS_DISTRO -y
  cd ~/gz_ros2_control_ws
  colcon build

Docker အသုံးပြုခြင်း
---------------------------------
docker image ကို တည်ဆောက်ပါ

.. code-block:: shell

  cd Dockerfile
  docker build -t gz_ros2_control .

ပြီးနောက် demo ကို လုပ်ဆောင်ပါ

1. Docker အသုံးပြုခြင်း

  သင့်တော်စွာ configuration ပြုပါက Docker က demo ကို GUI မပါဘဲ လုပ်ဆောင်နိုင်သည်။ အောက်ပါ command က demo ကို GUI မပါဘဲ လုပ်ဆောင်သည်:

  .. code-block:: shell

    docker run -it --rm --name gz_ros2_control_demo --net host gz_ros2_control ros2 launch gz_ros2_control_demos cart_example_position.launch.py gui:=false

  ထို့နောက် သင့် local စက်တွင် Gazebo client ကို လုပ်ဆောင်နိုင်သည်:

  .. code-block:: shell

    gz sim -g


2. Rocker အသုံးပြုခြင်း

  Demo ကို GUI ဖြင့် လုပ်ဆောင်ရန် NVIDIA support ကဲ့သို့ customized local support ပါသော docker image
  များကို လုပ်ဆောင်နိုင်သည့် `rocker <https://github.com/osrf/rocker/>`__ tool ကို အသုံးပြုမည်။
  Rocker က mounting file permission ပိုမိုရှင်းလင်းစေရန် user id အလိုက် ဖိုင်များကိုလည်း အထောက်အပံ့ပြုသည်။
  ဤtool ကို အောက်ပါ `instructions <https://github.com/osrf/rocker/#installation>`__ ဖြင့် ထည့်သွင်းနိုင်သည်။ (လိုအပ်သော `prerequisites <https://github.com/osrf/rocker/#prerequisites>`__ အားလုံး ပြည့်မီကြောင်း သေချာပါ)။

  အောက်ပါ command က Gazebo ကို စတင်မည်:

  .. code-block:: xml

    rocker --x11 --nvidia --name gz_ros2_control_demo gz_ros2_control:latest

  အောက်ပါ command များက cart ကို rail ပေါ်တွင် ရွှေ့နိုင်စေသည်:

  .. code-block:: xml

    docker exec -it gz_ros2_control_demo bash
    source /home/ros2_ws/install/setup.bash
    ros2 run gz_ros2_control_demos example_position


URDF သို့မဟုတ် SDF ထဲသို့ ros2_control tag ထည့်ခြင်း
==========================================

ရိုးရှင်းသော setup
-----------------------------------------------------------

သင့် robot အတွက် *ros2_control* အသုံးပြုရန် URDF သို့မဟုတ် SDF ထဲတွင် ထပ်မံ element အချို့ ထည့်ရမည်။
robot interface များကို အသုံးပြု၊ ထိန်းချုပ်ရန် ``<ros2_control>`` tag ကို ထည့်သင့်သည်။
ထည့်ရမည်မှာ:

* robot အတွက် သီးခြား ``<plugin>``
* command နှင့် state များပါသော robot controller များကို ဖော်ပြသည့် ``<joint>`` tag

.. code-block:: xml

  <ros2_control name="GazeboSimSystem" type="system">
    <hardware>
      <plugin>gz_ros2_control/GazeboSimSystem</plugin>
    </hardware>
    <joint name="slider_to_cart">
      <command_interface name="effort">
        <param name="min">-1000</param>
        <param name="max">1000</param>
      </command_interface>
      <state_interface name="position">
        <param name="initial_value">1.0</param>
      </state_interface>
      <state_interface name="velocity"/>
      <state_interface name="effort"/>
    </joint>
  </ros2_control>

simulation တွင် mimic joint အသုံးပြုခြင်း
-----------------------------------------------------------

*gz_ros2_control* တွင် ``mimic`` joint အသုံးပြုရန် URDF သို့မဟုတ် SDF 内တွင် ၎င်း၏ parameter များကို သတ်မှတ်ရမည်။
ဆိုလိုသည်မှာ mimicked joint သို့ ``<mimic>`` tag ကို သတ်မှတ်ရမည် (`URDF specification <https://wiki.ros.org/urdf/XML/joint>`__ သို့မဟုတ် `SDF specification <https://sdformat.org/spec/1.11/joint/#axis_mimic>`__ ကြည့်)။

.. code-block:: xml

  <joint name="right_finger_joint" type="prismatic">
    <axis xyz="0 1 0"/>
    <origin xyz="0.0 -0.48 1" rpy="0.0 0.0 0.0"/>
    <parent link="base"/>
    <child link="finger_right"/>
    <limit effort="1000.0" lower="0" upper="0.38" velocity="10"/>
  </joint>
  <joint name="left_finger_joint" type="prismatic">
    <mimic joint="right_finger_joint" multiplier="1" offset="0"/>
    <axis xyz="0 1 0"/>
    <origin xyz="0.0 0.48 1" rpy="0.0 0.0 3.1415926535"/>
    <parent link="base"/>
    <child link="finger_left"/>
    <limit effort="1000.0" lower="0" upper="0.38" velocity="10"/>
  </joint>

mimic joint တွင် ``<ros2_control>`` tag 内တွင် command interface မသတ်မှတ်ရပါ။ state interface များကို သတ်မှတ်နိုင်သည်။

simulation တွင် force-torque sensor အသုံးပြုခြင်း
-----------------------------------------------------------

*gz_ros2_control* တွင် ``force-torque`` sensor အသုံးပြုရန် URDF သို့မဟုတ် SDF 内တွင် ၎င်း၏ parameter များကို သတ်မှတ်ရမည် (`SDF specification <https://sdformat.org/spec/1.12/sensor/#sensor_force_torque>`__ ကြည့်)။

SDF နမူနာကို အောက်တွင် ပြထားသည်:

.. code-block:: xml

  <sensor name="force_torque_sensor" type="force_torque">
    <update_rate>10.0</update_rate>
    <always_on>true</always_on>
    <visualize>true</visualize>
    <topic>force_torque_sensor</topic>
  </sensor>

URDF ဖိုင်内ရှိ ``<gazebo>`` tag တွင် ၎င်းကို force torque sensor တပ်ဆင်မည့် joint ကို reference အဖြစ်
သတ်မှတ်ပြီး ``reference`` sensor အဖြစ် ထည့်သွင်းခြင်း အရေးကြီးသည်:

.. code-block:: xml

  <gazebo reference="attached_joint">
    <!-- 'attached_joint' က 'fixed' အမျိုးအစားဖြစ်ပါက
    'preserveFixedJoint' ကို true သတ်မှတ်ခြင်းက URDF မှ
    SDF ပြောင်းသည့်အခါ link များကို ပေါင်းမသွားစေပါ။
    မဖြစ်မနေမသတ်ရပါ။ -->
    <preserveFixedJoint>true</preserveFixedJoint>
    <sensor name="force_torque_sensor" type="force_torque">
      <update_rate>10.0</update_rate>
      <always_on>true</always_on>
      <visualize>true</visualize>
      <topic>force_torque_sensor</topic>
    </sensor>
  </gazebo>

gz_ros2_control plugin ထည့်ခြင်း
==========================================

*ros2_control* tag များအပြင် URDF သို့မဟုတ် SDF ထဲသို့ *ros2_control* tag များကို parse လုပ်ပြီး
သင့်တော်သော hardware interface နှင့် controller manager ကို load လုပ်သည့် Gazebo plugin ထည့်ရမည်။
မူလအနေဖြင့် *gz_ros2_control* plugin ရိုးရှင်းသည်။ သို့သော် power user များက
*ros2_control* နှင့် Gazebo အကြား မိမိစိတ်ကြိုက် robot hardware interface ဖန်တီးနိုင်ရန်
အပို plugin architecture ဖြင့် ချဲ့နိုင်သည်။

.. tabs::

  .. group-tab:: URDF

    .. code-block:: xml

      <gazebo>
        <plugin filename="libgz_ros2_control-system.so" name="gz_ros2_control::GazeboSimROS2ControlPlugin">
          <parameters>$(find gz_ros2_control_demos)/config/cart_controller.yaml</parameters>
        </plugin>
      </gazebo>

  .. group-tab:: SDF

    .. code-block:: xml

      <plugin filename="libgz_ros2_control-system.so" name="gz_ros2_control::GazeboSimROS2ControlPlugin">
        <parameters>$(find gz_ros2_control_demos)/config/cart_controller.yaml</parameters>
      </plugin>

*gz_ros2_control* ``<plugin>`` tag တွင် အောက်ပါ optional child element များလည်း ရှိသည်:

* ``<parameters>``: controller configuration ပါသော YAML ဖိုင်။ ဖိုင်များစွာ load လုပ်ရန် ဤelement ကို အကြိမ်များစွာ ပေးနိုင်သည်။
* ``<controller_manager_name>``: controller manager name သတ်မှတ်ခြင်း (မူလ: ``controller_manager``)
* ``<hardware_init_timeout>``: controller manager က ``robot_description`` ရယူပြီး hardware initialize လုပ်မည့်အထိ စောင့်မည့်အကြာဆုံးစက္ကန့်။
  timeout ဖြစ်ပါက plugin က error log လုပ်ပြီး robot ကို မထိန်းချုပ်ပါ။ (မူလ: ``0``၊ အမြဲတမ်းစောင့်)

အောက်ပါအပို parameter များကို URDF/SDF ရှိ child element ဖြင့် သို့မဟုတ် အထက် YAML ရှိ ROS parameter ဖြင့် သတ်မှတ်နိုင်သည်:

* ``<hold_joints>``: true (မူလ) သတ်မှတ်ပါက interface ကို မclaim လုပ်ထားသည့် joint ၏ position ကို ထိန်းထားသည်။ ဥပမာ controller မactivate ရသေးခင်။
* ``<position_proportional_gain>``: position command interface က အသုံးပြုသော proportional gain သတ်မှတ်ခြင်း။ (မူလ: 0.1) Joint velocity setpoint ကို
  ``joint_velocity = position_proportional_gain * joint_position_error * controller_manager_update_rate``.
  ရလာသော closed-loop အပြုအမူနှင့် ၎င်းတန်ဖိုး၏ stability bound အတွက် `Notes on the command interface`_ ကို ကြည့်ပါ။

သို့မဟုတ် ROS parameter ဖြင့်:

.. code-block:: yaml

  gz_ros_control:
    ros__parameters:
      hold_joints: false
      position_proportional_gain: 0.5

namespace နှင့် remapping rule များကိုလည်း သတ်မှတ်နိုင်ပြီး controller_manager၊ hardware component node နှင့် load လုပ်ထားသော controller များထံ ပေးပို့မည်။
အောက်ပါ ``<ros>`` section ကို ထည့်ပါ:

.. tabs::

  .. group-tab:: URDF

    .. code-block:: xml

      <gazebo>
        <plugin filename="libgz_ros2_control-system.so" name="gz_ros2_control::GazeboSimROS2ControlPlugin">
          ...
          <ros>
            <namespace>my_namespace</namespace>
            <remapping>robot_description:=/robot_description_full</remapping>
          </ros>
        </plugin>
      </gazebo>

  .. group-tab:: SDF

    .. code-block:: xml

      <plugin filename="libgz_ros2_control-system.so" name="gz_ros2_control::GazeboSimROS2ControlPlugin">
        ...
        <ros>
          <namespace>my_namespace</namespace>
          <remapping>robot_description:=/robot_description_full</remapping>
        </ros>
      </plugin>

Advanced: စိတ်ကြိုက် gz_ros2_control Simulation Plugin များ
-----------------------------------------------------------

*gz_ros2_control* Gazebo plugin က pluginlib အခြေခံ interface ကိုလည်း ပေးသည်။ ၤင်းက Gazebo နှင့်
*ros2_control* အကြား nonlinear spring၊ linkage စသည်နှင့် actuator dynamics ကဲ့သို့
ပိုမိုရှုပ်ထွေးသော mechanism များကို simulation လုပ်ရန် စိတ်ကြိုက် interface တည်ဆောက်နိုင်စေသည်။

ဤplugin များသည် simulation *ros2_control*
``hardware_interface::SystemInterface`` ကို implementation လုပ်သော
``gz_ros2_control::GazeboSimSystemInterface`` မှ inherit လုပ်ရမည်။

သက်ဆိုင်သော GazeboSimSystemInterface ကို URDF သို့မဟုတ် SDF မော်ဒယ်တွင် သတ်မှတ်ပြီး robot model load လုပ်သည့်အခါ load လုပ်သည်။
ဥပမာ အောက်ပါ XML က စိတ်ကြိုက် plugin ကို load လုပ်မည်:

.. tabs::

  .. group-tab:: URDF

    .. code-block:: xml

      <ros2_control name="GazeboSimSystem" type="system">
        <hardware>
          <plugin>gz_ros2_control_demos/GazeboCustomSimSystem</plugin>
        </hardware>
        ...
      <ros2_control>
      <gazebo>
        <plugin name="gz_ros2_control::GazeboSimROS2ControlPlugin" filename="libgz_ros2_control-system">
          ...
        </plugin>
      </gazebo>

  .. group-tab:: SDF

    .. code-block:: xml

      <ros2_control name="GazeboSimSystem" type="system">
        <hardware>
          <plugin>gz_ros2_control_demos/GazeboCustomSimSystem</plugin>
        </hardware>
        ...
      <ros2_control>
      <plugin name="gz_ros2_control::GazeboSimROS2ControlPlugin" filename="libgz_ros2_control-system">
        ...
      </plugin>

``gz_ros2_control_demos/GazeboCustomSimSystem`` က configurable low pass filter ဖြင့်
velocity command interface ပါ joint တစ်ခုအတွက် actuator dynamics ကို မည်သို့ implementation လုပ်ရမည်ကို ပြသသည်။ လုပ်ဆောင်ရန်:

.. code-block:: shell

  ros2 launch gz_ros2_control_demos cart_example_velocity_custom_plugin.launch.py

plotjuggler ကဲ့သို့ မည်သည့် plotting tool ဖြင့်မဆို ၎င်း၏ အပြုအမူကို ``cart_example_velocity.launch.py`` နှင့် နှိုင်းယှဉ်ပါ။

Controller များ စနစ်ချခြင်း
-----------------------------------------------------------

controller configuration ပါသော YAML ဖိုင် သတ်မှတ်ရန် ``<plugin>`` အတွင်းရှိ ``<parameters>`` tag ကို အသုံးပြုပါ။
controller manager node name သတ်မှတ်ရန် ``<controller_manager_prefix_node_name>`` tag ကို အသုံးပြုပါ။

.. tabs::

  .. group-tab:: URDF

    .. code-block:: xml

      <gazebo>
        <plugin name="gz_ros2_control::GazeboSimROS2ControlPlugin" filename="libgz_ros2_control-system">
          <parameters>$(find gz_ros2_control_demos)/config/cart_controller.yaml</parameters>
          <controller_manager_prefix_node_name>controller_manager</controller_manager_prefix_node_name>
        </plugin>
      <gazebo>

  .. group-tab:: SDF

    .. code-block:: xml

      <plugin name="gz_ros2_control::GazeboSimROS2ControlPlugin" filename="libgz_ros2_control-system">
        <parameters>$(find gz_ros2_control_demos)/config/cart_controller.yaml</parameters>
        <controller_manager_prefix_node_name>controller_manager</controller_manager_prefix_node_name>
      </plugin>

အောက်ပါအရာမှာ controller များ၏ အခြေခံ configuration ဖြစ်သည်:

- ``joint_state_broadcaster``: ဤ controller က ``hardware_interface::StateInterface`` သို့ မှတ်ပုံတင်ထားသော resource အားလုံး၏ state ကို ``sensor_msgs/msg/JointState`` အမျိုးအစား topic ထဲတွင် publish လုပ်သည်။
- ``joint_trajectory_controller``: ဤ controller က ``control_msgs::action::FollowJointTrajectory`` အမျိုးအစားရှိ ``/joint_trajectory_controller/follow_joint_trajectory`` ဟု ခေါ်သော action ဖန်တီးသည်။

.. literalinclude:: ../gz_ros2_control_demos/config/cart_controller_position.yaml
   :language: yaml


gz_ros2_control_demos
==========================================

*gz_ros2_control_demos* ပက်ကေ့ဂျ်တွင် နမူနာအချို့ရှိသည်။
URDF သို့မဟုတ် SDF အသုံးပြုမည်ကို သတ်မှတ်ရန် အောက်ပါနည်းဖြင့် demo ကို စတင်နိုင်သည် (မူလ URDF ဖြစ်သည်):

.. code-block:: shell

  ros2 launch gz_ros2_control_demos <launch file> description_format:=sdf

Rail 上ရှိ cart
-----------------------------------------------------------

ဤနမူနာများက 30 မီတာ rail 上ရှိ cart ကို စတင်နိုင်သည်။

.. image:: img/gz_ros2_control.gif
  :alt: Cart

အောက်ပါ command များဖြင့် နမူနာ configuration အချို့ကို လုပ်ဆောင်နိုင်သည်:

.. code-block:: shell

  ros2 launch gz_ros2_control_demos cart_example_position.launch.py
  ros2 launch gz_ros2_control_demos cart_example_velocity.launch.py
  ros2 launch gz_ros2_control_demos cart_example_effort.launch.py

Gazebo world စတင်ပြီးနောက် cart ကို ရွှေ့ရန် အောက်ပါ command များအနက် အချို့ကို လုပ်ဆောင်နိုင်သည်:

.. code-block:: shell

  ros2 run gz_ros2_control_demos example_position
  ros2 run gz_ros2_control_demos example_velocity
  ros2 run gz_ros2_control_demos example_effort

Mobile robot များ
-----------------------------------------------------------

.. image:: img/diff_drive.gif
  :alt: DiffBot

အောက်ပါ command များဖြင့် mobile robot အချို့ကို လုပ်ဆောင်နိုင်သည်:

.. code-block:: shell

  ros2 launch gz_ros2_control_demos diff_drive_example.launch.py
  ros2 launch gz_ros2_control_demos tricycle_drive_example.launch.py
  ros2 launch gz_ros2_control_demos ackermann_drive_example.launch.py
  ros2 launch gz_ros2_control_demos mecanum_drive_example.launch.py

Gazebo world စတင်ပြီးနောက် robot များကို ရွှေ့ရန် အောက်ပါ command ကို လုပ်ဆောင်နိုင်သည်:

.. code-block:: shell

  ros2 run gz_ros2_control_demos example_mobile_robots --ros-args -p use_sim_time:=true

အောက်ပါ command ဖြင့် keyboard မှ robot များကိုလည်း မောင်းနှင်နိုင်သည်:

.. code-block:: shell

  ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -p stamped:=true -p use_sim_time:=true

robot များကို မောင်းနှင်ရန် ``/cmd_vel`` topic 上တွင် manual publish လုပ်နိုင်သည်:

.. code-block:: shell

  ros2 topic pub --rate 10 /cmd_vel geometry_msgs/msg/TwistStamped "
  twist:
    linear:
      x: 0.7
      y: 0.0
      z: 0.0
    angular:
      x: 0.0
      y: 0.0
      z: 1.0"

Gripper
-----------------------------------------------------------

အောက်ပါနမူနာက mimic joint ပါသော parallel gripper ကို ပြသည်:

.. code-block:: shell

  ros2 launch gz_ros2_control_demos gripper_mimic_joint_example_position.launch.py

.. image:: img/gz_gripper.gif
  :alt: Gripper

မော်ဒယ်လုပ်မည့် joint の effort command interface အတွက် initial position နှင့်
position-mimicked joint setup ကို ပြသရန် အောက်ပါတို့ကို လုပ်ဆောင်ပါ:

.. code-block:: shell

  ros2 launch gz_ros2_control_demos gripper_mimic_joint_example_effort.launch.py

အစား။

နမူနာ command များ ပို့ခြင်း:

.. code-block:: shell

  ros2 run gz_ros2_control_demos example_gripper


Passive joint ပါသော Pendulum (cart-pole)
-----------------------------------------------------------

အောက်ပါနမူနာက pendulum arm ပါသော cart ကို ပြသည်:

.. code-block:: shell

  ros2 launch gz_ros2_control_demos pendulum_example_effort.launch.py
  ros2 run gz_ros2_control_demos example_effort

ၤင်းက rail 上 cart の degree of freedom အတွက် effort command interface ကို အသုံးပြုသည်။
position command interface ဖြင့်လည်း pendulum の passive joint の physics ကို မှန်ကန်စွာ solve လုပ်ကြောင်း ပြရန် အောက်ပါတို့ကို လုပ်ဆောင်ပါ:

.. code-block:: shell

  ros2 launch gz_ros2_control_demos pendulum_example_position.launch.py
  ros2 run gz_ros2_control_demos example_position

command interface အကြောင်း မှတ်စု
==============================

*gz_ros2_control* plugin က ROS2 Control controller များမှ command interface များစွာဖြင့် command ရယူပြီး
Gazebo simulation joint များတွင် အသုံးချသည်။ အထူးအားဖြင့် command interface အမျိုးအစား သုံးမျိုးရှိပြီး
လက်ရှိအပြုအမူကို အောက်တွင် ဖော်ပြသည်:

* **Effort Command Interface**: controller က တောင်းဆိုသော force သို့မဟုတ် torque ကို joint ပေါ်သို့ တိုက်ရိုက် အသုံးချသည်။
* **Velocity Command Interface**: controller က တောင်းဆိုသော velocity ကို joint ပေါ်သို့ တိုက်ရိုက် အသုံးချသည်။
  အချို့ vehicle model များတွင် velocity command interface ဖြင့် wheel မောင်းနှင်ခြင်းက wheel slippage နှင့် odometer error ဖြစ်စေနိုင်သည်။
  အကြောင်းမှာ wheel များကို တောင်းဆိုမြန်နှုန်းသို့ ချက်ချင်း accelerate လုပ်သော်လည်း chassis က အမြန်နှုန်းတူကို ချက်ချင်း မရောက်နိုင်သောကြောင့်ဖြစ်သည်။
* **Position Command Interface**: *gz_ros2_control* plugin က controller လိုချင်သော position ရောက်စေရန် joint の velocity ကို ထိန်းချုပ်သည်။
  velocity ကို ``joint_velocity = position_proportional_gain * joint_position_error * controller_manager_update_rate`` ဖြင့် တွက်သည်။
  ၎င်းတွင် ``position_proportional_gain`` ကို အထက်တွင် ဖော်ပြသလို configuration ပြုနိုင်သည်။
  control system ဒီဇိုင်းဆွဲသူများအတွက် joint の response က discrete-time first-order system နှင့် ညီမျှသည်။
  system の time constant မှာ ``T = 1 / (position_proportional_gain * controller_manager_update_rate)`` ဖြစ်သည်။
  သီအိုရီအားဖြင့် stability ထိန်းထားရန် ``position_proportional_gain`` 2 ထက် မကြီးရ၊ oscillation မဖြစ်စေရန် 1 ထက် မကြီးရ။

Controller update rate အကြောင်း မှတ်စု
===================================

``gz_ros2_control`` က state ကို ဖတ်ပြီး ယခင် update မှ စ၍ controller period
(``1 / update_rate``) အနည်းဆုံးတစ်ခု ကုန်ဆုံးပြီးပါက ပထမဆုံး Gazebo physics step တွင်
``controller_manager`` ကို update လုပ်သည်။

controller များကို configuration ပြုထားသော ``update_rate`` တွင် လုပ်ဆောင်ရန်:

* physics step size (world の ``<physics>`` tag 内ရှိ ``<max_step_size>``) က
  controller update period ထက် သို့မဟုတ် တူညီရမည်။
* controller period က ``<max_step_size>`` の **ကိန်းပြည့်ဆတိုး** ဖြစ်ရမည်
  (တူညီစွာ physics update frequency ``1 / max_step_size`` က ``update_rate`` の ကိန်းပြည့်ဆတိုး ဖြစ်ရမည်)။

controller period က physics step の ကိန်းပြည့်ဆတိုး မဟုတ်ပါက update တစ်ခုစီသည် နောက် physics step
အထိ စောင့်သည်။ effective period ကို
``ceil(control_period / max_step_size) * max_step_size`` အဖြစ် ကုန်းပြီး actual loop rate ကိုနှိမ့်သည်။
ဥပမာ ``update_rate: 750`` (period ``1.333333 ms``) နှင့် Gazebo မူလ
``<max_step_size>0.001</max_step_size>`` (``1 ms``) ပါက plugin က step 2 ခုတိုင်အောင် update လုပ်သည်
(``2 ms``)။ ၤင်းက effective rate ကို 750 Hz အစား **500 Hz** ဖြစ်စေသည်။

non-divisor controller rate ဖြစ်သော ``750 Hz`` နှင့် ကိုက်ညီရန် world SDF 内ရှိ
ပိုမိုသေးငယ်သော world physics step ကို configuration ပြုပါ။ ၎င်း၏ reciprocal က
``update_rate`` の ဆတိုး ဖြစ်ရမည် (ဥပမာ ``1500 Hz``):

.. code-block:: xml

  <physics name="1500hz" type="ignored">
    <max_step_size>0.000666667</max_step_size>
    <real_time_factor>1.0</real_time_factor>
  </physics>

.. note::

  Gazebo နှင့် ``rclcpp`` က duration များကို integer nanosecond ဖြင့် သိမ်းသဖြင့်
  repeating decimal step size ကို ချိုင်ခြင်း မလုပ်သင့်ပါ။ ``750 Hz`` (``1,333,333 ns``) အတွက်
  ``0.000666667`` (``666,667 ns``) က step 2 ခုတိုင်အောင် update trigger လုပ်သည် (``~750 Hz``)။
  သို့သော် ``0.000666`` သို့မဟုတ် ``0.000666666`` က step 2 ခုတွင် မလုံလောက်ဘဲ step 3 ခု
  (``500 Hz``) သို့ ကျဆင်းသည်။
