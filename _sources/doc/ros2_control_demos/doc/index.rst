:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/doc/index.rst

.. _ros2_control_demos:

#################
သရုပ်ပြများ
#################

ဤ `GitHub Repository <https://github.com/ros-controls/ros2_control_demos>`_
သည် ``ros2_control`` ဖြင့်ဖွင့်နိုင်သော စက်ရုပ်များနှင့် ရိုးရှင်းသော အတုဖန်တီးမှုများ တီထွင်ရာတွင် အသုံးပြုနိုင်သည့် ပုံစံပြားများကို ပေးပြီး ``ros2_control`` အယူအဆများကို ပြသစိစစ်ပါသည်။

``ros2_control`` ဖြင့် အဆင့်ဆင့် လုပ်ဆောင်နည်း လမ်းညွှန်လိုပါက `ros-control/roscon2022_workshop <https://github.com/ros-controls/roscon2022_workshop>`_ repository ကို ကြည့်ပါ။

==========================================
ဤ repository တွင် တွေ့နိုင်သောအရာများ
==========================================

ဤ repository တွင် အောက်ပါ ``ros2_control`` အယူအဆများကို ပြသထားသည်-

  * System၊ Sensor နှင့် Actuator တို့အတွက် ``HardwareInterface`` တည်ဆောက်ခြင်း။
  * URDF ဖိုင်များဖြင့် စက်ရုပ်ဖော်ပြချက် တည်ဆောက်ခြင်း။
  * launch ဖိုင်များအသုံးပြု၍ configuration ကို ဖွင့်တင်ပြီး စက်ရုပ်ကို စတင်ခြင်း။
  * differential mobile base *DiffBot* ကို ထိန်းချုပ်ခြင်း။
  * *RRBot* တွင် အဆစ်နှစ်ခုကို ထိန်းချုပ်ခြင်း။
  * လွတ်လပ်မှုအဆင့် ၆ ရှိသော စက်ရုပ်ကို ထိန်းချုပ်ခြင်း။
  * စက်ရုပ်အတွက် controller ပြောင်းလဲမှုနည်းလမ်းကို အကောင်အထည်ဖော်ခြင်း။
  * ``ros2_control`` တွင် joint limit နှင့် transmission အယူအဆများကို အသုံးပြုခြင်း။

=====================
ပန်းတိုင်များ
=====================

ဤ repository တွင် နောက်ထပ်ပန်းတိုင်နှစ်ခုရှိသည်-

1. ``ros-controls/roadmap`` repository အတွင်းရှိ `components_architecture_and_urdf_examples <https://github.com/ros-controls/roadmap/blob/master/design_drafts/components_architecture_and_urdf_examples.md>`_ ဖိုင်တွင် ဖော်ပြထားသော ဥပမာ configuration ကို အကောင်အထည်ဖော်ထားသည်။
2. ဤ repository သည် run-time တွင်သာ စမ်းသပ်နိုင်သော ``ros2_control`` အယူအဆများအတွက် validation environment ဖြစ်သည် (ဥပမာ- controller manager က controller များကို လုပ်ဆောင်ခြင်း၊ စက်ရုပ် hardware နှင့် controller များအကြား ဆက်သွယ်ခြင်း)။

=====================
ဥပမာများ အနှစ်ချုပ်
=====================

ဥပမာ ၁: RRBot
   *RRBot* (''Revolute-Revolute Manipulator Robot'') သည် hardware interface တစ်ခုသာရှိသော ရိုးရှင်းသော position-controlled စက်ရုပ်ဖြစ်သည်။ ဤဥပမာသည် controller များအကြား ပြောင်းလဲခြင်းကိုလည်း ပြသသည်။

ဥပမာ ၂: DiffBot
   *DiffBot* (''Differential Mobile Robot'') သည် differential drive ပါသော ရိုးရှင်းသော mobile base ဖြစ်သည်။
   စက်ရုပ်မှာ differential drive kinematics ကိုလိုက်၍ ရွေ့လျားသော အိမ်ရာတစ်ခုပုံသဏ္ဍာန် ဖြစ်သည်။

ဥပမာ ၃: "interface များစွာပါသော RRBot"
   interface များစွာပါသော *RRBot*။

ဥပမာ ၄: "sensor ပါဝင်သော စက်မှုစက်ရုပ်"
   sensor စနစ်တကျ ပါဝင်သော *RRBot*။

