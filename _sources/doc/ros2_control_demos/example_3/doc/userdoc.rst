:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_3/doc/userdoc.rst

.. _ros2_control_demos_example_3_userdoc:

************************************************
ဥပမာ ၃: interface များစွာပါသော စက်ရုပ်များ
************************************************

ဤဥပမာသည် အသုံးပြုမည့် interface များကို ဂရုစိုက်၍ multi-interface စက်ရုပ် hardware ကို မည်သို့ အကောင်အထည်ဖော်မည်ကို ပြသသည်။

*example_3* အတွက် hardware interface plugin တွင် interface များစွာ ပါဝင်အကောင်အထည်ဖော်ထားသည်။

* ဆက်သွယ်မှုကို robot control box နှင့် ဆက်သွယ်ရန် proprietary API ဖြင့် လုပ်ဆောင်သည်။
* joint အားလုံး၏ ဒေတာကို တစ်ပြိုင်နက် ဖလှယ်သည်။
* ဥပမာ- KUKA FRI, ABB Yumi, Schunk LWA4p စသည်။

controller မမှန်ကန်အောင်လုပ်ထားသော နှစ်ခုသည် hardware interface က joint command interface ကို ရယူရန် မှားယွင်းသော claim များကို မည်သို့ငြင်းပယ်မည်ကို ပြသသည်။

.. include:: ../../doc/run_from_docker.rst


သင်တန်းအဆင့်များ
--------------------------

1. *RRBot* ဖော်ပြချက်များ ကောင်းစွာလုပ်ဆောင်ကြောင်း စစ်ရန် အောက်ပါ launch command များကို အသုံးပြုပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_3 view_robot.launch.py

   .. note::
    Terminal တွင် အောက်ပါ output ရခြင်းသည် ပုံမှန်ဖြစ်သည်- ``Warning: Invalid frame ID "odom" passed to canTransform argument target_frame - frame does not exist``။
    ၎င်းသည် ``joint_state_publisher_gui`` node စတင်ရန် အချိန်အနည်းငယ်လိုအပ်သောကြောင့် ဖြစ်သည်။
    ``joint_state_publisher_gui`` က RRBot အတွက် random configuration ဖန်တီးနိုင်သော GUI ပေးသည်။ *RViz* တွင် ချက်ချင်းပြသသည်။


2. *RRBot* ဥပမာကို စတင်ရန် terminal ဖွင့်ပြီး ROS2 workspace ကို source လုပ်ကာ launch file ကို အောက်ပါအတိုင်း လုပ်ဆောင်ပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_3 rrbot_system_multi_interface.launch.py

   အသုံးဝင်သော launch-file ရွေးချယ်မှုများ-

   ``robot_controller:=forward_position_controller``
    demo ကို စတင်ပြီး position controller ကို spawner ဖြင့် ဖန်တီးသည်။ အောက်တွင်ဖော်ပြသည့်အတိုင်း ``forward_position_controller`` ဖြင့် စက်ရုပ်ကို ထိန်းချုပ်နိုင်သည်။

   ``robot_controller:=forward_acceleration_controller``
    demo ကို စတင်ပြီး acceleration controller ကို spawner ဖြင့် ဖန်တီးသည်။ အောက်တွင်ဖော်ပြသည့်အတိုင်း ``forward_acceleration_controller`` ဖြင့် စက်ရုပ်ကို ထိန်းချုပ်နိုင်သည်။

   launch file က စက်ရုပ် hardware၊ controller များကို ဖွင့်တင်ပြီး စတင်ကာ *RViz* ကို ဖွင့်သည်။
   စတင်သည့် terminal တွင် hardware implementation မှ internal state များကို ပြသသော output များစွာရှိမည်။
   ၎င်းသည် demo သက်သက်သာဖြစ်ပြီး hardware interface implementation တွင် လျော့ပါးအောင် ရှောင်သင့်သည်။

   *RViz* တွင် လိမ္မော်ရောင်စတုဂံနှစ်ခုနှင့် အဝါရောင်စတုဂံတစ်ခု မြင်ရပါက အားလုံးကောင်းစွာ စတင်ထားသည်။
   သေချာစေရန် *RRBot* မရွေ့မီ control system ကို စစ်ဆေးပါ။

