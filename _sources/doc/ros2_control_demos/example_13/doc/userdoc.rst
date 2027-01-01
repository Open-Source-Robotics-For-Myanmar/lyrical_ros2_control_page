:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_13/doc/userdoc.rst

.. _ros2_control_demos_example_13_userdoc:

ဥပမာ ၁၃: lifecycle management ပါသော စက်ရုပ်များစနစ်
==========================================================

ဤဥပမာသည် controller manager instance တစ်ခုတွင် စက်ရုပ်များစွာ ထည့်သွင်းနည်းကို ပြသသည်။
ထို့ပြင် hardware lifecycle management ကိုလည်း ပြသသည်။

Hardware နှင့် interface များ
-------------------------

- RRBotSystemPositionOnly (auto-start)

  - Command ပေးသည့် interface:

    - rrbot_joint1/position
    - rrbot_joint2/position

  - State ဖော်ပြသည့် interface:

    - rrbot_joint1/position
    - rrbot_joint2/position

- ExternalRRBotFTSensor (auto-start)

  - State ဖော်ပြသည့် interface:

    - rrbot_tcp_fts_sensor/force.x
    - rrbot_tcp_fts_sensor/force.y
    - rrbot_tcp_fts_sensor/force.z
    - rrbot_tcp_fts_sensor/torque.x
    - rrbot_tcp_fts_sensor/torque.y
    - rrbot_tcp_fts_sensor/torque.z

- RRBotSystemWithSensor (auto-configure)

  - Command ပေးသည့် interface:

    - rrbot_with_sensor_joint1/position
    - rrbot_with_sensor_joint2/position

  - State ဖော်ပြသည့် interface:

    - rrbot_with_sensor_joint1/position
    - rrbot_with_sensor_joint2/position
    - rrbot_with_sensor_tcp_fts_sensor/force.x
    - rrbot_with_sensor_tcp_fts_sensor/torque.z

- ThreeDofBot

  - Command interface

    - threedofbot_joint1/position
    - threedofbot_joint1/pid_gain
    - threedofbot_joint2/position
    - threedofbot_joint2/pid_gain
    - threedofbot_joint3/position
    - threedofbot_joint3/pid_gain

  - State ဖော်ပြသည့် interface:

    - threedofbot_joint1/position
    - threedofbot_joint1/pid_gain
    - threedofbot_joint2/position
    - threedofbot_joint2/pid_gain
    - threedofbot_joint3/position
    - threedofbot_joint3/pid_gain

ရရှိနိုင်သော controller များ
-------------------------

- Global

  - ``joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster]``

- RRBotSystemPositionOnly

  - ``rrbot_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster]``
  - ``rrbot_position_controller[forward_command_controller/ForwardCommandController]``

- ExternalRRBotFTSensor

  - ``rrbot_external_fts_broadcaster[force_torque_sensor_broadcaster/ForceTorqueSensorBroadcaster]``

- RRBotSystemPositionOnly

  - ``rrbot_with_sensor_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster]``
  - ``rrbot_with_sensor_position_controller[forward_command_controller/ForwardCommandController]``
  - ``rrbot_with_sensor_fts_broadcaster[force_torque_sensor_broadcaster/ForceTorqueSensorBroadcaster]``

- FakeThreeDofBot

  - ``threedofbot_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster]``
  - ``threedofbot_position_controller[forward_command_controller/ForwardCommandController]``
  - ``threedofbot_pid_gain_controller[forward_command_controller/ForwardCommandController]``


Hardware lifecycle အတွက် သတိပြုချက်များ
--------------------------------

- လက်ရှိတွင် အသုံးပြုနိုင်သော interface နှင့် ၎င်းကိုအသုံးပြုသော controller များအကြား synchronization မရှိသေးပါ။
  ဒါကြောင့် ၎င်းတို့အသုံးပြုသော interface ကို unavailable မလုပ်မီ controller ကို ရပ်သင့်သည်။
  မပြုဘဲ interface ကို အရင် deactivate/cleanup လုပ်ပါက ကွန်ပျူတာတွင် ပြဿနာ ဖြစ်နိုင်သည်။