ဥပမာ ၅: "ပြင်ပမှချိတ်ဆက်ထားသော sensor ပါသော စက်မှုစက်ရုပ်"
   ပြင်ပမှချိတ်ဆက်ထားသော sensor ပါသော *RRBot*။

ဥပမာ ၆: "actuator တစ်ခုစီနှင့် သီးခြားဆက်သွယ်သော modular စက်ရုပ်"
   actuator တစ်ခုစီနှင့် သီးခြားဆက်သွယ်နိုင်သော စက်ရုပ် hardware ကို မည်သို့ အကောင်အထည်ဖော်ရမည်ကို ဤဥပမာက ပြသသည်။

ဥပမာ ၇: "လွတ်လပ်မှု ၆ DOF ရှိသော စက်ရုပ်"
   အလယ်အလတ် ROS 2 အသုံးပြုသူများအတွက် ၆ DOF စက်ရုပ်၏ တပြည့်တဝမ်းအကယ်အထောက်ရှင်။

ဥပမာ ၈: "transmission အသုံးပြုခြင်း"
   transmission interface ထုတ်ဖော်ပြထားသော *RRBot*။

ဥပမာ ၉: "Gazebo Classic"
   simulation နှင့် hardware အကြား ပြောင်းလဲနည်းကို ပြသသည်။

ဥပမာ ၁၀: "GPIO interface များ"
   GPIO interface များပါသော စက်မှုစက်ရုပ်

ဥပမာ ၁၁: "CarlikeBot"
    bicycle steering controller ပါသော *CarlikeBot*

ဥပမာ ၁၂: "Controller chaining"
   ရိုးရှင်းသော chainable controller နှင့် *RRBot* အဆစ်များကို ထိန်းချုပ်ရန် controller chain တည်ဆောက်သည့် ပေါင်းစည်းနည်းကို ပြသသည်။

ဥပမာ ၁၃: "hardware lifecycle စီမံခန့်ခွဲမှုပါသော စက်ရုပ်များစနစ်"
   controller manager instance တစ်ခုထဲတွင် စက်ရုပ်များစွာကို မည်သို့စီမံမည်ကို ဤဥပမာက ပြသသည်။

ဥပမာ ၁၄: "state မပေးသော actuator နှင့် sensor ထပ်မံပါသော modular စက်ရုပ်များ"
   state မပေးသော actuator နှင့် sensor ထပ်မံပါသော စက်ရုပ် hardware ကို မည်သို့ အကောင်အထည်ဖော်မည်ကို ဤဥပမာက ပြသသည်။

ဥပမာ ၁၅: "controller manager များစွာ အသုံးပြုခြင်း"
   controller manager instance များစွာအောက်တွင် စက်ရုပ်များကို မည်သို့ပေါင်းစပ်မည်ကို ဤဥပမာက ပြသသည်။

ဥပမာ ၁၆: "chain ချထားသော controller များပါသော DiffBot"
   differential drive စက်ရုပ်ကို ထိန်းချုပ်ရန် diff_drive_controller နှင့် pid_controllers အသုံးပြု၍ chain controller များ မည်သို့တည်ဆောက်မည်ကို ဤဥပမာက ပြသသည်။

ဥပမာ ၁၇: "diagnostics ထုတ်ပြန်သော Hardware Component ပါသော RRBot"
   Controller Manager မှ ပေးအပ်သော Executor ကို အသုံးပြု၍ hardware component တစ်ခုမှ diagnostics များကို မည်သို့ထုတ်ပြန်မည်ကို ဤဥပမာက ပြသသည်။

ဥပမာ ၁၈: "MuJoCo တွင် Open Duck Mini"
   ဤဥပမာသည် ONNX inference နှင့် state_interfaces_broadcaster ဖြင့် MuJoCo တွင် policy-driven Open Duck Mini ကို လုပ်ဆောင်သည်။

.. _ros2_control_demos_install:

=====================
ထည့်သွင်းခြင်း
=====================

သရုပ်ပြများကို local တွင် ထည့်သွင်းနိုင်သည်၊ သို့မဟုတ် ပေးထားသော docker ဖိုင်ကို အသုံးပြုနိုင်သည်။


Local ထည့်သွင်းခြင်း
------------------