3. terminal အသစ်ဖွင့်ပြီး အောက်ပါတို့ကို လုပ်ဆောင်၍ hardware interface က ကောင်းစွာဖွင့်တင်ထားကြောင်း စစ်ပါ-

   .. code-block:: shell

    ros2 control list_hardware_interfaces

   .. code-block:: shell

    command interfaces
        joint1/acceleration [available] [unclaimed]
        joint1/position [available] [unclaimed]
        joint1/velocity [available] [claimed]
        joint2/acceleration [available] [unclaimed]
        joint2/position [available] [unclaimed]
        joint2/velocity [available] [claimed]
    state interfaces
        joint1/acceleration
        joint1/position
        joint1/velocity
        joint2/acceleration
        joint2/position
        joint2/velocity

   command interface ရှိ ``[claimed]`` marker က controller တွင် *RRBot* ကို ထိန်းချုပ်ခွင့်ရှိကြောင်း ဖော်ပြသည်။

4. controller အဘယ်မျာ လုပ်ဆောင်နေသည်ကို စစ်ပါ-

   .. code-block:: shell

    ros2 control list_controllers

   အောက်ပါအတိုင်း ပြမည်-

   .. code-block:: shell

    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    forward_velocity_controller[forward_command_controller/ForwardCommandController] active

   အထက်တွင်ဖော်ပြထားသော launch file argument မတူညီသုံးပါက output မည်သို့ပြောင်းမည်ကို စစ်ပါ။

5. အထက်ပါ output ရပါက *Forward Command Controller* သို့ command ပို့နိုင်သည်။ နည်းလမ်းမှာ-

   #. ROS 2 CLI interface ဖြင့် လက်ဖြင့်-

      * ``forward_position_controller`` controller အသုံးပြုသောအခါ

        .. code-block:: shell

          ros2 topic pub /forward_position_controller/commands std_msgs/msg/Float64MultiArray "data:
          - 0.5
          - 0.5"

      * ``forward_velocity_controller`` controller (မူလ) အသုံးပြုသောအခါ

        .. code-block:: shell

          ros2 topic pub /forward_velocity_controller/commands std_msgs/msg/Float64MultiArray "data:
          - 5
          - 5"

      * ``forward_acceleration_controller`` controller အသုံးပြုသောအခါ

        .. code-block:: shell

          ros2 topic pub /forward_acceleration_controller/commands std_msgs/msg/Float64MultiArray "data:
          - 10
          - 10"


   #. ``forward_position_controller`` controller အသုံးပြုသောအခါ ၅ စက္ကန့်တစ်ကြိမ် ပန်းတိုင်နှစ်ခုကို loop ဖြင့် ပို့သော demo node ကို စတင်နိုင်သည်-

      .. code-block:: shell

         ros2 launch ros2_control_demo_example_3 test_forward_position_controller.launch.py

   *RViz* တွင် လိမ္မော်နှင့် အဝါရောင်အကွက်များ ရွေ့လျားနေသည်ကို မြင်ရမည်။
   ထို့ပြင် launch file စတင်ထားသော terminal တွင် ပြောင်းလဲနေသော state များကိုလည်း မြင်ရမည် (ဥပမာ)-

   .. code-block:: shell

      [ros2_control_node-1] [INFO] [1728857332.160329225] [controller_manager.resource_manager.hardware_component.system.RRBotSystemMultiInterface]: Writing commands:
      [ros2_control_node-1]   command pos: 0.00, vel: 5.00, acc: 0.00 for joint 0, control lvl: 2
      [ros2_control_node-1]   command pos: 0.00, vel: 5.00, acc: 0.00 for joint 1, control lvl: 2
      [ros2_control_node-1] [INFO] [1728857332.320242591] [controller_manager.resource_manager.hardware_component.system.RRBotSystemMultiInterface]: Reading states:
      [ros2_control_node-1]   pos: 0.67, vel: 5.00, acc: 0.00 for joint 0
      [ros2_control_node-1]   pos: 0.67, vel: 5.00, acc: 0.00 for joint 1

