:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_9/doc/userdoc.rst

.. _ros2_control_demos_example_9_userdoc:

ဥပမာ ၉: RRBot ဖြင့် simulation
=================================

*example_9* ဖြင့် simulator များနှင့် ros2_control အကြား ဆက်သွယ်ပြုမူမှုကို ပြသသည်။ ပိုမိုတိကျစွာဆိုသော် gazebo ကို အသုံးပြုသည်။

.. note::

  မှီခိုလိုအပ်ချက်များအားလုံးကို ထည့်သွင်းရန် :ref:`ros2_control_demos_install` ရှိ ထည့်သွင်းမှုညွှန်ကြားချက်များကို လိုက်နာပါ။
  Gazebo ကို အလိုအလျောက် ထည့်သွင်းပေးမည်ဖြစ်သည်။ ``gz_ros2_control`` plugin အသေးစိတ်အတွက် :ref:`gz_ros2_control` ကို ကြည့်ပါ။

သင်တန်းအဆင့်များ
--------------------------

1. *RRBot* ဖော်ပြချက်များ ကောင်းစွာလုပ်ဆောင်ကြောင်း စစ်ရန် အောက်ပါ launch command များကို အသုံးပြုပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_9 view_robot.launch.py

   ``joint_state_publisher_gui`` က *RRBot* configuration ပြောင်းရန် GUI ပေးသည်။ *RViz* တွင် ချက်ချင်းပြသသည်။


2. simulator မသုံးဘဲ hardware interface ဖြင့် *RRBot* ကို စတင်ရန် terminal ဖွင့်ပြီး ROS2 workspace ကို source လုပ်ကာ launch file ကို အောက်ပါအတိုင်း လုပ်ဆောင်ပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_9 rrbot.launch.py

   *example_1* တွင် ဖော်ပြခဲ့သည့်အတိုင်း တူညီသော hardware interface ကို အသုံးပြုသည်။ hardware interface အသေးစိတ်အတွက် ထို docs ကို ကြည့်ပါ။

3. simulator တွင် *RRBot* ကို စတင်ရန် terminal ဖွင့်ပြီး ROS2 workspace ကို ဦးစွာ source လုပ်ပါ။ ထို့နောက် launch file ကို အောက်ပါအတိုင်း လုပ်ဆောင်ပါ-

  .. code-block:: shell

    ros2 launch ros2_control_demo_example_9 rrbot_gazebo.launch.py

  launch file က စက်ရုပ်ဖော်ပြချက်ကို ဖွင့်တင်ပြီး gazebo၊ *Joint State Broadcaster* နှင့် *Forward Command Controller* ကို စတင်သည်။
  gazebo တွင် လိမ္မော်ရောင်အိမ်ရာနှစ်ခုနှင့် အဝါရောင်အိမ်ရာတစ်ခု မြင်ရပါက အားလုံးကောင်းစွာ စတင်ထားသည်။

  .. image:: rrbot_gazebo.png
    :width: 400
    :alt: Gazebo အတွင်းရှိ Revolute-Revolute Manipulator Robot

4. terminal အသစ်ဖွင့်ပြီး hardware interface က ကောင်းစွာဖွင့်တင်ထားကြောင်း စစ်ရန် အောက်ပါတို့ကို လုပ်ဆောင်ပါ-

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

5. controller များ လုပ်ဆောင်နေကြောင်း အောက်ပါအတိုင်း စစ်ပါ-

   .. code-block:: shell

    ros2 control list_controllers

   .. code-block:: shell

    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    forward_position_controller[forward_command_controller/ForwardCommandController] active

6. အထက်ပါ output ရပါက *Forward Command Controller* သို့ command ပို့နိုင်သည်။ နည်းလမ်းမှာ-

   a. ROS 2 CLI interface ကို ကိုယ်တိုင်အသုံးပြုခြင်း-

   .. code-block:: shell

    ros2 topic pub /forward_position_controller/commands std_msgs/msg/Float64MultiArray "data:
    - 0.5
    - 0.5"

   B. သို့မဟုတ် ၅ စက္ကန့်တိုင်း goal နှစ်ခုကို ထပ်ခါတလဲလဲ ပို့ပေးသည့် demo node ကို စတင်နိုင်သည်။

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_9 test_forward_position_controller.launch.py

   ယခု Gazebo တွင် စက်ရုပ်ရွေ့လျားနေသည်ကို တွေ့ရမည်။

   ``/joint_states`` topic ကို echo လုပ်ပါက ပြောင်းလဲနေသော တန်ဖိုးများကို တွေ့ရမည်ဖြစ်ပြီး၊
   ယင်းတို့မှာ စက်ရုပ်၏ simulation ပြုလုပ်ထားသော state များဖြစ်သည်။

   .. code-block:: shell

    ros2 topic echo /joint_states


ဤ demo တွင် အသုံးပြုသော ဖိုင်များ
-------------------------

- Launch ဖိုင်များ-

  + Hardware အတွက်: `rrbot.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_9/bringup/launch/rrbot.launch.py>`__
  + Gazebo အတွက်: `rrbot_gazebo.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_9/bringup/launch/rrbot_gazebo.launch.py>`__

- Controller များ၏ YAML ဖိုင်: `rrbot_controllers.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_9/bringup/config/rrbot_controllers.yaml>`__
- URDF ဖိုင်: `rrbot.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_9/description/urdf/rrbot.urdf.xacro>`__

  + ဖော်ပြချက်: `rrbot_description.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/urdf/rrbot_description.urdf.xacro>`__
  + ``ros2_control`` tag: `rrbot.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_9/description/ros2_control/rrbot.ros2_control.xacro>`__

- RViz ပြင်ဆင်သတ်မှတ်မှု: `rrbot.rviz <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/rviz/rrbot.rviz>`__
- Test node များအတွက် goal ပြင်ဆင်သတ်မှတ်မှု-

  + `rrbot_forward_position_publisher <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_9/bringup/config/rrbot_forward_position_publisher.yaml>`__

- ဟာ့ဒ်ဝဲ interface plugin: `rrbot.cpp <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_9/hardware/rrbot.cpp>`__


ဤ demo မှ controller များ
--------------------------
- ``Joint State Broadcaster`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/joint_state_broadcaster>`__): :ref:`doc <joint_state_broadcaster_userdoc>`
- ``Forward Command Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/forward_command_controller>`__): :ref:`doc <forward_command_controller_userdoc>`
