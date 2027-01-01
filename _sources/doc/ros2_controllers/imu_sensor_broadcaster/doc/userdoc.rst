:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/imu_sensor_broadcaster/doc/userdoc.rst

.. _imu_sensor_broadcaster_userdoc:

IMU Sensor Broadcaster
--------------------------------
IMU sensor မှ messages များကို ထုတ်လွှင့်သော broadcaster။
publish လုပ်သော message type မှာ ``sensor_msgs/msg/Imu`` ဖြစ်သည်။

controller သည် ``IMUSensor`` semantic component ကို ထုပ်ပိုးထားသော wrapper ဖြစ်သည် (``controller_interface`` package ကို ကြည့်ပါ)။

broadcaster သည် chainable ဖြစ်သည်- orientation, angular velocity နှင့် linear acceleration ကို state interfaces (``<controller_name>/<sensor_name>/orientation.x`` စသည်) အဖြစ် export လုပ်ပြီး control cycle တိုင်း publish လုပ်သော message 内ရှိ transform ပြောင်းထားသော values တူညီများဖြင့် update လုပ်သည်။

Parameters
^^^^^^^^^^^
ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။ ``src`` ဖိုင်တွဲရှိ parameter `definition file <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/imu_sensor_broadcaster/src/imu_sensor_broadcaster_parameters.yaml>`_ တွင် controller အသုံးပြုသော parameters အားလုံး၏ ဖော်ပြချက်များ ပါဝင်သည်။

Parameters စာရင်း
=========================
.. generate_parameter_library_details:: ../src/imu_sensor_broadcaster_parameters.yaml


နမူနာ parameter file
=========================

ဤ controller အတွက် နမူနာ parameter file ကို `test directory <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/imu_sensor_broadcaster/test/imu_sensor_broadcaster_params.yaml>`_ တွင် ရှာတွေ့နိုင်သည်-

.. literalinclude:: ../test/imu_sensor_broadcaster_params.yaml
   :language: yaml
