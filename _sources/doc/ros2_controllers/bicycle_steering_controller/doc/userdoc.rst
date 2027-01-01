:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/bicycle_steering_controller/doc/userdoc.rst

.. _bicycle_steering_controller_userdoc:

bicycle_steering_controller
=============================

ဤ controller သည် axis နှစ်ခုနှင့် ဘီးနှစ်လုံးပါသော kinematics ကို အကောင်အထည်ဖော်သည်။ axis တစ်ခုရှိ ဘီးသည် fixed (traction/drive) ဘီးဖြစ်ပြီး အခြား axis ရှိ ဘီးသည် လှည့်နိုင်သည်။

controller တွင် traction အတွက် commanding joint တစ်ခုနှင့် steering အတွက် commanding joint တစ်ခု ပါရမည်။
သင့် Ackermann steering ယာဉ်၏ axes များတွင် differentials အသုံးပြုလျှင် axis အလယ်ရှိ virtual wheels အတွက် traction velocity တစ်ခုနှင့် steering angle တစ်ခုသာ command လုပ်နိုင်သောကြောင့် ဤ controller ကို အသုံးပြုသင့်သည်။

controller အလုပ်လည်ပတ်မှုနှင့် interfaces အကြောင်း အသေးစိတ်အတွက် :ref:`Steering Controller Library <steering_controllers_library_userdoc>` ကို ကြည့်ပါ။


Parameters
,,,,,,,,,,,

ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။

parameterization နမူနာအတွက် controller ပါကေ့၏ ``test`` ဖိုင်တွဲကို ကြည့်ပါ။

:ref:`Steering Controller Library <doc/ros2_controllers/steering_controllers_library/doc/userdoc:parameters>` parameters များအပြင် ဤ controller သည် အောက်ပါ parameters များကိုလည်း ထပ်မံပေးသည်-

.. generate_parameter_library_details:: ../src/bicycle_steering_controller.yaml