- Global Joint State Broadcaster က စတင်ပြီးနောက် အသုံးပြုနိုင်လာသော interface များကို ထုတ်လွှင့်မည်မဟုတ်ပါ။
  ယာယီအားဖြင့် ၎င်းကို လက်ဖြင့် restart လုပ်ပါ။ restart ကာလတွင် TF-transform မရရှိနိုင်ပါ။
- controller ကို တစ်ပြိုင်နက် စတင်/ရပ်နေစဉ် hardware lifecycle (state ပြောင်းလဲမှု) က ``update`` loop ကို အနှောင့်အယှက် ဖြစ်စေနိုင်သည်။

``rqt_controller_manager`` ဖြင့် controller များကို စစ်ဆေးခြင်း
----------------------------------------------------------

ဤဥပမာကို စတင်သောအခါ ``rqt_controller_manager`` ကို RViz နှင့်အတူ အလိုအလျောက် launch လုပ်သည်။
controller manager တစ်ခုအောက်ရှိ controller နှင့် hardware component အားလုံးကို ကြည့်ရန်၊ active/deactive လုပ်ရန်၊ စစ်ဆေးရန် graphical interface ပေးသည်။ hardware component ၄ ခုတွင် controller ၁၀ ခုပါသော စက်ရုပ်များစွာ ဥပမာအတွက် အထူးအသုံးဝင်သည်။

လက်ဖြင့် ဖွင့်ရန်-

.. code-block:: shell

  ros2 run rqt_controller_manager rqt_controller_manager

အပေါ်ဘယ် drop-down မှ controller manager namespace ကို ``/controller_manager`` သို့ သတ်မှတ်ပါ။
အောက်ပါသင်တန်းအဆင့်များရှိ လုပ်ဆောင်ချက်များ (hardware active လုပ်ခြင်း၊ controller ပြောင်းခြင်း) ကို CLI မလိုဘဲ ဤ GUI မှ တိုက်ရိုက်လုပ်နိုင်သည်။

GUI မပါဘဲ launch လုပ်ရန် ``rqt:=false`` ပေးပါ-

.. code-block:: shell

  ros2 launch ros2_control_demo_example_13 three_robots.launch.py rqt:=false


သင်တန်းအဆင့်များ
--------------------------

.. include:: ../../doc/run_from_docker.rst

