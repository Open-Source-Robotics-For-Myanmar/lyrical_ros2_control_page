.. _getting_started:

#################
စတင်အသုံးပြုခြင်း
#################

တပ်ဆင်ခြင်း
============================

ကြိုတင်တည်ဆောက်ထားသော ပက်ကေ့ချ်များ
-----------------------------------
ros2_control ဖရိမ်းဝက်ကို `REP-2000 <https://www.ros.org/reps/rep-2000.html>`__ အရ Ubuntu နှင့် RHEL ပေါ်ရှိ ROS 2 {DISTRO} အတွက် ထုတ်ဝေထားပါသည်။
အသုံးပြုရန် ``ros-{DISTRO}-ros2-control`` နှင့် ``ros-{DISTRO}-ros2-controllers`` ပက်ကေ့ချ်များကို တပ်ဆင်ရပါမည်။ ဥပမာ အောက်ပါ command များကို အသုံးပြုနိုင်ပါသည်-

Ubuntu deb ပက်ကေ့ချ်များအတွက်

  .. code-block:: shell

    sudo apt install ros-{DISTRO}-ros2-control ros-{DISTRO}-ros2-controllers

RHEL (RPM) ပက်ကေ့ချ်များအတွက်

  .. code-block:: shell

    sudo dnf install ros-{DISTRO}-ros2-control ros-{DISTRO}-ros2-controllers




ရင်းမြစ်ကုဒ်မှ တည်ဆောက်ခြင်း
----------------------------

rolling branch သည် Humble နှင့် Jazzy ROS distribution နှစ်ခုစလုံးနှင့် လိုက်ဖက်ပါသည်။ ဤလိုက်ဖက်မှုအကြောင်း ပိုမိုသိရှိလိုပါက ဤစာမျက်နှာ၏ သက်ဆိုင်ရာ `Humble <https://control.ros.org/humble/doc/getting_started/getting_started.html#building-from-source>`__ နှင့် `Jazzy <https://control.ros.org/jazzy/doc/getting_started/getting_started.html#building-from-source>`__ မူကွဲများကို ကြည့်ပါ။

.. raw:: html

    <a href="https://github.com/ros-controls/ros2_control_ci/actions/workflows/{DISTRO}-binary-build.yml">
        <img src="https://github.com/ros-controls/ros2_control_ci/actions/workflows/{DISTRO}-binary-build.yml/badge.svg" alt="{DISTRO} Binary Build"/></a></br>
    <a href="https://github.com/ros-controls/ros2_control_ci/actions/workflows/rolling-compatibility-jazzy-binary-build.yml">
        <img src="https://github.com/ros-controls/ros2_control_ci/actions/workflows/rolling-compatibility-jazzy-binary-build.yml/badge.svg" alt="Rolling Compatibility Jazzy"/></a>
    <a href="https://github.com/ros-controls/ros2_control_ci/actions/workflows/rolling-compatibility-humble-binary-build.yml">
        <img src="https://github.com/ros-controls/ros2_control_ci/actions/workflows/rolling-compatibility-humble-binary-build.yml/badge.svg" alt="Rolling Compatibility Humble"/></a>

ဖရိမ်းဝက်ကို ရင်းမြစ်ကုဒ်မှ တပ်ဆင်လိုပါက (ဥပမာ ဖရိမ်းဝက်ကို ပံ့ပိုးရန်) အောက်ပါ command များကို အသုံးပြုပါ-

* Repository အားလုံးကို ဒေါင်းလုဒ်ရယူပါ-

  .. code-block:: shell

    mkdir -p ~/ros2_ws/src
    cd ~/ros2_ws/
    wget https://raw.githubusercontent.com/ros-controls/ros2_control_ci/master/ros_controls.$ROS_DISTRO.repos
    vcs import src < ros_controls.$ROS_DISTRO.repos

