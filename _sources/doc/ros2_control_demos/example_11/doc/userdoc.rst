:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_11/doc/userdoc.rst

.. _ros2_control_demos_example_11_userdoc:

************
CarlikeBot
************

*CarlikeBot* သည် လက်မ ၄ ချပ်ပါသော bicycle model ကို အသုံးပြုသည့် ရိုးရှင်းသော mobile base ဖြစ်သည်။

ဤဥပမာသည် steering controller library အတွင်းရှိ sub-design ဖြစ်သော bicycle steering controller ကို မည်သို့ အသုံးပြုမည်ကို ပြသသည်။

စက်ရုပ်တွင် ရှေ့ steering ပါသော wheel ၄ ချပ်ရှိသော်လည်း ယင်း၏ vehicle dynamicsသည် bicycle နှင့် ဆင်တူသည်။ ရှေ့ wheel များ၏ steering angle ကို ထိန်းချုပ်ရန် အသုံးပြုသည့် virtual front wheel joint တစ်ခုရှိသည်။ စက်ရုပ်ပေါ်ရှိ ရှေ့ wheel များက virtual front wheel joint၏ steering angle ကို တုပသည်။ အလားတူ rear wheel များကို virtual rear wheel joint ဖြင့် ထိန်းချုပ်သည်။

ဤဥပမာသည် wheel ၄ ချပ်ရှိသော်လည်း steering နှင့် driving အတွက် ထိန်းချုပ်နိုင်သော joint ၂ ခုသာရှိသော carlike စက်ရုပ်ကို bicycle steering controller ဖြင့် မည်သို့ထိန်းချုပ်မည်ကို ပြသသည်။

* ဆက်သွယ်မှုကို robot control box နှင့် ဆက်သွယ်ရန် proprietary API ဖြင့် လုပ်ဆောင်သည်။
* joint အားလုံး၏ ဒေတာကို တစ်ပြိုင်နက် ဖလှယ်သည်။

*CarlikeBot* URDF ဖိုင်များကို ``ros2_control_demo_description/carlikebot/urdf`` ဖိုင်တွဲတွင် တွေ့နိုင်သည်။

.. include:: ../../doc/run_from_docker.rst

သင်တန်းအဆင့်များ
--------------------------

1. *CarlikeBot* ဖော်ပြချက် ကောင်းစွာလုပ်ဆောင်နေကြောင်း စစ်ရန် အောက်ပါ launch command များကို အသုံးပြုပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_11 view_robot.launch.py

   .. warning::
    Terminal တွင် အောက်ပါ output ရခြင်းသည် ပုံမှန်ဖြစ်သည်- ``Warning: Invalid frame ID "odom" passed to canTransform argument target_frame - frame does not exist``။
    ၎င်းသည် ``joint_state_publisher_gui`` node စတင်ရန် အချိန်အနည်းငယ်လိုအပ်သောကြောင့် ဖြစ်သည်။

   .. image:: carlikebot.png
    :width: 400
    :alt: ကားပုံစံ မိုဘိုင်းစက်ရုပ်

2. *CarlikeBot* ဥပမာကို စတင်ရန် terminal ဖွင့်ပြီး ROS2 workspace ကို source လုပ်ကာ launch file ကို အောက်ပါအတိုင်း လုပ်ဆောင်ပါ-

   .. code-block:: shell

    ros2 launch ros2_control_demo_example_11 carlikebot.launch.py remap_odometry_tf:=true

   launch file က စက်ရုပ် hardware နှင့် controller များကို ဖွင့်တင်ပြီး စတင်ကာ *RViz* ကို ဖွင့်သည်။
   စတင်သည့် terminal တွင် hardware implementation မှ internal state များကို ပြသသော output များစွာရှိမည်။
   ထိုထုတ်ယူမှုများကို demo အတွက်သာ ထည့်ထားခြင်းဖြစ်သည်။ hardware interface implementation တွင် terminal သို့ ထုတ်ယူခြင်းကို အတတ်နိုင်ဆုံး ရှောင်သင့်သည်။

   *RViz* တွင် wheel လေးလုံးပါသော လိမ္မော်ရောင်အိမ်ရာမြင်ရပါက အားလုံးကောင်းစွာ စတင်ထားသည်။

   .. note::

    ဤ repository ရှိ RRBot ဥပမာများကဲ့သို့ world frame တွင် တည်ငြိမ်ထားသော စက်ရုပ်များအတွက် ``robot_state_publisher`` က ``/joint_states`` topic ကို subscribe လုပ်ပြီး TF tree ကို ဖန်တီးသည်။ Mobile စက်ရုပ်များအတွက် world coordinate system အတွင်း စက်ရုပ် pose ပါဝင်သော TF tree ကို ထုတ်ပြန်သည့် node လိုအပ်သည်။ ရိုးရှင်းဆုံးနည်းမှာ ``bicycle_steering_controller`` ဖြင့် တွက်ချက်သော odometry ဖြစ်သည်။

   မူလအနေဖြင့် controller က စက်ရုပ် odometry ကို ``~/tf_odometry`` topic သို့ ထုတ်ပြန်သည်။ ``remap_odometry_tf`` argument ဖြင့် odometry TF ကို ``/tf`` topic သို့ remap လုပ်သည်။ ဤ argument ကို ``false`` သတ်မှတ်ပါက (သို့မဟုတ် မသတ်မှတ်ပါက) odometry data ဖြင့် TF tree ကို update မလုပ်ပါ။