6. runtime တွင် controller များကိုလည်း ပြောင်းနိုင်ပြီး command mode ကို အလိုအလျောက် ပြောင်းပေးသည်။ ဦးစွာ launch file argument မပြောင်းထားပါက ဥပမာ ``forward_position_controller`` ကဲ့သို့ controller အသစ်ကို load လုပ်ရမည်-

  .. code-block:: shell

    ros2 control load_controller forward_position_controller $(ros2 pkg prefix ros2_control_demo_example_3 --share)/config/rrbot_multi_interface_forward_controllers.yaml
    ros2 control set_controller_state forward_position_controller inactive

  ထို့နောက် အောက်ပါ command ဖြင့် controller ပြောင်းနိုင်သည်-

  .. code-block:: shell

    ros2 control switch_controllers --deactivate forward_velocity_controller --activate forward_position_controller

  အောက်ပါ CLI command များ၏ output ကို ကြည့်ပြီး command interface အသစ်ကို controller အသစ်က မည်သို့ claim မည်ကို စစ်ပါ-

  .. code-block:: shell

    ros2 control list_controllers
    ros2 control list_hardware_interfaces

  ယခင်အဆင့်တွင် ဖော်ပြသည့်အတိုင်း controller အသစ်သို့ ယခု command ပို့ကြည့်ပါ။


7. မမှန်ကန်သော controller configuration ကို ပြသရန် အောက်ပါ launch file argument နှစ်မျိုးအနက် တစ်ခုကို အသုံးပြုပါ-

   * ``robot_controller:=forward_illegal1_controller`` or
   * ``robot_controller:=forward_illegal2_controller``

   joint အားလုံးက တူညီသော command interface ရှိရမည်ဟု hardware interface က တားမြစ်သောကြောင့် အောက်ပါ error message များကို မြင်ရမည်-

   .. code-block:: shell

    [ros2_control_node-1] [ERROR] [1676209982.531163501] [resource_manager]: Component 'RRBotSystemMultiInterface' did not accept new command resource combination:
    [ros2_control_node-1]  Start interfaces:
    [ros2_control_node-1] [
    [ros2_control_node-1]   joint1/position
    [ros2_control_node-1] ]
    [ros2_control_node-1] Stop interfaces:
    [ros2_control_node-1] [
    [ros2_control_node-1] ]
    [ros2_control_node-1]
    [ros2_control_node-1] [ERROR] [1676209982.531223835] [controller_manager]: Could not switch controllers since prepare command mode switch was rejected.
    [spawner-4] [ERROR] [1676209982.531717376] [spawner_forward_illegal1_controller]: Failed to activate controller

   ``ros2 control list_hardware_interfaces`` ကို လုပ်ဆောင်ပါက interface မည်သည်ကိုမျှ claim မလုပ်ထားကြောင်း မြင်ရမည်-

   .. code-block:: shell

    command interfaces
          joint1/acceleration [available] [unclaimed]
          joint1/position [available] [unclaimed]
          joint1/velocity [available] [unclaimed]
          joint2/acceleration [available] [unclaimed]
          joint2/position [available] [unclaimed]
          joint2/velocity [available] [unclaimed]
    state interfaces
          joint1/acceleration
          joint1/position
          joint1/velocity
          joint2/acceleration
          joint2/position
          joint2/velocity

   ``ros2 control list_controllers`` က မမှန်ကန်သော controller ကို load မလုပ်ထားကြောင်း ပြသည်-

   .. code-block:: shell

    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    forward_illegal1_controller[forward_command_controller/ForwardCommandController] inactive

ဤ demo တွင် အသုံးပြုသော ဖိုင်များ
--------------------------

* Launch ဖိုင်: `rrbot_system_multi_interface.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_3/bringup/launch/rrbot_system_multi_interface.launch.py>`__
* Controller များ၏ YAML ဖိုင်: `rrbot_multi_interface_forward_controllers.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_3/bringup/config/rrbot_multi_interface_forward_controllers.yaml>`__
* URDF: `rrbot_system_multi_interface.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_3/description/urdf/rrbot_system_multi_interface.urdf.xacro>`__

  * ဖော်ပြချက်: `rrbot_description.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/urdf/rrbot_description.urdf.xacro>`__
  * ``ros2_control`` URDF tag: `rrbot_system_multi_interface.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_3/description/ros2_control/rrbot_system_multi_interface.ros2_control.xacro>`__

* RViz ပြင်ဆင်သတ်မှတ်မှု: `rrbot.rviz <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/rviz/rrbot.rviz>`__
* ဟာ့ဒ်ဝဲ interface plugin: `rrbot_system_multi_interface.cpp <https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_3/hardware/rrbot_system_multi_interface.cpp>`__

ဤ demo မှ controller များ
--------------------------
* ``Joint State Broadcaster`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/joint_state_broadcaster>`__): :ref:`doc <joint_state_broadcaster_userdoc>`
* ``Forward Command Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/forward_command_controller>`__): :ref:`doc <forward_command_controller_userdoc>`