ROS 2 ကို ထည့်သွင်းပြီးပါက သင့် ROS 2 distribution နှင့် ကိုက်ညီသော documentation ဗားရှင်းနှင့် ``ros2_control_demos`` repository branch ကို ရွေးပါ။ `ဤဇယား <https://github.com/ros-controls/ros2_control_demos#build-status>`__ ကို ကြည့်ပါ။

မဟုတ်ပါက `သင့်ကွန်ပျူတာတွင် ROS 2 {DISTRO} ကို ထည့်သွင်းပါ <https://docs.ros.org/en/{DISTRO}/Installation.html>`__။

.. note::

  ``ros2_control`` နှင့် ``ros2_controllers`` package များကို ထုတ်ဝေထားပြီး package manager ဖြင့် ထည့်သွင်းနိုင်သည်။
  aptitude ဖြင့် လွယ်ကူစွာ ထည့်သွင်းနိုင်သော တရားဝင်ထုတ်ဝေပြီး ပြုပြင်ထိန်းသိမ်းထားသော debian package များကို ပေးထားသည်။
  သို့သော် မထုတ်ဝေရသေးသော demo သို့မဟုတ် feature များသည် သင့်ကိုယ်ပိုင် workspace တွင် source build ဖြင့်သာ ရနိုင်သည့် ကိစ္စများ ရှိနိုင်သည်။

debian package များမှ build ပြုလုပ်ခြင်း
^^^^^^^^^^^^^^^^^^^^^^^^^^

``ros2_control_demos`` repository ကို ဒေါင်းလုဒ်လုပ်ပြီး ၎င်း၏ dependencies များကို အောက်ပါအတိုင်း ထည့်သွင်းပါ-

.. code-block:: shell

  mkdir -p ~/ros2_ws/src
  cd ~/ros2_ws/src
  git clone https://github.com/ros-controls/ros2_control_demos -b {REPOS_FILE_BRANCH}
  cd ~/ros2_ws/
  sudo apt-get update
  rosdep update --rosdistro=$ROS_DISTRO
  rosdep install --from-paths ./ -i -y --rosdistro ${ROS_DISTRO}

ယခု repository ကို build လုပ်နိုင်ပါပြီ (ဦးစွာ ROS 2 ထည့်သွင်းထားမှုကို source လုပ်ပါ)-

.. code-block:: shell

  cd ~/ros2_ws/
  . /opt/ros/${ROS_DISTRO}/setup.sh
  colcon build --merge-install


Source မှ build ပြုလုပ်ခြင်း
^^^^^^^^^^^^^^^^^

* repository အားလုံးကို ဒေါင်းလုဒ်လုပ်ပါ

  .. code-block:: shell

    mkdir -p ~/ros2_ws/src
    cd ~/ros2_ws/src
    git clone https://github.com/ros-controls/ros2_control_demos
    cd ~/ros2_ws/
    vcs import src < src/ros2_control_demos/ros2_control_demos.$ROS_DISTRO.repos
    rosdep update --rosdistro=$ROS_DISTRO
    sudo apt-get update

နောက်ဆုံး feature ပါသော ros2_control development ဗားရှင်းကို ထည့်သွင်းလိုပါက အောက်ပါ repos ဖိုင်ကို အသုံးပြုပါ-

  .. code-block:: shell

    vcs import src --input https://raw.githubusercontent.com/ros-controls/ros2_control_ci/master/ros_controls.rolling-on-$ROS_DISTRO.repos


* dependencies များကို ထည့်သွင်းပါ-

  .. code-block:: shell

    rosdep install --from-paths src --ignore-src -r -y

* အားလုံးကို build လုပ်ပါ (ဥပမာ-)

  .. code-block:: shell

    . /opt/ros/${ROS_DISTRO}/setup.sh
    colcon build --symlink-install

``install`` ဖိုင်တွဲရှိ ``setup.bash`` ကို source လုပ်ရန် မမေ့ပါနှင့်!

Docker အသုံးပြုခြင်း
---------------

ဦးစွာ dockerfile ကို အောက်ပါအတိုင်း build လုပ်ပါ-

.. code-block:: shell

  mkdir -p ~/ros2_ws/src
  cd ~/ros2_ws/src
  git clone https://github.com/ros-controls/ros2_control_demos
  cd ros2_control_demos
  docker build . -t ros2_control_demos -f Dockerfile/Dockerfile

စက်ရုပ်ကို ကြည့်ခြင်း
^^^^^^^^^^^^^^^^^

