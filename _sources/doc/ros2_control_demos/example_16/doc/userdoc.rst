:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_16/doc/userdoc.rst

.. _ros2_control_demos_example_16_userdoc:

********************************
Chain ချထားသော Controller များပါသော DiffBot
********************************

diff_drive_controller နှင့် pid_controllers အသုံးပြု၍ differential drive စက်ရုပ်ကို ထိန်းချုပ်သော chain controller များ ဖန်တီးနည်းကို ဤဥပမာက ပြသသည်။ ၎င်းသည် *example_2* ကို တိုးချဲ့ထားခြင်းဖြစ်သည်။ မဖတ်ရသေးပါက *example_2* အတွက် ညွှန်ကြားချက်များကို :ref:`ros2_control_demos_example_2_userdoc` တွင် ရှာဖွေနိုင်သည်။ ဤဥပမာမစမီ ထိုသင်တန်းရှိ အဆင့်များကို အရင်လိုက်နာရန် အကြံပြုသည်။

ဤဥပမာသည် :ref:`controller_chaining` တွင် ဖော်ပြထားသည့် controller chaining ကို ပြသသည်။ Control chain က diff_drive_controller မှ PID controller နှစ်ခုကိုဖြတ်၍ DiffBot hardware သို့ စီးဆင်းသည်။ diff_drive_controller က လိုချင်သော စက်ရုပ် twist ကို wheel velocity command များသို့ ပြောင်းလဲပြီး PID controller များက wheel velocity များကို တိုက်ရိုက်ထိန်းချုပ်ရန် ထပ်ဆင့်လုပ်ဆောင်သည်။ ထို့ပြင် PID controller များအတွက် feedforward mode ကို မည်သို့ဖွင့်မည်ကိုလည်း ပြသသည်။

ဤဥပမာသည် controller state များကို မြင်ယောင်ဖော်ရန် plotjuggler ကို မည်သို့အသုံးပြုမည်ကိုလည်း ပြသသည်။

*DiffBot* URDF ဖိုင်များကို ``description/urdf`` ဖိုင်တွဲတွင် တွေ့နိုင်သည်။

.. include:: ../../doc/run_from_docker.rst


သင်တန်းအဆင့်များ
--------------------------

1. *DiffBot* ဥပမာကို စတင်ရန် terminal ဖွင့်ပြီး ROS2 workspace ကို source လုပ်ကာ launch file ကို အောက်ပါအတိုင်း လုပ်ဆောင်ပါ-

  .. code-block:: shell

    ros2 launch ros2_control_demo_example_16 diffbot.launch.py

  launch file က စက်ရုပ် hardware နှင့် controller များကို ဖွင့်တင်ပြီး စတင်ကာ *RViz* ကို ဖွင့်သည်။
  စတင်သည့် terminal တွင် hardware implementation မှ internal state များကို ပြသသော output များစွာရှိမည်။
  ထိုထုတ်ယူမှုများကို demo အတွက်သာ ထည့်ထားခြင်းဖြစ်သည်။ hardware interface implementation တွင် terminal သို့ ထုတ်ယူခြင်းကို အတတ်နိုင်ဆုံး ရှောင်သင့်သည်။

  *RViz* တွင် လိမ္မော်ရောင်အိမ်ရာမြင်ရပါက အားလုံးကောင်းစွာ စတင်ထားသည်။ *DiffBot* မရွေ့မီ control system ကို စစ်ဆေးကြပါစို့။

2. controller များကို စစ်ဆေးပါ-

  .. code-block:: shell

    ros2 control list_controllers

  အောက်ပါအတိုင်း ရမည်-

  .. code-block:: shell

    joint_state_broadcaster          joint_state_broadcaster/JointStateBroadcaster  active
    diffbot_base_controller          diff_drive_controller/DiffDriveController      active
    pid_controller_right_wheel_joint pid_controller/PidController                   active
    pid_controller_left_wheel_joint  pid_controller/PidController                   active

