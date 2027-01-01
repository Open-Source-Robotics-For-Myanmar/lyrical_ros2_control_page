:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/joint_trajectory_controller/doc/trajectory.rst

.. _joint_trajectory_controller_trajectory_representation:

Trajectory Representation
---------------------------------

Trajectories များကို အတွင်းပိုင်းတွင် ``trajectory_msgs/msg/JointTrajectory`` data structure ဖြင့် ဖော်ပြသည်။

လက်ရှိ interpolation methods နှစ်မျိုး ဖြစ်သော ``none`` နှင့် ``spline`` ကို အကောင်အထည်ဖော်ထားသည်။
default အားဖြင့် spline interpolator ပေးပြီး အခြား representations များလည်း ထောက်ပံ့နိုင်သည်။

.. warning::
  controller の command interfaces setup နှင့် PID configuration လိုအပ်သော trajectory အတွက် inputs မှန်များပေးရန် အသုံးပြုသူက သေချာရမည်။ sanity check မရှိသောကြောင့် sampled trajectory 内 fields ပျောက်ပါက segmentation faults ဖြစ်နိုင်သည်။

Interpolation Method ``none``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ပထမ trajectory data point の အချိန်မရောက်မချင်း initial point ကို ပြန်ပေးသည်။ ထို့နောက် ပေးထားသော နောက် datapoint ကို ယူသည်။

.. warning::
  Derivatives မှ trajectory ကို deduce (integrate) မလုပ်သလို derivatives ကိုလည်း မတွက်ပါ။
  သို့ဖြစ်၍ လိုအပ်သလို position နှင့် ၎င်း၏ derivatives များပေးရမည်။

Interpolation Method ``spline``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

spline interpolator သည် waypoint specification အပေါ်မူတည်၍ အောက်ပါ interpolation strategies အသုံးပြုသည်-

* Linear:

  * position တစ်ခုသာ သတ်မှတ်ပါက အသုံးပြု
  * position နှင့် velocity ပြန်ပေး
  * position level continuity အာမခံ
  * waypoints 内 discontinuous velocities ဖြစ်စေသောကြောင့် မသုံးစေလို

* Cubic:

  * position နှင့် velocity သတ်မှတ်ပါက အသုံးပြု
  * position, velocity, acceleration ပြန်ပေး
  * velocity level continuity အာမခံ

* Quintic:

  * position, velocity, acceleration သတ်မှတ်ပါက အသုံးပြု
  * position, velocity, acceleration ပြန်ပေး
  * acceleration level continuity အာမခံ

.. note::
  အထက်ရှိ linear case ကို မသုံးစေလိုပါ။ positions-only waypoints များကြောင့် discontinuous velocities ဖြစ်သည်။ ``positions_upsampling`` enable လုပ်ပါက positions-only inputs အတွက် ကွာဟမှုကို ရှောင်နိုင်သည်- controller က global cubic spline の knot velocities ကို ကြိုဖြေရှင်း (``fill_cubic_spline_velocities``) ပြီး trajectory 内ရေးသွင်းသောကြောင့် cubic strategy အသုံးပြုမည်။ sampled motion သည် နောက်ဆုံး command state မှစ၍ acceleration continuity ရှိမည်။ :ref:`Ingesting positions-only action chunks <joint_trajectory_controller_userdoc>` ကို ကြည့်ပါ။

``allow_integration_in_goal_trajectories=true`` ဖြစ်ပါက velocity fields သာ၊ velocity+acceleration သာ သို့မဟုတ် acceleration fields သာပါသော trajectories များကို လက်ခံနိုင်သည်။ Position (နှင့် velocity) ကို velocity (သို့မဟုတ် acceleration) မှ Heun's method ဖြင့် integrate လုပ်သည်။

``effort`` command interface claim လုပ်သော controllers များအတွက် effort trajectories ကို ခွင့်ပြုပြီး position feedback に ထပ်ဖြည့်သော feed-forward effort အဖြစ် သတ်မှတ်သည်။ Effort ကို position, velocity, acceleration များနှင့် သီးခြား စီမံသည်။ ``spline`` interpolation method ရွေးထားပါက effort အတွက် linear interpolation အသုံးပြုသည်။

မြင်ယောင်ပြဥပမာများ
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Interpolation methods များနှင့် ၎င်းတို့၏ inputs အကြားကွာခြားချက်ကို မြင်ယောင်ရန် 0.5s grid ဖြင့်သတ်မှတ် trajectory များကို 10ms rate ဖြင့် sample လုပ်ထားသည်။

* Sampled trajectory with linear spline if position is given only:

.. image:: spline_position.png
  :alt: Sampled trajectory with splines if position is given only

* Sampled trajectory with the same positions-only points, with ``positions_upsampling`` disabled and enabled:

