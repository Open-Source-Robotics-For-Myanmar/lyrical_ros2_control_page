:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/parallel_gripper_controller/doc/userdoc.rst

.. _parallel_gripper_controller_userdoc:

Parallel Gripper Action Controller
-----------------------------------

ရိုးရှင်းသော parallel grippers အတွက် ``ParallelGripperCommand`` action လုပ်ဆောင်ရန် controller။
ဤ controller သည် position-only control ပေးသော grippers များနှင့် velocity/effort configure နိုင်သော grippers များကို ထောက်ပံ့သည်။
default အားဖြင့် controller သည် control အတွက် ``{joint}/position`` interface ကိုသာ claim လုပ်သည်။
velocity နှင့် effort interfaces များကို ``max_velocity_interface`` နှင့် ``max_effort_interface`` parameters ဖြင့် အသီးသီး သတ်မှတ်၍ ရွေးချယ် claim နိုင်သည်။
default အားဖြင့် controller သည် position နှင့် velocity state interfaces ကို claim လုပ်ရန် ကြိုးစားသည်။
claim လုပ်သော state interfaces များကို ``state_interfaces`` parameter ဖြင့် configure နိုင်သည်။

Parameters
^^^^^^^^^^^
ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။

.. generate_parameter_library_details:: ../src/gripper_action_controller_parameters.yaml
