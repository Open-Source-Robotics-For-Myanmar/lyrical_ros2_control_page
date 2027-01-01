:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_4/doc/userdoc.rst

.. _ros2_control_demos_example_4_userdoc:

***************************************************
ဥပမာ ၄: sensor ပေါင်းစည်းထားသော စက်မှုစက်ရုပ်
***************************************************

ဤဥပမာသည် sensor ကို hardware interface တွင် မည်သို့ ပေါင်းစည်းမည်ကို ပြသသည်-

* ဆက်သွယ်မှုကို robot control box နှင့် ဆက်သွယ်ရန် proprietary API ဖြင့် လုပ်ဆောင်သည်။
* joint အားလုံး၏ ဒေတာကို တစ်ပြိုင်နက် ဖလှယ်သည်။
* Sensor ဒေတာကို joint ဒေတာနှင့်အတူ ဖလှယ်သည်။
* ဥပမာ- KRC (KUKA control box) သို့ချိတ်ထားသော sensor ပါ KUKA RSI သို့မဟုတ် prototype စက်ရုပ် (ODRI interface)။

``hardware_interface::SystemInterface`` အမျိုးအစား hardware interface မှ တဆင့် random sensor reading များ ဖန်တီး၍ 2D Force-Torque Sensor (FTS) ကို simulation ပြုလုပ်ထားသည်။

.. include:: ../../doc/run_from_docker.rst

သင်တန်းအဆင့်များ
--------------------------

1. *RRBot* ဖော်ပြချက်များ ကောင်းစွာလုပ်ဆောင်ကြောင်း စစ်ရန် အောက်ပါ launch command များကို အသုံးပြုပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_4 view_robot.launch.py

   .. note::

    Terminal တွင် အောက်ပါ output ရခြင်းသည် ပုံမှန်ဖြစ်သည်- ``Warning: Invalid frame ID "odom" passed to canTransform argument target_frame - frame does not exist``။
    ၎င်းသည် ``joint_state_publisher_gui`` node စတင်ရန် အချိန်အနည်းငယ်လိုအပ်သောကြောင့် ဖြစ်သည်။
    ``joint_state_publisher_gui`` က RRBot အတွက် random configuration ဖန်တီးနိုင်သော GUI ပေးသည်။ *RViz* တွင် ချက်ချင်းပြသသည်။


2. *RRBot* ဥပမာကို စတင်ရန် terminal ဖွင့်ပြီး ROS2 workspace ကို source လုပ်ကာ launch file ကို အောက်ပါအတိုင်း လုပ်ဆောင်ပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_4 rrbot_system_with_sensor.launch.py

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
            joint1/position [available] [claimed]
            joint2/position [available] [claimed]
    state interfaces
            joint1/position
            joint2/position
            tcp_fts_sensor/force.x
            tcp_fts_sensor/torque.z

   command interface ရှိ ``[claimed]`` marker က controller တွင် *RRBot* ကို ထိန်းချုပ်ခွင့်ရှိကြောင်း ဖော်ပြသည်။

   အောက်ပါ command ဖြင့် hardware component များကို စစ်ဆေးကြည့်ပါ-

   .. code-block:: shell

    ros2 control list_hardware_components -v

   စက်ရုပ်အတွက် command နှင့် state interface များကို ပံ့ပိုးပေးသည့် hardware component တစ်ခုသာ ရှိသည်-

   .. code-block:: shell

    Hardware Component 1
        name: RRBotSystemWithSensor
        type: system
        plugin name: ros2_control_demo_example_4/RRBotSystemWithSensorHardware
        state: id=3 label=active
        command interfaces
                joint1/position [available] [claimed]
                joint2/position [available] [claimed]
        state interfaces
                joint1/position [available]
                joint2/position [available]
                tcp_fts_sensor/force.x [available]
                tcp_fts_sensor/torque.z [available]

4. Controller များ လုပ်ဆောင်နေကြောင်း စစ်ဆေးပါ-

   .. code-block:: shell

    ros2 control list_controllers

   .. code-block:: shell

    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    fts_broadcaster     [force_torque_sensor_broadcaster/ForceTorqueSensorBroadcaster] active
    forward_position_controller[forward_command_controller/ForwardCommandController] active

