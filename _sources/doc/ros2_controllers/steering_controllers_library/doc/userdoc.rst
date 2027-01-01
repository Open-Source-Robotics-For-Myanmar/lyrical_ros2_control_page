:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/steering_controllers_library/doc/userdoc.rst

.. _steering_controllers_library_userdoc:

steering_controllers_library
=============================

.. _steering_controller_status_msg: https://github.com/ros-controls/control_msgs/blob/master/control_msgs/msg/SteeringControllerStatus.msg
.. _odometry_msg: https://github.com/ros2/common_interfaces/blob/{DISTRO}/nav_msgs/msg/Odometry.msg
.. _twist_msg: https://github.com/ros2/common_interfaces/blob/{DISTRO}/geometry_msgs/msg/TwistStamped.msg
.. _tf_msg: https://github.com/ros2/geometry2/blob/{DISTRO}/tf2_msgs/msg/TFMessage.msg
.. _set_odometry_srv: https://github.com/ros-controls/control_msgs/blob/master/control_msgs/srv/SetOdometry.srv

Steering drive (degrees of freedom 2) နှင့် non-holonomic constraints ရှိ mobile robot controllers အတွက် မျှဝေထားသော functionalities ပါဝင်သော library။

library သည် generic odometry နှင့် update methods ကို အကောင်အထည်ဖော်ပြီး အဓိက interfaces များကို သတ်မှတ်သည်။

update methods များသည် inverse kinematics ကိုသာ အသုံးပြုပြီး path-tracking controllers စသည့် feedback control loops များကို အကောင်အထည်မဖော်ပါ။

Mobile robot kinematics နှင့် ဤတွင်အသုံးပြုသော သဘောတရားအမည်များ မိတ်ဆက်အတွက် :ref:`mobile_robot_kinematics` ကို ကြည့်ပါ။

Execution logic of the controller
----------------------------------

controller သည် linear ``x`` နှင့် angular ``z`` components အသုံးပြုသော stamped `twist messages <twist_msg_>`_ ကို velocity input အဖြစ်ယူသည်။
အခြား components の values များကို လျစ်လျူရှုသည်။

chain mode 内တွင် controller သည် reference interfaces နှစ်ခု ပေးသည်- linear velocity တစ်ခုနှင့် steering angle position တစ်ခု။
အခြားသက်ဆိုင်သော features များမှာ-

* front နှင့် rear steering configurations ထောက်ပံ့မှု
* Odometry နှင့် TF message အဖြစ် odometry publishing
* parameter အပေါ်မူတည်သော input command timeout
* linear ``x`` နှင့် angular ``z`` reference 上တွင် ရွေးချယ်နိုင်သော velocity, acceleration နှင့် jerk limits (``linear.x.*`` နှင့် ``angular.z.*`` parameters၊ ``NaN`` သည် မသတ်မှတ်ဟု ဆိုလိုသည်)။ limit အုပ်စုတစ်ခုစီကို ၎င်း၏ maximum ဖြင့် enable လုပ်သည်- ``NaN`` ``max_velocity``၊ ``max_acceleration`` သို့မဟုတ် ``max_jerk`` သည် velocity၊ acceleration/deceleration သို့မဟုတ် jerk limits ကို disable လုပ်သည်။ မသတ်မှတ်ထားသော အခြား limits များသည် အောက်ပါ parameter ဖော်ပြချက်ထဲရှိ values သို့ ပြန်လည်သုံးသည်။ limits များကို runtime 内ပြောင်းနိုင်သည်။ reference timeout သို့မဟုတ် ``NaN`` ဖြစ်ပါက traction wheels များသည် deceleration limits အသုံးမပြုဘဲ ချက်ချင်း stop လုပ်ပြီး နောက် reference ကို သုညမှ ramp up လုပ်သည်။

wheels の commands များကို concrete kinematics အပေါ်မူတည်၍ traction နှင့် steering commands တွက်ချက်သော ``odometry`` library ဖြင့် တွက်သည်။

deactivation 時 traction commands များကို ``0.0`` သတ်မှတ်ပြီး steering commands များသည် ၎င်းတို့၏ နောက်ဆုံး value ကို ဆက်ထားသည်။

လက်ရှိအကောင်အထည်ဖော်ထားသော kinematics များ
--------------------------------------------------------------

* Bicycle - steering joint တစ်ခုနှင့် drive joint တစ်ခု
* Tricycle - steering joint တစ်ခုနှင့် drive joint တစ်ခု သို့မဟုတ် နှစ်ခု
* Ackermann - steering joint နှစ်ခုနှင့် drive joint နှစ်ခု

.. toctree::
   :titlesonly:

   Bicycle <../../bicycle_steering_controller/doc/userdoc.rst>
   Tricycle <../../tricycle_steering_controller/doc/userdoc.rst>
   Ackermann <../../ackermann_steering_controller/doc/userdoc.rst>

Description of controller's interfaces
--------------------------------------

References (from a preceding controller)
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

controller သည် chained mode 内ရှိသည့်အခါ အသုံးပြုသည် (``in_chained_mode == true``)။

- ``<controller_name>/linear/velocity``      double, in m/s
- ``<controller_name>/angular/velocity``     double, in rad/s

body twist ကို ကိုယ်စားပြုသည်။

Command interfaces
,,,,,,,,,,,,,,,,,,,

- ``<steering_joints_names[i]>/position``     double, in rad
- ``<traction_joints_names[i]>/velocity``      double, in rad/s

State interfaces
,,,,,,,,,,,,,,,,,

``position_feedback`` အပေါ်မူတည်၍ မတူညီသော feedback types မျှော်မှန်းသည်-

* ``position_feedback == true`` --> ``TRACTION_FEEDBACK_TYPE = position``
* ``position_feedback == false`` --> ``TRACTION_FEEDBACK_TYPE = velocity``

With the following state interfaces:

- ``<steering_joints_names[i]>/position``                  double, in rad
- ``<traction_joints_names[i]>/<TRACTION_FEEDBACK_TYPE>``   double, in rad or rad/s

Subscribers
,,,,,,,,,,,,

controller သည် chained mode မဟုတ်သည့်အခါ အသုံးပြုသည် (``in_chained_mode == false``)။

- ``<controller_name>/reference``  [`geometry_msgs/msg/TwistStamped <twist_msg_>`_]

Publishers
,,,,,,,,,,,

- ``<controller_name>/odometry``          [`nav_msgs/msg/Odometry <odometry_msg_>`_]
- ``<controller_name>/tf_odometry``       [`tf2_msgs/msg/TFMessage <tf_msg_>`_]
- ``<controller_name>/controller_state``  [`control_msgs/msg/SteeringControllerStatus <steering_controller_status_msg_>`_]
- ``<controller_name>/cmd_vel_out``  [`geometry_msgs/msg/TwistStamped <twist_msg_>`_], limits အသုံးပြုပြီးနောက် reference

Services
,,,,,,,,,,,
- ``~/set_odometry`` [`control_msgs/srv/SetOdometry <set_odometry_srv_>`_]

Parameters
,,,,,,,,,,,

ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။

parameterization နမူနာအတွက် controller ပါကေ့၏ ``test`` ဖိုင်တွဲကို ကြည့်ပါ။

.. generate_parameter_library_details:: ../src/steering_controllers_library.yaml