* လိုအပ်သော မှီခိုပက်ကေ့ချ်များကို တပ်ဆင်ပါ-

  .. code-block:: shell

    rosdep update --rosdistro=$ROS_DISTRO
    sudo apt-get update
    rosdep install --from-paths src --ignore-src -r -y

* အားလုံးကို တည်ဆောက်ပါ၊ ဥပမာ-

  .. code-block:: shell

    . /opt/ros/${ROS_DISTRO}/setup.sh
    colcon build --symlink-install

* ``install`` ဖိုင်တွဲထဲမှ ``setup.bash`` ကို source လုပ်ရန် မမေ့ပါနှင့်!


ဗိသုကာဖွဲ့စည်းပုံ
================================

ros2_control ဖရိမ်းဝက်၏ source code ကို `ros2_control`_ နှင့် `ros2_controllers`_ GitHub repository များတွင် တွေ့နိုင်ပါသည်။ အောက်ပါပုံသည် ros2_control ဖရိမ်းဝက်၏ ဗိသုကာဖွဲ့စည်းပုံကို ပြသထားပါသည်။

|ros2_control_architecture|

အောက်ပါ UML Class Diagram သည် ros2_control ဖရိမ်းဝက်၏ အတွင်းပိုင်း implementation ကို ဖော်ပြထားပါသည်။

|uml_class_diagram|

Controller Manager
------------------
`Controller Manager`_ (CM) သည် ros2_control ဖရိမ်းဝက်၏ controller များနှင့် ဟာ့ဒ်ဝဲ abstraction ဘက်များကို ချိတ်ဆက်ပေးပါသည်။
၎င်းသည် ROS service များမှတစ်ဆင့် အသုံးပြုသူများအတွက် ဝင်ပေါက်အဖြစ်လည်း ဆောင်ရွက်ပါသည်။
CM သည် executor မပါသော node တစ်ခုကို implement လုပ်ထားသဖြင့် စိတ်ကြိုက် setup တစ်ခုထဲသို့ ပေါင်းစပ်နိုင်ပါသည်။
သို့သော် များသောအားဖြင့် ``controller_manager`` ပက်ကေ့ချ်ရှိ `ros2_control_node <https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/controller_manager/src/ros2_control_node.cpp>`_ ဖိုင်တွင် implement လုပ်ထားသော မူလ node setup ကို အသုံးပြုရန် အကြံပြုထားပါသည်။
ဤလက်စွဲစာအုပ်သည် သင်သည် ဤမူလ node setup ကို အသုံးပြုသည်ဟု ယူဆထားပါသည်။

တစ်ဖက်တွင် CM သည် controller များနှင့် ၎င်းတို့လိုအပ်သော interface များကို စီမံပါသည် (ဥပမာ load လုပ်ခြင်း၊ activate လုပ်ခြင်း၊ deactivate လုပ်ခြင်း၊ unload လုပ်ခြင်း)။
အခြားတစ်ဖက်တွင် Resource Manager မှတစ်ဆင့် ဟာ့ဒ်ဝဲ component များ၊ ဆိုလိုသည်မှာ ၎င်းတို့၏ interface များသို့ ဝင်ရောက်နိုင်ပါသည်။
Controller Manager သည် *လိုအပ်သော* နှင့် *ပေးထားသော* interface များကို ကိုက်ညီစေပြီး controller များကို enable လုပ်ထားသောအခါ ဟာ့ဒ်ဝဲသို့ ဝင်ရောက်ခွင့်ပေးခြင်း သို့မဟုတ် ဝင်ရောက်ခွင့် ပဋိပက္ခရှိပါက error တင်ပြခြင်းတို့ ပြုလုပ်ပါသည်။


Control loop ၏ လုပ်ဆောင်မှုကို CM ၏ ``update()`` method က စီမံပါသည်။
၎င်းသည် ဟာ့ဒ်ဝဲ component များမှ data များကို ဖတ်ပြီး active controller အားလုံး၏ output များကို update လုပ်ကာ ရလဒ်ကို component များထံ ပြန်ရေးပါသည်။

