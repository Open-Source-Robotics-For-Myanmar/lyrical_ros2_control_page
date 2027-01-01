:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/diff_drive_controller/doc/userdoc.rst

.. _diff_drive_controller_userdoc:

diff_drive_controller
=====================

Differential drive ပါရှိသော mobile robots အတွက် controller။

robot body အတွက် velocity commands ကို input အဖြစ်ယူပြီး differential drive base အတွက် wheel commands အဖြစ် ပြောင်းလဲသည်။

hardware feedback မှ odometry ကို တွက်ချက်ပြီး publish လုပ်သည်။

Mobile robot kinematics နှင့် ဤတွင်အသုံးပြုသော သဘောတရားအမည်များ မိတ်ဆက်အတွက် :ref:`mobile_robot_kinematics` ကို ကြည့်ပါ။

Other features
--------------

   + Realtime-safe implementation
   + Odometry publishing
   + Task-space velocity၊ acceleration နှင့် jerk limits
   + command timeout ပြီးနောက် အလိုအလျောက် stop
   + Chainable Controller


Description of controller's interfaces
------------------------------------------------

References
,,,,,,,,,,,,,,,,,,

controller သည် chained mode တွင် ရှိသည့်အခါ ယခင် controller မှ command လုပ်နိုင်သော အောက်ပါ references များကို ထုတ်ဖော်သည်-

- ``<controller_name>/linear/velocity``      double, in m/s
- ``<controller_name>/angular/velocity``     double, in rad/s

နှစ်မျိုးစလုံး ပေါင်းလျှင် body twist ကို ကိုယ်စားပြုသည် (unchained mode တွင် ၎င်းကို ~/cmd_vel မှ ရရှိမည်)။
``<controller_name>`` ကို ပုံမှန်အားဖြင့် ``diff_drive_controller`` သတ်မှတ်သည်။

Feedback
,,,,,,,,,,,,,,

feedback interface အမျိုးအစားအဖြစ် joints များ၏ position (``hardware_interface::HW_IF_POSITION``) သို့မဟုတ် velocity (``position_feedback=false`` ဖြစ်လျှင် ``hardware_interface::HW_IF_VELOCITY``) ကို အသုံးပြုသည်။
``open_loop=true`` မသတ်မှတ်ပါက external state interfaces များကို အသုံးပြုမည်မဟုတ်ဘဲ (odometry အတွက် command လုပ်ထားသော velocity ကို အသုံးပြုသည်)။

Output
,,,,,,,,,

joints များ၏ velocity (``hardware_interface::HW_IF_VELOCITY``) ကို အသုံးပြုသည်။


ROS 2 Interfaces
------------------------

Subscribers
,,,,,,,,,,,,

~/cmd_vel [geometry_msgs/msg/TwistStamped]
  controller အတွက် velocity command။ controller သည် linear velocity の x component နှင့် angular velocity の z component ကို ရယူသည်။ အခြား components の velocities များကို လျစ်လျူရှုသည်။


Publishers
,,,,,,,,,,,
~/odom [nav_msgs::msg::Odometry]
  ဤသည်ကို free space 内ရှိ robot の position နှင့် velocity の estimate အဖြစ် သတ်မှတ်သည်။

/tf [tf2_msgs::msg::TFMessage]
  tf tree။ ``enable_odom_tf=true`` ဖြစ်လျှင်သာ publish လုပ်သည်။

~/cmd_vel_out [geometry_msgs/msg/TwistStamped]
  limits များ အသုံးပြုပြီးသော controller အတွက် velocity command။ ``publish_limited_velocity=true`` ဖြစ်လျှင်သာ publish လုပ်သည်။

Services
,,,,,,,,,,,
~/set_odometry [control_msgs::srv::SetOdometry]
  ဤ service ကို အသုံးပြု၍ robot の လက်ရှိ odometry ကို လိုချင်သော values သတ်မှတ်နိုင်သည်။

Parameters
,,,,,,,,,,,,

ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။ ``src`` ဖိုင်တွဲရှိ parameter `definition file <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/diff_drive_controller/src/diff_drive_controller_parameter.yaml>`_ တွင် controller အသုံးပြုသော parameters အားလုံး၏ ဖော်ပြချက်များ ပါဝင်သည်။

.. generate_parameter_library_details:: ../src/diff_drive_controller_parameter.yaml
  parameters_context.yaml

ဤ controller အတွက် နမူနာ parameter file ကို `test directory <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/diff_drive_controller/test/config/test_diff_drive_controller.yaml>`_ တွင် ရှာတွေ့နိုင်သည်-

.. literalinclude:: ../test/config/test_diff_drive_controller.yaml
   :language: yaml