1. အောက်ပါ command ဖြင့် ဥပမာကို စတင်ပြီးနောက်-

  .. code-block:: shell

   ros2 launch ros2_control_demo_example_13 three_robots.launch.py

  အောက်ပါမြင်ကွင်း ဖြစ်မည်-

  - ညာဘက်စက်ရုပ် ရွေ့နေသည် (RRBotSystemPositionOnly - auto-start အသုံးပြု)

    - interface အားလုံး အသုံးပြုနိုင်ပြီး position controller စတင်ကာ command လက်ခံနေသည်
    - controller အားလုံး လုပ်ဆောင်နေသည်

  - ဘယ်ဘက်စက်ရုပ် မတ်တပ်ရပ်နေသည် (RRBotWithSensor - auto-configure အသုံးပြု)

    - state interface များသာ အသုံးပြုနိုင်သဖြင့် မြင်ယောင်ဖော်နိုင်သော်လည်း မရွေ့နိုင်
    - position command controller မလုပ်ဆောင်

  - အလယ်စက်ရုပ် "ပျက်နေသည်" (FakeThreeDofBot - initialize လုပ်ထားခြင်းသာ)

    - interface မရှိ
    - controller အားလုံး inactive

  Hardware အခြေအနေ-

  .. code-block:: shell

    $ ros2 control list_hardware_components
    Hardware Component 1
      name: FakeThreeDofBot
      type: system
      plugin name: mock_components/GenericSystem
      state: id=1 label=unconfigured
      command interfaces
              threedofbot_joint1/position [unavailable] [unclaimed]
              threedofbot_joint1/pid_gain [unavailable] [unclaimed]
              threedofbot_joint2/position [unavailable] [unclaimed]
              threedofbot_joint2/pid_gain [unavailable] [unclaimed]
              threedofbot_joint3/position [unavailable] [unclaimed]
              threedofbot_joint3/pid_gain [unavailable] [unclaimed]
    Hardware Component 2
            name: RRBotSystemWithSensor
            type: system
            plugin name: ros2_control_demo_hardware/RRBotSystemWithSensorHardware
            state: id=2 label=inactive
            command interfaces
                    rrbot_with_sensor_joint1/position [available] [unclaimed]
                    rrbot_with_sensor_joint2/position [available] [unclaimed]
    Hardware Component 3
            name: ExternalRRBotFTSensor
            type: sensor
            plugin name: ros2_control_demo_hardware/ExternalRRBotForceTorqueSensorHardware
            state: id=3 label=active
            command interfaces
    Hardware Component 4
            name: RRBotSystemPositionOnly
            type: system
            plugin name: ros2_control_demo_hardware/RRBotSystemPositionOnlyHardware
            state: id=3 label=active
            command interfaces
                    rrbot_joint1/position [available] [claimed]
                    rrbot_joint2/position [available] [claimed]

  Controller အခြေအနေ-

  .. code-block:: shell

    $ ros2 control list_controllers
    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    rrbot_external_fts_broadcaster[force_torque_sensor_broadcaster/ForceTorqueSensorBroadcaster] active
    rrbot_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    rrbot_position_controller[forward_command_controller/ForwardCommandController] active
    rrbot_with_sensor_fts_broadcaster[force_torque_sensor_broadcaster/ForceTorqueSensorBroadcaster] active
    rrbot_with_sensor_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    rrbot_with_sensor_position_controller[forward_command_controller/ForwardCommandController] inactive
    threedofbot_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] inactive
    threedofbot_pid_gain_controller[forward_command_controller/ForwardCommandController] inactive
    threedofbot_position_controller[forward_command_controller/ForwardCommandController] inactive


2. ``RRBotWithSensor`` hardware component ကို active လုပ်ပါ။ ros2controlcli ကို အသုံးပြုနိုင်သည်-

  .. code-block:: shell

    ros2 control set_hardware_component_state RRBotSystemWithSensor active

  သို့မဟုတ် service ကို လက်ဖြင့် ခေါ်နိုင်သည်-

  .. code-block:: shell

    ros2 service call /controller_manager/set_hardware_component_state controller_manager_msgs/srv/SetHardwareComponentState "
    name: RRBotSystemWithSensor
    target_state:
      id: 0
      label: active"

  ထို့နောက် ယင်း၏ position controller ကို အောက်ပါအတိုင်း active လုပ်ပါ-

  .. code-block:: shell

    ros2 control switch_controllers --activate rrbot_with_sensor_position_controller

  အခြေအနေ-

  - ညာဘက်စက်ရုပ် ရွေ့နေသည်
  - ဘယ်ဘက်စက်ရုပ် ရွေ့နေသည်
  - အလယ်စက်ရုပ် "ပျက်နေသည်"

  Hardware အခြေအနေ: ``RRBotSystemWithSensor`` ယခု active အခြေအနေနှင့် ရှိသည်

  .. code-block:: shell

    $ ros2 control list_hardware_components
    ...
    Hardware Component 2
        name: RRBotSystemWithSensor
        type: system
        plugin name: ros2_control_demo_example_4/RRBotSystemWithSensorHardware
        state: id=3 label=active
        command interfaces
                rrbot_with_sensor_joint1/position [available] [claimed]
                rrbot_with_sensor_joint2/position [available] [claimed]
    ...

  Controller အခြေအနေ: ``rrbot_with_sensor_position_controller`` ယခု active ဖြစ်သည်-

  .. code-block:: shell

    $ ros2 control list_controllers
    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    rrbot_external_fts_broadcaster[force_torque_sensor_broadcaster/ForceTorqueSensorBroadcaster] active
    rrbot_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    rrbot_position_controller[forward_command_controller/ForwardCommandController] active
    rrbot_with_sensor_fts_broadcaster[force_torque_sensor_broadcaster/ForceTorqueSensorBroadcaster] active
    rrbot_with_sensor_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    rrbot_with_sensor_position_controller[forward_command_controller/ForwardCommandController] active
    threedofbot_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] inactive
    threedofbot_pid_gain_controller[forward_command_controller/ForwardCommandController] inactive
    threedofbot_position_controller[forward_command_controller/ForwardCommandController] inactive


