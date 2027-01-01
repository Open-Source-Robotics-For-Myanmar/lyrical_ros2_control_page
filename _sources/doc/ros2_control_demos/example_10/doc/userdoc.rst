:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_10/doc/userdoc.rst

.. _ros2_control_demos_example_10_userdoc:

ဥပမာ ၁၀: GPIO interface ပါသော စက်မှုစက်ရုပ်
===============================================================

ဤ demo သည် GPIO interface များနှင့် မည်သို့ ဆက်သွယ်မည်ကို ပြသသည်။

*RRBot* URDF ဖိုင်များကို ``description/urdf`` ဖိုင်တွဲတွင် တွေ့နိုင်သည်။

1. *RRBot* ဖော်ပြချက်များ ကောင်းစွာလုပ်ဆောင်ကြောင်း စစ်ရန် အောက်ပါ launch command များကို အသုံးပြုပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_10 view_robot.launch.py


2. *RRBot* ဥပမာကို စတင်ရန် terminal ဖွင့်ပြီး ROS2 workspace ကို source လုပ်ကာ launch file ကို အောက်ပါအတိုင်း လုပ်ဆောင်ပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_10 rrbot.launch.py

   launch file က စက်ရုပ် hardware နှင့် controller များကို ဖွင့်တင်ပြီး စတင်သည်။

3. terminal အသစ်ဖွင့်ပြီး အောက်ပါတို့ကို လုပ်ဆောင်၍ hardware interface က ကောင်းစွာဖွင့်တင်ထားကြောင်း စစ်ပါ-

   .. code-block:: console

    ros2 control list_hardware_interfaces

   .. code-block::

    command interfaces
        flange_analog_IOs/analog_output1 [available] [claimed]
        flange_vacuum/vacuum [available] [claimed]
        joint1/position [available] [claimed]
        joint2/position [available] [claimed]
    state interfaces
        flange_analog_IOs/analog_input1
        flange_analog_IOs/analog_input2
        flange_analog_IOs/analog_output1
        flange_vacuum/vacuum
        joint1/position
        joint2/position

   example_1 ရှိ *RRBot* နှင့် မတူဘဲ ယခု joint များအပြင် GPIO interface များကိုလည်း တွေ့ရသည်။

4. controller များ လုပ်ဆောင်နေကြောင်း အောက်ပါအတိုင်း စစ်ပါ-

   .. code-block:: shell

    ros2 control list_controllers

   .. code-block:: shell

    joint_state_broadcaster     joint_state_broadcaster/JointStateBroadcaster        active
    gpio_controller             gpio_controllers/GpioCommandController               active
    forward_position_controller forward_command_controller/ForwardCommandController  active

5. အထက်ပါ output ရပါက ROS 2 CLI interface ဖြင့် *joint_state_broadcaster* မှ ထုတ်ပြန်သော ``/joint_states`` topic ကို subscribe လုပ်နိုင်သည်-

   .. code-block:: shell

    ros2 topic echo /joint_states --once


   ၎င်းသည် joint များ၏ ရွေ့လျားမှုဆိုင်ရာ state interface (``position``) ကို ပြသည်။

   .. code-block:: shell

      header:
        stamp:
          sec: 1730670203
          nanosec: 875008879
        frame_id: ''
      name:
      - joint1
      - joint2
      position:
      - 0.0
      - 0.0
      velocity: []
      effort: []
      ---

   ROS 2 CLI interface ဖြင့် *gpio_controller* မှ ထုတ်ပြန်သော ``/gpio_controller/gpio_states`` topic ကိုလည်း subscribe လုပ်နိုင်သည်-

   .. code-block:: shell

    ros2 topic echo /gpio_controller/gpio_states

   configure လုပ်ထားသော GPIO များ၏ state_interfaces တန်ဖိုးများကို ပြသသည်-

   .. code-block:: shell

    header:
      stamp:
        sec: 1731875120
        nanosec: 2015630
      frame_id: ''
    interface_groups:
    - flange_analog_IOs
    - flange_vacuum
    interface_values:
    - interface_names:
      - analog_output1
      - analog_input1
      - analog_input2
      values:
      - 0.0
      - 991951680.0
      - 1467646976.0
    - interface_names:
      - vacuum
      values:
      - 0.0
    ---


