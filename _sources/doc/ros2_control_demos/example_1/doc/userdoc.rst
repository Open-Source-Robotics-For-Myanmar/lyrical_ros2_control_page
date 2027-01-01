:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_1/doc/userdoc.rst

.. _ros2_control_demos_example_1_userdoc:

ဥပမာ ၁: RRBot
=====================

*RRBot* (''Revolute-Revolute Manipulator Robot'') သည် လုပ်ဆောင်ချက်အမျိုးမျိုးကို ပြသရန် အသုံးပြုမည့် ၃-linkage၊ ၂-joint ရှိသော ရိုးရှင်းသော လက်မောင်းဖြစ်သည်။

၎င်းသည် အစရှိသော double inverted pendulum ဖြစ်ပြီး simulator အတွင်း ထိန်းချုပ်ရေးအယူအဆများကို ပြသကာ Gazebo သင်တန်းများအတွက် မူလတီထွင်ခဲ့ခြင်းဖြစ်သည်။

*example_1* အတွက် hardware interface plugin တွင် interface တစ်ခုသာ ပါဝင်အကောင်အထည်ဖော်ထားသည်။

* ဆက်သွယ်မှုကို robot control box နှင့် ဆက်သွယ်ရန် proprietary API ဖြင့် လုပ်ဆောင်သည်။
* joint အားလုံး၏ ဒေတာကို တစ်ပြိုင်နက် ဖလှယ်သည်။
* ဥပမာ- KUKA RSI

*RRBot* URDF ဖိုင်များကို ``description/urdf`` ဖိုင်တွဲတွင် တွေ့နိုင်သည်။

.. include:: ../../doc/run_from_docker.rst

သင်တန်းအဆင့်များ
--------------------------

1. (ချန်လှပ်နိုင်) *RRBot* ဖော်ပြချက်များ ကောင်းစွာလုပ်ဆောင်နေကြောင်း စစ်ရန် အောက်ပါ launch command များကို အသုံးပြုပါ-

   .. tabs::

      .. group-tab:: Local

         .. code-block:: shell

           ros2 launch ros2_control_demo_example_1 view_robot.launch.py

      .. group-tab:: Docker

အောက်ပါ command ဖြင့် docker container ကို စတင်ကြပါစို့-

        .. code-block:: shell

          docker run -it --rm --name ros2_control_demos --net host ros2_control_demos ros2 launch ros2_control_demo_example_1 view_robot.launch.py gui:=false

ယခု ROS 2 installation ကို source လုပ်ပြီးနောက် ကိုယ်ပိုင် terminal တစ်ခုစီတွင် စက်ရုပ်ကြည့်ရန် ``joint_state_publisher_gui`` နှင့် ``rviz2`` ကို စတင်ရပါမည်။

        .. code-block:: shell

          source /opt/ros/${ROS_DISTRO}/setup.bash
          ros2 run joint_state_publisher_gui joint_state_publisher_gui

အောက်ပါအဆင့်များဖြင့် *RViz* setup ကို ပြန်လည်ဖန်တီးနိုင်သည်-

        * ``/robot_description`` topic ကို အသုံးပြုသော ``RobotModel`` display ဖြင့် စက်ရုပ်မော်ဒယ်များကို မြင်ယောင်ဖော်နိုင်သည်။
        * သို့မဟုတ် အခြား terminal မှ အောက်ပါ command ဖြင့် သို့မဟုတ် လက်ဖြင့် ``ros2_control_demo_description/rrbot/rviz`` ဖိုင်တွဲရှိ configuration ကို ဖွင့်နိုင်သည်-

        .. code-block:: shell

          source /opt/ros/${ROS_DISTRO}/setup.bash
          rviz2 -d src/ros2_control_demos/ros2_control_demo_description/rrbot/rviz/rrbot.rviz

   .. note::

     Terminal တွင် အောက်ပါ output ရခြင်းသည် ပုံမှန်ဖြစ်သည်- ``Warning: Invalid frame ID "odom" passed to canTransform argument target_frame - frame does not exist``။
     ၎င်းသည် ``joint_state_publisher_gui`` node စတင်ရန် အချိန်အနည်းငယ်လိုအပ်သောကြောင့် ဖြစ်သည်။

   ``joint_state_publisher_gui`` က *RRBot* configuration ပြောင်းရန် GUI ပေးသည်။ *RViz* တွင် ချက်ချင်း ပြသသည်။

   .. image:: rrbot.png
    :width: 400
    :alt: လှည့်ပတ်အဆစ်နှစ်ခုပါဝင်သည့် လက်မောင်းစက်ရုပ်