3. terminal အသစ်ဖွင့်ပြီး အောက်ပါတို့ကို လုပ်ဆောင်၍ hardware interface ကို စစ်ဆေးပါ-

  .. code-block:: shell

    ros2 control list_hardware_interfaces

  အောက်ပါအတိုင်း ရမည်-

  .. code-block:: shell

    command interfaces
      diffbot_base_controller/angular/velocity [unavailable] [unclaimed]
      diffbot_base_controller/linear/velocity [unavailable] [unclaimed]
      left_wheel_joint/velocity [available] [claimed]
      pid_controller_left_wheel_joint/left_wheel_joint/velocity [available] [unclaimed]
      pid_controller_right_wheel_joint/right_wheel_joint/velocity [available] [unclaimed]
      right_wheel_joint/velocity [available] [claimed]
    state interfaces
      left_wheel_joint/position
      left_wheel_joint/velocity
      pid_controller_left_wheel_joint/left_wheel_joint/velocity
      pid_controller_right_wheel_joint/right_wheel_joint/velocity
      right_wheel_joint/position
      right_wheel_joint/velocity


  command interface ရှိ ``[claimed]`` marker က controller တွင် *DiffBot* ကို ထိန်းချုပ်ခွင့်ရှိကြောင်း ဖော်ပြသည်။ pid_controller မှ left wheel နှင့် right wheel အတွက် ``[claimed]`` interface နှစ်ခုရှိသည်။ ထို interface များကို diff_drive_controller က ရည်ညွှန်းထားသည်။ ထို့ကြောင့် diff_drive_controller က ထို interface များသို့ command ပို့နိုင်သည်။ ထိုအရာများ မြင်ရပါက controller chaining အောင်မြင်သွားပြီဖြစ်သည်။

  diff_drive_controller မှ angular velocity နှင့် linear velocity အတွက် ``[unclaimed]`` interface နှစ်ခုလည်းရှိသည်။ chainable ဖြစ်သောကြောင့် diff_drive_controller က ထို interface များကို ပေးထားခြင်းဖြစ်သည်။ ဤဥပမာတွင် အသုံးမပြုသဖြင့် လျစ်လျူရှုနိုင်သည်။

4. pid_controller လုပ်ဆောင်မှုကို ကြည့်ရန် controller_state topic ကို subscribe လုပ်ပါ၊ ဥပမာ pid_controller_left_wheel_joint/controller_state topic။

  .. code-block:: shell

    ros2 topic echo /pid_controller_left_wheel_joint/controller_state

5. စက်ရုပ်ကို ရွေ့ရန် command ပို့ရန် အသင့်ဖြစ်ပြီ။ terminal အသစ်ဖွင့်ပြီး အောက်ပါတို့ကို လုပ်ဆောင်၍ *Diff Drive Controller* သို့ command ပို့ပါ-

  .. code-block:: shell

    ros2 topic pub --rate 10 /cmd_vel geometry_msgs/msg/TwistStamped "
      header: auto
      twist:
        linear:
          x: 0.7
          y: 0.0
          z: 0.0
        angular:
          x: 0.0
          y: 0.0
          z: 1.0"

  *RViz* တွင် စက်ရုပ်သည် အဝိုင်းပတ်ရွေ့နေသည်ကို မြင်ရမည်။

6. launch file စတင်ထားသော terminal တွင် wheel များသို့ ပေးပို့သော command များနှင့် ပန်းတိုင် velocity သို့ တဖြည်းဖြည်း တည်ငြိမ်သွားပုံကို အောက်ပါ output နှင့်အလားတူ မြင်ရမည်-

  .. code-block:: shell

    [ros2_control_node-1] [INFO] [1739860498.634431841] [controller_manager.resource_manager.hardware_component.system.DiffBot]: Reading states:
    [ros2_control_node-1] 	 position 5.78 and velocity 27.52 for 'right_wheel_joint/position'!
    [ros2_control_node-1] 	 position 5.23 and velocity 24.90 for 'left_wheel_joint/position'!
    [ros2_control_node-1] [INFO] [1739860498.634800954] [controller_manager.resource_manager.hardware_component.system.DiffBot]: Writing commands:
    [ros2_control_node-1] 	command 35.55 for 'right_wheel_joint/velocity'!
    [ros2_control_node-1] 	command 32.16 for 'left_wheel_joint/velocity'!
    [ros2_control_node-1] [INFO] [1739860499.234393780] [controller_manager.resource_manager.hardware_component.system.DiffBot]: Reading states:
    [ros2_control_node-1] 	 position 36.99 and velocity 60.61 for 'right_wheel_joint/position'!
    [ros2_control_node-1] 	 position 33.19 and velocity 53.17 for 'left_wheel_joint/position'!
    [ros2_control_node-1] [INFO] [1739860499.234812092] [controller_manager.resource_manager.hardware_component.system.DiffBot]: Writing commands:
    [ros2_control_node-1] 	command 60.53 for 'right_wheel_joint/velocity'!
    [ros2_control_node-1] 	command 52.27 for 'left_wheel_joint/velocity'!


7. controller_state topic ကို subscribe လုပ်ထားသော terminal သို့ ပြန်သွားပြီး ပြောင်းလဲနေသော state များကို ကြည့်ပါ။

  .. code-block:: shell

    ---
    header:
      stamp:
        sec: 1739860821
        nanosec: 314185285
      frame_id: ''
    dof_states:
    - name: left_wheel_joint
      reference: 18.967273133333336
      feedback: 13.294059091678035
      feedback_dot: 0.0
      error: 5.673214041655301
      error_dot: 0.0
      time_step: 0.100077098
      output: 24.857442270936623
    ---
    header:
      stamp:
        sec: 1739860821
        nanosec: 414126639
      frame_id: ''
    dof_states:
    - name: left_wheel_joint
      reference: 25.296198783333335
      feedback: 19.8859538167493
      feedback_dot: 0.0
      error: 5.410244966584035
      error_dot: 0.0
      time_step: 0.099941354
      output: 32.090205119481226


