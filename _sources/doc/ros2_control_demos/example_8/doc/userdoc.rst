:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_8/doc/userdoc.rst

.. _ros2_control_demos_example_8_userdoc:

********************************************************************************
ဥပမာ ၈: transmission interface ထုတ်ဖော်ထားသော စက်မှုစက်ရုပ်များ
********************************************************************************

*RRBot* (''Revolute-Revolute Manipulator Robot'') သည် လုပ်ဆောင်ချက်အမျိုးမျိုးကို ပြသရန် အသုံးပြုမည့် ၃-linkage၊ ၂-joint ရှိသော ရိုးရှင်းသော လက်မောင်းဖြစ်သည်။

ဤဥပမာတွင် joint နှစ်ခုစလုံးသည် ထုတ်ဖော်ထားသော transmission interface ကို အသုံးပြုသည်-

  * စက်ရုပ် control box နှင့် ဆက်သွယ်ရန် proprietary API ကို အသုံးပြုသည်။
  * joint အားလုံး၏ ဒေတာကို တစ်ပြိုင်နက် ဖလှယ်သည်။

.. include:: ../../doc/run_from_docker.rst

သင်တန်းအဆင့်များ
--------------------------

1. *RRBot* ဖော်ပြချက်များ ကောင်းစွာလုပ်ဆောင်ကြောင်း စစ်ရန် အောက်ပါ launch command များကို အသုံးပြုပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_8 view_robot.launch.py

   .. note::

    Terminal တွင် အောက်ပါ output ရခြင်းသည် ပုံမှန်ဖြစ်သည်- ``Warning: Invalid frame ID "odom" passed to canTransform argument target_frame - frame does not exist``။
    ၎င်းသည် ``joint_state_publisher_gui`` node စတင်ရန် အချိန်အနည်းငယ်လိုအပ်သောကြောင့် ဖြစ်သည်။
    ``joint_state_publisher_gui`` က RRBot configuration ပြောင်းနိုင်သော GUI ပေးသည်။ *RViz* တွင် ချက်ချင်းပြသသည်။

2. *RRBot* ဥပမာကို စတင်ရန် terminal ဖွင့်ပြီး ROS2 workspace ကို source လုပ်ကာ launch file ကို အောက်ပါအတိုင်း လုပ်ဆောင်ပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_8 rrbot_transmissions_system_position_only.launch.py

   launch file က စက်ရုပ် hardware၊ controller များကို ဖွင့်တင်ပြီး စတင်ကာ *RViz* ကို ဖွင့်သည်။
   စတင်သည့် terminal တွင် hardware implementation မှ internal state များကို ပြသသော output များစွာရှိမည်။
   ၎င်းသည် demo သက်သက်သာဖြစ်ပြီး hardware interface implementation တွင် လျော့ပါးအောင် ရှောင်သင့်သည်။

   *RViz* တွင် လိမ္မော်ရောင်စတုဂံနှစ်ခုနှင့် အဝါရောင်စတုဂံတစ်ခု မြင်ရပါက အားလုံးကောင်းစွာ စတင်ထားသည်။
   သေချာစေရန် *RRBot* မရွေ့မီ control system ကို စစ်ဆေးပါ။

3. terminal အသစ်ဖွင့်ပြီး hardware interface က ကောင်းစွာဖွင့်တင်ထားကြောင်း စစ်ရန် အောက်ပါတို့ကို လုပ်ဆောင်ပါ-

   .. code-block:: shell

    ros2 control list_hardware_interfaces

   .. code-block:: shell

    command interfaces
          joint1/position [available] [claimed]
          joint2/position [available] [claimed]
    state interfaces
          joint1/position
          joint2/position

   command interface ရှိ ``[claimed]`` marker က controller တွင် *RRBot* ကို ထိန်းချုပ်ခွင့်ရှိကြောင်း ဖော်ပြသည်။

4. controller များ လုပ်ဆောင်နေကြောင်း အောက်ပါအတိုင်း စစ်ပါ-

   .. code-block:: shell

    ros2 control list_controllers

   .. code-block:: shell

    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    forward_position_controller[forward_command_controller/ForwardCommandController] active

5. အထက်ပါ output ရပါက *Forward Command Controller* သို့ command ပို့နိုင်သည်။ နည်းလမ်းမှာ-

   a. ROS 2 CLI interface ကို ကိုယ်တိုင်အသုံးပြုခြင်း-

   .. code-block:: shell

    ros2 topic pub /forward_position_controller/commands std_msgs/msg/Float64MultiArray "data:
    - 0.5
    - 0.5"

   B. သို့မဟုတ် ၅ စက္ကန့်တိုင်း goal နှစ်ခုကို ထပ်ခါတလဲလဲ ပို့ပေးသည့် demo node ကို စတင်နိုင်သည်။

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_8 test_forward_position_controller.launch.py

   ယခု *RViz* တွင် လိမ္မော်ရောင်နှင့် အဝါရောင်တုံးများ ရွေ့လျားနေသည်ကို တွေ့ရမည်။
   ထို့အပြင် launch file စတင်ထားသော terminal တွင် state များ ပြောင်းလဲနေသည်ကိုလည်း အောက်ပါဥပမာအတိုင်း တွေ့ရမည်-

   .. code-block:: shell

    [ros2_control_node-1] [INFO] [1728857106.562714002] [controller_manager.resource_manager.hardware_component.system.RRBotTransmissionsSystemPositionOnly]: Command data:
    [ros2_control_node-1]   joint1: 0.5 --> transmission1(R=2) --> actuator1: 1
    [ros2_control_node-1]   joint2: 0.5 --> transmission2(R=4) --> actuator2: 2
    [ros2_control_node-1] [INFO] [1728857106.762624114] [controller_manager.resource_manager.hardware_component.system.RRBotTransmissionsSystemPositionOnly]: State data:
    [ros2_control_node-1]   joint1: 0.166196 <-- transmission1(R=2) <-- actuator1: 0.332392
    [ros2_control_node-1]   joint2: 0.166196 <-- transmission2(R=4) <-- actuator2: 0.664784


ဤ demo တွင် အသုံးပြုသော ဖိုင်များ
--------------------------

* Launch ဖိုင်: `rrbot_transmissions_system_position_only.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_8/bringup/launch/rrbot_transmissions_system_position_only.launch.py>`__
* Controller များ၏ YAML ဖိုင်: `rrbot_controllers.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_8/bringup/config/rrbot_controllers.yaml>`__
* URDF ဖိုင်: `rrbot_transmissions_system_position_only.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_8/description/urdf/rrbot_transmissions_system_position_only.urdf.xacro>`__

  * ဖော်ပြချက်: `rrbot_description.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/urdf/rrbot_description.urdf.xacro>`__
  * ``ros2_control`` tag: `rrbot_transmissions_system_position_only.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_8/description/ros2_control/rrbot_transmissions_system_position_only.ros2_control.xacro>`__

* RViz ပြင်ဆင်သတ်မှတ်မှု: `rrbot.rviz <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/rviz/rrbot.rviz>`__

* ဟာ့ဒ်ဝဲ interface plugin: `rrbot_transmissions_system_position_only.cpp <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_8/hardware/rrbot_transmissions_system_position_only.cpp>`__


ဤ demo မှ controller များ
--------------------------
* ``Joint State Broadcaster`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/joint_state_broadcaster>`__): :ref:`doc <joint_state_broadcaster_userdoc>`
* ``Forward Command Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/forward_command_controller>`__): :ref:`doc <forward_command_controller_userdoc>`