6. ယခု ROS 2 CLI interface ဖြင့် *gpio_controller* သို့ command ပို့နိုင်သည်။ message တစ်စောင်တည်းတွင် interface တစ်ခု သို့မဟုတ် အားလုံးကို တစ်ပြိုင်နက် သတ်မှတ်နိုင်သည်-

   .. code-block:: shell

    ros2 topic pub /gpio_controller/commands control_msgs/msg/DynamicInterfaceGroupValues "{interface_groups: [flange_analog_IOs], interface_values: [{interface_names: [analog_output1], values: [0.5]}]}"

    ros2 topic pub /gpio_controller/commands control_msgs/msg/DynamicInterfaceGroupValues "{interface_groups: [flange_vacuum], interface_values: [{interface_names: [vacuum], values: [0.27]}]}"

    ros2 topic pub /gpio_controller/commands control_msgs/msg/DynamicInterfaceGroupValues "{interface_groups: [flange_vacuum, flange_analog_IOs], interface_values: [{interface_names: [vacuum], values: [0.27]}, {interface_names: [analog_output1], values: [0.5]} ]}"

   launch file စတင်ထားသော terminal တွင် ``/gpio_controller/gpio_states`` topic ပြောင်းလဲမှုနှင့် အခြား output ကို မြင်ရမည် (ဥပမာ)-

   .. code-block:: shell

    [ros2_control_node-1] [INFO] [1721765648.271058850] [controller_manager.resource_manager.hardware_component.system.RRBot]: Writing commands:
    [ros2_control_node-1]   0.50 for GPIO output '0'
    [ros2_control_node-1]   0.70 for GPIO output '1'

