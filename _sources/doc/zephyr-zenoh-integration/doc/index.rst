:github_url: https://github.com/ros-controls/zenbedded/blob/{REPOS_FILE_BRANCH}/doc/index.rst

.. _zenbedded:

Zenbedded
=========

ROS 2 စနစ်ကို အသုံးပြုသော စက်ရုပ်များအတွက် embedded ပေါင်းစည်းမှုကို ပိုမိုကောင်းမွန်စေသည် — `Zephyr RTOS`_ ဖြင့် လည်ပတ်သော microcontroller များကို ``ros2_control`` တွင် အဓိကပါဝင်သူများအဖြစ် ထည့်သွင်းပြီး agent မလိုအပ်သော low-latency communication ကို `Zenoh`_ ပေါ်တွင် ပံ့ပိုးသည်။

`GitHub Repository သို့ လင့်ခ် <https://github.com/ros-controls/zenbedded>`_


Package များ
************

.. toctree::
   :titlesonly:

   အသုံးပြုနိုင်သော Utility နှင့် Helper များ <../zenbedded_common/doc/userdoc.rst>
   Hardware Interface <../zenbedded_hardware_interface/doc/userdoc.rst>
   Transport <../zenbedded_transport/doc/userdoc.rst>
   Firmware Client Library <../zenbedded_rcl/doc/userdoc.rst>


လမ်းညွှန်များနှင့် နမူနာများ
***************************

.. toctree::
   :titlesonly:

   စတင်အသုံးပြုခြင်း <getting_started.rst>
   ပံ့ပိုးထားသော ROS 2 Distribution များ <supported_distributions.rst>
   ဖွဲ့စည်းပုံ <architecture.rst>
   Demo များ <../demos/doc/userdoc.rst>
   စမ်းသပ်မှုများ <../tests/zenoh_e2e/userdoc.rst>
   Docker <../docker/doc/userdoc.rst>
   Benchmarking <benchmarking.rst>


.. _Zephyr RTOS: https://zephyrproject.org/
.. _Zenoh: https://zenoh.io/