.. note::
  Linear strategy သည် acceleration မပေးသောကြောင့် enabled series ကိုသာ bottom plot 内ရေးသည်။ နောက်ဆုံး command state ကို ``t=0`` waypoint အဖြစ် solve 内ပေါင်းထည့်ပြီး motion は acceleration step မပါဘဲ initial point မှ ထွက်သွားသည်။

.. image:: spline_position_upsampling.png
  :alt: Sampled trajectory with positions-only points, with and without positions_upsampling

* Sampled trajectory with cubic splines if velocity is given only (no deduction for interpolation method ``none``):

.. image:: spline_velocity.png
  :alt: Sampled trajectory with splines if velocity is given only

* Sampled trajectory if position and velocity is given:

.. note::
  Integration method အတူတူ အသုံးပြုပါက (``Trajectory`` class သည် Heun's method) ``spline`` method は velocity-only input case နှင့် တူညီသော ရလဒ်ပေးသည်။

.. image:: spline_position_velocity.png
  :alt: Sampled trajectory if position and velocity is given

* Sampled trajectory with quintic splines if acceleration is given only (no deduction for interpolation method ``none``):

.. image:: spline_acceleration.png
  :alt: Sampled trajectory with splines if acceleration is given only

* Sampled trajectory if position, velocity, and acceleration points are given:

.. note::
  Integration method အတူတူ အသုံးပြုပါက (``Trajectory`` class သည် Heun's method) ``spline`` method は acceleration-only input case နှင့် တူညီသော ရလဒ်ပေးသည်။

.. image:: spline_position_velocity_acceleration.png
  :alt: Sampled trajectory with splines if position, velocity, and acceleration is given

* Sampled trajectory if the same position, velocity, and acceleration points as above are given, but with a nonzero initial point:

.. image:: spline_position_velocity_acceleration_initialpoint.png
  :alt: Sampled trajectory with splines if position, velocity, and acceleration is given with nonzero initial point

* Sampled trajectory if the same position, velocity, and acceleration points as above are given but with the first point starting at ``t=0``:

.. note::
  ပထမ point ကို ``t=0`` မှစပါက initial point မှ trajectory သို့ interpolation မရှိပါ။

.. image:: spline_position_velocity_acceleration_initialpoint_notime.png
  :alt: Sampled trajectory with splines if position, velocity, and acceleration is given with nonzero initial point and first point starting at ``t=0``

* Sampled trajectory with splines if inconsistent position, velocity, and acceleration points are given:

.. note::
  Interpolation method ``none`` only gives the next input points, while the ``spline`` interpolation method shows high overshoot to match the given trajectory points.

.. image:: spline_wrong_points.png
  :alt: Sampled trajectory with splines if inconsistent position, velocity, and acceleration is given

.. _joint_trajectory_controller_trajectory_replacement:

Trajectory Replacement
---------------------------------
*Parts of this documentation were originally published in the ROS 1 wiki under the* `CC BY 3.0 license <https://creativecommons.org/licenses/by/3.0/>`_. [#f1]_

Joint trajectory messages များတွင် header timestamp ဖြင့် trajectory အသစ် စတင်လုပ်ဆောင်ရမည့်အချိန်ကို သတ်မှတ်နိုင်ပြီး default zero time သည် "ယခုစတင်" ဟု ဆိုလိုသည်။

.. note::
  ဤ behavior ကို ROS 2 内 ``allow_trajectory_replacement`` parameter (default ``true``) ဖြင့် အကောင်အထည်ဖော်သည်။
  Enable ဖြစ်ပါက trajectory အသစ်သည် discard မခံဘဲ အောက်တွင်ဖော်ပြထားသည့်အတိုင်း active trajectory 内 splice လုပ်မည်။ ``speed_scaling`` သည် trajectory の speed ကို ဆက်စဉ်းစားပြီး header timestamp က handoff ဖြစ်မည့်အချိန်ကို သတ်မှတ်သည်။ scaling factor မည်သို့ရှိစေကာမူ wall-clock instant အဖြစ် လေးစားသည်။ Handoff anchor ကို active trajectory မှ ထို instant တွင် sample လုပ်သောကြောင့် transition は velocity-continuous ဖြစ်ပြီး position jumps မရှိ။

.. warning::
  ROS 1 မှ ကွာခြားမှုတစ်ခု ရှိနေသေးသည်- ROS 2 သည် monolithic trajectory တစ်ခုသာ အသုံးပြုသောကြောင့် partial goal 内မပါသော joints များကို trajectory အသစ်၏ time grid 上 re-sample လုပ်သည်။ sparse new waypoints များရှိပါက re-interpolation は မပါသော joint の မူလလမ်းကြောင်းမှ အနည်းငယ် ကွာနိုင်သည်။

trajectory command အသစ်ရောက်လာခြင်းသည် လက်ရှိ executeနေသော trajectory ကို အပြည့်အဝဖျက်ပြီး အသစ်ဖြင့် အစားထိုးသည် မဟုတ်ပါ။
controller သည် နှစ်ခုစလုံး၏ အသုံးဝင်သော အစိတ်အပိုင်းများကိုယူပြီး သင့်တင့်စွာ ပေါင်းစပ်ကာ ပိုမိုထိရောက်သော replacement strategy ဖြစ်စေသည်။

trajectory replacement အတွက် controller လုပ်ဆောင်သော အဆင့်များမှာ-

  + Get useful parts of the new trajectory: Preserve all waypoints whose time to be reached is in the future, and discard those with times in the past.
    အသုံးဝင်သော အစိတ်အပိုင်းမရှိပါက (waypoints အားလုံးအတိတ်内) trajectory အသစ်ကို ပယ်ချပြီး လက်ရှိ trajectory ကို ပြင်မဲ့ ဆက် execute လုပ်သည်။

  + Get useful parts of the current trajectory: Preserve the current trajectory up to the start time of the new trajectory, discard the later parts.

  + Combine the useful parts of the current and new trajectories.

အောက်ပါဥပမာများတွင် ဤ behavior ကို အသေးစိတ် ရှင်းပြသည်။

ပထမဥပမာသည် hold position mode 内ရှိ joint ကို ပြသည် (အောက်ပုံ内 *pos hold* ဟုညွှန်ထားသော flat grey line)။
အနာဂတ် (*traj start*) start time နှင့် waypoints သုံးခုပါသော trajectory အသစ် (အနီ) ကို လက်ရှိအချိန်တွင် ရောက်လာသည်။
waypoints ရောက်ရမည့်အချိန် (``trajectory_msgs/JointTrajectoryPoint`` の ``time_from_start`` member)သည် trajectory start time နှင့်နှိုင်းစဉ်ဖြစ်သည်။

controller သည် လက်ရှိ hold trajectory ကို *traj start* အချိန်တွင် splice လုပ်ပြီး waypoints သုံးခုကို ပေါင်းထည့်သည်။
ယခုနှင့် *traj start* ကြားတွင် trajectory အသစ် မစတင်သေးသောကြောင့် ယခင် position hold ကို ဆက်ထားသည်။
နောက်ဆုံး waypoint ရောက်ပြီးနောက် trajectory အသစ် command မရမချင်း position ကို hold လုပ်သည်။

.. image:: new_trajectory.png
  :alt: Receiving a new trajectory.

|

controller သည် လက်ရှိနှင့် trajectory အသစ်အကြား transition ကို smooth ဖြစ်စေသည်။ ပထမ waypoint သို့ ရောက်ရန်အချိန်ရှည်ပါက transition ပိုနှေးသည်။

နောက်ဥပမာများတွင် start time မတူညီသော trajectory တစ်ခုတည်းကို controller သို့ ပို့ခြင်း၏အကျိုးသက်ရောက်မှုကို ရှင်းပြသည်။
အစောပိုင်းဥပမာ trajectory (အနီ) executeနေသော controller သည် start time ကို သုည (ယခုစ), အနာဂတ် သို့မဟုတ် အတိတ်အဖြစ်သတ်ထားသော command အသစ် (အစိမ်း) လက်ခံသည်။

.. image:: trajectory_replacement_future.png
  :alt: Trajectory start time in the future.

|

.. image:: trajectory_replacement_now.png
  :alt: Zero trajectory start time (start now).

|

Of special interest is the last example, where the new trajectory start time and first waypoint are in the past (before now).
In this case, the first waypoint is discarded and only the second one is realized.

.. image:: trajectory_replacement_past.png
  :alt: Trajectory start time in the past.

|

Internally, the controller assembles the merged trajectory from four regions, shown in the diagram below.
*Prefix* waypoints are the old trajectory between the current playback position (*cursor*) and the handoff.
The *bridge* point is sampled from the old trajectory at the handoff instant, providing velocity continuity into the new trajectory.
*New points* are the waypoints from the incoming message.

If the new trajectory is a partial goal (not all joints are commanded), the controller must reconcile the shared timeline.
The *suffix* carries old waypoints that fall after the new trajectory ends and only exists for partial-joint goals:
commanded joints are held at their final new value with zero velocity, while omitted joints keep their original waypoints so they can finish uninterrupted.

.. image:: trajectory_blending.png
  :alt: Structure of the merged trajectory message showing prefix, bridge, new points, and suffix regions.

.. [#f1] Adolfo Rodriguez: `Understanding trajectory replacement <http://wiki.ros.org/joint_trajectory_controller/UnderstandingTrajectoryReplacement>`_