Resource Manager
----------------
`Resource Manager`_ (RM) သည် ros2_control ဖရိမ်းဝက်အတွက် ရုပ်ပိုင်းဆိုင်ရာ ဟာ့ဒ်ဝဲနှင့် ၎င်း၏ driver များ (*ဟာ့ဒ်ဝဲ component* များဟု ခေါ်သည်) ကို abstraction ပြုလုပ်ပေးပါသည်။
RM သည် ``pluginlib`` library ကို အသုံးပြု၍ component များကို load လုပ်ပြီး ၎င်းတို့၏ lifecycle နှင့် component များ၏ state နှင့် command interface များကို စီမံပါသည်။
RM ပေးသော abstraction ကြောင့် implement လုပ်ပြီးသား ဟာ့ဒ်ဝဲ component များကို ထပ်မံ implement လုပ်ရန်မလိုဘဲ ပြန်လည်အသုံးပြုနိုင်ပြီး (ဥပမာ ရိုဘော့နှင့် gripper) state နှင့် command interface များအတွက် ဟာ့ဒ်ဝဲကို လိုက်လျောညီထွေ အသုံးချနိုင်ပါသည်၊ ဥပမာ motor control နှင့် encoder reading အတွက် သီးခြား ဟာ့ဒ်ဝဲ/ဆက်သွယ်ရေး library များ။

Control loop လုပ်ဆောင်စဉ်အတွင်း RM ၏ ``read()`` နှင့် ``write()`` method များက ဟာ့ဒ်ဝဲ component များနှင့် ဆက်သွယ်မှုကို ကိုင်တွယ်ပါသည်။

.. _overview-controllers:

Controller များ
----------------
ros2_control ဖရိမ်းဝက်ရှိ controller များသည် control theory အပေါ် အခြေခံထားပါသည်။ ၎င်းတို့သည် reference တန်ဖိုးကို တိုင်းတာရရှိသော output နှင့် နှိုင်းယှဉ်ပြီး ဤ error အပေါ် အခြေခံ၍ စနစ်၏ input ကို တွက်ချက်ပါသည်။
Controller များသည် `ControllerInterface`_ ( `ros2_control`_ ရှိ ``controller_interface`` ပက်ကေ့ချ်) မှ ဆင်းသက်လာသော object များဖြစ်ပြီး ``pluginlib`` library ကို အသုံးပြု၍ plugin အဖြစ် export လုပ်ထားပါသည်။
Controller နမူနာအတွက် `ros2_controllers`_ repository ရှိ `ForwardCommandController implementation`_ ကို ကြည့်ပါ။
Controller ၏ lifecycle သည် LifecycleNode class အပေါ် အခြေခံပြီး Node Lifecycle Design စာရွက်စာတမ်းတွင် ဖော်ပြထားသော state machine ကို implement လုပ်ထားပါသည်။

Control-loop လုပ်ဆောင်စဉ် ``update()`` method ကို ခေါ်ပါသည်။
ဤ method သည် နောက်ဆုံးရရှိသော ဟာ့ဒ်ဝဲ state ကို ဝင်ရောက်ကြည့်ရှုနိုင်ပြီး controller ကို ဟာ့ဒ်ဝဲ command interface များထံ ရေးနိုင်စေပါသည်။

အသုံးပြုသူ interface များ
--------------------------
အသုံးပြုသူများသည် `Controller Manager`_ ၏ service များကို အသုံးပြု၍ ros2_control ဖရိမ်းဝက်နှင့် ဆက်သွယ်ပါသည်။
Service များနှင့် ၎င်းတို့၏ သတ်မှတ်ချက်များစာရင်းအတွက် `controller_manager_msgs`_ ပက်ကေ့ချ်ရှိ ``srv`` folder ကို ကြည့်ပါ။

