:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/mecanum_drive_controller/doc/userdoc.rst

.. _mecanum_drive_controller_userdoc:

mecanum_drive_controller
=========================

Mecanum drive (mecanum wheel လေးလုံး) ပါသော mobile robot controllers အတွက် မျှဝေထားသော functionalities ပါသည့် library။
library သည် generic odometry နှင့် update methods ကို အကောင်အထည်ဖော်ပြီး အဓိက interfaces များကို သတ်မှတ်သည်။

Execution logic of the controller
----------------------------------

controller သည် linear ``x``၊ ``y`` နှင့် angular ``z`` components အသုံးပြုသော stamped Twist messages ကို velocity input အဖြစ်ယူသည်။
အခြား components の values များကို လျစ်လျူရှုသည်။
chain mode တွင် controller သည် reference interfaces သုံးခု ပေးသည်- linear velocity နှင့် steering angle position။
အခြားသက်ဆိုင်သော features များမှာ-

  - Odometry နှင့် TF message အဖြစ် odometry publishing
  - parameter အပေါ်မူတည်သော input command timeout

Odometry တွက်ချက်မှုဆိုင်ရာ မှတ်ချက်-
DiffDRiveController တွင် velocity ကို filter လုပ်သော်လည်း မ filter ထားသော raw values ကို ပြန်ပေးပြီး အသုံးပြုသူက post-processing လုပ်စေခြင်းကို ပိုနှစ်သက်သည်။
filter လုပ်လျှင် delay ဖြစ်ပေါ်ပြီး behavior curves များကို အဓိပ္ပါယ်ဖော်ထုတ်/နှိုင်းယှဉ်ရန် ခက်ခဲစေသောကြောင့် ဤနည်းကို ပိုရွေးချယ်သည်။


Description of controller's interfaces
--------------------------------------

References (from a preceding controller)
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,
controller သည် chained mode တွင် ရှိသည့်အခါ ယခင် controller မှ command လုပ်နိုင်သော အောက်ပါ references များကို ထုတ်ဖော်သည်-

- ``<controller_name>/linear/x/velocity``, in m/s
- ``<controller_name>/linear/y/velocity``, in m/s
- ``<controller_name>/angular/z/velocity``, in rad/s

Commands
,,,,,,,,,
- ``<*_wheel_command_joint_name>/velocity``, in rad/s

States
,,,,,,,
- ``<joint_name>/velocity``, in rad/s

.. note::

  ``joint_name`` can be of ``*_wheel_state_joint_name`` parameter (if used), ``*_wheel_command_joint_name`` otherwise.


Subscribers
,,,,,,,,,,,,
controller သည် chained mode မဟုတ်သည့်အခါ အသုံးပြုသည် (``in_chained_mode == false``)။

- ``<controller_name>/reference``  [``geometry_msgs/msg/TwistStamped``]

Publishers
,,,,,,,,,,,
- ``<controller_name>/odometry``          [``nav_msgs/msg/Odometry``]
- ``<controller_name>/tf_odometry``       [``tf2_msgs/msg/TFMessage``]
- ``<controller_name>/controller_state``  [``control_msgs/msg/MecanumDriveControllerState``]

Services
,,,,,,,,,,,
~/set_odometry [control_msgs::srv::SetOdometry]
  ဤ service ကို အသုံးပြု၍ robot の လက်ရှိ odometry ကို လိုချင်သော values သတ်မှတ်နိုင်သည်။

Parameters
,,,,,,,,,,,


ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။ ``src`` ဖိုင်တွဲရှိ parameter `definition file <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/mecanum_drive_controller/src/mecanum_drive_controller.yaml>`_ တွင် controller အသုံးပြုသော parameters အားလုံး၏ ဖော်ပြချက်များ ပါဝင်သည်။

.. generate_parameter_library_details:: ../src/mecanum_drive_controller.yaml

ဤ controller အတွက် နမူနာ parameter file ကို `test directory <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/mecanum_drive_controller/test/mecanum_drive_controller_params.yaml>`_ တွင် ရှာတွေ့နိုင်သည်-

.. literalinclude:: ../test/mecanum_drive_controller_params.yaml
   :language: yaml