လုပ်ဆောင်နေပြီဆိုပါက နောက် launch file က RViz ကို စတင်နေစဉ် CTRL+C ဖြင့် rviz ကို ရပ်နိုင်သည်။

2. *RRBot* ဥပမာကို စတင်ရန် terminal ဖွင့်ပြီး ROS2 workspace ကို source လုပ်ကာ launch file ကို အောက်ပါအတိုင်း လုပ်ဆောင်ပါ-

   .. tabs::

      .. group-tab:: Local

        .. code-block:: shell

          ros2 launch ros2_control_demo_example_1 rrbot.launch.py

        launch file က စက်ရုပ် hardware နှင့် controller များကို ဖွင့်တင်ပြီး စတင်ကာ *RViz* ကို ဖွင့်သည်။

      .. group-tab:: Docker

        .. code-block:: shell

          docker run -it --rm --name ros2_control_demos --net host ros2_control_demos ros2 launch ros2_control_demo_example_1 rrbot.launch.py gui:=false

        launch file က စက်ရုပ် hardware နှင့် controller များကို ဖွင့်တင်ပြီး စတင်သည်။ အထက်တွင် ဖော်ပြသည့်အတိုင်း terminal အသစ်တွင် *RViz* ကို ဖွင့်ပါ။

   စတင်သည့် terminal တွင် hardware implementation မှ internal state များကို ပြသသော output များစွာ ရှိသည်။
   ထိုအရာများသည် ဥပမာသက်သက်သာဖြစ်ပြီး hardware interface implementation တွင် လျော့ပါးအောင် ရှောင်သင့်သည်။

   *RViz* တွင် လိမ္မော်ရောင်စတုဂံနှစ်ခုနှင့် အဝါရောင်စတုဂံတစ်ခု မြင်ရပါက အားလုံး ကောင်းစွာ စတင်ထားသည်။
   သေချာစေရန် *RRBot* မရွေ့မီ control system ကို စစ်ဆေးကြပါစို့။

3. terminal အသစ်ဖွင့်ပြီး အောက်ပါတို့ကို လုပ်ဆောင်၍ hardware interface က ကောင်းစွာဖွင့်တင်ထားကြောင်း စစ်ပါ-

   .. tabs::

      .. group-tab:: Local

        .. code-block:: shell

          ros2 control list_hardware_interfaces

      .. group-tab:: Docker

လုပ်ဆောင်နေသော docker container အတွင်း bash terminal ဖွင့်ရန်-

        .. code-block:: shell

          docker exec -it ros2_control_demos ./entrypoint.sh bash

ထို့နောက် အောက်ပါ command ကို လုပ်ဆောင်ပါ-

        .. code-block:: shell

          ros2 control list_hardware_interfaces

အားလုံး ပုံမှန်စတင်ထားပါက အောက်ပါ output ကို ရှိမည်-

   .. code-block:: shell

    command interfaces
          joint1/position [available] [claimed]
          joint2/position [available] [claimed]
    state interfaces
          joint1/position
          joint2/position

command interface ရှိ ``[claimed]`` သည် controller တွင် *RRBot* ကို ထိန်းချုပ်ရန် အသုံးပြုခွင့်ရှိကြောင်း ဖော်ပြသည်။

4. controller များ လုပ်ဆောင်နေကြောင်း အောက်ပါ command ဖြင့် စစ်ပါ-

   .. tabs::

      .. group-tab:: Local

        .. code-block:: shell

          ros2 control list_controllers

      .. group-tab:: Docker

        (အထက်ပါ docker terminal မှ)

        .. code-block:: shell

          ros2 control list_controllers

active အခြေအနေနှင့် controller နှစ်ခုကို မြင်ရမည်-

   .. code-block:: shell

    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    forward_position_controller[forward_command_controller/ForwardCommandController] active

