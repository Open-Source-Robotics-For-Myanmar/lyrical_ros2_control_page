:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/omni_wheel_drive_controller/doc/userdoc.rst

.. _omni_wheel_drive_controller_userdoc:

omni_wheel_drive_controller
=================================

Omnidirectional drive ပါရှိသော mobile robots အတွက် controller။

စက်ဝိုင်းပုံစံဖြင့် အကွာဝေးတစ်မျိုးတည်းရှိ omni wheels သုံးလုံး သို့မဟုတ် ပိုများကို ထောက်ပံ့သည်။
ပိုမိုနားလည်ရန် :ref:`mobile_robot_kinematics` ကို ကြည့်ပါ။

controller သည် linear ``x``၊ ``y`` နှင့် angular ``z`` components အသုံးပြုသော stamped Twist messages ကို velocity input အဖြစ်ယူသည်။
အခြား components の values များကို လျစ်လျူရှုသည်။

hardware feedback မှ odometry ကို တွက်ချက်ပြီး publish လုပ်သည်။

Other features
--------------

   + Realtime-safe implementation
   + Odometry publishing
   + command timeout ပြီးနောက် အလိုအလျောက် stop

Description of controller's interfaces
--------------------------------------

References (from a preceding controller)
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

controller သည် chained mode 内ရှိသည့်အခါ ယခင် controller မှ command လုပ်နိုင်သော အောက်ပါ references များကို ထုတ်ဖော်သည်-

- ``<controller_name>/linear/x/velocity`` double, in m/s
- ``<controller_name>/linear/y/velocity`` double, in m/s
- ``<controller_name>/angular/z/velocity`` double, in rad/s

နှစ်မျိုးစလုံး ပေါင်းလျှင် body twist ကို ကိုယ်စားပြုသည် (unchained mode တွင် ၎င်းကို ~/cmd_vel မှ ရရှိမည်)။

State interfaces
,,,,,,,,,,,,,,,,

feedback interface အမျိုးအစားအဖြစ် joints များ၏ position (``hardware_interface::HW_IF_POSITION``) သို့မဟုတ် velocity (``position_feedback=false`` ဖြစ်လျှင် ``hardware_interface::HW_IF_VELOCITY``) ကို အသုံးပြုသည်။

Command interfaces
,,,,,,,,,,,,,,,,,,,,,,

joints の velocity (``hardware_interface::HW_IF_VELOCITY``) ကို အသုံးပြုသည်။


ROS 2 Interfaces
----------------

Subscribers
,,,,,,,,,,,

~/cmd_vel [geometry_msgs/msg/TwistStamped]
  controller အတွက် velocity command။ controller သည် linear velocity の x နှင့် y components နှင့် angular velocity の z component ကို ရယူသည်။ အခြား components の velocities များကို လျစ်လျူရှုသည်။

Publishers
,,,,,,,,,,
~/odom [nav_msgs::msg::Odometry]
  ဤသည်ကို free space 内ရှိ robot の position နှင့် velocity の estimate အဖြစ် သတ်မှတ်သည်။

/tf [tf2_msgs::msg::TFMessage]
  tf tree။ ``enable_odom_tf=true`` ဖြစ်လျှင်သာ publish လုပ်သည်။

Services
,,,,,,,,,,,
~/set_odometry [control_msgs::srv::SetOdometry]
  ဤ service ကို အသုံးပြု၍ robot の လက်ရှိ odometry ကို လိုချင်သော values သတ်မှတ်နိုင်သည်။

Parameters
,,,,,,,,,,

ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။ ``src`` ဖိုင်တွဲရှိ parameter `definition file <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/omni_wheel_drive_controller/src/omni_wheel_drive_controller_parameters.yaml>`_ တွင် controller အသုံးပြုသော parameters အားလုံး၏ ဖော်ပြချက်များ ပါဝင်သည်။

.. generate_parameter_library_details:: ../src/omni_wheel_drive_controller_parameters.yaml

ဤ controller အတွက် နမူနာ parameter file ကို `test directory <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/omni_wheel_drive_controller/test/config/test_omni_wheel_drive_controller.yaml>`_ တွင် ရှာတွေ့နိုင်သည်-

.. literalinclude:: ../test/config/test_omni_wheel_drive_controller.yaml
   :language: yaml
