:github_url: https://github.com/ros-controls/mujoco_ros2_control/blob/{REPOS_FILE_BRANCH}/doc/index.rst

=====================
mujoco_ros2_control
=====================

ဤသည်မှာ *ros2_control* controller architecture ကို `MuJoCo <https://mujoco.readthedocs.io>`__ ရူပဗေဒ simulation ဖြင့် ပေါင်းစည်းရန် ရည်ရွယ်သည့် ROS 2 ပက်ကေ့ဂျ် ဖြစ်သည်။

ဤပက်ကေ့ဂျ်တွင် MuJoCo ၏ `Simulate App <https://github.com/google-deepmind/mujoco/tree/main/simulate>`__ ကို လွှမ်းခြုံပြီး hardware interface များကို ထုတ်ပေးသည့် *ros2_control* system interface plugin ပါဝင်သည်။ ၤင်းက MJCF ဖြင့် ဖော်ပြထားသည့် သို့မဟုတ် URDF မှ ပြောင်းလဲထားသော robot များကို စံ ROS 2 control stack မှတစ်ဆင့် ထိန်းချုပ်နိုင်စေသည်။

အဓိကအင်္ဂါရပ်များ:

* MuJoCo အတွက် အပြည့်အစုံ *ros2_control* ``SystemInterface`` plugin
* MuJoCo မော်ဒယ်များကို အလိုအလျောက် ဖန်တီးရန် MJCF/URDF ပြောင်းလဲမှု tool များ
* စိတ်ကြိုက် publisher နှင့် service များဖြင့် simulation ကို ချဲ့ထွင်ရန် မိန့်မြိုက်နိုင်သော plugin စနစ်
* Force-torque sensor၊ IMU၊ camera နှင့် lidar အထောက်အပံ့
* ROS 2 service များဖြင့် အဆင့်ဆင့် simulation ထိန်းချုပ်မှု
* အခြေခံထိန်းချုပ်မှု၊ PID နှင့် transmission setup များပြသသော နမူနာ demo များ

ထည့်သွင်းခြင်း
============

Binary ပက်ကေ့ဂျ်များ
---------------

``mujoco_ros2_control`` ကို Ubuntu ပေါ်တွင် ROS 2 {DISTRO} အတွက် ထုတ်ဝေထားသည်။ အသုံးပြုရန် ``ros-{DISTRO}-mujoco-ros2-control`` ပက်ကေ့ဂျ်ကို ထည့်သွင်းပါ:

.. code-block:: shell

  sudo apt install ros-{DISTRO}-mujoco-ros2-control ros-{DISTRO}-mujoco-ros2-control-demos

Source မှ တည်ဆောက်ခြင်း
--------------------

နောက်ဆုံးအင်္ဂါရပ်များကို အသုံးပြုရန် သို့မဟုတ် စိတ်ကြိုက် MuJoCo ဗားရှင်းဖြင့် တည်ဆောက်ရန် source မှ တည်ဆောက်ပါ။
ဤပက်ကေ့ဂျ်ကို အခြေခံ MuJoCo ထည့်သွင်းမှုပေးသော ``mujoco_vendor`` ပက်ကေ့ဂျ် လိုအပ်သည်။

.. code-block:: shell

  mkdir -p ~/mujoco_ros2_control_ws/src
  cd ~/mujoco_ros2_control_ws/src
  git clone https://github.com/ros-controls/mujoco_ros2_control -b main
  git clone https://github.com/pal-robotics/mujoco_vendor -b master
  rosdep install -r --from-paths . --ignore-src --rosdistro $ROS_DISTRO -y
  cd ~/mujoco_ros2_control_ws
  colcon build

မြန်ဆန်စတင်ခြင်း
===========

ထည့်သွင်းပြီးနောက် workspace ကို source လုပ်ပြီး demo ကို လုပ်ဆောင်ပါ:

.. code-block:: shell

  source install/setup.bash
  ros2 launch mujoco_ros2_control_demos demo.launch.py

demo က MuJoCo Simulate ဝင်းဒိုးကို စမ်းသပ် robot နှင့် ဆက်ထားသော *ros2_control* stack ဖြင့် စတင်သည်။

URDF ထဲသို့ ros2_control tag ထည့်ခြင်း
================================

