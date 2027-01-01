:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/cartesian_trajectory_controller/doc/userdoc.rst

.. _cartesian_trajectory_controller_userdoc:

cartesian_trajectory_controller
===============================

Serial manipulator 上 Cartesian motion ကို လုပ်ဆောင်ရန် controller။
၎င်းသည် end-effector poses များကို လက်ခံပြီး Cartesian space 内တွင် အကြား interpolation ပြုလုပ်ကာ inverse kinematics အသုံးပြု၍ ရလဒ်ကို ပုံမှန် joint trajectory အဖြစ် ပြောင်းလဲသည်။
ထို့နောက် joint trajectory ကို ဤ controller က ဆင်းသက်လာသော :ref:`joint_trajectory_controller
<joint_trajectory_controller_userdoc>` က execute လုပ်သည်။

joint trajectory controller နှင့် ကွာခြားချက်မှာ interpolation ဖြစ်ပေါ်ရာနေရာဖြစ်သည်။
joint trajectory controller သည် waypoints များအကြားကို *joint* space 内တွင် interpolate လုပ်သောကြောင့် tool center point သည် pose နှစ်ခုအကြား မျဉ်းဖြောင့်အတိုင်း မသွားဘဲ arm configuration အပေါ်မူတည်၍ မျဉ်းလမ်းမှ ကွေးထွက်နိုင်သည်။
ဤ controller သည် *Cartesian* space 内တွင် interpolate လုပ်ပြီး interpolated pose တစ်ခုစီအတွက် inverse kinematics ကို ဖြေရှင်းသောကြောင့် tool center point သည် command လုပ်ထားသော လမ်းကြောင်းပေါ်တွင် ရှိနေသည်။
၎င်းသည် industrial applications 内 linear motions နှင့် planner သို့မဟုတ် policy မှ ထုတ်လုပ်သော end-effector pose targets များကို လုပ်ဆောင်ရာတွင် သင့်တော်စေသည်။

controller သည် external kinematics plugin လိုအပ်သည်။
`kinematics_interface <https://github.com/ros-controls/kinematics_interface>`_ repository တွင် interface နှင့် default အသုံးပြုသော KDL based implementation ပါဝင်သည်။
plugin သည် joint names မသိသောကြောင့် ``kinematics.base`` မှ ``kinematics.tip`` အထိ chain အစဉ်အတိုင်း joint vectors ကို လက်ခံ/ပြန်ပို့ရမည်။
controller သည် ထိုအစဉ်နှင့် ``joints`` အစဉ်အကြား ပြောင်းလဲပေးသည်။

controller က trajectory ကို တည်ဆောက်ပုံ
--------------------------------------

အဝင် message တစ်ခုစီကို အဆင့်လေးဆင့်ဖြင့် joint trajectory အဖြစ် ပြောင်းလဲသည်-

1. လက်ရှိ end-effector pose ကို message 内ရှိ poses များ၏ ရှေ့တွင် ထည့်သွင်းသောကြောင့် motion ကို robot လက်ရှိရောက်နေရာမှ စတင်သည်။
2. ရလဒ် waypoints များကြား translation ကို cubic spline ဖြင့် interpolate လုပ်ပြီး orientation ကို consecutive quaternions များကြား spherical linear interpolation (SLERP) ဖြင့် လုပ်သည်။ quaternions 的 signs မည်သို့ဖြစ်စေ segment တိုင်းကို arc အတိုတည်းဖြင့် လှည့်သည်။
3. လမ်းကြောင်းကို ``resample_dt`` စက္ကန့်တိုင်း sample လုပ်ပြီး sample တိုင်းတွင် differential inverse kinematics ကို run၍ ဆက်စပ် joint positions ရယူသည်။
4. ရလဒ် joint trajectory ကို joint trajectory controller သို့ လွှဲပေးပြီး ၎င်းက real-time loop 内 execute လုပ်သည်။

ပြောင်းလဲမှုကို control loop 内မဟုတ်ဘဲ subscription callback 内 message တစ်ခုလျှင် တစ်ကြိမ် run သောကြောင့် real-time လမ်းကြောင်းသည် joint trajectory controller နှင့် မပြောင်းလဲပေ။

.. warning::
   Joint limits မစစ်ဆေးပါ၊ :ref:`cartesian_trajectory_controller_limitations` ကို ကြည့်ပါ။

.. note::
   ``kinematics.alpha`` ပိုမြင့်ပါက လမ်းကြောင်းနောက်ကျသည်။ ပိုနိမ့်ပါက singularities အနီးတွင် မတည်ငြိမ်မှုရှိသည်။

Timing
^^^^^^

