:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_2/doc/userdoc.rst

.. _ros2_control_demos_example_2_userdoc:

*********
DiffBot
*********

*DiffBot* (''Differential Mobile Robot'') သည် differential drive ပါသော ရိုးရှင်းသော mobile base ဖြစ်သည်။
စက်ရုပ်သည် differential drive kinematics အတိုင်း ရွေ့လျားသော အိမ်ရာတစ်ခုပုံသဏ္ဍာန် ဖြစ်သည်။

*example_2* အတွက် hardware interface plugin တွင် interface တစ်ခုသာ ပါဝင်အကောင်အထည်ဖော်ထားသည်။

* ဆက်သွယ်မှုကို robot control box နှင့် ဆက်သွယ်ရန် proprietary API ဖြင့် လုပ်ဆောင်သည်။
* joint အားလုံး၏ ဒေတာကို တစ်ပြိုင်နက် ဖလှယ်သည်။

*DiffBot* URDF ဖိုင်များကို ``description/urdf`` ဖိုင်တွဲတွင် တွေ့နိုင်သည်။

.. include:: ../../doc/run_from_docker.rst

ဤ demo တွင် custom controller manager name အသုံးပြုပြီး configuration ကို ရိုးရှင်းစွာ မည်သို့လုပ်ရမည်ကိုလည်း ပြသသည်။ ထို့ပြင် ``.launch.py`` ဗားရှင်းနှင့် တိုက်ရိုက်နှိုင်းယှဉ်နိုင်ရန် launch file အတွက် ``.launch.xml`` ဗားရှင်းကိုလည်း ပေးထားသည်။

တူညီသော machine ပေါ်တွင် hardware စီမံခန့်ခွဲမှုကို ခွဲထုတ်လိုသည့်အခါ စသည်ဖြင့် ``controller_manager`` node ကို အမည်ပြောင်းနိုင်သည်။ default name သတ်မှတ်နည်းကို ``launch.py`` တွင်လည်းကောင်း၊ custom name သတ်မှတ်နည်းကို ``launch.xml`` တွင်လည်းကောင်း ကြည့်ပါ။

   .. code-block:: shell

    ros2 node list | grep diffbot

   manager ``/my_diffbot_manager`` နှင့် hardware node ``/diffbot`` (သို့မဟုတ် URDF name အပေါ်မူတည်၍ တူညီသောအမည်) ကို မြင်ရမည်။

**Configuration မှတ်ချက်**:
``diffbot_controllers.yaml`` ဖိုင်သည် controller parameter များကို ``controller_manager`` namespace အောက်တွင် nest မလုပ်ရကြောင်း ပြသသည်။ spawner သည် controller တစ်ခုစီအတွက် parameter များကို တိုက်ရိုက်ဖွင့်တင်သဖြင့် YAML ဖိုင်တွင် controller များကို root level တွင် ရိုးရှင်းစွာ စာရင်းပြုနိုင်သည်။ ၎င်းက configuration ကို ပိုမိုပြောင်းလွယ်ပြင်လွယ်ပြီး ပြန်အသုံးပြုရပိုလွယ်စေသည်။

သင်တန်းအဆင့်များ
--------------------------

1. *DiffBot* ဖော်ပြချက် ကောင်းစွာလုပ်ဆောင်နေကြောင်း စစ်ရန် အောက်ပါ launch command ကို အသုံးပြုပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_2 view_robot.launch.py

   .. warning::
    Terminal တွင် အောက်ပါ output ရခြင်းသည် ပုံမှန်ဖြစ်သည်- ``Warning: Invalid frame ID "odom" passed to canTransform argument target_frame - frame does not exist``။
    ၎င်းသည် ``joint_state_publisher_gui`` node စတင်ရန် အချိန်အနည်းငယ်လိုအပ်သောကြောင့် ဖြစ်သည်။

   .. image:: diffbot.png
    :width: 400
    :alt: Differential drive အသုံးပြုသော မိုဘိုင်းစက်ရုပ်

2. *DiffBot* ဥပမာကို စတင်ရန် terminal ဖွင့်ပြီး ROS2 workspace ကို source လုပ်ကာ launch file ကို အောက်ပါအတိုင်း လုပ်ဆောင်ပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_2 diffbot.launch.py

   launch file က စက်ရုပ် hardware၊ controller များကို ဖွင့်တင်ပြီး စတင်ကာ *RViz* ကို ဖွင့်သည်။
   စတင်သည့် terminal တွင် hardware implementation မှ internal state များကို ပြသသော output များစွာရှိမည်။
   အပိုထုတ်ယူမှုကို demo အတွက်သာ ထည့်ထားခြင်းဖြစ်သည်။ hardware interface implementation တွင် terminal ထုတ်ယူခြင်းကို အတတ်နိုင်ဆုံး ရှောင်သင့်သည်။

   *RViz* တွင် လိမ္မော်ရောင်အိမ်ရာမြင်ရပါက အားလုံးကောင်းစွာ စတင်ထားသည်။
   သေချာစေရန် *DiffBot* မရွေ့မီ control system ကို စစ်ဆေးကြပါစို့။

