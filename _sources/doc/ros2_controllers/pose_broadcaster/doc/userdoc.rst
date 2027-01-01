:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/pose_broadcaster/doc/userdoc.rst

.. _pose_broadcaster_userdoc:

Pose Broadcaster
--------------------------------
robot သို့မဟုတ် sensor မှ တိုင်းတာသော poses အတွက် broadcaster။
poses များကို ``geometry_msgs/msg/PoseStamped`` messages အဖြစ်နှင့် လိုအပ်ပါက tf transforms အဖြစ် publish လုပ်သည်။

controller သည် ``PoseSensor`` semantic component ကို ထုပ်ပိုးထားသော wrapper ဖြစ်သည် (``controller_interface`` package ကို ကြည့်ပါ)။

Parameters
^^^^^^^^^^^
ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။ ``src`` ဖိုင်တွဲရှိ parameter `definition file <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/pose_broadcaster/src/pose_broadcaster_parameters.yaml>`_ တွင် controller အသုံးပြုသော parameters အားလုံး၏ ဖော်ပြချက်များ ပါဝင်သည်။

Parameters စာရင်း
=========================
.. generate_parameter_library_details:: ../src/pose_broadcaster_parameters.yaml


နမူနာ parameter file
=========================

ဤ controller အတွက် နမူနာ parameter file ကို `test directory <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/pose_broadcaster/test/pose_broadcaster_params.yaml>`_ တွင် ရှာတွေ့နိုင်သည်-

.. literalinclude:: ../test/pose_broadcaster_params.yaml
   :language: yaml
