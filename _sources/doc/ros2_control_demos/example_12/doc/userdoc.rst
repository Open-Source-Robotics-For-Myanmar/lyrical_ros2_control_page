:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_12/doc/userdoc.rst

.. _ros2_control_demos_example_12_userdoc:

ဥပမာ ၁၂: RRBot ဖြင့် Controller chaining
===========================================

ဤဥပမာသည် ရိုးရှင်းသော chainable controller ရေးသားနည်းနှင့် လုပ်ဆောင်နိုင်သော controller chaining ဖန်တီးရန် ပေါင်းစည်းနည်းကို ပြသသည်။

*example_12* အတွက် controller chaining လုပ်ဆောင်ချက်ကို ပြသရန် ၃-linkage၊ ၂-joint လက်မောင်းဖြစ်သော RRBot (''Revolute-Revolute Manipulator Robot'') ကို အသုံးပြုမည်။

*example_12* အတွက် interface vector ကို input အဖြစ်ယူကာ ပြောင်းလဲမှုမရှိပဲ ထပ်ဆင့်ထုတ်ပေးသော ရိုးရှင်းသော chainable ros2_controller ကို အကောင်အထည်ဖော်ထားသည်။ ထိုကဲ့သို့ controller ကို ရိုးရှင်းစွာ ``passthrough_controller`` ဟု ခေါ်သည်။

.. include:: ../../doc/run_from_docker.rst

သင်တန်းအဆင့်များ
--------------------------

1. *RRBot* ဖော်ပြချက်များ ကောင်းစွာလုပ်ဆောင်ကြောင်း စစ်ရန် အောက်ပါ launch command များကို အသုံးပြုပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_12 view_robot.launch.py

   .. image:: rrbot.png
    :width: 400
    :alt: လှည့်ပတ်အဆစ်နှစ်ခုပါဝင်သည့် လက်မောင်းစက်ရုပ်

   ``joint_state_publisher_gui`` က *RRBot* configuration ပြောင်းရန် GUI ပေးသည်။ *RViz* တွင် ချက်ချင်းပြသသည်။


2. hardware interface ဖြင့် *RRBot* ကို စတင်ရန် terminal ဖွင့်ပြီး ROS2 workspace ကို source လုပ်ကာ launch file ကို အောက်ပါအတိုင်း လုပ်ဆောင်ပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_12 rrbot.launch.py

   launch file က စက်ရုပ် hardware နှင့် controller များကို ဖွင့်တင်ပြီး စတင်ကာ RViz ကို ဖွင့်သည်။ စတင်သည့် terminal တွင် hardware implementation မှ internal state များကို ပြသသော output များစွာ ရှိမည်။ *example_1* တွင် ပြောခဲ့သည့်အတိုင်း တူညီသော hardware interface ကို အသုံးပြုသည်။

   RViz တွင် လိမ္မော်ရောင်စတုဂံနှစ်ခုနှင့် အဝါရောင်စတုဂံတစ်ခု မြင်ရပါက အားလုံးကောင်းစွာ စတင်ထားသည်။ သေချာစေရန် RRBot မရွေ့မီ control system ကို စစ်ဆေးပါ။

3. controller များ လုပ်ဆောင်နေကြောင်း အောက်ပါအတိုင်း စစ်ပါ-

   .. code-block:: shell

    ros2 control list_controllers

   .. code-block:: shell

    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    joint2_position_controller[passthrough_controller/PassthroughController] active
    joint1_position_controller[passthrough_controller/PassthroughController] active

