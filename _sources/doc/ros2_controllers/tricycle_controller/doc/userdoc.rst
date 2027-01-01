:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/tricycle_controller/doc/userdoc.rst

.. _tricycle_controller_userdoc:

tricycle_controller
=====================

.. warning::

    ဤ controller ကို deprecated လုပ်ထားပြီး ROS 2 Makoa Mata-Mata release တွင် ဖယ်ရှားမည်။ အစားထိုးအတွက် :ref:`tricycle_steering_controller_userdoc` ကို အသုံးပြုပါ။
    လိုအပ်သော ပြောင်းလဲမှုများအတွက် :doc:`migration guide <../../doc/migration>` ကို ကြည့်ပါ။

traction နှင့် steering ပါသော တစ်လုံးတည်း double-actuated wheel ရှိ mobile robots အတွက် controller။ ဥပမာ- front တွင် actuated wheel တစ်လုံးနှင့် rear axle 上 trailing wheels နှစ်လုံးပါသော tricycle robot။

control အတွက် input မှာ robot base_link twist commands ဖြစ်ပြီး tricycle drive base の traction နှင့် steering commands အဖြစ် ပြောင်းလဲသည်။ Odometry ကို hardware feedback မှ တွက်ချက်ပြီး publish လုပ်သည်။

Mobile robot kinematics နှင့် ဤတွင်အသုံးပြုသော သဘောတရားအမည်များ မိတ်ဆက်အတွက် :ref:`mobile_robot_kinematics` ကို ကြည့်ပါ။


Other features
--------------

    Realtime-safe implementation
    Odometry publishing
    Velocity, acceleration နှင့် jerk limits
    command timeout ပြီးနောက် အလိုအလျောက် stop

ROS 2 Interfaces
------------------------

Subscribers
,,,,,,,,,,,,

~/cmd_vel [geometry_msgs/msg/TwistStamped]
  controller အတွက် velocity command။ controller သည် linear velocity の x component နှင့် angular velocity の z component ကို ရယူသည်။ အခြား components の velocities များကို လျစ်လျူရှုသည်။


Parameters
--------------

ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။

.. generate_parameter_library_details:: ../src/tricycle_controller_parameter.yaml
