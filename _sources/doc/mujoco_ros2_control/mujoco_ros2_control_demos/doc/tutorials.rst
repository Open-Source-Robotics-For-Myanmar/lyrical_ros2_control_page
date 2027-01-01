Demos နှင့် Tutorials
===================

``mujoco_ros2_control_demos`` ပက်ကေ့ဂျ်တွင် MuJoCo ကို ``ros2_control`` နှင့် အသုံးပြုပုံကို ပြသသော အသင့်လျှောက်နိုင်သော tutorial များ ပါဝင်သည်။
tutorial တစ်ခုစီသည် ယခင် tutorial အပေါ် အခြေခံပြီး concept အသစ်ကို မိတ်ဆက်သည်။

.. note::

tutorial အားလုံးတွင် MuJoCo visualizer ဝင်းဒိုးမပါဘဲ လုပ်ဆောင်ရန် ``headless:=true`` argument ကို အသုံးပြုနိုင်သည်:

   .. code-block:: bash

      ros2 launch mujoco_ros2_control_demos 01_basic_robot.launch.py headless:=true

.. tip::

MuJoCo viewer အတွင်း UI panel များကို :kbd:`Tab` သို့မဟုတ် :kbd:`Shift+Tab` ဖြင့် ဖွင့်ပိတ်နိုင်သည်။
စံ MuJoCo ကီးဘုတ်အတိုကောက်အားလုံး ရရှိနိုင်သည်။ အတိုချုံးအညွှန်းအတွက် :kbd:`F1` ကို နှိပ်ပါ။


Tutorial 1: အခြေခံ Robot
-----------------------

အလွယ်ဆုံး ပြင်ဆင်မှုမှာ ကြိုတင်သတ်မှတ်ထားသော MJCF မော်ဒယ်ဖြင့် position controller များပါသော link နှစ်ခုတပ် arm ကို စတင်ခြင်းဖြစ်သည်။

.. code-block:: bash

   ros2 launch mujoco_ros2_control_demos 01_basic_robot.launch.py

**အဓိကအကြောင်းအရာများ:** ကြိုတင်သတ်မှတ် MJCF loading၊ အခြေခံ ``ros2_control`` ပေါင်းစည်းမှု၊ position ထိန်းချုပ်မှု။

**အရင်းအမြစ်များ:** ``demo_resources/scenes/scene.xml``, ``demo_resources/robot/test_robot.xml``


Tutorial 2: Runtime တွင် MJCF ဖန်တီးခြင်း
---------------------------------------

ပြောင်းလဲမှု script ကို အသုံးပြု၍ runtime တွင် URDF မှ MJCF မော်ဒယ်များ ဖန်တီးပုံကို ပြသသည်။

.. code-block:: bash

   # ပြင်ပ input ဖိုင်များ အသုံးပြုခြင်း
   ros2 launch mujoco_ros2_control_demos 02_mjcf_generation.launch.py

   # URDF ထဲတွင် embed လုပ်ထားသော mujoco_inputs အသုံးပြုခြင်း
   ros2 launch mujoco_ros2_control_demos 02_mjcf_generation.launch.py use_urdf_inputs:=true

**အဓိကအကြောင်းအရာများ:** Runtime URDF→MJCF ပြောင်းလဲမှု၊ ``<mujoco_inputs>`` tag များ၊ ပြင်ပ input ဖိုင်များ။

**အရင်းအမြစ်များ:** ``demo_resources/mjcf_generation/test_inputs.xml``, ``demo_resources/scenes/scene_info.xml``

URDF မှ MJCF ပြောင်းလဲသည့် tool အတွက် အသေးစိတ် documentation ကို :doc:`../../mujoco_ros2_control/docs/tools` တွင် ကြည့်ပါ။


Tutorial 3: PID ထိန်းချုပ်မှု
------------------------

velocity/effort control mode များအတွက် motor actuator တပ်ဆင်ထားသော PID controller များကို ပြသသည်။

.. code-block:: bash

   ros2 launch mujoco_ros2_control_demos 03_pid_control.launch.py

**အဓိကအကြောင်းအရာများ:** PID gain configuration၊ motor actuator များ၊ velocity/effort ထိန်းချုပ်မှု။

