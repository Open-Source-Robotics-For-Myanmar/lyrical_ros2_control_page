:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_15/doc/userdoc.rst

.. _ros2_control_demos_example_15_userdoc:

ဥပမာ ၁၅: Controller manager များစွာ အသုံးပြုခြင်း
==============================================

controller manager instance များစွာအောက်တွင် စက်ရုပ်များစွာကို မည်သို့ ပေါင်းစည်းမည်ကို ဤဥပမာက ပြသသည်။

.. include:: ../../doc/run_from_docker.rst

အခြေအနေ: local namespace အတွင်း ros2_control အသုံးပြုခြင်း
-----------------------------------------------------

.. note::

  ``ros2 control`` CLI command များလုပ်ဆောင်သောအခါ controller manager node အမည်အတိအကျဖြင့် ထပ်မံ parameter သုံးရမည်၊ ဥပမာ ``-c /rrbot/controller_manager``။

ဥပမာကို အောက်ပါအတိုင်း launch လုပ်ပါ-

.. code-block:: shell

  ros2 launch ros2_control_demo_example_15 rrbot_namespace.launch.py

- Command ပေးသည့် interface:

  - joint1/position
  - joint2/position

- State ဖော်ပြသည့် interface:

  - joint1/position
  - joint2/position

ရရှိနိုင်သော controller များ- (namespace "/rrbot" အောက်ရှိ node များ)

.. code-block:: shell

  $ ros2 control list_controllers -c /rrbot/controller_manager
  joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
  forward_position_controller[forward_command_controller/ForwardCommandController] active
  position_trajectory_controller[joint_trajectory_controller/JointTrajectoryController] inactive


``ForwardCommandController`` (name: ``/rrbot/forward_position_controller``) ဖြင့် စက်ရုပ်ကို ထိန်းချုပ်ခြင်း

.. code-block:: shell

  ros2 launch ros2_control_demo_example_15 test_forward_position_controller.launch.py publisher_config:=rrbot_namespace_forward_position_publisher.yaml

Command ကို ရပ်ပြီး ``JointTrajectoryController`` (name: ``/rrbot/position_trajectory_controller``) သုံးရန် controller ပြောင်းပါ-

.. code-block:: shell

  ros2 control switch_controllers -c /rrbot/controller_manager --deactivate forward_position_controller --activate position_trajectory_controller

``JointTrajectoryController`` (name: ``/rrbot/position_trajectory_controller``) ဖြင့် စက်ရုပ်ကို ထိန်းချုပ်ခြင်း

.. code-block:: shell

  ros2 launch ros2_control_demo_example_15 test_joint_trajectory_controller.launch.py publisher_config:=rrbot_namespace_joint_trajectory_publisher.yaml

ဤ demo တွင် အသုံးပြုသော ဖိုင်များ-

* Launch ဖိုင်: `rrbot_namespace.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_15/bringup/launch/rrbot_namespace.launch.py>`__
* Controller များ၏ YAML ဖိုင်: `rrbot_namespace_controllers.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_15/bringup/config/rrbot_namespace_controllers.yaml>`__
* URDF ဖိုင်: `rrbot.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/description/urdf/rrbot.urdf.xacro>`__

  * ဖော်ပြချက်: `rrbot_description.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/urdf/rrbot_description.urdf.xacro>`__
  * ``ros2_control`` tag: `rrbot.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/description/ros2_control/rrbot.ros2_control.xacro>`__

* RViz ပြင်ဆင်သတ်မှတ်မှု: `rrbot.rviz <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/rviz/rrbot.rviz>`__
* စမ်းသပ် node များ၏ ပန်းတိုင် configuration:

  + `rrbot_forward_position_publisher <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_15/bringup/config/rrbot_namespace_forward_position_publisher.yaml>`__
  + `rrbot_joint_trajectory_publisher <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_15/bringup/config/rrbot_namespace_joint_trajectory_publisher.yaml>`__

* ဟာ့ဒ်ဝဲ interface plugin: `rrbot.cpp <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/hardware/rrbot.cpp>`__


အခြေအနေ: တူညီသော machine ပေါ်တွင် controller manager များစွာ အသုံးပြုခြင်း
----------------------------------------------------------------


.. note::

  ``ros2 control`` CLI command များလုပ်ဆောင်သောအခါ controller manager node အမည်အတိအကျဖြင့် ထပ်မံ parameter သုံးရမည်၊ ဥပမာ ``-c /rrbot_1/controller_manager`` သို့မဟုတ် ``-c /rrbot_2/controller_manager``။

ဥပမာကို အောက်ပါအတိုင်း launch လုပ်ပါ-

.. code-block:: shell

  ros2 launch ros2_control_demo_example_15 multi_controller_manager_example_two_rrbots.launch.py

