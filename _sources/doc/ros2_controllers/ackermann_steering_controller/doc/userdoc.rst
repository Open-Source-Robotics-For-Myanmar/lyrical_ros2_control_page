:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/ackermann_steering_controller/doc/userdoc.rst

.. _ackermann_steering_controller_userdoc:

ackermann_steering_controller
=============================

ဤ controller သည် axis နှစ်ခုနှင့် ဘီးလေးလုံးပါသော kinematics ကို အကောင်အထည်ဖော်သည်။ axis တစ်ခုရှိ ဘီးများသည် fixed (traction/drive) ဘီးများဖြစ်ပြီး အခြား axis ရှိ ဘီးများသည် လှည့်နိုင်သည်။

controller တွင် traction အတွက် fixed wheel တစ်လုံးစီအတွက် commanding joint နှစ်ခု၊ steering အတွက် wheel တစ်လုံးစီအတွက် commanding joint နှစ်ခု ပါရမည်။

controller အလုပ်လည်ပတ်မှုနှင့် interfaces အကြောင်း အသေးစိတ်အတွက် :ref:`Steering Controller Library <steering_controllers_library_userdoc>` ကို ကြည့်ပါ။


Parameters
,,,,,,,,,,,

ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။

parameterization နမူနာအတွက် controller ပါကေ့၏ ``test`` ဖိုင်တွဲကို ကြည့်ပါ။

:ref:`Steering Controller Library <doc/ros2_controllers/steering_controllers_library/doc/userdoc:parameters>` parameters များအပြင် ဤ controller သည် အောက်ပါ parameters များကိုလည်း ထပ်မံပေးသည်-

.. generate_parameter_library_details:: ../src/ackermann_steering_controller.yaml
