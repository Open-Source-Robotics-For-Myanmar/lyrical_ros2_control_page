:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/doc/release_notes.rst

Release Notes: Kilted Kaiju to Lyrical Luth
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

ဤစာရင်းသည် Kilted Kaiju (ယခင်) နှင့် Lyrical Luth (လက်ရှိ) releases အကြား အရေးကြီးပြောင်းလဲမှုများကို အကျဉ်းချုပ်ထားသည်။

battery_state_broadcaster
*************************
* 🚀 battery_state_broadcaster ကို ထည့်သွင်းခဲ့သည် 🎉 (`#1888 <https://github.com/ros-controls/ros2_controllers/pull/1888>`_)။
* broadcaster deactivate/reactivate ပြီးနောက် ``~/battery_state`` 内ရှိ ``capacity`` နှင့် ``design_capacity`` ကို ``0.0`` သို့ reset ဖြစ်စေသော ပြဿနာကို ပြုပြင်ခဲ့သည်။

state_interfaces_broadcaster
*********************************
* 🚀 state_interfaces_broadcaster ကို ထည့်သွင်းခဲ့သည် 🎉 (`#2006 <https://github.com/ros-controls/ros2_controllers/pull/2006>`_)။

cartesian_trajectory_controller
*******************************
* 🚀 cartesian_trajectory_controller ကို ထည့်သွင်းခဲ့သည် 🎉။ ၎င်းသည် Cartesian interpolation နှင့် differential inverse kinematics အသုံးပြု၍ end-effector pose trajectories ကို follow လုပ်ရန် joint_trajectory_controller ကို တိုးချဲ့သည် (`#2664 <https://github.com/ros-controls/ros2_controllers/pull/2664>`_)။

force_torque_sensor_broadcaster
*******************************
* Wrench messages များကို ပေးထားသော target frames စာရင်းသို့ ပြောင်းလဲခြင်းကို ထောက်ပံ့ခဲ့သည်။ application များက သူတို့၏ လိုလားသော coordinate frames 内 force/torque data လိုအပ်ပါက အသုံးဝင်သည်။ (`#2021 <https://github.com/ros-controls/ros2_controllers/pull/2021/files>`__)။

diff_drive_controller
*****************************
* ``tf_frame_prefix_enable`` parameter ကို deprecated လုပ်ထားပြီး အနာဂတ် release တွင် ဖယ်ရှားမည် (`#1997 <https://github.com/ros-controls/ros2_controllers/pull/1997>`_)။
* ``tf_frame_prefix`` 内ရှိ tilde ("~") character ကို node namespace ဖြင့် အစားထိုးသည် (`#1997 <https://github.com/ros-controls/ros2_controllers/pull/1997>`_)။
* runtime 内အသုံးပြုရန် set odometry service ကို ထည့်သွင်းခဲ့သည် (`#2096 <https://github.com/ros-controls/ros2_controllers/pull/2096>`_)။
* deprecated parameter ``publish_rate`` နှင့် ဆက်စပ် rate-limiting logic ကို ဖယ်ရှားခဲ့သည် (`#2259 <https://github.com/ros-controls/ros2_controllers/pull/2259>`_)။
* deactivation 時 wheel commands ကို ``0.0`` သတ်မှတ်ရန် command interfaces အသုံးမရှိသည်အထိ ထပ်ကြိုးစားသည် (`#2468 <https://github.com/ros-controls/ros2_controllers/pull/2468>`_)။

mecanum_drive_controller
*****************************
* ``tf_frame_prefix_enable`` ကို deprecated လုပ်ထားပြီး အနာဂတ် release တွင် ဖယ်ရှားမည် (`#2063 <https://github.com/ros-controls/ros2_controllers/pull/2063>`_)။
* ``tf_frame_prefix`` 内ရှိ tilde ("~") character ကို node namespace ဖြင့် အစားထိုးသည် (`#2063 <https://github.com/ros-controls/ros2_controllers/pull/2063>`_)။
* runtime 内အသုံးပြုရန် set odometry service ကို ထည့်သွင်းခဲ့သည် (`#2110 <https://github.com/ros-controls/ros2_controllers/pull/2110>`_)။
* deactivation 時 wheel commands ကို ``0.0`` သတ်မှတ်ရန် ထပ်ကြိုးစားပြီး wheel တစ်လုံး write မအောင်မြင်လျှင်လည်း ကျန် wheel များကို မကျော်တော့ပါ (`#2468 <https://github.com/ros-controls/ros2_controllers/pull/2468>`_)။