**အရင်းအမြစ်များ:** ``demo_resources/pid_control/test_robot_pid.xml``, ``config/mujoco_pid.yaml``

hardware-interface parameter အားလုံး၊ ``pids_config_file`` အပါအဝင်၊ ကို :doc:`../../mujoco_ros2_control/docs/hardware_interface` တွင် ကြည့်ပါ။


Tutorial 4: Transmission များ
--------------------------

mechanical reduction ratio ပါသော ``ros2_control`` transmission များကို ပြသသည်။

.. code-block:: bash

   ros2 launch mujoco_ros2_control_demos 04_transmissions.launch.py

**အဓိကအကြောင်းအရာများ:** ``DifferentialTransmission`` interface၊ mechanical reduction၊ actuator မှ joint သို့ mapping။

**အရင်းအမြစ်များ:** ``use_transmissions:=true`` ဖြင့် ``demo_resources/robot/test_robot.urdf``


Tutorial 5: Base Velocity Plugin
---------------------------------

``BaseVelocityPlugin`` ဖြင့် mobile/floating-base robot ကို မောင်းနှင်ပုံကို ပြသသည်။ 1-DOF arm ပါသော free-floating
wheeled chassis (MJCF ``<freejoint>``) ကို စက်ဝန်းတစ်ခုစီတွင် chassis free-joint ``qvel`` သို့ တိုက်ရိုက်
hard velocity override အဖြစ် အသုံးပြု၍ ``cmd_vel`` topic မှ မောင်းနှင်သည်။
wheel နှင့် ground friction သုညဖြစ်ရာ propulsion အတွက် wheel-ground contact ကို လုံးဝ မသုံးတော့ဘဲ
friction အပေါ် မူတည်တော့သည်။

.. warning::

   override က kinematic ဖြစ်သောကြောင့် ၎င်းသည် contact solver ထက် ပိုမိုဦးစားပေးသည်။ scene ရှိ
   wall သည် base ကို **မတားနိုင်**—collision မရှိသလို တုံ့ပြန်နိုင်သည်။ contact ဖြင့် မရပ်ဘဲ
   ၎င်းကို တွန်းဖယ် သို့မဟုတ် တက်မည်။ collision ရှိမရှိတိုင်း commanded velocity ကို စက်ဝန်းတစ်ခုစီတွင်
   ပြန်သတ်မှတ်သည်။ ၎င်းသည် တိကျပြီး disturbance-immune velocity tracking အတွက် trade-off ဖြစ်သည်။
   အသေးစိတ်ကို ``BaseVelocityPlugin`` documentation တွင် ကြည့်ပါ။

.. code-block:: bash

   ros2 launch mujoco_ros2_control_demos 05_base_velocity_plugin.launch.py

   # အခြား terminal တွင် base ကို မောင်းနှင်ရန်:
   ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.5}, angular: {z: 0.2}}" --rate 10

**Disturbance ခုခံနိုင်မှု**: တပ်ဆင်ထားသော arm ကို လှုပ်ရှားခြင်းက ground friction နှင့် မဆိုင်ဘဲ
joint တစ်ဆင့် တဆင့် base သို့ reaction force/torque ကို ဖန်တီးသည်။
``BaseVelocityPlugin`` က base ကို servoing မလုပ်ဘဲ driven DOF များကို တိုက်ရိုက် override လုပ်သောကြောင့်
ဤ reaction သည် base အရှိန်အပေါ် *လုံးဝ သက်ရောက်မှုမရှိပါ*—ခန့်မှန်းချေမဟုတ်ဘဲ တိကျစွာ မရှိပါ။
၎င်းကြောင့် ``cmd_vel`` မရှိလျှင် arm ရွှေ့နေစဉ် base တည်နေရာတွင် တိကျစွာ ရှိနေမည်။
arm joint ကို continuous spin မဟုတ်ဘဲ back-and-forth sweep အဖြစ် range ချုပ်ထားသည်:

.. code-block:: bash

   ros2 topic pub /arm_position_controller/commands std_msgs/msg/Float64MultiArray "data: [0.7]"
   ros2 topic pub /arm_position_controller/commands std_msgs/msg/Float64MultiArray "data: [-0.7]"