5. အထက်ပါ output ရပါက *Forward Command Controller* သို့ command ပို့နိုင်သည်။ နည်းလမ်းမှာ-

   a. ROS 2 CLI interface ဖြင့် လက်ဖြင့်-

   .. tabs::

      .. group-tab:: Local

        .. code-block:: shell

          ros2 topic pub /forward_position_controller/commands std_msgs/msg/Float64MultiArray "data:
          - 0.5
          - 0.5"

      .. group-tab:: Docker

        အထက်ပါ docker terminal အတွင်း အောက်ပါ command ကို လုပ်ဆောင်ပါ-

        .. code-block:: shell

          ros2 topic pub /forward_position_controller/commands std_msgs/msg/Float64MultiArray "data:
          - 0.5
          - 0.5"

   b. သို့မဟုတ် ၅ စက္ကန့်တစ်ကြိမ် ပန်းတိုင်နှစ်ခုကို loop ဖြင့် ပို့သော demo node ကို စတင်နိုင်သည်-

   .. tabs::

      .. group-tab:: Local

        .. code-block:: shell

          ros2 launch ros2_control_demo_example_1 test_forward_position_controller.launch.py

      .. group-tab:: Docker

        အထက်ပါ docker terminal အတွင်း အောက်ပါ command ကို လုပ်ဆောင်ပါ-

        .. code-block:: shell

          ros2 launch ros2_control_demo_example_1 test_forward_position_controller.launch.py

   *RViz* တွင် လိမ္မော်နှင့် အဝါရောင်အကွက်များ ရွေ့လျားနေသည်ကို မြင်ရမည်။
   ထို့ပြင် launch file စတင်ထားသော terminal တွင် ပြောင်းလဲနေသော state များကိုလည်း မြင်ရမည် (ဥပမာ)-

   .. code-block:: shell

    [ros2_control_node-1] [INFO] [1721763082.437870177] [controller_manager.resource_manager.hardware_component.system.RRBot]: Writing commands:
    [ros2_control_node-1]   0.50 for joint 'joint2/position'
    [ros2_control_node-1]   0.50 for joint 'joint1/position'

   ``/joint_states`` topic ကို echo လုပ်ပါက စက်ရုပ်၏ simulated state များဖြစ်သော အလားတူတန်ဖိုးများကို ရရှိမည်-

   .. tabs::

      .. group-tab:: Local

        .. code-block:: shell

          ros2 topic echo /joint_states

      .. group-tab:: Docker

        အထက်ပါ docker terminal အတွင်း အောက်ပါ command ကို လုပ်ဆောင်ပါ-

        .. code-block:: shell

          ros2 topic echo /joint_states


