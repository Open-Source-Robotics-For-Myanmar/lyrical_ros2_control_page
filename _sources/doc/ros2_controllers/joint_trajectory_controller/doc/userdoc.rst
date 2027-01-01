:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/joint_trajectory_controller/doc/userdoc.rst

.. _joint_trajectory_controller_userdoc:

joint_trajectory_controller
===========================

joints အုပ်စု上 joint-space trajectories ကို လုပ်ဆောင်ရန် controller။
controller သည် points အကြား အချိန်အလိုက် interpolate လုပ်ပြီး points အကွာအဝေးကို မည်မျှမဆို ရှိနိုင်သည်။
point တစ်ခုတည်းသာပါသော trajectories များကိုပင် လက်ခံသည်။
trajectories များကို သတ်မှတ်အချိန်တိုင်း ရောက်ရှိရန် waypoints စုအဖြစ် သတ်မှတ်ပြီး hardware ဖြင့် လုပ်ဆောင်နိုင်သလောက် controller က execute ရန် ကြိုးစားသည်။
waypoints များတွင် positions ပါပြီး velocity/acceleration ကို ရွေးချယ် ထည့်နိုင်သည်။

*Parts of this documentation were originally published in the ROS 1 wiki under the* `CC BY 3.0 license <https://creativecommons.org/licenses/by/3.0/>`_. *Citations are given in the respective section, but were adapted for the ROS 2 implementation.* [#f1]_

Hardware interface types
-------------------------------

လက်ရှိတွင် hardware interface types ``position``၊ ``velocity``၊ ``acceleration`` နှင့် ``effort`` (`here <https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/hardware_interface/include/hardware_interface/types/hardware_interface_type_values.hpp>`_ 内သတ်မှတ်) ကို command interfaces အဖြစ် အောက်ပါပေါင်းစပ်ပုံစံများဖြင့် ထောက်ပံ့သည်-

* ``position``
* ``position``, ``velocity``
* ``position``, ``velocity``, ``acceleration``
* ``velocity``
* ``effort``
* ``position``, ``effort``

ဒါက joints များတွင် command interfaces တစ်မျိုး သို့မဟုတ် ပိုများ ရှိနိုင်ပြီး အောက်ပါ control laws များကို တစ်ပြိုင်နက် အသုံးပြုသည်-

* ``position`` command interfaces အတွက် desired positions ကို joints များသို့ တိုက်ရိုက် forward လုပ်သည်။
* ``acceleration`` command interfaces အတွက် desired accelerations ကို joints များသို့ တိုက်ရိုက် forward လုပ်သည်။
* ``velocity`` command interfaces အတွက် configure ထားပါက position+velocity trajectory following error ကို PID loop ဖြင့် ``velocity`` commands သို့ map လုပ်သည် (:ref:`parameters`)။
* (``position`` မပါသော) ``effort`` command interface အတွက် configure ထားပါက position+velocity trajectory following error ကို PID loop ဖြင့် ``effort`` commands သို့ map လုပ်သည် (:ref:`parameters`)။ ထို့အပြင် trajectory の effort ကို feedforward effort အဖြစ် PID output に ထည့်သည်။
* ``position, effort`` command interface အတွက် PID loop မသုံးပါ။ trajectory 内 effort ပါပါက ၎င်း၏ value ကို ``effort`` interface သို့ တိုက်ရိုက်ပို့ပြီး desired positions ကို ``position`` interface သို့ forward လုပ်သည်။ ဆက်သွယ်မှုထိန်းရန် အပိုအား လိုသော manipulation tasks အတွက် အသုံးဝင်သည်။

ဒါက အောက်ပါအတိုင်း ခွင့်ပြုသော command/state interface ပေါင်းစပ်ပုံစံများ ဖြစ်စေသည်-

* ``position`` command interface ရှိပါက state interfaces 上 ကန့်သတ်ချက်မရှိ။
* ``velocity`` command interface ရှိပါက-

  * ``velocity`` တစ်မျိုးတည်းသာပါက state interfaces 内 ``position, velocity`` ပါရမည်။

* ``effort`` သို့မဟုတ် ``position, effort`` command interface ရှိပါက state interfaces 内 ``position, velocity`` ပါရမည်။

* ``acceleration`` command interface ရှိပါက state interfaces 内 ``position, velocity`` ပါရမည်။

Further restrictions of state interfaces exist:

* ``velocity`` state interface cannot be used if ``position`` interface  is missing.
* ``acceleration`` state interface cannot be used if ``position`` and ``velocity`` interfaces are not present.

နမူနာ controller configurations များကို :ref:`below <ROS 2 interface>` တွင် ရှာနိုင်သည်။

Other features
--------------

* Realtime-safe implementation
* Wrapping (continuous) joints များကို မှန်ကန်စွာ စီမံ
* system clock ပြောင်းလဲမှုနှင့် ခံနိုင်- discontinuous system clock ပြောင်းလဲမှုများက queue 内ရှိ trajectory segments の execution 内 discontinuities မဖြစ်စေပါ။
* cancel 時 ရွေးချယ်နိုင်သော smooth deceleration- position ကို abrupt hold မလုပ်ဘဲ configure လုပ်နိုင်သော joint တစ်ခုစီ deceleration limits ဖြင့် joints များကို stop သို့ decelerate လုပ်နိုင်သည်။ :ref:`joint_trajectory_controller_decelerate_on_cancel` ကို ကြည့်ပါ။


Joint Trajectory Controller(s) အသုံးပြုခြင်း
------------------------------------

controller သည် hardware မှ အနည်းဆုံး position feedback မျှော်မှန်းသည်။
Joint velocities နှင့် accelerations များသည် မဖြစ်မနေမဟုတ်ပါ။
လက်ရှိ controller သည် acceleration မှ velocity နှင့် velocity မှ position ကို internal integrate မလုပ်ပါ။
hardware သည် acceleration သို့မဟုတ် velocity states သာပေးပါက controller အသုံးပြုရန် hardware-interface implementation 内 velocity နှင့် position integrate လုပ်ရမည်။

Joint Trajectory controller の generic version ကို ဤ package 内အကောင်အထည်ဖော်ထားသည်။
အသုံးပြုရန် yaml file နမူနာ-

   .. code-block:: yaml

      controller_manager:
        ros__parameters:
          joint_trajectory_controller:
            type: "joint_trajectory_controller/JointTrajectoryController"

      joint_trajectory_controller:
        ros__parameters:
          joints:
            - joint1
            - joint2
            - joint3
            - joint4
            - joint5
            - joint6

          command_interfaces:
            - position

          state_interfaces:
            - position
            - velocity

          action_monitor_rate: 20.0

          allow_partial_joints_goal: false
          interpolate_from_desired_state: true
          constraints:
            stopped_velocity_tolerance: 0.01
            goal_time: 10.0
            joint1:
              trajectory: 0.05
              goal: 0.03


Ingesting positions-only action chunks
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Action policies (ဥပမာ diffusion policy, ACT) က *action chunks* — velocities မရှိ၊ timing မပါတတ်သော positions-only waypoints ပါသည့် အတို trajectory များကို ထုတ်သည်။ positions-only ဖြင့် ပေးပါက controller က linear (C0) interpolate လုပ်ပြီး waypoint တိုင်းတွင် discontinuous velocities ဖြစ်စေသည် (ပုံနှိုင်းယှဉ်အတွက် :ref:`trajectory representation <joint_trajectory_controller_trajectory_representation>` ကို ကြည့်ပါ)။

``positions_upsampling.enable`` solves the knot velocities of a global cubic spline for incoming
``~/joint_trajectory`` 上 positions-only messages များကို C0 မှ C2 သို့ အဆင့်မြှင့်သည်။ controller の နောက်ဆုံး command state ကို ``time_from_start = 0`` တွင် extra waypoint အဖြစ် ရှေ့တွင်ထည့်ပြီး ပထမ waypoint သို့ segment ကို solve 内ပါဝင်စေသည်။ Mid-motion chunk ရောက်လာပါက stop မလုပ်ဘဲ ဆက်လုပ်သည်။ spline は အမြဲ rest သို့ဆုံးသည်။ Velocities ရှိပြီးသား messages မပြောင်းဘဲ pass လုပ်သည်။ Feature は default off ဖြစ်ပြီး ``interpolation_method=none`` ဖြစ်ပါက အကျိုးမရှိ။

Message တွင် zero ``header.stamp`` နှင့် ပထမ waypoint の ``time_from_start > 0`` ဖြစ်ပါကသာ extra waypoint ကို ရှေ့တွင်ထည့်သည်။ မဟုတ်ပါက rest start (``v0 = 0``) သို့ fallback လုပ်ပြီး chunk は standstill မှ ပထမ waypoint သို့ accelerate လုပ်သည်။ Activation ပြီးနောက် ပထမ chunk အတွက် controller မ command မီလည်း fallback အတူတူ သက်ရောက်သည်။

``positions_upsampling.policy_frequency`` (double, Hz) synthesizes
``time_from_start = (i + 1) / policy_frequency`` for chunks that arrive without timing, placing the
first waypoint one policy step ahead. ``0`` means the chunks must carry their own
strictly-increasing ``time_from_start``.

   .. code-block:: yaml

      arm_controller:
        ros__parameters:
          joints:
            - joint1
            - joint2
          command_interfaces:
            - position
          state_interfaces:
            - position
          positions_upsampling:
            enable: true
            policy_frequency: 30.0

   .. note::
      Topic interface (``~/joint_trajectory``) ကိုသာ upsample လုပ်သည်။ ``FollowJointTrajectory`` action goals များသည် ဤလမ်းကို ကျော်ပြီး upsample မလုပ်ပါ။


Preemption policy [#f1]_
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

တစ်ချိန်တွင် action goal တစ်ခုသာ active ဖြစ်နိုင်သည်၊ topic interface အသုံးပြုပါက ဘာမှမရှိနိုင်ပါ။ Path နှင့် goal tolerances များကို active goal の trajectory segments အတွက်သာ စစ်သည်။

active action goal ကို action interface မှ အခြား command ဖြင့် preempt လုပ်ပါက goal ကို abort လုပ်ပြီး client ကို အသိပေးသည်။ trajectory ကို သတ်မှတ်နည်းဖြင့် အစားထိုးသည်၊ :ref:`trajectory replacement <joint_trajectory_controller_trajectory_replacement>` ကို ကြည့်ပါ။

topic interface (action interface မဟုတ်) မှ အလွတ် trajectory message ပို့ပါက လက်ရှိ action goal ကို override လုပ်ပြီး action ကို abort မလုပ်ပါ။

.. _ROS 2 interface:

Description of controller's interfaces
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

References
,,,,,,,,,,,,,,,,,,

(controller ကို chainable controller အဖြစ် မဖွံ့ဖြိုးရသေးပါ)

States
,,,,,,,,,,,,,,,,,,

state interfaces များကို ``joints`` နှင့် ``state_interfaces`` parameters ဖြင့် အောက်ပါအတိုင်း သတ်မှတ်သည်- ``<joint>/<state_interface>``။

Legal combinations of state interfaces are given in section `Hardware Interface Types`_.

Commands
,,,,,,,,,

controller သို့ trajectories ပို့ရန် နည်းလမ်းနှစ်မျိုးရှိသည်-

* via action, see :ref:`actions <Actions>`
* via topic, see :ref:`subscriber <Subscriber>`

နှစ်မျိုးစလုံးသည် trajectory သတ်မှတ်ရန် ``trajectory_msgs/msg/JointTrajectory`` message အသုံးပြုပြီး ``allow_partial_joints_goal=True`` မသတ်ထားပါက subset တစ်ခုသာမဟုတ် controller joints အားလုံး၏ values များကို သတ်မှတ်ရမည်။ message format အသေးစိတ်အတွက် :ref:`trajectory representation <joint_trajectory_controller_trajectory_representation>` ကို ကြည့်ပါ။

.. _Actions:

Actions  [#f1]_
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

<controller_name>/follow_joint_trajectory [control_msgs::action::FollowJointTrajectory]
  controller ကို command လုပ်ရန် action server

trajectories ပို့ရန် အဓိကနည်းမှာ action interface ဖြစ်ပြီး execution monitoring လိုချင်ပါက ဦးစားပေးသင့်သည်။

Action goals allow to specify not only the trajectory to execute, but also (optionally) path and goal tolerances. For details, see the `JointTolerance message <https://github.com/ros-controls/control_msgs/blob/master/control_msgs/msg/JointTolerance.msg>`_:

.. code-block:: markdown

  The tolerances specify the amount the position, velocity, and
  accelerations can vary from the setpoints.  For example, in the case
  of trajectory control, when the actual position varies beyond
  (desired position + position tolerance), the trajectory goal may
  abort.

  There are two special values for tolerances:
    * 0 - The tolerance is unspecified and will remain at whatever the default is
    * -1 - The tolerance is "erased".  If there was a default, the joint will be
          allowed to move without restriction.

When no tolerances are specified, the defaults given in the parameter interface are used (see :ref:`parameters`).
Velocity path and goal tolerances (including ``constraints.stopped_velocity_tolerance``) are enforced whenever a ``velocity`` state interface is present, regardless of the configured command interfaces.
If tolerances are violated during trajectory execution, the action goal is aborted, the client is notified, and the current position is held.

The action server returns success to the client and continues with the last commanded point after the target is reached within the specified tolerances.

.. _Subscriber:

Subscriber [#f1]_
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

<controller_name>/joint_trajectory [trajectory_msgs::msg::JointTrajectory]
  controller ကို command လုပ်ရန် topic

topic interface သည် fire-and-forget အခြားနည်းဖြစ်သည်။ execution monitoring မစိုးရပါက ဤ interface ကို အသုံးပြုပါ။
ဤကိစ္စတွင် goal tolerance specification ကို အသုံးမပြုပါ၊ tolerance violate ဖြစ်လျှင် sender ကို အသိမပေးနိုင်သောကြောင့်ဖြစ်သည်။ state tolerances violate ဖြစ်ပါက trajectory ကို abort လုပ်ပြီး လက်ရှိ position ကို hold လုပ်သည်။
``~/query_state`` service နှင့် ``~/controller_state`` topic ဖြင့် အချို့ monitoring ရနိုင်သော်လည်း action interface နဲ့နှိုင်းလျှင် အသုံးပြုရန် ပိုခက်ခဲသည်။


Publishers
,,,,,,,,,,,

<controller_name>/controller_state [control_msgs::msg::JointTrajectoryControllerState]
  controller manager の update-rate ဖြင့် အတွင်းပိုင်း states များကို publish လုပ်သော topic


Services
,,,,,,,,,,,

<controller_name>/query_state [control_msgs::srv::QueryTrajectoryState]
  အနာဂတ်အချိန်မည်သည့်အချိန်မဆို controller state ကို စုံစမ်းသည်


Further information
--------------------------------------------------------------

.. toctree::
   :titlesonly:

   Trajectory Representation <trajectory.rst>
   Decelerate on cancel <decelerate_on_cancel.rst>
   Speed scaling <speed_scaling.rst>
   joint_trajectory_controller Parameters <parameters.rst>
   rqt_joint_trajectory_controller <../../rqt_joint_trajectory_controller/doc/userdoc.rst>


.. rubric:: Footnote

.. [#f1] Adolfo Rodriguez: `joint_trajectory_controller <http://wiki.ros.org/joint_trajectory_controller>`_