Service call များကို command line မှ တိုက်ရိုက် သို့မဟုတ် node များမှတစ်ဆင့် အသုံးပြုနိုင်သော်လည်း ``ros2 cli`` နှင့် ပေါင်းစပ်ထားသော အသုံးပြုရလွယ်ကူသည့် ``Command Line Interface`` (CLI) လည်း ရှိပါသည်။ ၎င်းသည် auto-complete ကို ပံ့ပိုးပြီး အသုံးများသော command များစွာ ရရှိနိုင်ပါသည်။ အခြေခံ command မှာ ``ros2 control`` ဖြစ်ပါသည်။
ကျွန်ုပ်တို့၏ CLI စွမ်းဆောင်ရည်များ ဖော်ပြချက်အတွက် :ref:`Command Line Interface (CLI) documentation <ros2controlcli_userdoc>` ကို ကြည့်ပါ။

.. _overview_hardware_components:

ဟာ့ဒ်ဝဲ component များ
=======================
*ဟာ့ဒ်ဝဲ component* များသည် ရုပ်ပိုင်းဆိုင်ရာ ဟာ့ဒ်ဝဲနှင့် ဆက်သွယ်မှုကို အကောင်အထည်ဖော်ပြီး ros2_control ဖရိမ်းဝက်အတွင်း ၎င်း၏ abstraction ကို ကိုယ်စားပြုပါသည်။
Component များကို ``pluginlib`` library ကို အသုံးပြု၍ plugin အဖြစ် export လုပ်ရပါမည်။
`Resource Manager`_ သည် ထို plugin များကို dynamic load လုပ်ပြီး ၎င်းတို့၏ lifecycle ကို စီမံပါသည်။

အခြေခံ component အမျိုးအစား သုံးမျိုး ရှိပါသည်-

System
  စက်မှုလုပ်ငန်းသုံး ရိုဘော့များကဲ့သို့ ရှုပ်ထွေးသော (multi-DOF) ရိုဘော့ဟာ့ဒ်ဝဲ။
  *Actuator* component နှင့် အဓိကကွာခြားချက်မှာ humanoid ရိုဘော့၏ လက်များအတွက် လိုအပ်သည့် ရှုပ်ထွေးသော transmission များကို အသုံးပြုနိုင်ခြင်း ဖြစ်ပါသည်။
  ဤ component တွင် ဖတ်ခြင်းနှင့် ရေးခြင်း စွမ်းရည်များ ရှိပါသည်။
  ဟာ့ဒ်ဝဲသို့ logical ဆက်သွယ်မှုလမ်းကြောင်း တစ်ခုတည်းသာ ရှိသောအခါ (ဥပမာ KUKA-RSI) ၎င်းကို အသုံးပြုပါသည်။

Sensor
  ရိုဘော့ဟာ့ဒ်ဝဲကို ၎င်း၏ပတ်ဝန်းကျင်ကို အာရုံခံရန် အသုံးပြုပါသည်။
  Sensor component သည် joint တစ်ခု (ဥပမာ encoder) သို့မဟုတ် link တစ်ခု (ဥပမာ force-torque sensor) နှင့် သက်ဆိုင်ပါသည်။
  ဤ component အမျိုးအစားတွင် ဖတ်ခြင်း စွမ်းရည်သာ ရှိပါသည်။

Actuator
  မော်တာများ၊ valve များနှင့် အလားတူ အရိုးရှင်းသော (1 DOF) ရိုဘော့ဟာ့ဒ်ဝဲ။
  Actuator implementation တစ်ခုသည် joint တစ်ခုတည်းနှင့်သာ သက်ဆိုင်ပါသည်။
  ဤ component အမျိုးအစားတွင် ဖတ်ခြင်းနှင့် ရေးခြင်း စွမ်းရည်များ ရှိပါသည်။ မဖြစ်နိုင်ပါက (ဥပမာ Arduino board ဖြင့် DC motor ထိန်းချုပ်ခြင်း) ဖတ်ခြင်းသည် မဖြစ်မနေလိုအပ်ချက် မဟုတ်ပါ။
  ဟာ့ဒ်ဝဲက modular ဒီဇိုင်းကို ခွင့်ပြုပါက (ဥပမာ မော်တာတစ်ခုချင်းစီနှင့် သီးခြား CAN ဆက်သွယ်မှု) actuator အမျိုးအစားကို multi-DOF ရိုဘော့တွင်လည်း အသုံးပြုနိုင်ပါသည်။