4. terminal အသစ်ဖွင့်ပြီး အောက်ပါတို့ကို လုပ်ဆောင်၍ hardware interface က ကောင်းစွာဖွင့်တင်ထားကြောင်း စစ်ပါ-

   .. code-block:: shell

    ros2 control list_hardware_interfaces

   output က အောက်ပါအတိုင်း ဖြစ်မည်-

   .. code-block:: shell

    command interfaces
          joint1/position [available] [claimed]
          joint1_position_controller/joint1/position [unavailable] [unclaimed]
          joint2/position [available] [claimed]
          joint2_position_controller/joint2/position [unavailable] [unclaimed]
    state interfaces
          joint1/position
          joint2/position

   ဤအဆင့်တွင် ``ros2 control list_hardware_interfaces`` ကို လုပ်ဆောင်သောအခါ controller များ၏ reference interface များကို ``command_interfaces`` အောက်တွင် စာရင်းပြထားသည်။

   * command interface ရှိ ``[available]`` marker က hardware interface အသုံးပြုနိုင်ပြီး command ပို့ရန် အသင့်ဖြစ်ကြောင်း ဖော်ပြသည်။

   * command interface ရှိ ``[claimed]`` marker က controller တွင် *RRBot* ကို ထိန်းချုပ်ခွင့်ရှိကြောင်း ဖော်ပြသည်။

   * command interface ရှိ ``[unavailable]`` marker က hardware interface အသုံးမပြုနိုင်၍ command မပို့နိုင်ကြောင်း ဖော်ပြသည်။ ဥပမာ actuator module ဖတ်ခြင်း သို့မဟုတ် ရေးခြင်း၌ အမှားတစ်ခုရှိပါက ယင်း၏ interface များသည် အလိုအလျောက် unavailable ဖြစ်သွားသည်။

   * command interface ရှိ ``[unclaimed]`` marker က ``joint1_position_controller`` နှင့် ``joint2_position_controller`` ရှိ reference interface များ chain mode မဝင်သေးကြောင်း ဖော်ပြသည်။ controller များ active ဖြစ်နေသဖြင့် ယင်းတို့၏ reference interface များကို chain လုပ်နိုင်သည်။

   .. note::

    chain controller များတွင် exposed reference interface ပါသော controller များ active ဖြစ်နေသော်လည်း command interface များသည် ``unavailable`` နှင့် ``unclaimed`` ဖြစ်သည်။ အဘယ်ကြောင့်ဆိုသော် ထို interface များသည် chained mode (အခြား controller က ထို interface ကို အသုံးပြုသောအခါ) တွင်သာ ``available`` ဖြစ်သောကြောင့်ဖြစ်သည်။ non-chained mode တွင် chain controller က subscriber များထံမှ reference များကို အသုံးပြုရမည်ဖြစ်၍ ``unavailable`` အဖြစ် သတ်မှတ်သည်။

5. controller chain အပြည့်အစုံကို စတင်ရန် terminal ဖွင့်ပြီး ROS2 workspace ကို source လုပ်ကာ launch file ကို အောက်ပါအတိုင်း လုပ်ဆောင်ပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_12 launch_chained_controllers.launch.py

   ဤ launch file က ``joint1_position_controller`` နှင့် ``joint2_position_controller`` နှစ်ခုလုံး၏ reference interface များကို အသုံးပြုပြီး တစ်ခုတည်းသို့ စုစည်းသော ``position_controller`` ကို စတင်သည်။ ထို့နောက် ``forward_position_controller`` က ``position_controller`` ရှိ reference interface များကို အသုံးပြုပြီး *RRBot* joint များကို ထိန်းချုပ်သည်။

   .. note::

    ဒုတိယအဆင့် ``position_controller`` ကို demo အတွက်သာ ထည့်ထားခြင်းဖြစ်သည်။ သို့သော် chainable controller အသစ်ကို configure လုပ်၍ ``joint1_position_controller`` နှင့် ``joint2_position_controller`` နှစ်ခုလုံး၏ reference interface များကို တိုက်ရိုက်ထိန်းချုပ်နိုင်သည်။

6. controller အသစ်များ လုပ်ဆောင်နေကြောင်း အောက်ပါအတိုင်း စစ်ပါ-

   .. code-block:: shell

    ros2 control list_controllers

   .. code-block:: shell

    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    joint2_position_controller[passthrough_controller/PassthroughController] active
    joint1_position_controller[passthrough_controller/PassthroughController] active
    position_controller [passthrough_controller/PassthroughController] active
    forward_position_controller[forward_command_controller/ForwardCommandController] active