**အဓိကအကြောင်းအရာများ:** ``BaseVelocityPlugin`` free-joint velocity override၊ MJCF
``<freejoint>`` body ကို မောင်းနှင်ခြင်း၊ ရွှေ့နေသော တပ်ဆင် joint ထံမှ reaction force ခုခံနိုင်မှု၊ floating-base
odometry (``odom_free_joint_name``)။

**အရင်းအမြစ်များ:** ``demo_resources/scenes/scene_mobile_base.xml``, ``demo_resources/mobile_base/mobile_base.xml``,
``demo_resources/mobile_base/mobile_base.urdf``, ``config/mujoco_ros2_control_plugins_base_velocity.yaml``

``BaseVelocityPlugin`` parameter အပြည့်အစုံကို :doc:`../../mujoco_ros2_control_plugins/doc/plugins` တွင် ကြည့်ပါ။


ပေါင်းစပ် Demo
-------------

``demo.launch.py`` ဖိုင်သည် အင်္ဂါရပ်များစွာကို ပေါင်းစပ်ထားပြီး နောက်ထပ် compatibility နှင့်
integration testing အတွက် ဆက်လက်သိမ်းထားသည်:

.. code-block:: bash

   ros2 launch mujoco_ros2_control_demos demo.launch.py
   ros2 launch mujoco_ros2_control_demos demo.launch.py use_pid:=true
   ros2 launch mujoco_ros2_control_demos demo.launch.py use_mjcf_from_topic:=true
   ros2 launch mujoco_ros2_control_demos demo.launch.py test_transmissions:=true


Robot ကို ထိန်းချုပ်ခြင်း
---------------------

tutorial တစ်ခုမဆို လုပ်ဆောင်နေသည့်အခါ စံ ROS 2 CLI tool များဖြင့် command ပို့ပြီး state ကို စစ်ဆေးနိုင်သည်:

.. code-block:: bash

   # joint positions ကို သတ်မှတ်ခြင်း (joint1, joint2)
   ros2 topic pub /position_controller/commands std_msgs/msg/Float64MultiArray "data: [0.5, -0.5]"

   # gripper ကို ထိန်းချုပ်ခြင်း
   ros2 topic pub /gripper_controller/commands std_msgs/msg/Float64MultiArray "data: [-0.02]"

   # joint state များကို စောင့်ကြည့်ခြင်း
   ros2 topic echo /joint_states


Package ဖွဲ့စည်းပုံ
-----------------

.. code-block:: text

   mujoco_ros2_control_demos/
   ├── launch/
   │   ├── 01_basic_robot.launch.py         # Tutorial 1
   │   ├── 02_mjcf_generation.launch.py     # Tutorial 2
   │   ├── 03_pid_control.launch.py         # Tutorial 3
   │   ├── 04_transmissions.launch.py       # Tutorial 4
   │   ├── 05_base_velocity_plugin.launch.py # Tutorial 5
   │   └── demo.launch.py                  # Combined demo
   ├── config/
   │   ├── controllers.yaml                        # Controller configuration
   │   ├── mujoco_pid.yaml                         # PID gains (Tutorial 3)
   │   ├── controllers_base_velocity.yaml          # joint_state_broadcaster + arm_position_controller (Tutorial 5)
   │   └── mujoco_ros2_control_plugins_base_velocity.yaml  # BaseVelocityPlugin config (Tutorial 5)
   └── demo_resources/
       ├── robot/
       │   ├── test_robot.urdf          # Shared URDF description
       │   └── test_robot.xml           # MJCF robot model
       ├── scenes/
       │   ├── scene.xml                # Basic scene (Tutorial 1, 4)
       │   ├── scene_pid.xml            # PID scene (Tutorial 3)
       │   ├── scene_info.xml           # Scene generation info
       │   └── scene_mobile_base.xml    # Mobile base + wall obstacle (Tutorial 5)
       ├── mjcf_generation/
       │   └── test_inputs.xml          # MJCF conversion inputs (Tutorial 2)
       ├── pid_control/
       │   └── test_robot_pid.xml       # Robot with motor actuators
       └── mobile_base/
           ├── mobile_base.xml          # MJCF chassis with freejoint (Tutorial 5)
           └── mobile_base.urdf         # Minimal URDF, no ros2_control joints (Tutorial 5)