ဟာ့ဒ်ဝဲ component များ၏ အသေးစိတ်ရှင်းလင်းချက်ကို `Hardware Access through Controllers design document`_ တွင် ပေးထားပါသည်။

.. _hardware_description_in_urdf:

URDF အတွင်း ဟာ့ဒ်ဝဲ ဖော်ပြချက်
---------------------------------
ros2_control ဖရိမ်းဝက်သည် ရိုဘော့၏ URDF ဖိုင်ရှိ ``<ros2_control>`` tag ကို အသုံးပြု၍ ၎င်း၏ component များ၊ ဆိုလိုသည်မှာ ဟာ့ဒ်ဝဲ setup ကို ဖော်ပြပါသည်။
ရွေးချယ်ထားသော ဖွဲ့စည်းပုံသည် ``xacro`` macro များစွာကို မပြောင်းလဲဘဲ တစ်ခုတည်းအဖြစ် ပေါင်းစပ်ခြေရာခံနိုင်စေပါသည်။
အောက်ပါနမူနာသည် 2-DOF (RRBot) position-controlled ရိုဘော့တစ်ခု၊ ပြင်ပ 1-DOF force-torque sensor တစ်ခုနှင့် end-effector အဖြစ် ပြင်ပမှ ထိန်းချုပ်သော 1-DOF parallel gripper တစ်ခုကို ပြသထားပါသည်။
နမူနာများနှင့် အသေးစိတ်ရှင်းလင်းချက်များအတွက် :ref:`ros2_control_demos site <ros2_control_demos>` နှင့် `ROS 2 Control Components URDF Examples design document`_ ကို ကြည့်ပါ။

.. code:: xml

   <ros2_control name="RRBotSystemPositionOnly" type="system">
    <hardware>
      <plugin>ros2_control_demo_hardware/RRBotSystemPositionOnlyHardware</plugin>
      <param name="example_param_write_for_sec">2</param>
      <param name="example_param_read_for_sec">2</param>
    </hardware>
    <joint name="joint1">
      <command_interface name="position">
        <param name="min">-1</param>
        <param name="max">1</param>
      </command_interface>
      <state_interface name="position"/>
    </joint>
    <joint name="joint2">
      <command_interface name="position">
        <param name="min">-1</param>
        <param name="max">1</param>
      </command_interface>
      <state_interface name="position"/>
    </joint>
   </ros2_control>
   <ros2_control name="RRBotForceTorqueSensor1D" type="sensor">
    <hardware>
      <plugin>ros2_control_demo_hardware/ForceTorqueSensor1DHardware</plugin>
      <param name="example_param_read_for_sec">0.43</param>
    </hardware>
    <sensor name="tcp_fts_sensor">
      <state_interface name="force"/>
      <param name="frame_id">rrbot_tcp</param>
      <param name="min_force">-100</param>
      <param name="max_force">100</param>
    </sensor>
   </ros2_control>
   <ros2_control name="RRBotGripper" type="actuator">
    <hardware>
      <plugin>ros2_control_demo_hardware/PositionActuatorHardware</plugin>
      <param name="example_param_write_for_sec">1.23</param>
      <param name="example_param_read_for_sec">3</param>
    </hardware>
    <joint name="gripper_joint ">
      <command_interface name="position">
        <param name="min">0</param>
        <param name="max">50</param>
      </command_interface>
      <state_interface name="position"/>
      <state_interface name="velocity"/>
    </joint>
   </ros2_control>


