:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_5/doc/userdoc.rst

.. _ros2_control_demos_example_5_userdoc:

*************************************************************
ဥပမာ ၅: ပြင်ပမှချိတ်ဆက်ထားသော sensor ပါသော စက်မှုစက်ရုပ်
*************************************************************

ဤဥပမာသည် ပြင်ပမှချိတ်ဆက်ထားသော sensor ကို မည်သို့ အသုံးပြုမည်ကို ပြသသည်-

* ဆက်သွယ်မှုကို robot control box နှင့် ဆက်သွယ်ရန် proprietary API ဖြင့် လုပ်ဆောင်သည်။
* joint အားလုံး၏ ဒေတာကို တစ်ပြိုင်နက် ဖလှယ်သည်။
* Sensor ဒေတာကို joint ဒေတာနှင့် သီးခြား ဖလှယ်သည်။
* ဥပမာ- ROS 2 ပါသော သီးခြား PC တွင် KUKA RSI နှင့် FTS ကို ချိတ်ဆက်ထားခြင်း။

``hardware_interface::SensorInterface`` အမျိုးအစား hardware interface မှ random sensor reading များ ဖန်တီး၍ 3D Force-Torque Sensor (FTS) ကို simulation ပြုလုပ်ထားသည်။

.. include:: ../../doc/run_from_docker.rst

သင်တန်းအဆင့်များ
--------------------------

1. *RRBot* ဖော်ပြချက်များ ကောင်းစွာအလုပ်လုပ်ကြောင်း စစ်ဆေးရန် အောက်ပါ launch command များကို အသုံးပြုပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_5 view_robot.launch.py

   .. note::

    Terminal တွင် အောက်ပါ output ရရှိခြင်းသည် ပုံမှန်ဖြစ်သည်- ``Warning: Invalid frame ID "odom" passed to canTransform argument target_frame - frame does not exist``။
    ``joint_state_publisher_gui`` node စတင်ရန် အချိန်အနည်းငယ် လိုအပ်သောကြောင့် ဤသို့ဖြစ်သည်။
    ``joint_state_publisher_gui`` သည် rrbot အတွက် ကျပန်း configuration တစ်ခု ဖန်တီးပေးသည့် GUI ဖြစ်ပြီး၊ ၎င်းကို *RViz* တွင် ချက်ချင်းပြသသည်။


2. *RRBot* ဥပမာကို စတင်ရန် terminal တစ်ခုဖွင့်ပြီး ROS 2 workspace ကို source လုပ်ကာ အောက်ပါ command ဖြင့် launch file ကို လုပ်ဆောင်ပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_5 rrbot_system_with_external_sensor.launch.py

   Launch file သည် စက်ရုပ် hardware နှင့် controller များကို load လုပ်၍ စတင်ပေးပြီး *RViz* ကို ဖွင့်ပေးသည်။
   စတင်အသုံးပြုသည့် terminal တွင် hardware implementation ၏ အတွင်းပိုင်း state များကို ပြသသော output အများအပြားကို တွေ့ရမည်။
   ဤ output များသည် ဥပမာပြသရန်သာဖြစ်ပြီး hardware interface implementation တွင် ဖြစ်နိုင်သမျှ ရှောင်ကြဉ်သင့်သည်။

   *RViz* တွင် လိမ္မော်ရောင် စတုဂံနှစ်ခုနှင့် အဝါရောင် စတုဂံတစ်ခုကို တွေ့ရပါက အားလုံး ကောင်းစွာစတင်နေပြီဖြစ်သည်။
   သို့သော် သေချာစေရန် *RRBot* ကို မရွှေ့မီ control system ကို စစ်ဆေးကြည့်ကြပါစို့။

   .. note::

    Wrench transformer node ကို ဖွင့်ရန် launch file တွင် ရွေးချယ်အသုံးပြုနိုင်သော ``use_wrench_transformer`` argument ပါရှိသည်။
    Wrench transformer လုပ်ဆောင်ချက်ကို အသုံးပြုပုံအသေးစိတ်အတွက် အဆင့် ၇ ကို ကြည့်ပါ။

