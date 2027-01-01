:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/tricycle_steering_controller/doc/userdoc.rst

.. _tricycle_steering_controller_userdoc:

tricycle_steering_controller
=============================

ဤ controller သည် axis နှစ်ခုနှင့် ဘီးသုံးလုံးပါသော kinematics ကို အကောင်အထည်ဖော်သည်။

configuration နှစ်မျိုးကို ထောက်ပံ့သည်-
1. Dual-Traction: axis တစ်ခုရှိ wheel နှစ်လုံးသည် fixed (traction/drive) ဖြစ်ပြီး အခြား axis の wheel ကို လှည့်နိုင်သည်။ controller တွင် fixed wheel တစ်လုံးစီအတွက် commanding joint နှစ်ခုနှင့် steering အတွက် commanding joint တစ်ခု ပါရမည်။
2. Single-Traction: လှည့်နိုင်သော traction wheel တစ်လုံးတည်းဖြစ်သည်။ controller တွင် traction အတွက် command joint တစ်ခုနှင့် steering အတွက် commanding joint တစ်ခု ပါရမည်။


controller အလုပ်လည်ပတ်မှုနှင့် interfaces အကြောင်း အသေးစိတ်အတွက် :ref:`Steering Controller Library <steering_controllers_library_userdoc>` ကို ကြည့်ပါ။


Parameters
,,,,,,,,,,,

ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။

parameterization နမူနာအတွက် controller ပါကေ့၏ ``test`` ဖိုင်တွဲကို ကြည့်ပါ။

:ref:`Steering Controller Library <doc/ros2_controllers/steering_controllers_library/doc/userdoc:parameters>` parameters များအပြင် ဤ controller သည် အောက်ပါ parameters များကိုလည်း ထပ်မံပေးသည်-

.. generate_parameter_library_details:: ../src/tricycle_steering_controller.yaml