အဝင် poses များတွင် ``time_from_start`` ပါပါက ပေးထားသော timing ကို အသုံးပြုပြီး ``max_cartesian_speed`` နှင့် ``max_angular_speed`` ကို မအသုံးပြုပါ။
poses များသည် planner သို့မဟုတ် မိမိ output rate ကို သိသော policy မှ လာသည့် ပုံမှန်ကိစ္စဖြစ်သည်။
times များသည် တိုးခိုင်ရမည်၊ မဟုတ်ပါက message ကို လျစ်လျူရှုမည်။
planner များက start state ပို့သည့်အတိုင်း ပထမ pose の ``time_from_start = 0`` ကို လက်ရှိ pose အဖြစ်ယူပြီး ကျော်မည်။

message 内တွင် timing မပါပါက controller သည် ``max_cartesian_speed`` နှင့် ``max_angular_speed`` မှ စတင်ဖန်တီးသည်။
segment တစ်ခုစီတွင် rest မှ rest သို့ သွားစဉ် limit နှစ်ခုလုံးအတွင်း ရှိရန်လိုအပ်သော အချိန်ကို ပေးပြီး တူညီသော poses များကို အချိန်ပြောင်းနိုင်ရန် အနည်းဆုံး ``resample_dt`` ဖြစ်သည်။
rest မှ target တစ်ခုတည်းသို့ ရောက်ရာတွင် ပြည့်စုံသော်လည်း arm သည် ရှေ့ဆက်ရွေ့နေပါက သို့မဟုတ် message 内တွင် poses များပါပါက limits ကျော်နိုင်သည်၊ :ref:`cartesian_trajectory_controller_limitations` ကို ကြည့်ပါ။

Choosing ``resample_dt``
^^^^^^^^^^^^^^^^^^^^^^^^

``resample_dt`` sets how finely the Cartesian path is sampled before the inverse kinematics runs.
Smaller values follow the commanded path more closely and cost more inverse kinematics steps per
message.
As a starting point, keep it below the spacing of the incoming poses, otherwise the controller
samples the path more coarsely than it was given and some of the commanded poses are passed over.

.. _cartesian_trajectory_controller_limitations:

သိထားရမည့် ကန့်သတ်ချက်များ
-----------------

* ``~/cartesian_reference`` topic တစ်ခုသာ လုပ်ဆောင်သည်။ Cartesian action interface မှာ အနာဂတ်အလုပ်ဖြစ်သည်။
* Joint limits မစစ်ဆေးသောကြောင့် controller manager က joint ကို ကန့်သတ်ထားလျှင် end effector သည် error မပေးဘဲ လမ်းကြောင်းမှ ထွက်သွားမည်။
* redundancy resolution၊ singularity detection သို့မဟုတ် inverse kinematics convergence check မရှိသောကြောင့် မရောက်နိုင်သော pose ကို မပယ်ချပါ။
* deferred start မထောက်ပံ့သေးသောကြောင့် အနာဂတ် ``header.stamp`` ကို ပယ်ချသည်၊ ကြည့်ပါ-
  `#2760 <https://github.com/ros-controls/ros2_controllers/issues/2760>`__.
* trajectory တည်ဆောက်မှုသည် လက်ရှိ control cycle の ကျန်ချိန်ထက် ပိုကြာပါက ယခင် trajectory မှ လွှဲပြောင်းမှုသည် လွဲချော်သွားသော cycles ကြောင့် နောက်ကျပြီး arm ကို ခဏရပ်ခြင်း သို့မဟုတ် နောက်ဆုတ်ခြင်း ဖြစ်စေနိုင်သည်။
* segment durations များ ကွာခြားသော waypoints အကြား cubic spline は translation နှင့် rotation နှစ်မျိုးလုံးတွင် overshoot ဖြစ်နိုင်ပြီး timing မပါသော message က ``max_cartesian_speed`` နှင့် ``max_angular_speed`` ကို ကျော်နိုင်သည်。

Cartesian Trajectory Controller အသုံးပြုနည်း
-----------------------------------------

controller သည် hardware မှ အနည်းဆုံး position feedback နှင့် ``kinematics.base`` မှ ``kinematics.tip`` အကြား chain ပါဝင်သော robot description ကို မျှော်မှန်းသည်။
``joints`` တွင် ထို chain の movable joints များကို မည်သည့်အစဉ်ဖြင့်မဆို အတိအကျ စာရင်းသွင်းရမည်။ ဂရစ်ပါးကဲ့သို့ chain အပြင် joint များအတွက် သီးခြား controller လိုသည်။
``joints`` က chain နှင့် မတိုက်ဆိုင်ပါက configuration မအောင်မြင်ပြီး error တွင် မျှော်မှန်းသော joints များကို စာရင်းပြသည်။

controller သည် joint trajectory controller မှ ဆင်းသက်လာသောကြောင့် ထို controller の parameters များနှင့် မိမိ၏ parameters များကိုလည်း လက်ခံသည်။
``joints``၊ ``command_interfaces`` နှင့် ``state_interfaces`` parameters များကို :ref:`၎င်း၏ documentation <joint_trajectory_controller_userdoc>` တွင် ဖော်ပြထားသည့်အတိုင်း အသုံးပြုသည်။

