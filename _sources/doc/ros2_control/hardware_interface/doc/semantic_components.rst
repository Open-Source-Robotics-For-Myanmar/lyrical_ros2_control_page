:github_url: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/hardware_interface/doc/semantic_components.rst

.. _semantic_components:

Semantic Components
---------------------------------------------------------

အသုံးများသော hardware interface တို့၏ configuration ကို လွယ်ကူစေရန် အခေါ်ဝေါ်ရှိသော semantic component များကို interface များကို claim/release လုပ်သည့် mechanism များကို wrap လုပ်ရန် အသုံးပြုနိုင်သည်။ Base component ``semantic_components::SemanticComponentInterface`` နှင့် ``semantic_components::SemanticComponentCommandInterface`` ကို read-only နှင့် write-only device များအတွက် semantic component များကို သီးခြားသတ်မှတ်ရန် အသုံးပြုသည်။

လက်ရှိရှိသော ``SemanticComponentInterface`` `(header file link) <https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/controller_interface/include/semantic_components/semantic_component_interface.hpp>`__ နှင့် သက်ဆိုင်ရာ broadcaster (ရှိပါက) စာရင်း:

   * `IMUSensor <https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/controller_interface/include/semantic_components/imu_sensor.hpp>`__, :ref:`IMU Sensor Broadcaster <imu_sensor_broadcaster_userdoc>` က အသုံးပြုသည်
   * `ForceTorqueSensor <https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/controller_interface/include/semantic_components/force_torque_sensor.hpp>`__, :ref:`Force Torque Sensor Broadcaster <force_torque_sensor_broadcaster_userdoc>` က အသုံးပြုသည်
   * `GPSSensor <https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/controller_interface/include/semantic_components/gps_sensor.hpp>`__
   * `MagneticFieldSensor <https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/controller_interface/include/semantic_components/magnetic_field_sensor.hpp>`__
   * `PoseSensor <https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/controller_interface/include/semantic_components/pose_sensor.hpp>`__, :ref:`Pose Broadcaster <pose_broadcaster_userdoc>` က အသုံးပြုသည်
   * `RangeSensor <https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/controller_interface/include/semantic_components/range_sensor.hpp>`__, :ref:`Range Sensor Broadcaster <range_sensor_broadcaster_userdoc>` က အသုံးပြုသည်

လက်ရှိရှိသော ``SemanticComponentCommandInterface`` `(header file link) <https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/controller_interface/include/semantic_components/semantic_component_command_interface.hpp>`__ နှင့် သက်ဆိုင်ရာ controller (ရှိပါက) စာရင်း:

   * `LedRgbDevice <https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/controller_interface/include/semantic_components/led_rgb_device.hpp>`__
