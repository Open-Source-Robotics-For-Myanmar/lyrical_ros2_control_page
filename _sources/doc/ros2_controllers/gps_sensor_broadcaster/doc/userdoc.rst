:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/gps_sensor_broadcaster/doc/userdoc.rst

.. _gps_sensor_broadcaster_userdoc:

GPS Sensor Broadcaster
--------------------------------
GPS sensor မှ messages များကို ထုတ်လွှင့်သော broadcaster။
publish လုပ်သော message type မှာ ``sensor_msgs/msg/NavSatFix`` ဖြစ်သည်။

controller သည် ``GPSSensor`` semantic component ကို ထုပ်ပိုးထားသော wrapper ဖြစ်သည် (``controller_interface`` package ကို ကြည့်ပါ)။

Parameters
^^^^^^^^^^^
ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။ ``src`` ဖိုင်တွဲရှိ parameter `definition file <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/gps_sensor_broadcaster/src/gps_sensor_broadcaster_parameters.yaml>`_ တွင် controller အသုံးပြုသော parameters အားလုံး၏ ဖော်ပြချက်များ ပါဝင်သည်။

Parameters စာရင်း
=========================
.. generate_parameter_library_details:: ../src/gps_sensor_broadcaster_parameters.yaml


နမူနာ parameter file
=========================

ဤ controller အတွက် နမူနာ parameter file ကို `test directory <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/gps_sensor_broadcaster/test/gps_sensor_broadcaster_params.yaml>`_ တွင် ရှာတွေ့နိုင်သည်-

.. literalinclude:: ../test/gps_sensor_broadcaster_params.yaml
   :language: yaml