.. code-block:: yaml

   cartesian_motion:
     ros__parameters:
       joints:
         - joint_1
         - joint_2
         - joint_3
         - joint_4
         - joint_5
         - joint_6
       command_interfaces:
         - position
       state_interfaces:
         - position

       kinematics:
         plugin_name: kinematics_interface_kdl/KinematicsInterfaceKDL
         plugin_package: kinematics_interface
         base: base_link
         tip: tool0

       max_cartesian_speed: 0.1
       max_angular_speed: 0.5
       resample_dt: 0.01

.. note::
   ဤ controller က joint trajectory controller の joint-space command inputs ကို disable လုပ်သည်။
   ``~/joint_trajectory`` topic နှင့် ``~/follow_joint_trajectory`` action ကို ဖန်တီးမထားသောကြောင့် motion ကို command လုပ်ရန် အောက်တွင်ဖော်ပြသော Cartesian reference topic တစ်ခုတည်းသာ ရှိသည်။

Controller の interfaces ဖော်ပြချက်
--------------------------------------

References
^^^^^^^^^^

(controller ကို chainable controller အဖြစ် မဖွံ့ဖြိုးရသေးပါ)

States
^^^^^^

state interfaces များကို ``joints`` နှင့် ``state_interfaces`` parameters ဖြင့် အောက်ပါအတိုင်း သတ်မှတ်သည်-
``<joint>/<state_interface>``.
controller က motion စတင်ရာကို သတ်မှတ်ရန် joint positions ကို ဖတ်သောကြောင့် ၎င်းတို့အနက် ``position`` ပါရမည်။

Commands
^^^^^^^^

command interfaces များကို ``joints`` နှင့် ``command_interfaces`` parameters ဖြင့် အောက်ပါအတိုင်း သတ်မှတ်သည်- ``<joint>/<command_interface>``။
controller သည် joint trajectory ကို ထုတ်လုပ်သောကြောင့် ခွင့်ပြုသော ပေါင်းစပ်ပုံစံများသည် :ref:`joint trajectory controller <joint_trajectory_controller_userdoc>` နှင့် အတူတူဖြစ်သည်။

Subscriber
^^^^^^^^^^

<controller_name>/cartesian_reference [trajectory_msgs::msg::MultiDOFJointTrajectory]
  controller ကို command လုပ်ရန် topic။

point တစ်ခုစီတွင် transform တစ်ခုပါဝင်ပြီး ၎င်းသည် ``kinematics.base`` 内ဖော်ပြသော ``kinematics.tip`` の ပစ်မှတ် pose ဖြစ်သည်။
point တစ်ခုစီ၏ ပထမ transform နှင့် ``time_from_start`` ကိုသာ အသုံးပြုပြီး ``joint_names``၊ velocities နှင့် accelerations ကို လျစ်လျူရှုသည်။
message တစ်ခုတွင် pose တစ်ခု သို့မဟုတ် အစဉ်လိုက် poses များ ပါနိုင်သောကြောင့် target တစ်ခုတည်းနှင့် လမ်းကြောင်းရှည်ကို အတူတူပို့နိုင်သည်။
``header.frame_id`` က အလွတ်ဖြစ်ရမည် သို့မဟုတ် ``kinematics.base`` နှင့် တူညီရမည်၊ မဟုတ်ပါက message ကို လျစ်လျူရှုမည်။

trajectory ကို ရောက်ရှိချိန် state မှ တည်ဆောက်ပြီး ချက်ချင်းစတင်သည်။
zero သို့မဟုတ် past ``header.stamp`` ကို လျစ်လျူရှုသည်။
အနာဂတ် ``header.stamp`` ကို မထောက်ပံ့သေးဘဲ message ကို ပယ်ချသည်၊ ကြည့်ပါ-
`#2760 <https://github.com/ros-controls/ros2_controllers/issues/2760>`__.

Publishers
^^^^^^^^^^

<controller_name>/controller_state [control_msgs::msg::JointTrajectoryControllerState]
  controller manager の update rate ဖြင့် underlying joint trajectory controller の အတွင်းပိုင်း state ကို publish လုပ်သော topic။

Parameters
----------

ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library
<https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။
``src`` ဖိုင်တွဲရှိ parameter `definition file
<https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/cartesian_trajectory_controller/src/cartesian_trajectory_controller_parameters.yaml>`_
တွင် controller အသုံးပြုသော parameters အားလုံး၏ ဖော်ပြချက်များ ပါဝင်သည်။
ဤနေရာတွင် စာရင်းပြထားသည်များအပြင် :ref:`joint trajectory controller <joint_trajectory_controller_userdoc>` の parameters များလည်း အကျုံးဝင်သည်။

.. generate_parameter_library_details:: ../src/cartesian_trajectory_controller_parameters.yaml

ဤ controller အတွက် နမူနာ parameter file ကို `test folder
<https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/cartesian_trajectory_controller/test/cartesian_trajectory_controller_params.yaml>`_ တွင် ရှာတွေ့နိုင်သည်-

.. literalinclude:: ../test/cartesian_trajectory_controller_params.yaml
   :language: yaml