7. ros2_control hardware component ကို စစ်ဆေးကြပါစို့။ အောက်ပါ command ကို လုပ်ဆောင်ပါ-

  .. code-block:: shell

    ros2 control list_hardware_components

  အောက်ပါအတိုင်း ရမည်-

  .. code-block:: shell

    Hardware Component 1
        name: RRBot
        type: system
        plugin name: ros2_control_demo_example_10/RRBotSystemWithGPIOHardware
        state: id=3 label=active
        command interfaces
                joint1/position [available] [claimed]
                joint2/position [available] [claimed]
                flange_analog_IOs/analog_output1 [available] [claimed]
                flange_vacuum/vacuum [available] [claimed]

  ၎င်းသည် custom hardware interface plugin ကို ဖွင့်တင်ပြီး လုပ်ဆောင်နေကြောင်း ပြသည်။ စက်ရုပ်အစစ်တစ်လုံးကို အသုံးပြု၍ simulator မလုပ်ဆောင်ဘဲ လုပ်သည့်အခါ custom hardware မရေးဘဲ ``mock_components/GenericSystem`` hardware component ကို အသုံးပြုခြင်းက များသောအားဖြင့် ပိုမြန်သည်။ launch file ကို ရပ်ပြီး parameter ထပ်တိုး၍ ထပ်မံစတင်ပါ-

  .. code-block:: shell

    ros2 launch ros2_control_demo_example_10 rrbot.launch.py use_mock_hardware:=True

  ``-v`` ရွေးချယ်မှုဖြင့် ``list_hardware_components`` ကို လုပ်ဆောင်ပါ-

  .. code-block:: shell

    ros2 control list_hardware_components -v

  ယခု အောက်ပါအတိုင်း ရမည်-

  .. code-block:: shell

    Hardware Component 1
        name: RRBot
        type: system
        plugin name: mock_components/GenericSystem
        state: id=3 label=active
        command interfaces
                joint1/position [available] [claimed]
                joint2/position [available] [claimed]
                flange_analog_IOs/analog_output1 [available] [claimed]
                flange_vacuum/vacuum [available] [claimed]
        state interfaces
                joint1/position [available]
                joint2/position [available]
                flange_analog_IOs/analog_output1 [available]
                flange_analog_IOs/analog_input1 [available]
                flange_analog_IOs/analog_input2 [available]
                flange_vacuum/vacuum [available]

  ယခုတော့ ``mock_components/GenericSystem`` plugin ကို ဖွင့်တင်ထားသည်ကို တွေ့ရမည်။ ၎င်းသည် အမည်တူ command interface များကို state interface များသို့ mirror လုပ်ပေးသည်။ အောက်ပါတို့ကို ထပ်မံလုပ်ဆောင်ပါ-

  .. code-block:: shell

    ros2 topic echo /gpio_controller/gpio_states

  ထပ်မံလုပ်ဆောင်ပါက command မရရှိသရွေ့ state interface တန်ဖိုးများသည် vacuum interface မှလွဲ၍ ယခု ``nan`` ဖြစ်နေသည်ကို တွေ့ရမည်။

  .. code-block:: shell

    header:
      stamp:
        sec: 1731875298
        nanosec: 783713170
      frame_id: ''
    interface_groups:
    - flange_analog_IOs
    - flange_vacuum
    interface_values:
    - interface_names:
      - analog_output1
      - analog_input1
      - analog_input2
      values:
      - .nan
      - .nan
      - .nan
    - interface_names:
      - vacuum
      values:
      - 1.0
    ---

  vacuum interface အတွက် URDF ဖိုင်တွင် initial value ``1.0`` သတ်မှတ်ထားသောကြောင့် ဖြစ်သည်။

  .. code-block:: xml

      <gpio name="flange_vacuum">
        <command_interface name="vacuum"/>
        <state_interface name="vacuum">
          <param name="initial_value">1.0</param>
        </state_interface>
      </gpio>

  ``/gpio_controller/commands`` သို့ topic ကို ထပ်မံပို့ပါက GPIO command interface များသည် သက်ဆိုင်ရာ state interface များသို့ mirror ဖြစ်သွားသည်ကို တွေ့ရမည်။

ဤ demo တွင် အသုံးပြုသော ဖိုင်များ
-------------------------

- Launch ဖိုင်: `rrbot.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_10/bringup/launch/rrbot.launch.py>`__
- Controller များ၏ YAML ဖိုင်: `rrbot_controllers.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_10/bringup/config/rrbot_controllers.yaml>`__
- URDF ဖိုင်: `rrbot.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_10/description/urdf/rrbot.urdf.xacro>`__

  + ဖော်ပြချက်: `rrbot_description.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/urdf/rrbot_description.urdf.xacro>`__
  + ``ros2_control`` tag: `rrbot.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_10/description/ros2_control/rrbot.ros2_control.xacro>`__

- RViz ပြင်ဆင်သတ်မှတ်မှု: `rrbot.rviz <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/rviz/rrbot.rviz>`__

- ဟာ့ဒ်ဝဲ interface plugin:

  + `rrbot.cpp <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_10/hardware/rrbot.cpp>`__
  + `generic_system.cpp <https://github.com/ros-controls/ros2_control/tree/{REPOS_FILE_BRANCH}/hardware_interface/src/mock_components/generic_system.cpp>`__


ဤ demo မှ controller များ
--------------------------
- ``Joint State Broadcaster`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/joint_state_broadcaster>`__): :ref:`doc <joint_state_broadcaster_userdoc>`
- ``Forward Command Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/forward_command_controller>`__): :ref:`doc <forward_command_controller_userdoc>`
- ``GPIO Command Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/gpio_controllers>`__): :ref:`doc <gpio_controllers_userdoc>`