DiffBot wheel velocity နှင့် command များ၏ convergence ကို မြင်ယောင်ဖော်ခြင်း
---------------------------------------------------------------------

အောက်ပါအပိုင်းတွင် PID controller များမှ DiffBot wheel velocity နှင့် command များ၏ convergence ကို ကြည့်ရန် *plotjuggler* ကို အသုံးပြုမည်။

*plotjuggler* သည် open-source data visualization tool ဖြစ်ပြီး ROS2 community မှ ကျယ်ပြန့်စွာ အသုံးပြုသည်။ ထည့်သွင်းထားခြင်းမရှိပါက `plotjuggler website <https://github.com/facontidavide/PlotJuggler>`__ တွင် ညွှန်ကြားချက်များ ရှာဖွေနိုင်သည်။


ရှေ့မဆက်မီ terminal မှ ယခင်အဆင့်များကို ရပ်ပြီး အစမှ ပြန်စပါ။

1. *DiffBot* ဥပမာကို စတင်ရန် terminal ဖွင့်ပြီး ROS2 workspace ကို source လုပ်ကာ launch file ကို အောက်ပါအတိုင်း လုပ်ဆောင်ပါ-

  .. code-block:: shell

    ros2 launch ros2_control_demo_example_16 diffbot.launch.py

  ယခင်အတိုင်း *RViz* တွင် လိမ္မော်ရောင်အိမ်ရာမြင်ရပါက အားလုံးကောင်းစွာ စတင်ထားသည်။

2. ပေးထားသော layout ဖိုင် (plotjuggler.xml) ဖြင့် plotjuggler ကို စတင်ရန် terminal အသစ်ဖွင့်ပြီး အောက်ပါ command ကို လုပ်ဆောင်ပါ-

  .. code-block:: shell

    ros2 run plotjuggler plotjuggler --layout $(ros2 pkg prefix ros2_control_demo_example_16 --share)/config/plotjuggler.xml

  ထို့နောက် dialog များအနည်းငယ် ပေါ်လာမည်။ ဥပမာ-

  .. code-block:: shell

    Start the previously used streaming plugin?

    ROS2 Topic Subscriber

  ပထမ dialog တွင် 'Yes' နှင့် နောက်တစ်ဆင့် dialog နှစ်ခုတွင် 'OK' ကိုနှိပ်ပါက plotjuggler window ပေါ်လာမည်။

3. plotjuggler မှ controller state နှင့် command များကို အောက်ပါပုံနှင့်အလားတူ plot လုပ်ပြထားသည်ကို တွေ့ရမည်။ ပုံအရ DiffBot wheel velocity နှင့် PID controller command များသည် ပန်းတိုင် velocity သို့ အလွန်မြန်ဆန်စွာ convergence ဖြစ်သည်။

  .. image:: diffbot_velocities.png
    :width: 400
    :alt: DiffBot ၏ velocity နှင့် command များကို PlotJuggler ဖြင့် မြင်ယောင်ပြသထားပုံ

4. ``diffbot_chained_controllers.yaml`` ဖိုင်ရှိ ``gains`` ကို တန်ဖိုးများပြောင်းပြီး အထက်ပါအဆင့်များကို ထပ်လုပ်ကာ pid_controller command များအပေါ် အကျိုးသက်ရောက်မှုကို ကြည့်ပါ။ ဥပမာ right wheel ရှိ ``feedforward_gain`` ကို 0.50 သို့ ပြောင်းရန် အောက်ပါ command ကို အသုံးပြုနိုင်သည်-

  .. code-block:: shell

    ros2 param set /pid_controller_right_wheel_joint gains.right_wheel_joint.feedforward_gain 0.50


ဤ demo တွင် အသုံးပြုသော ဖိုင်များ
--------------------------

* Launch ဖိုင်: `diffbot.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_16/bringup/launch/diffbot.launch.py>`__
* Controller များ၏ YAML ဖိုင်: `diffbot_chained_controllers.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_16/bringup/config/diffbot_chained_controllers.yaml>`__
* URDF ဖိုင်: `diffbot.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_16/description/urdf/diffbot.urdf.xacro>`__

  * ဖော်ပြချက်: `diffbot_description.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/diffbot/urdf/diffbot_description.urdf.xacro>`__
  * ``ros2_control`` tag: `diffbot.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_16/description/ros2_control/diffbot.ros2_control.xacro>`__

* RViz ပြင်ဆင်သတ်မှတ်မှု: `diffbot.rviz <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/diffbot/rviz/diffbot.rviz>`__

* ဟာ့ဒ်ဝဲ interface plugin: `diffbot_system.cpp <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_16/hardware/diffbot_system.cpp>`__

ဤ demo မှ controller များ
--------------------------

* ``Joint State Broadcaster`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/joint_state_broadcaster>`__): :ref:`doc <joint_state_broadcaster_userdoc>`
* ``Diff Drive Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/diff_drive_controller>`__): :ref:`doc <diff_drive_controller_userdoc>`
* ``pid_controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/pid_controller>`__): :ref:`doc <pid_controller_userdoc>`
