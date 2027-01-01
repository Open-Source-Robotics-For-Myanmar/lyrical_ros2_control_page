:github_url: https://github.com/ros-controls/zenbedded/blob/{REPOS_FILE_BRANCH}/doc/supported_distributions.rst

.. _supported_distributions:

ပံ့ပိုးထားသော ROS 2 Distribution များ
=====================================

Zenbedded ကို ``master`` branch တစ်ခုတည်းမှ build လုပ်သည်။ Host package နှင့် firmware ကို
တစ်ခုတည်းအဖြစ် version သတ်မှတ်ထားသောကြောင့် ROS 2 distribution သည် host ဘက်ကိုသာ သက်ရောက်သည်။
Zephyr ဘက်ကို development image (Zephyr v4.4.2 နှင့် ``zenbedded`` zenoh-pico fork) ဖြင့် ပိတ်ထားသည်။

.. list-table::
   :header-rows: 1
   :widths: 18 12 24 24 22

   * - ROS 2 distro
     - Branch
     - Host (ROS 2)
     - Firmware (Zephyr)
     - အခြေအနေ
   * - **Lyrical**
     - ``master``
     - CI: ``main`` နှင့် ``testing`` ကို binary build လုပ်သည်
     - CI: ``native_sim`` run၊ ESP32-S3 build
     - **ပံ့ပိုးထားသည်**
   * - **Jazzy**
     - ``master``
     - Source build သာ
     - Source build သာ
     - **အတည်ပြုမထားရသေး**
   * - Humble and older
     - --
     - Build မလုပ်ထား
     - Build မလုပ်ထား
     - **မပံ့ပိုးထား**

ပံ့ပိုးမှုအဆင့်များ
-----------------

**ပံ့ပိုးထားသည်**
   CI ဖြင့် လွှမ်းခြုံပြီး အစအဆုံး စမ်းသပ်ထားသည်။ ပြန်လည်သွားလာမှုကို ချို့ယွင်းချက်အဖြစ် မှတ်သည်။

**အတည်ပြုမထားရသေး**
   မူလ source တူတူမှ build လုပ်နိုင်သော်လည်း CI lane မရှိသေးပြီး ပေါင်းစပ်အသုံးပြုမှုကို
   အစအဆုံး အတည်ပြုမထားရသေးပါ။ Jazzy အတွက် CI လွှမ်းခြုံမှုကို ပထမ release ပြီးနောက် စီစဉ်ထားသည်။

**မပံ့ပိုးထား**
   Build သို့မဟုတ် စမ်းသပ်မှု မရှိပါ။ ပံ့ပိုးမှုထည့်သည့် pull request ကို ကြိုဆိုသော်လည်း
   ပံ့ပိုးမည်ဟု အာမမခံပါ။


Lyrical
-------

အတည်ပြုထားသော ပစ်မှတ်ဖြစ်သည်။

- Host: Lyrical ``main`` နှင့် ``testing`` repository များကို binary build လုပ်ပြီး
  pre-commit job ပါဝင်သည်။
- Firmware: twister က demo နှင့် test များကို
  ``esp32s3_devkitc/esp32s3/procpu`` and runs the pytest suites on
  ``native_sim/native/64``.
- Development image: ``ros:lyrical-ros-base`` တွင် ``ros2_control``,
  ``rmw_zenoh_cpp``, Zephyr, and zenoh-pico.

Source မှ build လုပ်ခြင်း:

.. code-block:: bash

   mkdir -p ~/zenbedded_ws/src
   cd ~/zenbedded_ws/src
   git clone https://github.com/ros-controls/zenbedded.git
   cd ~/zenbedded_ws
   rosdep install --from-paths src --ignore-src -r -y
   colcon build --packages-select zenbedded_hardware_interface zenbedded_transport
   source install/setup.bash


Jazzy
-----

အတည်ပြုမထားရသေးပါ။ Host package များသည် Jazzy တွင်လည်း ရှိသော ``ros2_control`` interface
များကို အသုံးပြုသဖြင့် source build အောင်မြင်မည်ဟု ခန့်မှန်းနိုင်သော်လည်း CI ဖြင့် လွှမ်းခြုံမထားပါ။
အစအဆုံး run သည် test matrix တွင် မပါဝင်သေးပါ။ Firmware ဘက်ကို မသက်ရောက်ပါ။
Build လုပ်မည့် distribution အတွက် ``ROS_DISTRO`` ကို သတ်မှတ်ပါ (ဒီတွင် ``jazzy``)။

.. code-block:: bash

   source /opt/ros/${ROS_DISTRO}/setup.bash
   mkdir -p ~/zenbedded_ws/src
   cd ~/zenbedded_ws/src
   git clone https://github.com/ros-controls/zenbedded.git
   cd ~/zenbedded_ws
   rosdep install --from-paths src --ignore-src -r -y
   colcon build --packages-select zenbedded_hardware_interface zenbedded_transport
   source install/setup.bash

Docker development image အား Lyrical အခြေခံထားသည်။ Jazzy အတွက် host package များကို
native အဖြစ် build လုပ်နိုင်သည်၊ သို့မဟုတ် :ref:`docker_userdoc` တွင် ဖော်ပြထားသော package များပါရှိသည့်
``ros:jazzy-ros-base`` မှ image တစ်ခု ထုတ်ယူနိုင်သည်။


မည်သည့် distro တွင်မဆို firmware
--------------------------------

Zephyr workspace သည် host distribution အပေါ် မမှီခိုပါ။ Zephyr v4.4.2၊ Zephyr SDK
နှင့် zenoh-pico fork ကို ပိတ်ထားသော development container ကို အသုံးပြု၍ application ကို build လုပ်ပါ။

.. code-block:: bash

   cd /zephyr_ws/demos/inverted_pendulum/inverted_pendulum_tier2
   west build -p always -b esp32s3_devkitc/esp32s3/procpu
   west flash

Workspace ဖွဲ့စည်းပုံအတွက် :ref:`docker_userdoc` ကို ကြည့်ပါ။


Distribution ထပ်ထည့်ခြင်း
-------------------------

Distribution ကို *အတည်ပြုမထားရသေး* မှ *ပံ့ပိုးထားသည်* အဖြစ် တိုးမြှင့်ရန်။

1. Distribution ကို binary build matrix တွင် ထည့်ပါ (ကြည့်ရန်
   ``.github/workflows/lyrical-binary-build.yml``) and add a pre-commit lane.
2. Distribution တွင် end-to-end run ထည့်ပါ သို့မဟုတ် လက်ဖြင့် စမ်းသပ်ခဲ့သည့်အချက်ကို မှတ်တမ်းတင်ပါ။
3. အထက်ပါ table နှင့် ``README.md`` ရှိ matrix ကို ပြင်ဆင်ပါ။
4. Distribution အလိုက် ကန့်သတ်ချက်ရှိပါက ဤနေရာတွင် မှတ်ချက် ထည့်ပါ။

Zephyr သို့မဟုတ် zenoh-pico pin ပြောင်းလဲမည် မဟုတ်ပါက firmware column ကို မပြောင်းပါနှင့်။
