:github_url: https://github.com/ros-controls/zenbedded/blob/{REPOS_FILE_BRANCH}/zenbedded_transport/doc/userdoc.rst

.. _zenbedded_transport_userdoc:

zenbedded_transport
===================

ROS 2 host မှ MCU publication များကို တိုက်ရိုက် ဖွင့်ထုတ်နိုင်ရန်
``JointState`` / ``JointCommand`` payload အတွက် မျှဝေသုံးစွဲသော MicroCDR wire-format serialization
(ဥပမာ — ``topic_based_hardware_interface`` မှတဆင့်) ဖြစ်သည်။

.. warning::

   ဤ package သည် **လက်ရှိ တိုးတက်ဖွံ့ဖြိုးဆဲ** ဖြစ်သည်။


ပါဝင်ချက်များ
------------

ထည့်သွင်းပြီး:

- **Serialization**: C (Zephyr) နှင့် C++ (ROS 2) build နှစ်မျိုးတွင် မျှဝေသုံးသော
  ``serialization.h`` ရှိ ``zcdr_*`` API မှတဆင့် MicroCDR ပုံစံ
  ``JointState`` နှင့် ``JointCommand`` serialization။


အသုံးပြုနည်း
--------------

``serialization.h`` ရှိ ``zcdr_*`` API သည် CDR payload လုပ်ငန်းစဉ်ကို လွှမ်းခြုံထားသည်။

- ``zcdr_init_joint_state`` / ``zcdr_init_joint_command`` တို့သည် static
  CDR buffer ကို ဖန်တီးပြီး field offset များကို ကြိုတင်တွက်ချက်သည်။
- ``zcdr_serialize_joint_state`` / ``zcdr_serialize_joint_command`` တို့သည်
  buffer ကို ``JointState`` / ``JointCommand`` payload ဖြင့် ဖြည့်သည်။
- ``zcdr_deserialize_joint_state`` / ``zcdr_deserialize_joint_command`` တို့သည်
  CDR buffer ကို primitive array များအဖြစ် ပြန်ဖွင့်သည်။