3. Terminal အသစ်တစ်ခုဖွင့်ပြီး အောက်ပါ command ကို လုပ်ဆောင်ကာ hardware interface ကောင်းစွာ load ဖြစ်မဖြစ် စစ်ဆေးပါ-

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
        tcp_fts_sensor/force.y
        tcp_fts_sensor/force.z
        tcp_fts_sensor/torque.x
        tcp_fts_sensor/torque.y

   Command interface ဘေးရှိ ``[claimed]`` marker သည် controller တစ်ခုက *RRBot* ကို command ပေးရန် အသုံးပြုနေကြောင်း ဖော်ပြသည်။

   အောက်ပါ command ဖြင့် hardware component များကို စစ်ဆေးကြည့်ပါ-

   .. code-block:: shell

    ros2 control list_hardware_components

   Hardware component နှစ်ခုရှိပြီး တစ်ခုမှာ စက်ရုပ်အတွက်ဖြစ်ကာ ကျန်တစ်ခုမှာ sensor အတွက်ဖြစ်သည်-

   .. code-block:: shell

    Hardware Component 1
            name: ExternalRRBotFTSensor
            type: sensor
            plugin name: ros2_control_demo_example_5/ExternalRRBotForceTorqueSensorHardware
            state: id=3 label=active
            command interfaces
    Hardware Component 2
            name: RRBotSystemPositionOnly
            type: system
            plugin name: ros2_control_demo_example_5/RRBotSystemPositionOnlyHardware
            state: id=3 label=active
            command interfaces
                    joint1/position [available] [claimed]
                    joint2/position [available] [claimed]

4. Controller များ လုပ်ဆောင်နေကြောင်း စစ်ဆေးပါ-

   .. code-block:: shell

    ros2 control list_controllers

   .. code-block:: shell

    forward_position_controller[forward_command_controller/ForwardCommandController] active
    fts_broadcaster[force_torque_sensor_broadcaster/ForceTorqueSensorBroadcaster] active
    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active

5. အထက်ပါ output ရပါက *Forward Command Controller* သို့ command ပို့နိုင်သည်။ နည်းလမ်းမှာ-

   #. ROS 2 CLI interface ကို ကိုယ်တိုင်အသုံးပြုခြင်း။

      .. code-block:: shell

        ros2 topic pub /forward_position_controller/commands std_msgs/msg/Float64MultiArray "data:
        - 0.5
        - 0.5"

   #. သို့မဟုတ် ၅ စက္ကန့်တိုင်း goal နှစ်ခုကို ထပ်ခါတလဲလဲ ပို့ပေးသည့် demo node ကို စတင်နိုင်သည်။

      .. code-block:: shell

         ros2 launch ros2_control_demo_example_5 test_forward_position_controller.launch.py

   ယခု *RViz* တွင် လိမ္မော်ရောင်နှင့် အဝါရောင်တုံးများ ရွေ့လျားနေသည်ကို တွေ့ရမည်။
   ထို့အပြင် launch file စတင်ထားသော terminal တွင် state များ ပြောင်းလဲနေသည်ကိုလည်း အောက်ပါဥပမာအတိုင်း တွေ့ရမည်-

   .. code-block:: shell

    [ros2_control_node-1] [INFO] [1721764191.201301188] [controller_manager.resource_manager.hardware_component.system.RRBotSystemPositionOnly]: Writing commands:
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
        x: 1.2126582860946655
        y: 2.3202226161956787
        z: 3.4302282333374023
      torque:
        x: 4.540233612060547
        y: 0.647800624370575
        z: 1.7602499723434448

   Wrench ဒေတာများကို *RViz* တွင်လည်း မြင်ယောင်ပြသထားသည်-

   .. image:: rrbot_wrench.png
    :width: 400
    :alt: Wrench ကို မြင်ယောင်ပြသထားသော Revolute-Revolute Manipulator Robot