6. အခြား controller ဖြစ်သော ``Joint Trajectory Controller`` သို့ ပြောင်းကြပါစို့။
   controller ကို လက်ဖြင့် load လုပ်ရန်-

   .. tabs::

      .. group-tab:: Local

        .. code-block:: shell

          ros2 control load_controller joint_trajectory_position_controller $(ros2 pkg prefix ros2_control_demo_example_1 --share)/config/rrbot_jtc.yaml

      .. group-tab:: Docker

        (အထက်ပါ docker terminal မှ)

        .. code-block:: shell

          ros2 control load_controller joint_trajectory_position_controller $(ros2 pkg prefix ros2_control_demo_example_1 --share)/config/rrbot_jtc.yaml

   ဤအရာသည် ``Successfully loaded controller joint_trajectory_position_controller`` ဟု ပြန်ပေးမည်။ အခြေအနေကို အောက်ပါအတိုင်း စစ်ပါ-

   .. tabs::

      .. group-tab:: Local

        .. code-block:: shell

          ros2 control list_controllers

      .. group-tab:: Docker

        (အထက်ပါ docker terminal မှ)

        .. code-block:: shell

          ros2 control list_controllers

   controller က ဖွင့်တင်ထားသော်လည်း configure မလုပ်ရသေးကြောင်း ပြသည်။

   .. code-block:: shell

    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    forward_position_controller[forward_command_controller/ForwardCommandController] active
    joint_trajectory_position_controller[joint_trajectory_controller/JointTrajectoryController] unconfigured

   controller ကို ``inactive`` အဖြစ် သတ်မှတ်၍ configure လုပ်ပါ-

   .. tabs::

      .. group-tab:: Local

        .. code-block:: shell

          ros2 control set_controller_state joint_trajectory_position_controller inactive

      .. group-tab:: Docker

        (အထက်ပါ docker terminal မှ)

        .. code-block:: shell

          ros2 control set_controller_state joint_trajectory_position_controller inactive

   ``Successfully configured joint_trajectory_position_controller`` ဟု ပြန်ပေးမည်။

   နောက်နည်းတစ်ခုအနေဖြင့် ``load_controller`` ရှိ ရွေးချယ်မှုကို အသုံးပြု၍ controller ကို တိုက်ရိုက် ``inactive`` အခြေအနေဖြင့် load လုပ်နိုင်သည်-

   .. tabs::

      .. group-tab:: Local

        .. code-block:: shell

          ros2 control load_controller --set-state inactive joint_trajectory_position_controller $(ros2 pkg prefix ros2_control_demo_example_1 --share)/config/rrbot_jtc.yaml

      .. group-tab:: Docker

        (အထက်ပါ docker terminal မှ)

        .. code-block:: shell

          ros2 control load_controller --set-state inactive joint_trajectory_position_controller $(ros2 pkg prefix ros2_control_demo_example_1 --share)/config/rrbot_jtc.yaml

   ``Successfully loaded controller joint_trajectory_position_controller into state inactive`` ဟု ရလဒ်ရမည်။

   ကောင်းစွာ load လုပ်ထားကြောင်း အောက်ပါအတိုင်း စစ်ပါ-

   .. tabs::

      .. group-tab:: Local

        .. code-block:: shell

          ros2 control list_controllers

      .. group-tab:: Docker

        (အထက်ပါ docker terminal မှ)

        .. code-block:: shell

          ros2 control list_controllers

   ယခု အောက်ပါအတိုင်း ပြန်ပေးမည်-

   .. code-block:: shell

    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    forward_position_controller[forward_command_controller/ForwardCommandController] active
    joint_trajectory_position_controller[joint_trajectory_controller/JointTrajectoryController] inactive

   controller ကို load လုပ်ထားသော်လည်း ``inactive`` ဖြစ်နေသည်ကို သတိပြုပါ။ ယခု controller ကို အောက်ပါအတိုင်း ပြောင်းနိုင်သည်-

   .. tabs::

      .. group-tab:: Local

        .. code-block:: shell

          ros2 control set_controller_state forward_position_controller inactive
          ros2 control set_controller_state joint_trajectory_position_controller active

      .. group-tab:: Docker

        (အထက်ပါ docker terminal မှ)

        .. code-block:: shell

          ros2 control set_controller_state forward_position_controller inactive
          ros2 control set_controller_state joint_trajectory_position_controller active

   သို့မဟုတ် အောက်ပါ တစ်ကြောင်းတည်းသော command ဖြင့် ပြောင်းနိုင်သည်-

   .. tabs::

      .. group-tab:: Local

        .. code-block:: shell

          ros2 control switch_controllers --activate joint_trajectory_position_controller --deactivate forward_position_controller

      .. group-tab:: Docker

        (အထက်ပါ docker terminal မှ)

        .. code-block:: shell

          ros2 control switch_controllers --activate joint_trajectory_position_controller --deactivate forward_position_controller

   နောက်တစ်ကြိမ် အောက်ပါအတိုင်း စစ်ပါ-

   .. tabs::

      .. group-tab:: Local

        .. code-block:: shell

          ros2 control list_controllers

      .. group-tab:: Docker

        (အထက်ပါ docker terminal မှ)

        .. code-block:: shell

          ros2 control list_controllers

   ယခု အောက်ပါအတိုင်း ပြန်ပေးမည်-

   .. code-block:: shell

    joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
    forward_position_controller[forward_command_controller/ForwardCommandController] inactive
    joint_trajectory_position_controller[joint_trajectory_controller/JointTrajectoryController] active

   ၆ စက္ကန့်တစ်ကြိမ် ပန်းတိုင်လေးခုကို loop ဖြင့် ပို့သော demo node အသုံးပြုပြီး controller သို့ command ပို့ရန်-

   .. tabs::

      .. group-tab:: Local

        .. code-block:: shell

          ros2 launch ros2_control_demo_example_1 test_joint_trajectory_controller.launch.py

      .. group-tab:: Docker

        (အထက်ပါ docker terminal မှ)

        .. code-block:: shell

          ros2 launch ros2_control_demo_example_1 test_joint_trajectory_controller.launch.py

   `rrbot_joint_trajectory_publisher <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/bringup/config/rrbot_joint_trajectory_publisher.yaml>`__ တွင် ပန်းတိုင်များကို ပြင်ဆင်နိုင်သည်။

