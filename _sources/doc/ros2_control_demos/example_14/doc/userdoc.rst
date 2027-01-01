:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_14/doc/userdoc.rst

.. _ros2_control_demos_example_14_userdoc:

**************************************************************
ဥပမာ ၁၄: state မပေးသော actuator ပါသော Modular စက်ရုပ်
**************************************************************

actuator တစ်ခုစီကို သီးခြားဆက်သွယ်သော စက်ရုပ် hardware နှင့် position feedback အတွက် sensor များကို သီးခြားအသုံးပြုနည်းကို ဤဥပမာက ပြသသည်-

* ဆက်သွယ်မှုကို actuator အဆင့်တွင် proprietary သို့မဟုတ် standardized API (ဥပမာ canopen_402၊ Modbus၊ RS232၊ RS485) ဖြင့် လုပ်ဆောင်သည်။
* actuator နှင့် sensor အားလုံး၏ ဒေတာကို တစ်ခုနှင့်တစ်ခု သီးခြား ဖလှယ်သည်။
* ဥပမာ- Arduino-based-robots၊ custom robots

၎င်းကို ``hardware_interface::ActuatorInterface`` နှင့် ``hardware_interface::SensorInterface`` အမျိုးအစား hardware interface များဖြင့် အကောင်အထည်ဖော်ထားသည်။

.. include:: ../../doc/run_from_docker.rst

သင်တန်းအဆင့်များ
--------------------------

1. *RRBot* ဖော်ပြချက်များ ကောင်းစွာလုပ်ဆောင်ကြောင်း စစ်ရန် အောက်ပါ launch command များကို အသုံးပြုပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_14 view_robot.launch.py

   .. note::

    Terminal တွင် အောက်ပါ output ရခြင်းသည် ပုံမှန်ဖြစ်သည်- ``Warning: Invalid frame ID "odom" passed to canTransform argument target_frame - frame does not exist``။
    ၎င်းသည် ``joint_state_publisher_gui`` node စတင်ရန် အချိန်အနည်းငယ်လိုအပ်သောကြောင့် ဖြစ်သည်။
    ``joint_state_publisher_gui`` က RRBot အတွက် random configuration ဖန်တီးနိုင်သော GUI ပေးသည်။ *RViz* တွင် ချက်ချင်းပြသသည်။


2. *RRBot* ဥပမာကို စတင်ရန် terminal ဖွင့်ပြီး ROS2 workspace ကို source လုပ်ကာ launch file ကို အောက်ပါအတိုင်း လုပ်ဆောင်ပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_14 rrbot_modular_actuators_without_feedback_sensors_for_position_feedback.launch.py

   launch file က စက်ရုပ် hardware နှင့် controller များကို ဖွင့်တင်ပြီး စတင်ကာ *RViz* ကို ဖွင့်သည်။
   စတင်သည့် terminal တွင် hardware implementation မှ internal state များကို ပြသသော output များစွာ ရှိမည်။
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

   command interface ရှိ ``[claimed]`` marker က controller တွင် *RRBot* ကို ထိန်းချုပ်ခွင့်ရှိကြောင်း ဖော်ပြသည်။

   ယခု hardware component များကို အောက်ပါအတိုင်း စစ်ဆေးကြပါစို့-

   .. code-block:: shell

    ros2 control list_hardware_components

   actuator တစ်ခုစီနှင့် sensor တစ်ခုစီအတွက် တစ်ခုစီဖြင့် hardware component လေးခုရှိသည်-

   .. code-block:: shell

      Hardware Component 1
              name: RRBotModularJoint2
              type: actuator
              plugin name: ros2_control_demo_example_14/RRBotActuatorWithoutFeedback
              state: id=3 label=active
              command interfaces
                      joint2/velocity [available] [claimed]
      Hardware Component 2
              name: RRBotModularJoint1
              type: actuator
              plugin name: ros2_control_demo_example_14/RRBotActuatorWithoutFeedback
              state: id=3 label=active
              command interfaces
                      joint1/velocity [available] [claimed]
      Hardware Component 3
              name: RRBotModularPositionSensorJoint2
              type: sensor
              plugin name: ros2_control_demo_example_14/RRBotSensorPositionFeedback
              state: id=3 label=active
              command interfaces
      Hardware Component 4
              name: RRBotModularPositionSensorJoint1
              type: sensor
              plugin name: ros2_control_demo_example_14/RRBotSensorPositionFeedback
              state: id=3 label=active
              command interfaces