3. ``FakeThreeDofBot`` နှင့် ယင်း၏ joint state broadcaster ကို configure လုပ်ပါ။ အောက်ပါတို့ကို လုပ်ဆောင်ပါ-

  .. code-block:: shell

    ros2 control set_hardware_component_state FakeThreeDofBot inactive
    ros2 control switch_controllers --activate threedofbot_joint_state_broadcaster

  အခြေအနေ-

  - ညာဘက်စက်ရုပ် ရွေ့နေသည်
  - ဘယ်ဘက်စက်ရုပ် ရွေ့နေသည်
  - အလယ်စက်ရုပ် "ပျက်နေဆဲ"

  Hardware အခြေအနေ: ``FakeThreeDofBot`` inactive ဖြစ်သည်။

  .. code-block:: shell

    $ ros2 control list_hardware_components
    Hardware Component 1
          name: FakeThreeDofBot
          type: system
          plugin name: mock_components/GenericSystem
          state: id=2 label=inactive
          command interfaces
                  threedofbot_joint1/position [available] [unclaimed]
                  threedofbot_joint1/pid_gain [available] [unclaimed]
                  threedofbot_joint2/position [available] [unclaimed]
                  threedofbot_joint2/pid_gain [available] [unclaimed]
                  threedofbot_joint3/position [available] [unclaimed]
                  threedofbot_joint3/pid_gain [available] [unclaimed]
    ...

  Controller အခြေအနေ: ``threedofbot_joint_state_broadcaster`` ယခု active ဖြစ်သည်-

  .. code-block:: shell

    $ ros2 control list_controllers
    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    rrbot_external_fts_broadcaster[force_torque_sensor_broadcaster/ForceTorqueSensorBroadcaster] active
    rrbot_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    rrbot_position_controller[forward_command_controller/ForwardCommandController] active
    rrbot_with_sensor_fts_broadcaster[force_torque_sensor_broadcaster/ForceTorqueSensorBroadcaster] active
    rrbot_with_sensor_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    rrbot_with_sensor_position_controller[forward_command_controller/ForwardCommandController] active
    threedofbot_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    threedofbot_pid_gain_controller[forward_command_controller/ForwardCommandController] inactive
    threedofbot_position_controller[forward_command_controller/ForwardCommandController] inactive


4. framework မှ အသုံးပြုနိုင်သော state အားလုံးကို ထုတ်လွှင့်ရန် global joint state broadcaster ကို restart လုပ်ပါ။ နှိုင်းယှဉ်ရန် output ကို ဦးစွာစစ်ပါ-

  .. code-block:: shell

    ros2 topic echo /joint_states --once

  Restart လုပ်ပါ-

  .. code-block:: shell

    ros2 control switch_controllers --deactivate joint_state_broadcaster
    ros2 control switch_controllers --activate joint_state_broadcaster

  နှိုင်းယှဉ်ရန် output စစ်ပါက ယခု ``threedofbot`` နှင့် ``rrbot_with_sensor`` ရှိ joint state များကိုလည်း ထုတ်လွှင့်သည်-

  .. code-block:: shell

    ros2 topic echo /joint_states --once

  အခြေအနေ (``joint_state_broadcaster`` restart ကာလတွင် အားလုံး ရပ်နေသည်)-

  - ညာဘက်စက်ရုပ် ရွေ့နေသည်
  - ဘယ်ဘက်စက်ရုပ် ရွေ့နေသည်
  - အလယ်စက်ရုပ် ယခု "မတ်တပ်ရပ်" နေသည်