သင့်ရိုဘော့အတွက် ဖရိမ်းဝက်ကို လည်ပတ်စေခြင်း
-------------------------------------------
ros2_control ဖရိမ်းဝက်ကို လည်ပတ်ရန် အောက်ပါအတိုင်း လုပ်ဆောင်ပါ။
နမူနာဖိုင်များကို `ros2_control_demos`_ repository တွင် တွေ့နိုင်ပါသည်။

#. Controller manager နှင့် controller နှစ်ခုအတွက် configuration ပါသော YAML ဖိုင်တစ်ခု ဖန်တီးပါ။ (`Example configuration for RRBot <https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_1/bringup/config/rrbot_controllers.yaml>`_)
#. ရိုဘော့၏ URDF ဖော်ပြချက်ကို လိုအပ်သော ``<ros2_control>`` tag များဖြင့် တိုးချဲ့ပါ။
   သာမန် URDF အစား macro ဖိုင်များ (xacro) ကို အသုံးပြုရန် အကြံပြုထားပါသည်။ (`Example URDF for RRBot <https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_1/description/ros2_control/rrbot.ros2_control.xacro>`_)
#. `Controller Manager`_ ပါသော node ကို စတင်ရန် launch ဖိုင်တစ်ခု ဖန်တီးပါ။
   မူလ `ros2_control node`_ ကို အသုံးပြုနိုင်သည် (အကြံပြုထားသည်) သို့မဟုတ် controller manager ကို သင့် software stack ထဲသို့ ပေါင်းစပ်နိုင်ပါသည်။
   (`Example launch file for RRBot <https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_1/bringup/launch/rrbot.launch.py>`_)

*မှတ်ချက်:* ကျွန်ုပ်တို့၏ maintainer တစ်ဦးမှ ပံ့ပိုးထားသော `scripts <https://rtw.b-robotized.com/master/use-cases/ros_packages/setup_robot_bringup_package.html>`_ များကို အသုံးပြု၍ `"robot bringup" package ၏ အရိုးစု (skeleton) <https://rtw.b-robotized.com/master/use-cases/ros_packages/setup_robot_bringup_package.html>`_ ကို ဖန်တီးရန် script တစ်ခုကို အစားထိုးအသုံးပြုနိုင်ပါသည်။ ros2_control ဖိုင်အတွက် xacro တိုးချဲ့မှုကို `templates for "robot description" package <https://rtw.b-robotized.com/master/use-cases/ros_packages/setup_robot_description_package.html>`_ တွင် တွေ့နိုင်ပါသည်။


.. _ros2_control: https://github.com/ros-controls/ros2_control
.. _ros2_controllers: https://github.com/ros-controls/ros2_controllers
.. _ros2_control_demos: https://github.com/ros-controls/ros2_control_demos
.. _controller_manager_msgs: https://github.com/ros-controls/ros2_control/tree/master/controller_manager_msgs
.. _ControllerInterface: https://github.com/ros-controls/ros2_control/blob/master/controller_interface/include/controller_interface/controller_interface.hpp
.. _ros2_control node: https://github.com/ros-controls/ros2_control/blob/master/controller_manager/src/ros2_control_node.cpp
.. _ForwardCommandController implementation: https://github.com/ros-controls/ros2_controllers/blob/master/forward_command_controller/src/forward_command_controller.cpp
.. _ros2controlcli: https://github.com/ros-controls/ros2_control/tree/master/ros2controlcli
.. _Hardware Access through Controllers design document: https://github.com/ros-controls/roadmap/blob/master/design_drafts/hardware_access.md
.. _ROS 2 Control Components URDF Examples design document: https://github.com/ros-controls/roadmap/blob/master/design_drafts/components_architecture_and_urdf_examples.md

.. |ros2_control_architecture| image:: images/components_architecture.png
   :alt: "ros2_control Architecture"

.. |uml_class_diagram| image:: images/uml_class_diagram.png
   :alt: "UML Class Diagram"