MuJoCo တွင် သင့် robot အတွက် *ros2_control* ကို အသုံးပြုရန် URDF ထဲသို့ ``MujocoSystemInterface`` plugin နှင့်
သင့် MJCF scene ဖိုင်ကို ညွှန်ပြသော ``<ros2_control>`` tag ထည့်ပါ:

.. code-block:: xml

  <ros2_control name="MujocoSystem" type="system">
    <hardware>
      <plugin>mujoco_ros2_control/MujocoSystemInterface</plugin>
      <param name="mujoco_model">$(find my_description)/description/scene.xml</param>
    </hardware>
    <joint name="joint1">
      <command_interface name="position"/>
      <state_interface name="position">
        <param name="initial_value">0.0</param>
      </state_interface>
      <state_interface name="velocity"/>
      <state_interface name="effort"/>
    </joint>
  </ros2_control>

compatibility လိုအပ်ချက်များကြောင့် ဤပက်ကေ့ဂျ်မှ အနည်းငယ် ပြင်ဆင်ထားသော ``ros2_control`` node ကို အသုံးပြုရမည်:

.. code-block:: python

  control_node = Node(
      package="mujoco_ros2_control",
      executable="ros2_control_node",
      output="both",
      parameters=[
          {"use_sim_time": True},
          controller_parameters,
      ],
  )

plugin parameter အပြည့်အစုံ၊ joint ထိန်းချုပ်မှု mode များ၊ gripper/mimic joint setup၊
sensor၊ camera နှင့် lidar configuration အတွက် အောက်တွင် ချိတ်ထားသော `Hardware Interface` documentation ကို ကြည့်ပါ။

URDF မှ MJCF ပြောင်းလဲမှု Tool
============================

MuJoCo က xacro/URDF များ၏ အင်္ဂါရပ်အပြည့်အစုံကို မပံ့ပိုးပါ။ robot description ဖိုင်များကို MJCF ပုံစံသို့
ပြောင်းလဲရာတွင် ကူညီရန် *အလွန်စမ်းသပ်ဆိုင်ရာ* ပြောင်းလဲမှု tool ကို ပံ့ပိုးထားသည်။

အသုံးပြုပုံအသေးစိတ်၊ parameter အညွှန်းနှင့် နမူနာများအတွက် အောက်တွင် ချိတ်ထားသော `URDF မှ MJCF ပြောင်းလဲခြင်း` documentation ကို ကြည့်ပါ။

mujoco_ros2_control_demos
==========================

နမူနာ launch ဖိုင်များကို ``mujoco_ros2_control_demos`` ပက်ကေ့ဂျ်တွင် ပံ့ပိုးထားသည်။

.. code-block:: shell

  # ထိန်းချုပ် interface များစွာပါသော အခြေခံ robot demo
  ros2 launch mujoco_ros2_control_demos 01_basic_robot.launch.py

  # runtime တွင် URDF မှ MJCF ဖန်တီးခြင်း
  ros2 launch mujoco_ros2_control_demos 02_mjcf_generation.launch.py

  # PID ထိန်းချုပ်မှု demo
  ros2 launch mujoco_ros2_control_demos 03_pid_control.launch.py

  # Transmission interface demo
  ros2 launch mujoco_ros2_control_demos 04_transmissions.launch.py

အထောက်အပံ့ဇယား
==============

.. list-table::
   :header-rows: 1

   * - ROS 2 Distribution
     - အခြေအနေ
   * - Humble
     - အထောက်အပံ့ရှိ
   * - Jazzy
     - Supported
   * - Rolling
     - အထောက်အပံ့ရှိ (development)

နောက်ထပ် Documentation
=====================

.. toctree::
   :titlesonly:

   Hardware Interface <../mujoco_ros2_control/docs/hardware_interface>
   URDF မှ MJCF ပြောင်းလဲခြင်း <../mujoco_ros2_control/docs/tools>
   မော်ဒယ်ပြုလုပ်ရန် အကြံပြုချက်များ <../mujoco_ros2_control/docs/modeling_tips>
   Tutorials <../mujoco_ros2_control_demos/doc/tutorials>
   Plugins <../mujoco_ros2_control_plugins/doc/plugins>
   MuJoCo Extension များ <../mujoco_extensions/doc/mujoco_extensions>
   တီထွင်သူများ လမ်းညွှန် <development>
