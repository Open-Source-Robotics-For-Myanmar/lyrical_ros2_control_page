:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/state_interfaces_broadcaster/doc/userdoc.rst

.. _state_interfaces_broadcaster_userdoc:

State Interfaces Broadcaster
--------------------------------
State Interfaces Broadcaster သည် double data type ပါသော သတ်မှတ်ထား hardware interfaces の state ကို publish လုပ်သည်။
broadcaster သည် topics နှစ်ခုကို publish လုပ်သည်-

- ``/state_interfaces_broadcaster/names``: စောင့်ကြည့်သော hardware interfaces の အမည်များကို ``control_msgs/msg/Keys`` message type ဖြင့် publish လုပ်သည်။
- ``/state_interfaces_broadcaster/values``: သတ်မှတ် hardware interfaces の လက်ရှိ state values ကို ``control_msgs/msg/Float64Values`` message type ဖြင့် publish လုပ်သည်။

Parameters
^^^^^^^^^^^
ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။ ``src`` ဖိုင်တွဲရှိ parameter `definition file <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/state_interfaces_broadcaster/src/state_interfaces_broadcaster_parameters.yaml>`_ တွင် controller အသုံးပြုသော parameters အားလုံး၏ ဖော်ပြချက်များ ပါဝင်သည်။

Parameters စာရင်း
=========================
.. generate_parameter_library_details:: ../src/state_interfaces_broadcaster_parameters.yaml


နမူနာ parameter file
=========================

ဤ controller အတွက် နမူနာ parameter file ကို `test directory <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/state_interfaces_broadcaster/test/test_state_interfaces_broadcaster_params.yaml>`_ တွင် ရှာတွေ့နိုင်သည်-

.. literalinclude:: ../test/test_state_interfaces_broadcaster_params.yaml
   :language: yaml