7. (ရွေးချယ်နိုင်သည်) *Wrench Transformer Node* ကို အသုံးပြု၍ မတူညီသော frame များရှိ ပြောင်းလဲပြီး wrench ဒေတာကို ရယူပါ-

   Launch file တွင် sensor frame (``tool_link``) မှ အခြား target frame များသို့ TF2 ကို အသုံးပြု၍ wrench message များကို ပြောင်းလဲပေးသည့် ``wrench_transformer_node`` ကို ရွေးချယ်စတင်နိုင်သည်။
   ဤလုပ်ဆောင်ချက်ကို မူလသတ်မှတ်ချက်အရ ပိတ်ထားသည်။

   Wrench transformer ကို ဖွင့်ရန် ``use_wrench_transformer`` argument ဖြင့် launch လုပ်ပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_5 rrbot_system_with_external_sensor.launch.py use_wrench_transformer:=true

   ဖွင့်ပြီးပါက ရရှိနိုင်သော ပြောင်းလဲထားသည့် wrench topic များကို စစ်ဆေးပါ-

   .. code-block:: shell

    ros2 topic list | grep wrench

   အောက်ပါကဲ့သို့သော topic များကို တွေ့ရမည်-

   .. code-block:: shell

    /fts_wrench_transformer/base_link/wrench
    /fts_wrench_transformer/link1/wrench

   ``base_link`` frame ရှိ ပြောင်းလဲထားသော wrench ဒေတာကို ကြည့်ရန်-

   .. code-block:: shell

    ros2 topic echo /fts_wrench_transformer/base_link/wrench

   ပြောင်းလဲထားသော wrench message များ၏ ဖွဲ့စည်းပုံသည် မူလ wrench နှင့် တူညီသော်လည်း
   ``frame_id`` ကို target frame (ဥပမာ ``base_link``) အဖြစ် သတ်မှတ်ထားပြီး force/torque တန်ဖိုးများကို
   ထို coordinate frame သို့ ပြောင်းလဲထားသည်။

   .. code-block:: shell

    header:
      stamp:
        sec: 1676444704
        nanosec: 332221422
      frame_id: base_link
    wrench:
      force:
        x: <transformed_value>
        y: <transformed_value>
        z: <transformed_value>
      torque:
        x: <transformed_value>
        y: <transformed_value>
        z: <transformed_value>

   Wrench transformer ၏ configuration ကို parameter ဖိုင်တွင် စိတ်ကြိုက်ပြင်ဆင်နိုင်သည်-
   `wrench_transformer_params.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_5/bringup/config/wrench_transformer_params.yaml>`__

ဤ demo တွင် အသုံးပြုသော ဖိုင်များ
--------------------------

* Launch ဖိုင်: `rrbot_system_with_external_sensor.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_5/bringup/launch/rrbot_system_with_external_sensor.launch.py>`__
* Controller များ၏ YAML ဖိုင်: `rrbot_with_external_sensor_controllers.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_5/bringup/config/rrbot_with_external_sensor_controllers.yaml>`__
* Wrench transformer params: `wrench_transformer_params.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_5/bringup/config/wrench_transformer_params.yaml>`__
* URDF: `rrbot_with_external_sensor_controllers.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_5/description/urdf/rrbot_system_with_external_sensor.urdf.xacro>`__

  * ဖော်ပြချက်: `rrbot_description.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/urdf/rrbot_description.urdf.xacro>`__
  * ``ros2_control`` robot: `rrbot_system_position_only.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_5/description/ros2_control/rrbot_system_position_only.ros2_control.xacro>`__
  * ``ros2_control`` sensor: `external_rrbot_force_torque_sensor.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_5/description/ros2_control/external_rrbot_force_torque_sensor.ros2_control.xacro>`__

* RViz ပြင်ဆင်သတ်မှတ်မှု: `rrbot.rviz <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_5/description/rviz/rrbot.rviz>`__
* ဟာ့ဒ်ဝဲ interface plugin:

  * စက်ရုပ်: `rrbot.cpp <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_5/hardware/rrbot.cpp>`__
  * sensor: `external_rrbot_force_torque_sensor.cpp <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_5/hardware/external_rrbot_force_torque_sensor.cpp>`__

ဤ demo မှ controller များ
--------------------------
* ``Joint State Broadcaster`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/joint_state_broadcaster>`__): :ref:`doc <joint_state_broadcaster_userdoc>`
* ``Forward Command Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/forward_command_controller>`__): :ref:`doc <forward_command_controller_userdoc>`
* ``Force Torque Sensor Broadcaster`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/force_torque_sensor_broadcaster>`__): :ref:`doc <force_torque_sensor_broadcaster_userdoc>`