5. အထက်ပါ output ရပါက *Forward Command Controller* သို့ command ပို့နိုင်သည်။ နည်းလမ်းမှာ-

   #. ROS 2 CLI interface ကို ကိုယ်တိုင်အသုံးပြုခြင်း။

      .. code-block:: shell

        ros2 topic pub /forward_position_controller/commands std_msgs/msg/Float64MultiArray "data:
        - 0.5
        - 0.5"

   #. သို့မဟုတ် ၅ စက္ကန့်တိုင်း goal နှစ်ခုကို ထပ်ခါတလဲလဲ ပို့ပေးသည့် demo node ကို စတင်နိုင်သည်။

      .. code-block:: shell

         ros2 launch ros2_control_demo_example_4 test_forward_position_controller.launch.py

   ယခု *RViz* တွင် လိမ္မော်ရောင်နှင့် အဝါရောင်တုံးများ ရွေ့လျားနေသည်ကို တွေ့ရမည်။
   ထို့အပြင် launch file စတင်ထားသော terminal တွင် state များ ပြောင်းလဲနေသည်ကိုလည်း အောက်ပါဥပမာအတိုင်း တွေ့ရမည်-

   .. code-block:: shell

    [ros2_control_node-1] [INFO] [1721763738.761847562] [controller_manager.resource_manager.hardware_component.system.RRBotSystemWithSensor]: Writing commands:
    [ros2_control_node-1]   0.50 for joint 'joint1'
    [ros2_control_node-1]   0.50 for joint 'joint2'

6. 2D FTS မှ wrench ဒေတာကို အောက်ပါအတိုင်း access လုပ်ပါ-

   .. code-block:: shell

    ros2 topic echo /fts_broadcaster/wrench

   ဤ command သည် ကျပန်းဖန်တီးထားသော sensor တန်ဖိုးများကို *Force Torque Sensor Broadcaster* က
   ``geometry_msgs/msg/WrenchStamped`` message အဖြစ် ပြန်လည်ထုတ်လွှင့်ထားသည်ကို ပြသသည်။

   .. code-block:: shell

    header:
      stamp:
        sec: 1676444704
        nanosec: 332221422
      frame_id: tool_link
    wrench:
      force:
        x: 2.946532964706421
        y: .nan
        z: .nan
      torque:
        x: .nan
        y: .nan
        z: 4.0540995597839355

   .. warning::
    *RViz* သည် NaN တန်ဖိုးများကို မကိုင်တွယ်နိုင်သည့်အပြင် FTS Broadcaster ကလည်း NaN တန်ဖိုးများ ပို့နိုင်သောကြောင့် wrench message များကို *RViz* တွင် မှန်ကန်စွာ ပြသမည်မဟုတ်ပါ။


ဤ demo တွင် အသုံးပြုသော ဖိုင်များ
--------------------------

* Launch ဖိုင်: `rrbot_system_with_sensor.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_4/bringup/launch/rrbot_system_with_sensor.launch.py>`__
* Controller များ၏ YAML ဖိုင်: `rrbot_with_sensor_controllers.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_4/bringup/config/rrbot_with_sensor_controllers.yaml>`__
* URDF: `rrbot_system_with_sensor.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_4/description/urdf/rrbot_system_with_sensor.urdf.xacro>`__

  * ဖော်ပြချက်: `rrbot_description.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/urdf/rrbot_description.urdf.xacro>`__
  * ``ros2_control`` URDF tag: `rrbot_system_with_sensor.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_4/description/ros2_control/rrbot_system_with_sensor.ros2_control.xacro>`__

* RViz ပြင်ဆင်သတ်မှတ်မှု: `rrbot.rviz <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_4/description/rviz/rrbot.rviz>`__
* ဟာ့ဒ်ဝဲ interface plugin: `rrbot_system_with_sensor.cpp <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_4/hardware/rrbot_system_with_sensor.cpp>`__


ဤ demo မှ controller များ
--------------------------
* ``Joint State Broadcaster`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/joint_state_broadcaster>`__): :ref:`doc <joint_state_broadcaster_userdoc>`
* ``Forward Command Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/forward_command_controller>`__): :ref:`doc <forward_command_controller_userdoc>`
* ``Force Torque Sensor Broadcaster`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/force_torque_sensor_broadcaster>`__): :ref:`doc <force_torque_sensor_broadcaster_userdoc>`