5. ``FakeThreeDofBot`` နှင့် ယင်း၏ controller များကို active လုပ်ပါ။ အောက်ပါတို့ကို လုပ်ဆောင်ပါ-

  .. code-block:: shell

    ros2 control set_hardware_component_state FakeThreeDofBot active
    ros2 control switch_controllers --activate threedofbot_pid_gain_controller threedofbot_position_controller

  အခြေအနေ-

  - ညာဘက်စက်ရုပ် ရွေ့နေသည်
  - ဘယ်ဘက်စက်ရုပ် ရွေ့နေသည်
  - အလယ်စက်ရုပ် ရွေ့နေသည်

  Hardware အခြေအနေ: ``FakeThreeDofBot`` active ဖြစ်သည်။

  .. code-block:: shell

    $ ros2 control list_hardware_components
    Hardware Component 1
        name: FakeThreeDofBot
        type: system
        plugin name: mock_components/GenericSystem
        state: id=3 label=active
        command interfaces
                threedofbot_joint1/position [available] [claimed]
                threedofbot_joint1/pid_gain [available] [claimed]
                threedofbot_joint2/position [available] [claimed]
                threedofbot_joint2/pid_gain [available] [claimed]
                threedofbot_joint3/position [available] [claimed]
                threedofbot_joint3/pid_gain [available] [claimed]
    ...

  Controller အခြေအနေ (အားလုံး ယခု active)-

  .. code-block:: shell

    $ ros2 control list_controllers
    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    rrbot_external_fts_broadcaster[force_torque_sensor_broadcaster/ForceTorqueSensorBroadcaster] active
    rrbot_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    rrbot_position_controller[forward_command_controller/ForwardCommandController] active
    rrbot_with_sensor_fts_broadcaster[force_torque_sensor_broadcaster/ForceTorqueSensorBroadcaster] active
    rrbot_with_sensor_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    rrbot_with_sensor_position_controller[forward_command_controller/ForwardCommandController] active
    threedofbot_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    threedofbot_pid_gain_controller[forward_command_controller/ForwardCommandController] active
    threedofbot_position_controller[forward_command_controller/ForwardCommandController] active


6. ``RRBotSystemPositionOnly`` နှင့် ယင်း၏ position controller ကို (ဦးစွာ) deactivate လုပ်ပါ။ အောက်ပါတို့ကို လုပ်ဆောင်ပါ-

  .. code-block:: shell

    ros2 control switch_controllers --deactivate rrbot_position_controller
    ros2 control set_hardware_component_state RRBotSystemPositionOnly inactive

  အခြေအနေ-

  - ညာဘက်စက်ရုပ် ယခင်နေရာတွင် "မတ်တပ်ရပ်" နေသည်
  - ဘယ်ဘက်စက်ရုပ် ရွေ့နေသည်
  - အလယ်စက်ရုပ် ရွေ့နေသည်

  Hardware အခြေအနေ: ``RRBotSystemPositionOnly`` inactive ဖြစ်သည်။

  .. code-block:: shell

    $ ros2 control list_hardware_components
    ...
    Hardware Component 4
        name: RRBotSystemPositionOnly
        type: system
        plugin name: ros2_control_demo_example_5/RRBotSystemPositionOnlyHardware
        state: id=2 label=inactive
        command interfaces
                rrbot_joint1/position [available] [unclaimed]
                rrbot_joint2/position [available] [unclaimed]
    ...

  Controller အခြေအနေ: ``rrbot_position_controller`` ယခု inactive ဖြစ်သည်-

  .. code-block:: shell

    $ ros2 control list_controllers
    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    rrbot_external_fts_broadcaster[force_torque_sensor_broadcaster/ForceTorqueSensorBroadcaster] active
    rrbot_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    rrbot_position_controller[forward_command_controller/ForwardCommandController] inactive
    rrbot_with_sensor_fts_broadcaster[force_torque_sensor_broadcaster/ForceTorqueSensorBroadcaster] active
    rrbot_with_sensor_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    rrbot_with_sensor_position_controller[forward_command_controller/ForwardCommandController] active
    threedofbot_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    threedofbot_pid_gain_controller[forward_command_controller/ForwardCommandController] active
    threedofbot_position_controller[forward_command_controller/ForwardCommandController] active