Docker ကို ကောင်းစွာ configure လုပ်ထားပါက GUI မပါဘဲ demo ကို လုပ်ဆောင်နိုင်သည်။ အောက်ပါအဆင့်များဖြင့် စက်ရုပ်ကို ကြည့်နိုင်သည်-

သင့် local system (docker အတွင်းမဟုတ်ဘဲ) တွင် `ROS 2 ထည့်သွင်းထားပြီးပါက <https://docs.ros.org/en/rolling/Installation.html>`__၊ စက်ရုပ်အခြေအနေကို မြင်ယောင်ဖော်ရန် ``rviz2`` ကိုလည်းကောင်း၊ joint တန်ဖိုးများကို လက်ဖြင့် ထည့်ရန် ``joint_state_publisher_gui`` package ကိုလည်းကောင်း အသုံးပြုနိုင်သည်။ package ကို ထည့်သွင်းရန်-

.. code-block:: shell

  sudo apt-get install -y ros-${ROS_DISTRO}-joint-state-publisher-gui ros-${ROS_DISTRO}-rviz2

ယခု စက်ရုပ်ကို ကြည့်ရန် component အားလုံးကို စတင်နိုင်ပါပြီ။ အောက်ပါ command ဖြင့် docker container ကို စတင်ပါ-

.. code-block:: shell

  docker run -it --rm --name ros2_control_demos --net host ros2_control_demos ros2 launch ros2_control_demo_example_1 view_robot.launch.py gui:=false

.. note::

သင့်ကွန်ပျူတာဆက်တင်အရ ``--net host`` ကို ဖယ်ရှားရနိုင်သည်။

ယခု ROS 2 installation ကို source လုပ်ပြီးနောက် ကိုယ်ပိုင် terminal တစ်ခုစီတွင် စက်ရုပ်ကြည့်ရန် ``rviz2`` နှင့် ``joint_state_publisher_gui`` ကို စတင်ရပါမည်။

Terminal ၁-

.. code-block:: shell

  source /opt/ros/${ROS_DISTRO}/setup.bash
  ros2 run joint_state_publisher_gui joint_state_publisher_gui

Terminal ၂-

.. code-block:: shell

  source /opt/ros/${ROS_DISTRO}/setup.bash
  cd ~/ros2_ws
  rviz2 -d src/ros2_control_demos/ros2_control_demo_description/rrbot/rviz/rrbot.rviz

``joint_state_publisher_gui`` ရှိ slider များကို ရွေ့၍ joint တန်ဖိုးများကို ပြောင်းခြင်းဖြင့် စက်ရုပ်ရွေ့လျားမှုကို ကြည့်နိုင်သည်။

ros2_control demo များကို လုပ်ဆောင်ခြင်း
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

အောက်ပါ command သည် GUI မပါဘဲ demo ကို လုပ်ဆောင်သည်-

.. code-block:: shell

  docker run -it --rm --name ros2_control_demos --net host ros2_control_demos

.. note::

သင့်ကွန်ပျူတာဆက်တင်အရ ``--net host`` ကို ဖယ်ရှားရနိုင်သည်။

ထို့နောက် သင့် local ကွန်ပျူတာတွင် ဖော်ပြထားသော config file ဖြင့် rviz2 ကို လုပ်ဆောင်နိုင်သည်-

.. code-block:: shell

  cd ~/ros2_ws
  source /opt/ros/${ROS_DISTRO}/setup.sh
  rviz2 -d src/ros2_control_demos/ros2_control_demo_description/rrbot/rviz/rrbot.rviz

docker မှ အခြား command သို့မဟုတ် launch ဖိုင်များကိုလည်း လုပ်ဆောင်နိုင်သည် (ဥပမာ)

.. code-block:: shell

  docker run -it --rm --name ros2_control_demos --net host ros2_control_demos ros2 launch ros2_control_demo_example_2 diffbot.launch.py

docker container အတွင်းတွင် ဒုတိယ terminal ကို အောက်ပါအတိုင်း ဖွင့်နိုင်သည်-

.. code-block:: shell

  docker exec -it ros2_control_demos bash

=====================
အမြန်အကြံပြုချက်များ
=====================