3. terminal အသစ်ဖွင့်ပြီး အောက်ပါတို့ကို လုပ်ဆောင်၍ hardware interface က ကောင်းစွာဖွင့်တင်ထားကြောင်း စစ်ပါ-

   .. code-block:: shell

    ros2 control list_hardware_interfaces

   အောက်ပါအတိုင်း ရမည်-

   .. code-block:: shell

    command interfaces
          left_wheel_joint/velocity [available] [claimed]
          right_wheel_joint/velocity [available] [claimed]
    state interfaces
          left_wheel_joint/position
          left_wheel_joint/velocity
          right_wheel_joint/position
          right_wheel_joint/velocity

   command interface ရှိ ``[claimed]`` marker က controller တွင် *DiffBot* ကို ထိန်းချုပ်ခွင့်ရှိကြောင်း ဖော်ပြသည်။

   ထို့ပြင် ယင်း command interface က differential drive စက်ရုပ်တွင် ပုံမှန်ဖြစ်သော ``velocity`` အမျိုးအစားဖြစ်ကြောင်း တွေ့ရသည်။

4. controller များ လုပ်ဆောင်နေကြောင်း စစ်ပါ-

   .. code-block:: shell

    ros2 control list_controllers

   အောက်ပါအတိုင်း ရမည်-

   .. code-block:: shell

    diffbot_base_controller[diff_drive_controller/DiffDriveController] active
    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active

5. အားလုံးပုံမှန်ပါက ROS 2 CLI interface ဖြင့် *Diff Drive Controller* သို့ command ပို့နိုင်သည်-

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

   *RViz* တွင် လိမ္မော်ရောင်အိမ်ရာ အဝိုင်းပတ်ရွေ့နေသည်ကို မြင်ရမည်။
   launch file စတင်ထားသော terminal တွင် ပြောင်းလဲနေသော state များကိုလည်း မြင်ရမည်။

   .. code-block:: shell

    [ros2_control_node-1] [INFO] [1721762311.808415917] [controller_manager.resource_manager.hardware_component.system.DiffBot]: Writing commands:
    [ros2_control_node-1]   command 43.33 for 'left_wheel_joint'!
    [ros2_control_node-1]   command 50.00 for 'right_wheel_joint'!

