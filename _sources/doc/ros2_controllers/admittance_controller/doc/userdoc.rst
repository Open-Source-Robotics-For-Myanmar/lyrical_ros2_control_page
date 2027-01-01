:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/admittance_controller/doc/userdoc.rst

.. _admittance_controller_userdoc:

Admittance Controller
======================

Admittance controller က TCP တွင်တိုင်းတာသော force မှ zero-force control ပြုလုပ်နိုင်စေသည်။
controller သည် ``ChainedControllerInterface`` ကို အကောင်အထည်ဖော်ထားသောကြောင့် ၎င်း၏ရှေ့တွင် controller အခြားတစ်ခု (ဥပမာ ``JointTrajectoryController``) ကို ထည့်နိုင်သည်။

controller အလုပ်လုပ်ရန် external kinematics plugin လိုအပ်သည်။ `kinematics_interface <https://github.com/ros-controls/kinematics_interface>`_ repository တွင် admittance controller အသုံးပြုနိုင်သော interface နှင့် implementation ပါဝင်သည်။


controller の ROS 2 interface
---------------------------------

Parameters
^^^^^^^^^^^

admittance controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။ ``src`` ဖိုင်တွဲရှိ parameter `definition file <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/admittance_controller/src/admittance_controller_parameters.yaml>`_ တွင် controller အသုံးပြုသော parameters များ၏ ဖော်ပြချက်များ ပါဝင်သည်။

.. generate_parameter_library_details:: ../src/admittance_controller_parameters.yaml

ဤ controller အတွက် နမူနာ parameter file ကို `test ဖိုင်တွဲ <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/admittance_controller/test/test_params.yaml>`_ တွင် ရှာတွေ့နိုင်သည်-

.. literalinclude:: ../test/test_params.yaml
   :language: yaml

Topics
^^^^^^^

~/joint_references (input topic) [trajectory_msgs::msg::JointTrajectoryPoint]
  controller သည် chained mode မဟုတ်သည့်အခါ ပစ်မှတ် joint commands။

~/wrench_reference (input topic) [geometry_msgs::msg::WrenchStamped]
  ပစ်မှတ် wrench offset (WrenchStamped သည် FT-sensor အဖွဲ့ frame တွင် ရှိရမည်)။

~/status (output topic) [control_msgs::msg::AdmittanceControllerState]
  အတွင်းပိုင်း states ကို publish လုပ်သော topic။


ros2_control interfaces
------------------------

References
^^^^^^^^^^^
controller တွင် ``position`` နှင့် ``velocity`` reference interfaces များကို အောက်ပါပုံစံဖြင့် export လုပ်ထားသည်-
``<controller_name>/<joint_name>/[position|velocity]``


States
^^^^^^^
state interfaces များကို ``joints`` နှင့် ``state_interfaces`` parameters ဖြင့် အောက်ပါပုံစံဖြင့် သတ်မှတ်သည်- ``<joint>/<state_interface>``။
ထောက်ပံ့သော state interfaces များမှာ `hardware_interface/hardware_interface_type_values.hpp <https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/hardware_interface/include/hardware_interface/types/hardware_interface_type_values.hpp>`_ တွင် သတ်မှတ်ထားသည့် ``position``, ``velocity`` နှင့် ``acceleration`` ဖြစ်သည်။
တချို့ interface ကို မပေးပါက နောက်ဆုံး command လုပ်ထားသော interface ကို တွက်ချက်မှုတွင် အသုံးပြုမည်။

TCP wrenches စီမံရန် `*Force Torque Sensor* semantic component (``controller_interface`` package မှ) <https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/controller_interface/include/semantic_components/force_torque_sensor.hpp>`_ ကို အသုံးပြုသည်။
interfaces များ၏ prefix မှာ ``ft_sensor.name`` ဖြစ်ပြီး interfaces များကို ``<sensor_name>/[force.x|force.y|force.z|torque.x|torque.y|torque.z]`` အဖြစ် ဖွဲ့စည်းသည်။


Commands
^^^^^^^^^
command interfaces များကို ``joints`` နှင့် ``command_interfaces`` parameters ဖြင့် အောက်ပါပုံစံဖြင့် သတ်မှတ်သည်- ``<joint>/<command_interface>``။
ထောက်ပံ့သော command interfaces များမှာ `hardware_interface/hardware_interface_type_values.hpp <https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/hardware_interface/include/hardware_interface/types/hardware_interface_type_values.hpp>`_ တွင် သတ်မှတ်ထားသည့် ``position``, ``velocity`` နှင့် ``acceleration`` ဖြစ်သည်။
