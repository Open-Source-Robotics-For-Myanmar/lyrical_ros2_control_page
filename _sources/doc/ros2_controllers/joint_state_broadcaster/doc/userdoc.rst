:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/joint_state_broadcaster/doc/userdoc.rst

.. _joint_state_broadcaster_userdoc:

joint_state_broadcaster
=======================

broadcaster သည် state interfaces အားလုံးကို ဖတ်ပြီး ``/joint_states`` 上တွင် ဖော်ပြသည်။

Commands
--------

Broadcasters များသည် controller မဟုတ်သောကြောင့် commands မလက်ခံပါ။

Hardware interface type
-----------------------

default အားဖြင့် ပြင်ဆင်မထားပါက ရရှိနိုင်သော *joint state interfaces* အားလုံးကို အသုံးပြုသည်။
ပြင်ဆင်ထားလျှင် ရလဒ် interfaces များကို ``joints`` နှင့် ``interfaces`` parameters の cross-product ဖြင့် သတ်မှတ်သော interface "matrix" အဖြစ် ပေးသည်။
တောင်းဆိုထားသော interfaces အချို့ ပျောက်ကွယ်ပါက controller သည် သတိပေး warning ထုတ်ပြီး အခြား interfaces များဖြင့် ဆက်လုပ်သည်။
တောင်းဆိုထားသော interface များတစ်ခုမျှ မသတ်မှတ်ထားပါက controller သည် activation 時 error ပြန်ပေးသည်။

Published topics
----------------

* ``/joint_states`` (``sensor_msgs/msg/JointState``):

  ၎င်းတို့ကို ပေးသော joints အတွက် *movement-related* interfaces များသာ — ``position``၊ ``velocity`` နှင့် ``effort`` — ကို publish လုပ်သည်။ joint တစ်ခုတွင် သတ်မှတ် movement interface မရှိပါက message 内 ထို joint の field ကို ချန်ထားပေးသည်။

.. note::

   ``use_local_topics=true`` ဖြစ်ပါက topic ကို controller の namespace 内 publish လုပ်သည် (ဥပမာ ``/my_state_broadcaster/joint_states``)။ ``false`` (default) ဖြစ်ပါက root 上 publish လုပ်သည် (ဥပမာ ``/joint_states``)။


Parameters
----------
ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။ ``src`` ဖိုင်တွဲရှိ parameter `definition file <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/joint_state_broadcaster/src/joint_state_broadcaster_parameters.yaml>`_ တွင် controller အသုံးပြုသော parameters အားလုံး၏ ဖော်ပြချက်များ ပါဝင်သည်။


List of parameters
,,,,,,,,,,,,,,,,,,

.. generate_parameter_library_details::
  ../src/joint_state_broadcaster_parameters.yaml
  joint_state_broadcaster_parameter_context.yml


An example parameter file
,,,,,,,,,,,,,,,,,,,,,,,,,

.. generate_parameter_library_default::
  ../src/joint_state_broadcaster_parameters.yaml


Order of the joints in the message
----------------------------------

message 内 joints の အစဉ်ကို parameter settings သုံးမျိုးဖြင့် ဆုံးဖြတ်နိုင်သည်-

1. ``joints`` parameter မသတ်မှတ်ထားဘဲ ``use_urdf_to_filter=false``:
    message 内 joints の အစဉ်သည် resource manager 内 register လုပ်ထားသော joints の state interfaces အစဉ်နှင့် အတူတူဖြစ်သည်။ ၎င်းသည် ပုံမှန်အားဖြင့် hardware components များကို load/ configure လုပ်သော အစဉ်ဖြစ်သည်။

2. ``joints`` parameter မသတ်မှတ်ထားဘဲ ``use_urdf_to_filter=true``:
    message 内 joints များကို အမည် alphabet အလိုက် စီထားပြီး URDF file နှင့် ``ros2_control`` tag 内အစဉ်နှင့် မသက်ဆိုင်ပါ။ အစဉ်အတိအကျလိုပါက ``joints`` နှင့် ``interfaces`` parameters များကို သတ်မှတ်ပါ။

3. ``joints`` parameter နှင့် ``interfaces`` parameter ကို သတ်မှတ်ထားပါက-
    message 内 joints の အစဉ်သည် ``joints`` parameter 内 joints の အစဉ်နှင့် အတူတူဖြစ်သည်။

    ``joints`` parameter သည် URDF 内ရရှိနိုင်သော joints အားလုံး၏ subset သို့မဟုတ် ရရှိနိုင်သော state interfaces အားလုံး၏ subset ဖြစ်ပါက ``joints`` parameter 内 joints ကိုသာ message 内 publish လုပ်မည်။

    သတ်မှတ်ထားသော ``joints`` နှင့် ``interfaces`` ပေါင်းစပ်ပုံစံတစ်ခုမှမဖြစ်မနေ ရရှိနိုင်သော state interfaces 内မရှိပါက controller activation မအောင်မြင်ပါ။

.. note::
    ``extra_joints`` parameter သတ်မှတ်ထားပါက ထို parameter 内 joints များကို message 内 joint names の အဆုံးတွင် ပေါင်းထည့်သည်။