4. controller များ လုပ်ဆောင်နေကြောင်း စစ်ပါ-

   .. code-block:: shell

    ros2 control list_controllers

   .. code-block:: shell

    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    forward_velocity_controller[forward_command_controller/ForwardCommandController] active

5. အထက်ပါ output ရပါက *Forward Command Controller* သို့ command ပို့နိုင်သည်-

   .. code-block:: shell

    ros2 topic pub /forward_velocity_controller/commands std_msgs/msg/Float64MultiArray "data:
    - 5
    - 5"

   *RViz* တွင် လိမ္မော်နှင့် အဝါရောင်အကွက်များ ရွေ့လျားနေသည်ကို မြင်ရမည်။
   ထို့ပြင် launch file စတင်ထားသော terminal တွင် ပြောင်းလဲနေသော state များကိုလည်း မြင်ရမည် (ဥပမာ)-

   .. code-block:: shell

    [ros2_control_node-1] [INFO] [1728858168.276013464] [controller_manager.resource_manager.hardware_component.actuator.RRBotModularJoint1]: Writing...
    [ros2_control_node-1] Writing command: 5.00
    [ros2_control_node-1] Sending data command: 5
    [ros2_control_node-1]
    [ros2_control_node-1] [INFO] [1728858168.776052116] [controller_manager.resource_manager.hardware_component.actuator.RRBotModularJoint2]: Writing...
    [ros2_control_node-1] Writing command: 5.00
    [ros2_control_node-1] Sending data command: 5
    [ros2_control_node-1]
    [ros2_control_node-1] [INFO] [1728858169.275878132] [controller_manager.resource_manager.hardware_component.sensor.RRBotModularPositionSensorJoint1]: Reading...
    [ros2_control_node-1] Got measured velocity 5.00
    [ros2_control_node-1] Got state 0.34 for joint 'joint1'
    [ros2_control_node-1]
    [ros2_control_node-1] [INFO] [1728858169.775863217] [controller_manager.resource_manager.hardware_component.sensor.RRBotModularPositionSensorJoint2]: Reading...
    [ros2_control_node-1] Got measured velocity 5.00
    [ros2_control_node-1] Got state 0.29 for joint 'joint2'
    [ros2_control_node-1]


ဤ demo တွင် အသုံးပြုသော ဖိုင်များ
--------------------------

* Launch ဖိုင်: `rrbot_modular_actuators_without_feedback_sensors_for_position_feedback.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_14/bringup/launch/rrbot_modular_actuators_without_feedback_sensors_for_position_feedback.launch.py>`__
* Controller များ၏ YAML ဖိုင်: `rrbot_modular_actuators_without_feedback_sensors_for_position_feedback.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_14/bringup/config/rrbot_modular_actuators_without_feedback_sensors_for_position_feedback.yaml>`__
* URDF: `rrbot_modular_actuators_without_feedback_sensors_for_position_feedback.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_14/description/urdf/rrbot_modular_actuators_without_feedback_sensors_for_position_feedback.urdf.xacro>`__

  * ဖော်ပြချက်: `rrbot_description.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/urdf/rrbot_description.urdf.xacro>`__
  * ``ros2_control`` URDF tag: `rrbot_modular_actuators_without_feedback_sensors_for_position_feedback.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_14/description/ros2_control/rrbot_modular_actuators_without_feedback_sensors_for_position_feedback.ros2_control.xacro>`__

* RViz ပြင်ဆင်သတ်မှတ်မှု: `rrbot.rviz <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/rviz/rrbot.rviz>`__
* ဟာ့ဒ်ဝဲ interface plugin:

  * `rrbot_actuator_without_feedback.cpp <https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_14/hardware/rrbot_actuator_without_feedback.cpp>`__
  * `rrbot_sensor_for_position_feedback.cpp <https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_14/hardware/rrbot_sensor_for_position_feedback.cpp>`__

ဤ demo မှ controller များ
--------------------------
* ``Joint State Broadcaster`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/joint_state_broadcaster>`__): :ref:`doc <joint_state_broadcaster_userdoc>`
* ``Forward Command Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/forward_command_controller>`__): :ref:`doc <forward_command_controller_userdoc>`