အောက်ပါတို့သည် အထူးသဖြင့် ROS1 control နောက်ခံရှိသူများအတွက် အမြန်အကြံပြုချက်များဖြစ်သည်-

  * hardware component အမျိုးအစား သုံးခုရှိသည်- *Sensor*, *Actuator*, နှင့် *System*။
    *Sensor* သည် တစ်ခုချင်း sensor အတွက်ဖြစ်သည်၊ *Actuator* သည် တစ်ခုချင်း actuator အတွက်ဖြစ်သည်၊ *System* သည် sensor/actuator အမျိုးမျိုးပေါင်းစပ်ထားမှုအတွက်ဖြစ်သည်။
    Sensor ကို read-only အဖြစ် မြင်နိုင်သည်။
    component အားလုံးကို plugin အဖြစ်အသုံးပြုပြီး ``PLUGINLIB_EXPORT_CLASS`` macro ဖြင့် export လုပ်သည်။
  * *ros(1)_control* တွင် hardware interface အမျိုးအစား သုံးမျိုးသာ ခွင့်ပြုသည်- position၊ velocity နှင့် effort။
    *ros2_control* တွင် custom string သတ်မှတ်၍ မည်သည့် interface အမျိုးအစားမဆို တည်ဆောက်နိုင်သည်။ ဥပမာ ``position_in_degrees`` သို့မဟုတ် ``temperature`` interface ကို သတ်မှတ်နိုင်သည်။
    အသုံးအများဆုံး (position၊ velocity၊ acceleration၊ effort) တို့ကို hardware_interface/types/hardware_interface_type_values.hpp တွင် constant အဖြစ် သတ်မှတ်ထားပြီးဖြစ်သည်။
  * ros2_control တွင် driver အတွက် parameter အားလုံးကို URDF တွင် သတ်မှတ်သည်။
    ros2_control framework က URDF ရှိ **<ros2_control>** tag ကို အသုံးပြုသည်။
  * URDF ထဲရှိ <ros2_control> tag များ၏ joint name များသည် controller configuration နှင့် ကိုက်ညီရမည်။

=====================
ဥပမာများ
=====================
.. toctree::
   :titlesonly:

   ဥပမာ ၁: RRBot <../example_1/doc/userdoc.rst>
   ဥပမာ ၂: DiffBot <../example_2/doc/userdoc.rst>
   ဥပမာ ၃: interface များစွာပါသော RRBot <../example_3/doc/userdoc.rst>
   ဥပမာ ၄: sensor ပေါင်းစည်းထားသော စက်မှုစက်ရုပ် <../example_4/doc/userdoc.rst>
   ဥပမာ ၅: ပြင်ပမှချိတ်ဆက်ထားသော sensor ပါသော စက်မှုစက်ရုပ် <../example_5/doc/userdoc.rst>
   ဥပမာ ၆: actuator တစ်ခုစီနှင့် သီးခြားဆက်သွယ်သော modular စက်ရုပ် <../example_6/doc/userdoc.rst>
   ဥပမာ ၇: ၆ DOF စက်ရုပ်အတွက် ပြည့်စုံသော သင်တန်း <../example_7/doc/userdoc.rst>
   ဥပမာ ၈: transmission အသုံးပြုခြင်း <../example_8/doc/userdoc.rst>
   ဥပမာ ၉: Gazebo <../example_9/doc/userdoc.rst>
   ဥပမာ ၁၀: GPIO interface ပါသော စက်မှုစက်ရုပ် <../example_10/doc/userdoc.rst>
   ဥပမာ ၁၁: CarlikeBot <../example_11/doc/userdoc.rst>
   ဥပမာ ၁၂: Controller chaining <../example_12/doc/userdoc.rst>
   ဥပမာ ၁၃: စက်ရုပ်များစွာ <../example_13/doc/userdoc.rst>
   ဥပမာ ၁၄: state မပေးသော actuator ပါသော modular စက်ရုပ် <../example_14/doc/userdoc.rst>
   ဥပမာ ၁၅: controller manager များစွာ အသုံးပြုခြင်း <../example_15/doc/userdoc.rst>
   ဥပမာ ၁၆: chain ချထားသော controller ပါသော DiffBot <../example_16/doc/userdoc.rst>
   ဥပမာ ၁၇: diagnostics ထုတ်ပြန်သော Hardware Component ပါသော RRBot <../example_17/doc/userdoc.rst>
   ဥပမာ ၁၈: MuJoCo တွင် Open Duck Mini <../example_18/doc/userdoc.rst>