7. terminal အသစ်ဖွင့်ပြီး အောက်ပါတို့ကို လုပ်ဆောင်၍ interface များ ကောင်းစွာဖွင့်တင်ထားကြောင်း ယခု စစ်ပါ-

   .. code-block:: shell

    ros2 control list_hardware_interfaces

   output က အောက်ပါအတိုင်း ဖြစ်မည်-

   .. code-block:: shell

    command interfaces
          joint1/position [available] [claimed]
          joint1_position_controller/joint1/position [available] [claimed]
          joint2/position [available] [claimed]
          joint2_position_controller/joint2/position [available] [claimed]
          position_controller/joint1_position_controller/joint1/position [available] [claimed]
          position_controller/joint2_position_controller/joint2/position [available] [claimed]
    state interfaces
          joint1/position
          joint2/position

   ဤအဆင့်တွင် controller အားလုံး၏ reference interface များကို ``ros2 control list_hardware_interfaces`` လုပ်ဆောင်လျှင် ``command_interfaces`` အောက်တွင် ``available`` နှင့် ``claimed`` အဖြစ် စာရင်းပြရမည်။ command interface ရှိ ``[claimed]`` marker က controller တွင် *RRBot* ကို ထိန်းချုပ်ခွင့်ရှိကြောင်း ဖော်ပြသည်။

8. အထက်ပါ output ရပါက *Forward Command Controller* သို့ command ပို့နိုင်သည်-

   .. code-block:: shell

    ros2 topic pub /forward_position_controller/commands std_msgs/msg/Float64MultiArray "data:
    - 0.5
    - 0.5"

   *RViz* တွင် လိမ္မော်နှင့် အဝါရောင်အကွက်များ ရွေ့လျားနေသည်ကို မြင်ရမည်။
   ထို့ပြင် launch file စတင်ထားသော terminal တွင် ပြောင်းလဲနေသော state များကိုလည်း မြင်ရမည် (ဥပမာ)-

   .. code-block:: shell

    [ros2_control_node-1] [INFO] [1721766407.439574931] [controller_manager.resource_manager.hardware_component.system.RRBot]: Writing commands:
    [ros2_control_node-1]   0.50 for joint 'joint1'
    [ros2_control_node-1]   0.50 for joint 'joint2'

   ``/joint_states`` topic ကို echo လုပ်ပါက စက်ရုပ်၏ simulated state များဖြစ်သော အလားတူတန်ဖိုးများကို ရရှိမည်-

   .. code-block:: shell

    ros2 topic echo /joint_states

   ``forward_position_controller`` သို့ ပို့သော command များကို ကောင်းစွာထပ်ဆင့်ပေးပို့ပြီး *RRBot* hardware interface တွင် ပြန်လည်ဖော်ပြသဖြင့် controller chaining က အလုပ်လုပ်နေကြောင်း ရှင်းလင်းစွာ ပြသည်။


ဤ demo တွင် အသုံးပြုသော ဖိုင်များ
-------------------------

- Launch ဖိုင်များ:

  + Hardware အတွက်: `rrbot.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_12/bringup/launch/rrbot.launch.py>`__
  + Controller အတွက်: `rrbot.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_12/bringup/launch/launch_chained_controllers.launch.py>`__
- ROS 2 Controller: `passthrough_controller.cpp <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_12/controllers/src/passthrough_controller.cpp>`__
- Controller များ၏ YAML ဖိုင်: `rrbot_controllers.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_12/bringup/config/rrbot_chained_controllers.yaml>`__
- URDF ဖိုင်: `rrbot.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_12/description/urdf/rrbot.urdf.xacro>`__

  + ဖော်ပြချက်: `rrbot_description.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/urdf/rrbot_description.urdf.xacro>`__
  + ``ros2_control`` tag: `rrbot.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_12/description/ros2_control/rrbot.ros2_control.xacro>`__
- RViz ပြင်ဆင်သတ်မှတ်မှု: `rrbot.rviz <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/rviz/rrbot.rviz>`__
- ဟာ့ဒ်ဝဲ interface plugin: `rrbot.cpp <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_12/hardware/rrbot.cpp>`__


ဤ demo မှ controller များ
--------------------------
- ``Joint State Broadcaster`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/joint_state_broadcaster>`__): :ref:`doc <joint_state_broadcaster_userdoc>`
- ``Forward Command Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/forward_command_controller>`__): :ref:`doc <forward_command_controller_userdoc>`