joint_state_broadcaster
************************
* parameters အားလုံးကို read-only လုပ်ထားသည် (`#2064 <https://github.com/ros-controls/ros2_controllers/pull/2064>`_)။
* dynamic joint states publish ကို enable/disable လုပ်ရန် ``publish_dynamic_joint_states`` ကို ထည့်သွင်းခဲ့သည် (`#2064 <https://github.com/ros-controls/ros2_controllers/pull/2064>`_)။
* ``dynamic_joint_states`` publish အတွက် double မဟုတ်သော data types ပါသော interfaces များကို ဖယ်ရှားခဲ့သည် (`#2115 <https://github.com/ros-controls/ros2_controllers/pull/2115>`_)။
* ``dynamic_joint_states`` ကို မ publishတော့သည့်အပြင် ``publish_dynamic_joint_states`` parameter ကို ဖယ်ရှားခဲ့သည် (`#2187 <https://github.com/ros-controls/ros2_controllers/pull/2187>`_)။

omni_wheel_drive_controller
*****************************
* ``tf_frame_prefix_enable`` ကို deprecated လုပ်ထားပြီး အနာဂတ် release တွင် ဖယ်ရှားမည် (`#2073 <https://github.com/ros-controls/ros2_controllers/pull/2073>`_)။
* ``tf_frame_prefix`` 内ရှိ tilde ("~") ကို node namespace ဖြင့် အစားထိုးသည် (`#2073 <https://github.com/ros-controls/ros2_controllers/pull/2073>`_)။
* runtime 内အသုံးပြုရန် set odometry service ကို ထည့်သွင်းခဲ့သည် (`#2148 <https://github.com/ros-controls/ros2_controllers/pull/2148>`_)။
* wheel command interface တစ်ခု write မအောင်မြင်ပါက မှန်ကန်စွာ log လုပ်သည် (`#2468 <https://github.com/ros-controls/ros2_controllers/pull/2468>`_)။

joint_trajectory_controller
***************************
* ``constraints.goal_time`` の default ကို ``0.0`` မှ ``10.0`` စက္ကန့်သို့ ပြောင်းပြီး အနုတ် values က အဆုံးမရှိစောင့်၊ ``0.0`` က grace period ကို disable လုပ်သည်။ ``action_execution_timeout`` parameter ကို ဖယ်ရှားခဲ့သည်။ migration guide ကို ကြည့်ပါ (`#2592 <https://github.com/ros-controls/ros2_controllers/pull/2592>`_)။
* ``set_last_command_interface_value_as_state_on_activation`` အသုံးပြုပါက state နှင့် command ကို interface type တစ်မျိုးတည်း (ဥပမာ velocity) ထားရန် မလိုတော့ပါ။ parameter သတ်ထားပါက JTC state နှင့် command ကို ရရှိနိုင်သော command interface value ဖြင့် initialize လုပ်ပြီး မရပါက state interface မှ ဖတ်သော value သို့ fallback လုပ်သည်။ ဥပမာ position command နှင့် position+velocity state ကို အသုံးပြုနိုင်ပြီး ယခင်က (parameter သတ်ထားပါက) ခွင့်မပြုခဲ့ပါ။ (`#2294
  <https://github.com/ros-controls/ros2_controllers/pull/2294>`_)
* State interfaces 内 velocity/acceleration မပါဘဲ trajectory 内 ပါလျှင် point မတိုင်မီ velocities နှင့် accelerations များကို ``0`` ဖြည့်ပါ။ ထိုသို့လုပ်ပါက ပထမ waypoint မတိုင်မီ segment သည် trajectory の ကျန်အစိတ်အပိုင်းနှင့် အတူတူ interpolate လုပ်မည် (`#2043
  <https://github.com/ros-controls/ros2_controllers/pull/2043>`_)