7. နောက်တစ်နည်းအနေဖြင့် စက်ရုပ်ကို ထိန်းချုပ်ရန် :ref:`rqt_joint_trajectory_controller <rqt_joint_trajectory_controller_userdoc>` GUI ကို အသုံးပြုနိုင်သည်။ ဦးစွာ command တစ်ကြောင်းတည်းဖြင့် Joint Trajectory Controller ကို load ပြီး ပြောင်းပါ-

   .. tabs::

      .. group-tab:: Local

        .. code-block:: shell

          ros2 control load_controller joint_trajectory_position_controller $(ros2 pkg prefix ros2_control_demo_example_1 --share)/config/rrbot_jtc.yaml --set-state inactive && ros2 control switch_controllers --activate joint_trajectory_position_controller --deactivate forward_position_controller

      .. group-tab:: Docker

        (အထက်ပါ docker terminal မှ)

        .. code-block:: shell

          ros2 control load_controller joint_trajectory_position_controller --set-state inactive && ros2 control switch_controllers --activate joint_trajectory_position_controller --deactivate forward_position_controller

   ထို့နောက် rqt_joint_trajectory_controller GUI ကို launch လုပ်ပါ-

   .. tabs::

      .. group-tab:: Local

        .. code-block:: shell

          ros2 run rqt_joint_trajectory_controller rqt_joint_trajectory_controller

      .. group-tab:: Docker

        (အထက်ပါ docker terminal မှ)

        .. code-block:: shell

          ros2 run rqt_joint_trajectory_controller rqt_joint_trajectory_controller

   ၎င်းသည် အောက်ပါလုပ်ဆောင်ချက်များ ပြုနိုင်သော graphical interface ကို ဖွင့်ပေးမည်-

   - dropdown menu မှ controller ကို ရွေးခြင်း
   - slider များအသုံးပြုပြီး joint တစ်ခုစီ၏ ပန်းတိုင်နေရာကို သတ်မှတ်ခြင်း
   - trajectory များ၏ လုပ်ဆောင်ချိန်ကို ထိန်းချုပ်ခြင်း
   - trajectory command များကို စက်ရုပ်သို့ ပို့ခြင်း

   rqt_joint_trajectory_controller သည် trajectory message များကို လက်ဖြင့် မတည်ဆောက်ဘဲ joint နေရာအမျိုးမျိုးကို စမ်းသပ်ရန် လွယ်ကူသောနည်းလမ်း ပေးသည်။

ဤ demo တွင် အသုံးပြုသော ဖိုင်များ
-------------------------

* Launch ဖိုင်: `rrbot.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/bringup/launch/rrbot.launch.py>`__
* Controller များ၏ YAML ဖိုင်:

  * `rrbot_controllers.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/bringup/config/rrbot_controllers.yaml>`__
  * `rrbot_jtc.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/bringup/config/rrbot_jtc.yaml>`__

* URDF ဖိုင်: `rrbot.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/description/urdf/rrbot.urdf.xacro>`__

  * ဖော်ပြချက်: `rrbot_description.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/urdf/rrbot_description.urdf.xacro>`__
  * ``ros2_control`` tag: `rrbot.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/description/ros2_control/rrbot.ros2_control.xacro>`__

* RViz ပြင်ဆင်သတ်မှတ်မှု: `rrbot.rviz <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/rviz/rrbot.rviz>`__
* စမ်းသပ် node များ၏ ပန်းတိုင် configuration:

  + `rrbot_forward_position_publisher <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/bringup/config/rrbot_forward_position_publisher.yaml>`__
  + `rrbot_joint_trajectory_publisher <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/bringup/config/rrbot_joint_trajectory_publisher.yaml>`__

* ဟာ့ဒ်ဝဲ interface plugin: `rrbot.cpp <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/hardware/rrbot.cpp>`__


ဤ demo မှ controller များ
--------------------------
  * ``Joint State Broadcaster`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/joint_state_broadcaster>`__): :ref:`doc <joint_state_broadcaster_userdoc>`
  * ``Forward Command Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/forward_command_controller>`__): :ref:`doc <forward_command_controller_userdoc>`
  * ``Joint Trajectory Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/joint_trajectory_controller>`__): :ref:`doc <joint_trajectory_controller_userdoc>`
