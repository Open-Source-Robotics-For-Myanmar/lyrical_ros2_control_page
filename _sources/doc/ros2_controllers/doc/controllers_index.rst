:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/doc/controllers_index.rst

.. _controllers:

#################
ros2_controllers
#################

robot များစွာ၊ `MoveIt2 <https://moveit.picknik.ai/main/index.html>`_ နှင့် `Nav2 <https://nav2.org/>`_ အတွက် အသုံးပြုရန် အဆင်သင့်ဖြစ်သော ros2_control framework の အသုံးအများဆုံးနှင့် စုံလင်သော controllers များ။

`GitHub Repository link <https://github.com/ros-controls/ros2_controllers>`_


လမ်းညွှန်ချက်နှင့် အကောင်းဆုံးအလေ့အထ
*****************************

.. toctree::
   :titlesonly:

   mobile_robot_kinematics.rst
   writing_new_controller.rst


ဘီးတပ် Mobile Robots အတွက် Controllers
*************************************

.. toctree::
   :titlesonly:

   Differential Drive Controller <../diff_drive_controller/doc/userdoc.rst>
   Mecanum Drive Controllers <../mecanum_drive_controller/doc/userdoc.rst>
   Omni Wheel Drive Controller <../omni_wheel_drive_controller/doc/userdoc.rst>
   Steering Controllers Library <../steering_controllers_library/doc/userdoc.rst>
   Tricycle Controller <../tricycle_controller/doc/userdoc.rst>

Manipulators နှင့် အခြား Robots အတွက် Controllers
*********************************************

.. toctree::
   :titlesonly:

   Admittance Controller <../admittance_controller/doc/userdoc.rst>
   Cartesian Trajectory Controller <../cartesian_trajectory_controller/doc/userdoc.rst>
   Forward Command Controller <../forward_command_controller/doc/userdoc.rst>
   Gpio Command Controller <../gpio_controllers/doc/userdoc.rst>
   Joint Trajectory Controller <../joint_trajectory_controller/doc/userdoc.rst>
   Motion Primitive Controller <../motion_primitives_controllers/doc/userdoc.rst>
   Parallel Gripper Controller <../parallel_gripper_controller/doc/userdoc.rst>
   PID Controller <../pid_controller/doc/userdoc.rst>

Broadcasters
**********************

Broadcasters များသည် hardware components မှ sensor data ကို ROS topics သို့ publish လုပ်ရန် အသုံးပြုသည်။
ros2_control အမြင်တွင် broadcasters များသည် အထက်ပါ controller များနှင့် အတူတူ controller interface ကို အသုံးပြုသော controllers ဖြစ်သေးသည်။

.. toctree::
   :titlesonly:

   Force Torque Sensor Broadcaster <../force_torque_sensor_broadcaster/doc/userdoc.rst>
   IMU Sensor Broadcaster <../imu_sensor_broadcaster/doc/userdoc.rst>
   Joint State Broadcaster <../joint_state_broadcaster/doc/userdoc.rst>
   Range Sensor Broadcaster <../range_sensor_broadcaster/doc/userdoc.rst>
   Pose Broadcaster <../pose_broadcaster/doc/userdoc.rst>
   GPS Sensor Broadcaster <../gps_sensor_broadcaster/doc/userdoc.rst>
   State Interfaces Broadcaster <../state_interfaces_broadcaster/doc/userdoc.rst>
   Magnetometer Broadcaster <../magnetometer_broadcaster/doc/userdoc.rst>
   Battery State Broadcaster <../battery_state_broadcaster/doc/userdoc.rst>

Filters
**********************

state interfaces ကို filter လုပ်ရန် chainable controllers။ filtered values များကို state interfaces အဖြစ် export လုပ်ပြီး အခြား controllers သို့မဟုတ် broadcasters များက အသုံးပြုနိုင်သည်။ ROS topics သို့မဟုတ်မ publish ပါ။

.. toctree::
   :titlesonly:

   Chained Filter Controller <../chained_filter_controller/doc/userdoc.rst>

Common Controller Parameters
****************************

controller နှင့် broadcaster တစ်ခုစီတွင် common parameters အနည်းငယ်ရှိသည်။ မဖြစ်မနေမဟုတ်သော်လည်း လိုအပ်ပါက ``inactive`` state သို့ မဝင်မီ ``onConfigure`` မတိုင်မီ သတ်မှတ်ရမည်။ အသေးစိတ်အတွက် `lifecycle documents <https://design.ros2.org/articles/node_lifecycle.html>`__ ကို ကြည့်ပါ။ controllers များ load ပြီးနောက် ဤ transition ကို controller_manager の ``configure_controller`` service ဖြင့် လုပ်သည်။

* ``update_rate``: controller/broadcaster တစ်ခုစီ၏ update cycle လည်ပတ်နှုန်းကို ကိုယ်စားပြုသော unsigned integer parameter။ မသတ်မှတ်ပါက controller_manager နှင့် အတူတူ frequency ဖြင့် လည်ပတ်သည်။
* ``is_async``: controller update ကို asynchronous အဖြစ် လည်ပတ်ရမလား သတ်မှတ်ရန်လိုသော boolean parameter။