* trajectory ကို cancel သို့မဟုတ် preempt လုပ်သည့်အခါ decelerate-to-stop လုပ်ဆောင်ချက်ကို ထည့်သွင်းခဲ့သည်။ position ကို ချက်ချင်း hold မလုပ်ဘဲ joint တစ်ခုစီ၏ ``max_deceleration_on_cancel`` ဖြင့် ရပ်သွားအောင် smoothly decelerate လုပ်နိုင်သည် (`#2163 <https://github.com/ros-controls/ros2_controllers/pull/2163>`_)။
* Fixed the final segment of every trajectory being cut short: the next-cycle lookahead sample advanced the shared segment search cursor to the end, so the following cycle jumped the reference to the last waypoint and succeeded the goal early. Independent of ``allow_trajectory_replacement``. (`#2419 <https://github.com/ros-controls/ros2_controllers/pull/2419>`_)
* ``allow_trajectory_replacement`` ဖြင့် ROS 1 trajectory-replacement behavior ကို ပြောင်းသွားခဲ့သည်။ အခြား trajectory executeနေစဉ် အသစ်ရောက်ပါက discard မလုပ်ဘဲ active trajectory 内 splice လုပ်သည်- ယခင်လမ်းကြောင်းကို new start time အထိ follow၊ handoff 内 velocity-continuous bridge သတ်မှတ်ပြီး partial goal 内မပါသော joints များသည် မိမိ motion မူလကို ဆက်ပြီးပြီးသည် (`#2419 <https://github.com/ros-controls/ros2_controllers/pull/2419>`_)။
* positions-only action chunks の optional upsampling ကို ``positions_upsampling.enable`` (default off) နောက်ထပ် ထည့်သွင်းခဲ့သည်။ enable ဖြစ်ပါက ``~/joint_trajectory`` 上 positions-only messages များကို knot velocities ဖြေရှင်း၍ smooth global C2 cubic spline အဖြစ် upsample လုပ်ပြီး timing မရှိပါက ``positions_upsampling.policy_frequency`` မှ synthesizes လုပ်သည် (`#2491 <https://github.com/ros-controls/ros2_controllers/pull/2491>`_)။
* Cancel 時 position command interface ရှိ controller များသည် hold နှင့် deceleration ramp ကို measured state အစား နောက်ဆုံး command state မှ စတင်ပြီး following error ကြောင့် command နောက်မရစ်တော့ပါ။ ``command_joints`` သည် ``joints`` の subset ဖြစ်ပါက deceleration ramp は right joint state ကို အသုံးပြုသည်။ measured position/velocity သည် non-finite ဖြစ်ပါက NaN first segment သို့မဟုတ် hold command မဖြစ်တော့ပါ။ Deceleration ramp は speed scaling ကို လျစ်လျူရှုသည် (`#2587 <https://github.com/ros-controls/ros2_controllers/pull/2587>`_)။
* ``compute_error_for_joint()`` 内 velocity tracking error ကို configured command interfaces မရွေးထားသော်လည်း ``velocity`` state interface ရှိသည့်အခါတိုင်း တွက်သည်။ ၎င်းကြောင့် velocity/effort command မပါသော setup များတွင် velocity path tolerances၊ goal tolerances (`constraints.stopped_velocity_tolerance` အပါအဝင်)၊ action feedback နှင့် ``~/controller_state`` error velocities များကို enforce/publish လုပ်သည်။ velocity feedback noisy/lagging ဖြစ်ပါက ``constraints.stopped_velocity_tolerance`` ကို ချိန်ညှိ သို့မဟုတ် disable လုပ်ရန် ``0.0`` သတ်မှတ်ရမည် (`#2849 <https://github.com/ros-controls/ros2_controllers/pull/2849>`_)။
* ``traj_time_ + update_period_`` 上 look-ahead sample သည် ထိန်းမပစ်ဘဲ separate segment iterators အသုံးပြုသည်။ ``before_last_point`` ကို နောက်ဆုံး waypoint မတိုင်မီ cycle တစ်ခုမဟုတ် ``traj_time_`` တွင် eval လုပ်ပြီး all interface configurations 内 final point reach ချိန်တွင် goal tolerance/goal success စတင်သည် (`#2849 <https://github.com/ros-controls/ros2_controllers/pull/2849>`_)။

