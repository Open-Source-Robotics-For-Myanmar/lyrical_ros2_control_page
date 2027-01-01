:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/pid_controller/doc/userdoc.rst

.. _pid_controller_userdoc:

PID Controller
--------------------------------

`control_toolbox <https://github.com/ros-controls/control_toolbox/>`_ package 内ရှိ PidROS implementation ကို အသုံးပြုသော PID Controller။
controller ကို topic မှတစ်ဆင့် references ပို့၍ တိုက်ရိုက်အသုံးပြုနိုင်သည် သို့မဟုတ် preceding/following controllers များပါသော chain 内အသုံးပြုနိုင်သည်။
reference နှင့် ၎င်း၏ feedback の first derivative ကို အသုံးပြု၍ second-order PID control ပြုလုပ်နိုင်သည်။

hardware の reference/state နှင့် command interface အပေါ်မူတည်၍ PidROS の parameter setup မတူညီရမည်၊ ဥပမာ-

- reference/state POSITION; command VELOCITY --> PI CONTROLLER
- reference/state VELOCITY; command ACCELERATION --> PI CONTROLLER

- reference/state VELOCITY; command POSITION --> PD CONTROLLER
- reference/state ACCELERATION; command VELOCITY --> PD CONTROLLER

- reference/state POSITION; command POSITION --> PID CONTROLLER
- reference/state VELOCITY; command VELOCITY --> PID CONTROLLER
- reference/state ACCELERATION; command ACCELERATION --> PID CONTROLLER
- reference/state EFFORT; command EFFORT --> PID CONTROLLER

.. note::

   သီအိုရီအားဖြင့် reference point တစ်ခုသာ ပို့၍ :ref:`Joint Trajectory Controller (JTC)<joint_trajectory_controller_userdoc>` ကို အလားတူရည်ရွယ်ချက်ဖြင့် အသုံးပြုနိုင်သော်လည်း အကြံမပြုပါ။ trajectory points အကြား linear, cubic သို့မဟုတ် quintic interpolation လိုအပ်ပါက JTC ကို အသုံးပြုရမည်။ PID Controller က ထိုလုပ်ငန်းမလုပ်ပါ။
   JTC の PID term ကို အခြားရည်ရွယ်ချက်ဖြင့်အသုံးပြုပြီး hardware သို့ ``velocity`` သို့မဟုတ် ``effort`` interfaces ကိုသာ command လုပ်နိုင်စေသည်။

Execution logic of the controller
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

"feed-forward" mode 内တွင် feed-forward gain အသုံးပြု၍ controller dynamics ကို တိုးပွားစေနိုင်သည်။
reference နှင့် state interface အမျိုးအစားတစ်မျိုးသာအသုံးပြုပါက immediate error ကိုသာ အသုံးပြုသည်။ နှစ်မျိုးရှိပါက ဒုတိယ interface အမျိုးအစားကို ပထမအမျိုးအစား၏ first derivative အဖြစ် သတ်မှတ်သည်။
ဥပမာ တရားဝင်ပေါင်းစပ်ပုံစံမှာ ``position`` နှင့် ``velocity`` interface types ဖြစ်သည်။

Using the controller
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Pluginlib-Library: pid_controller
Plugin name: pid_controller/PidController

Description of controller's interfaces
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

References (from a preceding controller)
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,
- <reference_and_state_dof_names[i]>/<reference_and_state_interfaces[j]>  [double]
  **NOTE**: ``reference_and_state_dof_names[i]`` can be from ``reference_and_state_dof_names`` parameter, or if it is empty then ``dof_names``.

Commands
,,,,,,,,,
- <dof_names[i]>/<command_interface>  [double]

States
,,,,,,,
- <reference_and_state_dof_names[i]>/<reference_and_state_interfaces[j]>  [double]
  **NOTE**: ``reference_and_state_dof_names[i]`` can be from ``reference_and_state_dof_names`` parameter, or if it is empty then ``dof_names``.


Subscribers
,,,,,,,,,,,,
controller သည် chained mode မဟုတ်ပါက (``in_chained_mode == false``)-

- <controller_name>/reference  [control_msgs/msg/MultiDOFCommand]

controller parameter ``use_external_measured_states=true`` ဖြစ်ပါက-

- <controller_name>/measured_state  [control_msgs/msg/MultiDOFCommand]

Publishers
,,,,,,,,,,,
- <controller_name>/controller_state  [control_msgs/msg/MultiDOFStateStamped]
- <controller_name>/<dof>/pid_state  [control_msgs/msg/PidState]

PidState publisher ကို အစတွင် ပိတ်ထားသည်။ ``gains.<dof>.activate_state_publisher`` parameter ဖြင့် ဖွင့်နိုင်သည်။

Parameters
,,,,,,,,,,,

PID controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။

Parameters စာရင်း
=========================
.. generate_parameter_library_details:: ../src/pid_controller.yaml


နမူနာ parameter file
=========================


ဤ controller အတွက် နမူနာ parameter file ကို `test folder (standalone) <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/pid_controller/test/pid_controller_params.yaml>`_ တွင် ရှာတွေ့နိုင်သည်-

.. literalinclude:: ../test/pid_controller_params.yaml
   :language: yaml

သို့မဟုတ် `preceding controller <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/pid_controller/test/pid_controller_preceding_params.yaml>`_ အဖြစ်-

.. literalinclude:: ../test/pid_controller_preceding_params.yaml
   :language: yaml