6. ros2_control hardware component ကို စစ်ဆေးကြပါစို့။ အောက်ပါတို့ကို လုပ်ဆောင်ပါ-

  .. code-block:: shell

    ros2 control list_hardware_components

  အောက်ပါအတိုင်း ရမည်-

  .. code-block:: shell

    Hardware Component 1
            name: DiffBot
            type: system
            plugin name: ros2_control_demo_example_2/DiffBotSystemHardware
            state: id=3 label=active
            command interfaces
                    left_wheel_joint/velocity [available] [claimed]
                    right_wheel_joint/velocity [available] [claimed]

  ၎င်းသည် custom hardware interface plugin ကို ဖွင့်တင်ပြီး လုပ်ဆောင်နေကြောင်း ပြသည်။ စက်ရုပ်အစစ်တစ်လုံးကို simulator မလုပ်ဆောင်ဘဲ အသုံးပြုသည့်အခါ custom hardware မရေးဘဲ ``mock_components/GenericSystem`` hardware component ကို အသုံးပြုခြင်းက များသောအားဖြင့် ပိုမြန်သည်။ launch file ကို ရပ်ပြီး parameter ထပ်တိုး၍ ထပ်မံစတင်ပါ-

  .. code-block:: shell

    ros2 launch ros2_control_demo_example_2 diffbot.launch.py use_mock_hardware:=True

  အောက်ပါတို့ကို လုပ်ဆောင်ပါ-

  .. code-block:: shell

    ros2 control list_hardware_components

  ယခု အောက်ပါအတိုင်း ရမည်-

  .. code-block:: shell

    Hardware Component 1
        name: DiffBot
        type: system
        plugin name: mock_components/GenericSystem
        state: id=3 label=active
        command interfaces
                left_wheel_joint/velocity [available] [claimed]
                right_wheel_joint/velocity [available] [claimed]

  plugin တစ်မျိုးကို ဖွင့်တင်ထားသည်ကို တွေ့ရမည်။ `diffbot.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_2/description/ros2_control/diffbot.ros2_control.xacro>`__ တွင် plugin ကို ``calculate_dynamics`` parameter နှင့်အတူ ဖွင့်တင်နည်းကို ရှာဖွေနိုင်သည်။

  .. code-block:: xml

    <hardware>
      <plugin>mock_components/GenericSystem</plugin>
      <param name="calculate_dynamics">true</param>
    </hardware>

  ၎င်းသည် velocity command များကို position state interface သို့ ပေါင်းစည်းခွင့်ပေးသည်။ စက်ရုပ်ရွေ့နေပါက position တန်ဖိုးများ အချိန်နှင့်အမျှ တိုးလာကြောင်း ``ros2 topic echo /joint_states`` ဖြင့် စစ်နိုင်သည်။
  အထက်ပါ command များဖြင့် setup ကို ယခု စမ်းသပ်နိုင်ပြီး custom hardware component plugin နှင့် တူညီစွာ လုပ်ဆောင်မည်။

  ``mock_components/GenericSystem`` ရှိ နောက် parameter တစ်ခုမှာ ``disable_commands`` ဖြစ်သည်။
  ``true`` သတ်မှတ်ပါက hardware plugin က command တန်ဖိုးများကို state interface များသို့ mirror မလုပ်တော့ပါ။
  ၎င်းသည် driver ချိတ်ဆက်မထားသော အခြေအနေကို simulation ပြုသည်—command ပို့နိုင်သော်လည်း encoder cable ကျိုးခြင်း သို့မဟုတ် network ပြတ်ခြင်းကဲ့သို့ feedback signal ပြန်မရပါ။

  launch file ကို ရပ်ပြီး parameter ထပ်တိုး၍ ပြန်စတင်ပါ-

  .. code-block:: shell

    ros2 launch ros2_control_demo_example_2 diffbot.launch.py use_mock_hardware:=True disable_commands:=True

  ယခင်အတိုင်း velocity command ပို့ပါ။ ထို့နောက် joint state များကို စစ်ပါ-

  .. code-block:: shell

    ros2 topic echo /joint_states

  command များ active ဖြစ်စွာ ထုတ်ပြန်နေသော်လည်း position နှင့် velocity တန်ဖိုးများ အချိန်နှင့်အမျှ **ပြောင်းလဲမနေ**ကြောင်း တွေ့ရမည်။
  controller manager terminal ရှိ warning ဖြင့် ၎င်းကို အတည်ပြုသည်-

  .. code-block:: shell

    [ros2_control_node-1] [WARN] [...] [controller_manager.hardware_component.system.DiffBot]: Command propagation is disabled - no values will be returned!

  ဆက်စပ် configuration ကို `diffbot.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_2/description/ros2_control/diffbot.ros2_control.xacro>`__ တွင် တွေ့ရသည်-

  .. code-block:: xml

    <hardware>
      <plugin>mock_components/GenericSystem</plugin>
      <param name="calculate_dynamics">true</param>
      <param name="disable_commands">true</param>
    </hardware>

  mock_components အကြောင်း ပိုမိုသိလိုပါက :ref:`ros2_control documentation <mock_components_userdoc>` တွင် ကြည့်ပါ။

ဤ demo တွင် အသုံးပြုသော ဖိုင်များ
--------------------------

* Launch ဖိုင်: `diffbot.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_2/bringup/launch/diffbot.launch.py>`__
* Controller များ၏ YAML ဖိုင်: `diffbot_controllers.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_2/bringup/config/diffbot_controllers.yaml>`__
* URDF ဖိုင်: `diffbot.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_2/description/urdf/diffbot.urdf.xacro>`__

  * ဖော်ပြချက်: `diffbot_description.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/diffbot/urdf/diffbot_description.urdf.xacro>`__
  * ``ros2_control`` tag: `diffbot.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_2/description/ros2_control/diffbot.ros2_control.xacro>`__

* RViz ပြင်ဆင်သတ်မှတ်မှု: `diffbot.rviz <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/diffbot/rviz/diffbot.rviz>`__

* ဟာ့ဒ်ဝဲ interface plugin: `diffbot_system.cpp <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_2/hardware/diffbot_system.cpp>`__


ဤ demo မှ controller များ
--------------------------

* ``Joint State Broadcaster`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/joint_state_broadcaster>`__): :ref:`doc <joint_state_broadcaster_userdoc>`
* ``Diff Drive Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/diff_drive_controller>`__): :ref:`doc <diff_drive_controller_userdoc>`