RViz တွင် စက်ရုပ်နှစ်လုံးကို မြင်ရမည်-

   .. image:: two_rrbot.png
    :width: 400
    :alt: လှည့်ပတ်အဆစ်နှစ်ခုပါဝင်သည့် လက်မောင်းစက်ရုပ် နှစ်ခု

``rrbot_1`` namespace:

  - Command ပေးသည့် interface:

    - rrbot_1_joint1/position
    - rrbot_1_joint2/position

  - State ဖော်ပြသည့် interface:

    - rrbot_1_joint1/position
    - rrbot_1_joint2/position

``rrbot_2`` namespace:

  - Command ပေးသည့် interface:

    - rrbot_2_joint1/position
    - rrbot_2_joint2/position

  - State ဖော်ပြသည့် interface:

    - rrbot_2_joint1/position
    - rrbot_2_joint2/position

ရရှိနိုင်သော controller များ (namespace ``/rrbot_1`` နှင့် ``/rrbot_2`` အောက်ရှိ node များ)

.. code-block:: shell

  $ ros2 control list_controllers -c /rrbot_1/controller_manager
  position_trajectory_controller[joint_trajectory_controller/JointTrajectoryController] inactive
  joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
  forward_position_controller[forward_command_controller/ForwardCommandController] active

  $ ros2 control list_controllers -c /rrbot_2/controller_manager
  joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
  position_trajectory_controller[joint_trajectory_controller/JointTrajectoryController] inactive
  forward_position_controller[forward_command_controller/ForwardCommandController] active

``ForwardCommandController`` အမျိုးအစားဖြစ်သော ``forward_position_controller`` ဖြင့် စက်ရုပ်များကို ထိန်းချုပ်ခြင်း

.. code-block:: shell

  ros2 launch ros2_control_demo_example_15 test_multi_controller_manager_forward_position_controller.launch.py

``JointTrajectoryController`` အမျိုးအစားဖြစ်သော ``position_trajectory_controller`` သုံးရန် controller ပြောင်းပါ- နောက်တစ်နည်းအနေဖြင့် main launch file ကို ``robot_controller:=position_trajectory_controller`` argument ဖြင့် စတင်နိုင်သည်-

.. code-block:: shell

  ros2 control switch_controllers -c /rrbot_1/controller_manager --deactivate forward_position_controller --activate position_trajectory_controller
  ros2 control switch_controllers -c /rrbot_2/controller_manager --deactivate forward_position_controller --activate position_trajectory_controller

ယခု active ဖြစ်သော ``position_trajectory_controller`` ဖြင့် စက်ရုပ်များကို ထိန်းချုပ်ခြင်း-

.. code-block:: shell

  ros2 launch ros2_control_demo_example_15 test_multi_controller_manager_joint_trajectory_controller.launch.py


ဤ demo တွင် အသုံးပြုသော ဖိုင်များ-

* Launch ဖိုင်: `multi_controller_manager_example_two_rrbots.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_15/bringup/launch/multi_controller_manager_example_two_rrbots.launch.py>`__
* Controller များ၏ YAML ဖိုင်:
  - `multi_controller_manager_rrbot_generic_controllers.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_15/bringup/config/multi_controller_manager_rrbot_generic_controllers.yaml>`__
* URDF ဖိုင်: `rrbot.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/description/urdf/rrbot.urdf.xacro>`__

  * ဖော်ပြချက်: `rrbot_description.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/urdf/rrbot_description.urdf.xacro>`__
  * ``ros2_control`` tag: `rrbot.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/description/ros2_control/rrbot.ros2_control.xacro>`__

* RViz ပြင်ဆင်သတ်မှတ်မှု: `rrbot.rviz <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/rviz/rrbot.rviz>`__
* စမ်းသပ် node များ၏ ပန်းတိုင် configuration:

  + `rrbot_forward_position_publisher <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_15/bringup/config/multi_controller_manager_forward_position_publisher.yaml>`__
  + `rrbot_joint_trajectory_publisher <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_15/bringup/config/multi_controller_manager_joint_trajectory_publisher.yaml>`__

* ဟာ့ဒ်ဝဲ interface plugin: `rrbot.cpp <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/hardware/rrbot.cpp>`__


ဤ demo မှ controller များ
--------------------------
  * ``Joint State Broadcaster`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/joint_state_broadcaster>`__): `doc <https://control.ros.org/{REPOS_FILE_BRANCH}/doc/ros2_controllers/joint_state_broadcaster/doc/userdoc.html>`__
  * ``Forward Command Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/forward_command_controller>`__): `doc <https://control.ros.org/{REPOS_FILE_BRANCH}/doc/ros2_controllers/forward_command_controller/doc/userdoc.html>`__
  * ``Joint Trajectory Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/joint_trajectory_controller>`__): `doc <https://control.ros.org/{REPOS_FILE_BRANCH}/doc/ros2_controllers/joint_trajectory_controller/doc/userdoc.html>`__
