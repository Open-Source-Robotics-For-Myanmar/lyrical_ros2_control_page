:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/doc/migration.rst

Migration Guides: Kilted Kaiju မှ Lyrical Luth
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ဤစာရင်းသည် Kilted Kaiju (ယခင်) နှင့် Lyrical Luth (လက်ရှိ) releases အကြား အသုံးပြုသူ code ပြောင်းလဲရန်လိုနိုင်သော အရေးကြီးပြောင်းလဲမှုများကို အကျဉ်းချုပ်ထားသည်။

အထွေထွေ
*****************************
* Controllers များသည် downstream packages သို့ ``generate_parameter_library`` ကို မထုတ်တော့ပါ- build time 内တွင်သာ dependency အဖြစ်သုံးပြီး runtime 内တွင် ``generate_parameter_library_runtime_cpp`` ကို သုံးသောကြောင့် code generator ကို target system 上မတပ်ဆင်ရ။ ``generate_parameter_library()`` ကို ခေါ်သော packages များသည် မိမိတို့၏ ``package.xml`` 内တွင် ``find_package(generate_parameter_library REQUIRED)`` နှင့် dependency ကို ထည့်ရမည်။ `generate_parameter_library README <https://github.com/ros-tooling/generate_parameter_library#readme>`__ ကို ကြည့်ပါ။ (`#2846 <https://github.com/ros-controls/ros2_controllers/pull/2846>`__)

  .. code-block:: cmake

     # ယခင်: generate_parameter_library ကို steering_controllers_library မှတစ်ဆင့် ရှာခဲ့သည်
     find_package(steering_controllers_library REQUIRED)
     generate_parameter_library(my_controller_parameters src/my_controller_parameters.yaml)

     # New
     find_package(steering_controllers_library REQUIRED)
     find_package(generate_parameter_library REQUIRED)
     generate_parameter_library(my_controller_parameters src/my_controller_parameters.yaml)

  .. code-block:: xml

     <!-- အသစ်: package.xml 内ထည့်ပါ -->
     <build_depend>generate_parameter_library</build_depend>
     <depend>generate_parameter_library_runtime_cpp</depend>

joint_state_broadcaster
*****************************
* ``dynamic_joint_states`` ကို publish လုပ်ရန် double မဟုတ်သော data types ပါသော interfaces များကို ဖယ်ရှားခဲ့သည်။ (`#2115 <https://github.com/ros-controls/ros2_controllers/pull/2115>`_)။
  non-double interfaces များ publish လုပ်ရန် custom controller အသုံးပြုပါ။
* ``publish_dynamic_joint_states`` parameter ကို ဖယ်ရှားခဲ့သည်။ (`#2107 <https://github.com/ros-controls/ros2_controllers/pull/2107>`_, `#2187 <https://github.com/ros-controls/ros2_controllers/pull/2187>`_)
  ပုံမှန်မဟုတ်သော interfaces များ publish လုပ်ရန် အောက်ပါရွေးချယ်မှုများကို စဉ်းစားပါ-

  * :ref:`state_interfaces_broadcaster <state_interfaces_broadcaster_userdoc>` for broadcasting arbitrary state interfaces
  * :ref:`gpio_controllers <gpio_controllers_userdoc>` for GPIO and custom hardware interfaces
  * `pal_statistics <https://github.com/pal-robotics/pal_statistics>`_ for flexible runtime statistics publishing

effort_controllers
*****************************
* ``effort_controllers/JointGroupEffortController`` ကို deprecated လုပ်ထားသည်။ အစားထိုးအတွက် :ref:`forward_command_controller <forward_command_controller_userdoc>` 内 ``interface_name`` parameter ထည့်ပြီး ``effort`` သတ်မှတ်ပါ။ (`#1913 <https://github.com/ros-controls/ros2_controllers/pull/1913>`_)။

joint_trajectory_controller
*****************************
* ``constraints.goal_time`` parameter の default value ကို ``0.0`` မှ ``10.0`` စက္ကန့်သို့ ပြောင်းပြီး အဓိပ္ပါယ်လည်း ပြောင်းခဲ့သည်။
  ယခင်က ``goal_time: 0.0`` ဆိုသည်မှာ goal ရောက်သည်အထိ မည်သို့မဆို infinite waiting ဖြစ်သည်။
  ယခု **အနုတ်** ``goal_time`` (ဥပမာ ``-1.0``) က controller ကို အနန္တစောင့်ခိုင်းပြီး ``0.0`` က grace period ကို disable လုပ်၍ goal ကို အချိန်အတိုင်း ရောက်ရမည်။ အပေါင်း values များက စက္ကန့်အတိုင်း finite grace period သတ်မှတ်သည်။
  ယခင် default သို့မဟုတ် infinite timeout အတွက် ``goal_time: 0.0`` အား ကိုးကားသော configuration များသည် ``constraints.goal_time`` ကို အနုတ် value (ဥပမာ ``-1.0``) သတ်မှတ်ရမည်။
  ``cmd_timeout`` ကို ``cmd_timeout > constraints.goal_time`` ဖြစ်လျှင်သာ activate လုပ်သည်။ new default timeout feature ဖြင့် ``cmd_timeout`` (ဥပမာ trajectory အဆုံးတွင် position hold) ကို ကိုးကားသော setup များသည် ``constraints.goal_time`` ကို လိုအပ်သလို သတ်မှတ်ရမည်။
  ``action_execution_timeout`` parameter ကို ဖယ်ရှားခဲ့သည်။