7. ``RRBotSystemPositionOnly`` ကို unconfigured အခြေအနေသို့ သတ်မှတ်ပြီး ယင်း၏ joint state broadcaster ကို deactivate လုပ်ပါ။ global joint state broadcaster ကိုလည်း restart လုပ်ပါ။ အောက်ပါတို့ကို လုပ်ဆောင်ပါ-

  .. code-block:: shell

    ros2 control switch_controllers --deactivate rrbot_joint_state_broadcaster joint_state_broadcaster
    ros2 control set_hardware_component_state RRBotSystemPositionOnly unconfigured
    ros2 control switch_controllers --activate joint_state_broadcaster

  အခြေအနေ (``joint_state_broadcaster`` restart ကာလတွင် အားလုံး ရပ်နေသည်)-

  - ညာဘက်စက်ရုပ် မရွေ့ဘဲ ရပ်နေသည်
  - ဘယ်ဘက်စက်ရုပ် ရွေ့နေသည်
  - အလယ်စက်ရုပ် ရွေ့နေသည်

  Controller အခြေအနေ-

  .. code-block:: shell

    $ ros2 control list_controllers
    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    rrbot_external_fts_broadcaster[force_torque_sensor_broadcaster/ForceTorqueSensorBroadcaster] active
    rrbot_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] inactive
    rrbot_position_controller[forward_command_controller/ForwardCommandController] inactive
    rrbot_with_sensor_fts_broadcaster[force_torque_sensor_broadcaster/ForceTorqueSensorBroadcaster] active
    rrbot_with_sensor_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    rrbot_with_sensor_position_controller[forward_command_controller/ForwardCommandController] active
    threedofbot_joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    threedofbot_pid_gain_controller[forward_command_controller/ForwardCommandController] active
    threedofbot_position_controller[forward_command_controller/ForwardCommandController] active

ဤ demo တွင် အသုံးပြုသော ဖိုင်များ
-------------------------

- Launch ဖိုင်: `three_robots.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_13/bringup/launch/three_robots.launch.py>`__
- Controller များ၏ YAML ဖိုင်: `three_robots_controllers.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_13/bringup/config/three_robots_controllers.yaml>`__
- URDF ဖိုင်: `three_robots.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_13/description/urdf/three_robots.urdf.xacro>`__

  + ဖော်ပြချက်: `threedofbot_description.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/r3bot/urdf/threedofbot_description.urdf.xacro>`__
  + ``ros2_control`` tag:
    + `threedofbot.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_13/description/ros2_control/threedofbot.ros2_control.xacro>`__
    + `rrbot_system_position_only.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_5/description/ros2_control/rrbot_system_position_only.ros2_control.xacro>`__
    + `rrbot_system_with_sensor.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_4/description/ros2_control/rrbot_system_with_sensor.ros2_control.xacro>`__
- RViz ပြင်ဆင်သတ်မှတ်မှု: `three_robots.rviz <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_13/description/rviz/three_robots.rviz>`__

ဤ demo မှ controller များ
--------------------------
- ``Joint State Broadcaster`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/joint_state_broadcaster>`__): `doc <https://control.ros.org/{REPOS_FILE_BRANCH}/doc/ros2_controllers/joint_state_broadcaster/doc/userdoc.html>`__
- ``Forward Command Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/forward_command_controller>`__): `doc <https://control.ros.org/{REPOS_FILE_BRANCH}/doc/ros2_controllers/forward_command_controller/doc/userdoc.html>`__
- ``rqt Controller Manager`` (`ros2_control repository <https://github.com/ros-controls/ros2_control/tree/{REPOS_FILE_BRANCH}/rqt_controller_manager>`__): `doc <https://control.ros.org/{REPOS_FILE_BRANCH}/doc/ros2_control/controller_manager/doc/userdoc.html#rqt-controller-manager>`__