3. *CarlikeBot* မရွေ့မီ control system ကို စစ်ဆေးကြပါစို့။ terminal အသစ်ဖွင့်ပြီး အောက်ပါတို့ကို လုပ်ဆောင်၍ hardware interface က ကောင်းစွာဖွင့်တင်ထားကြောင်း စစ်ပါ-

   .. code-block:: shell

    ros2 control list_hardware_interfaces

   အောက်ပါအတိုင်း ရမည်-

   .. code-block:: shell

      command interfaces
         bicycle_steering_controller/angular/position [unavailable] [unclaimed]
         bicycle_steering_controller/linear/velocity [unavailable] [unclaimed]
         virtual_front_wheel_joint/position [available] [claimed]
         virtual_rear_wheel_joint/velocity [available] [claimed]
      state interfaces
         virtual_front_wheel_joint/position
         virtual_rear_wheel_joint/position
         virtual_rear_wheel_joint/velocity

   command interface ရှိ ``[claimed]`` marker က controller တွင် *CarlikeBot* ကို ထိန်းချုပ်ခွင့်ရှိကြောင်း ဖော်ပြသည်။

4. controller များ လုပ်ဆောင်နေကြောင်း စစ်ပါ-

   .. code-block:: shell

    ros2 control list_controllers

   အောက်ပါအတိုင်း ရမည်-

   .. code-block:: shell

    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    bicycle_steering_controller[bicycle_steering_controller/BicycleSteeringController] active

5. အားလုံးပုံမှန်ပါက ROS 2 CLI ဖြင့် *bicycle_steering_controller* သို့ command ပို့နိုင်သည်-

   .. code-block:: shell

    ros2 topic pub --rate 30 /bicycle_steering_controller/reference geometry_msgs/msg/TwistStamped "
      header: auto
      twist:
        linear:
          x: 1.0
          y: 0.0
          z: 0.0
        angular:
          x: 0.0
          y: 0.0
          z: 0.1"

   *RViz* တွင် လိမ္မော်ရောင်အိမ်ရာ အဝိုင်းပတ်ရွေ့နေသည်ကို မြင်ရမည်။
   ထို့ပြင် launch file စတင်ထားသော terminal တွင် ပြောင်းလဲနေသော state များကိုလည်း မြင်ရမည်။

   .. code-block:: shell

      [ros2_control_node-1] [INFO] [1721766165.108212153] [controller_manager.resource_manager.hardware_component.system.CarlikeBot]: Writing commands:
      [ros2_control_node-1]   position: 0.03 for joint 'virtual_front_wheel_joint'
      [ros2_control_node-1]   velocity: 20.00 for joint 'virtual_rear_wheel_joint'

ဤ demo တွင် အသုံးပြုသော ဖိုင်များ
--------------------------

* Launch ဖိုင်: `carlikebot.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_11/bringup/launch/carlikebot.launch.py>`__
* Controller များ၏ YAML ဖိုင်: `carlikebot_controllers.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_11/bringup/config/carlikebot_controllers.yaml>`__
* URDF ဖိုင်: `carlikebot.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_11/description/urdf/carlikebot.urdf.xacro>`__

  * ဖော်ပြချက်: `carlikebot_description.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/carlikebot/urdf/carlikebot_description.urdf.xacro>`__
  * ``ros2_control`` tag: `carlikebot.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_11/description/ros2_control/carlikebot.ros2_control.xacro>`__

* RViz ပြင်ဆင်သတ်မှတ်မှု: `carlikebot.rviz <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/carlikebot/rviz/carlikebot.rviz>`__

* ဟာ့ဒ်ဝဲ interface plugin: `carlikebot_system.cpp <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_11/hardware/carlikebot_system.cpp>`__


ဤ demo မှ controller များ
--------------------------

* ``Joint State Broadcaster`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/joint_state_broadcaster>`__): :ref:`doc <joint_state_broadcaster_userdoc>`
* ``Bicycle Steering Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/bicycle_steering_controller>`__): :ref:`doc <bicycle_steering_controller_userdoc>`