pid_controller
**************
* controller activate 時 လက်ရှိ state ကို ပထမ setpoint အဖြစ်သတ်ရန် ``set_current_state_as_first_setpoint`` (default: true) ကို ထည့်သွင်းပြီး ကြီးမားသော initial errors နှင့် control output の sudden jumps ကို ကာကွယ်နိုင်သည် (`#2205 <https://github.com/ros-controls/ros2_controllers/pull/2205>`_)။
* controller deactivate 時 commands ကို ``0.0`` သို့ reset လုပ်ရန် ``reset_commands_at_deactivation`` (default: false) ကို ထည့်သွင်းခဲ့သည် (`#2602 <https://github.com/ros-controls/ros2_controllers/pull/2602>`_)။
* initialization ပြီးနောက် မပြောင်းနိုင်အောင် ``use_external_measured_states`` ကို read-only လုပ်ခဲ့သည် (`#2890 <https://github.com/ros-controls/ros2_controllers/issues/2890>`_)။

steering_controllers_library
*****************************
* အခြား controllers に အလားတူလုပ်ဆောင်ချက်ရှိသော ``tf_frame_prefix`` ကို ထည့်သွင်းခဲ့သည် (`#2080 <https://github.com/ros-controls/ros2_controllers/pull/2080>`_)။
* runtime 内အသုံးပြုရန် set odometry service ကို ထည့်သွင်းခဲ့သည် (`#2244 <https://github.com/ros-controls/ros2_controllers/pull/2244>`_)။
* steering controllers library 内 reference limiter ထည့်သွင်းခဲ့သည်။ ၎င်း၏ parameters နှင့် ``reference_timeout`` ကို runtime 内ပြောင်းနိုင်ပြီး ``position_feedback``၊ ``open_loop``၊ ``velocity_rolling_window_size``၊ ``base_frame_id``၊ ``odom_frame_id`` နှင့် covariance diagonals များသည် read-only ဖြစ်သည်။ limited reference ကို ``~/cmd_vel_out`` 上 publish လုပ်သည် (`#2413 <https://github.com/ros-controls/ros2_controllers/pull/2413>`_)။
* On deactivation, traction commands are set to ``0.0`` instead of ``NaN``, and steering commands keep their last value instead of being set to ``NaN``. (`#2468 <https://github.com/ros-controls/ros2_controllers/pull/2468>`_).
* valid reference မရှိပါက ``update()`` သည် traction command interfaces အသုံးမရှိသည်အထိ မတားဆီးတော့ဘဲ နောက် cycle 内ပြန်ကြိုးစားသည်။ joint တစ်ခု write မအောင်မြင်လျှင်လည်း ကျန် joints များကို မကျော်တော့ပါ (`#2468 <https://github.com/ros-controls/ros2_controllers/pull/2468>`_)။
* single-drive tricycle အတွက် kinematics ကို ထည့်သွင်းခဲ့သည် (`#1695 <https://github.com/ros-controls/ros2_controllers/pull/1695>`_)။

magnetometer_broadcaster
************************
``semantic_components::MagneticFieldSensor`` ဖြင့် သတ်မှတ်ထားသော state interfaces မှ ``sensor_msgs/msg/MagneticField`` ကို publish လုပ်ရန် package အသစ် (`#2214 <https://github.com/ros-controls/ros2_controllers/pull/2214>`_)။

tricycle_controller
*****************************
* tricycle_steering_controller အသစ်အတွက် deprecated လုပ်ထားသည် (`#1695 <https://github.com/ros-controls/ros2_controllers/pull/1695>`_)။
* deactivation 時 steering command ကို ``0.0`` မသတ်ဘဲ နောက်ဆုံး value ကို ဆက်ထားသည် (`#2468 <https://github.com/ros-controls/ros2_controllers/pull/2468>`_)။

tricycle_steering_controller
*****************************
* tricycle_controller (single-drive tricycle) の drop-in replacement ကို ထည့်သွင်းခဲ့သည် (`#1695 <https://github.com/ros-controls/ros2_controllers/pull/1695>`_)။

position_controllers, velocity_controllers, effort_controllers
**************************************************************
* ``JointGroupPositionController``၊ ``JointGroupVelocityController`` နှင့် ``JointGroupEffortController`` ကို ဖယ်ရှားခဲ့သည် (`#1913 <https://github.com/ros-controls/ros2_controllers/pull/1913>`_, `#2016 <https://github.com/ros-controls/ros2_controllers/pull/2016>`_)။