* position command interface အသုံးပြုပါက goal cancel လုပ်သည့်အခါ နောက်ဆုံးတိုင်းတာထားသော position အစား နောက်ဆုံး command လုပ်ထားသော position ကို hold သို့မဟုတ် decelerate ပြုလုပ်သည်။
  တိုင်းတာထားသော position ကို anchor လုပ်ပါက following error ကြောင့် command ကို control period တစ်ခုတည်းအတွင်း နောက်သို့ရစ်ပြီး downstream တွင် မလိုလားအပ်သော ကြီးမားသည့် deceleration ဖြစ်စေသည်။
* cancel 上 deceleration ramp သည် speed scaling ကို လျစ်လျူရှုသည်- joints の လက်ရှိ velocity မှ စပြီး wall-clock time 内 ``max_deceleration_on_cancel`` ဖြင့် decelerate လုပ်သည်။

position_controllers
*****************************
* ``position_controllers/JointGroupPositionController`` ကို deprecated လုပ်ထားသည်။ အစားထိုးအတွက် :ref:`forward_command_controller <forward_command_controller_userdoc>` 内 ``interface_name`` ထည့်ပြီး ``position`` သတ်မှတ်ပါ။ (`#1913 <https://github.com/ros-controls/ros2_controllers/pull/1913>`_)။

velocity_controllers
*****************************
* ``velocity_controllers/JointGroupVelocityController`` ကို deprecated လုပ်ထားသည်။ အစားထိုးအတွက် :ref:`forward_command_controller <forward_command_controller_userdoc>` 内 ``interface_name`` ထည့်ပြီး ``velocity`` သတ်မှတ်ပါ။ (`#1913 <https://github.com/ros-controls/ros2_controllers/pull/1913>`_)။

diff_drive_controller
*****************************
* ``tf_frame_prefix_enable:=false`` အစား အလွတ် ``tf_frame_prefix:=""`` parameter သတ်မှတ်ပါ။ (`#1997 <https://github.com/ros-controls/ros2_controllers/pull/1997>`_)။
* node namespace ကို tf prefix အဖြစ်အသုံးပြုရန် ``tf_frame_prefix:="~"`` သတ်မှတ်ပါ။ ("~") ကို node namespace ဖြင့် အစားထိုးသည်။ (`#1997 <https://github.com/ros-controls/ros2_controllers/pull/1997>`_)။

mecanum_drive_controller
*****************************
* Instead of using ``tf_frame_prefix_enable:=false``, set an empty ``tf_frame_prefix:=""`` parameter instead. (`#1997 <https://github.com/ros-controls/ros2_controllers/pull/1997>`_).
* node namespace ကို tf prefix အဖြစ်အသုံးပြုရန် ``tf_frame_prefix:="~"`` သတ်မှတ်ပါ။ ("~") ကို node namespace ဖြင့် အစားထိုးသည်။ (`#1997 <https://github.com/ros-controls/ros2_controllers/pull/1997>`_)။

omni_wheel_drive_controller
*****************************
* Instead of using ``tf_frame_prefix_enable:=false``, set an empty ``tf_frame_prefix:=""`` parameter instead. (`#2073 <https://github.com/ros-controls/ros2_controllers/pull/2073>`_).
* node namespace ကို tf prefix အဖြစ်အသုံးပြုရန် ``tf_frame_prefix:="~"`` သတ်မှတ်ပါ။ ("~") ကို node namespace ဖြင့် အစားထိုးသည်။ (`#2073 <https://github.com/ros-controls/ros2_controllers/pull/2073>`_)။

tricycle_steering_controller
*****************************
* single-drive tricycle steering အတွက် tricycle_controller အစား tricycle_steering_controller အသုံးပြုပါ (`#1695 <https://github.com/ros-controls/ros2_controllers/pull/1695>`_)။
  လိုအပ်သော ပြောင်းလဲမှုများကို `here <https://github.com/ros-controls/gz_ros2_control/pull/865/changes>`_ တွင်ကြည့်နိုင်ပြီး အောက်ပါအတိုင်း အကျဉ်းချုပ်ထားသည်-

  * ROS parameters

  .. code:: yaml

    # tricycle_controller မှ ပြောင်းရမည့် parameters
    traction_joint_name: traction_joint
    steering_joint_name: steering_joint
    wheel_radius: 0.3
    cmd_vel_timeout: 500

    # tricycle_steering_controller သို့
    traction_joints_names: ["traction_joint"]
    steering_joints_names: ["steering_joint"]
    traction_wheels_radius: 0.3
    reference_timeout: 0.5 # In seconds.
    reduce_wheel_speed_until_steering_reached: true # is default false

    # ဖယ်ရှားရမည့် parameters
    odom_only_twist: false
    publish_ackermann_command: true

  * ROS command topic ကို ``/tricycle_controller/cmd_vel`` မှ ``/tricycle_controller/reference`` သို့ ပြောင်းသည်။
  * Limiters: tricycle_controller တွင် command interfaces の limiters ရှိသော်လည်း tricycle_steering_controller တွင် reference velocity の limiters ရှိသည်။ resource_manager မှ command limits များ ထိန်းချုပ်နိုင်ရန် URDF ကို update လုပ်ပြီး လိုအပ်ပါက ``limits.angular.z`` နှင့် ``limits.linear.x`` ထည့်ပါ။

tricycle_controller
*****************************
အထက်ရှိ tricycle_steering_controller ကို ကြည့်ပါ။
