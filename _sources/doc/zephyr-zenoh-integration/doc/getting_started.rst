:github_url: https://github.com/ros-controls/zenbedded/blob/{REPOS_FILE_BRANCH}/doc/getting_started.rst

.. _zephyr_zenoh_getting_started:

စတင်အသုံးပြုခြင်း
=================

ဤလမ်းညွှန်သည် Zenbedded ကို အစအဆုံး တပ်ဆင်သုံးစွဲပုံကို ရှင်းပြသည်။


လိုအပ်ချက်များ
-------------

- ROS 2 Lyrical (Jazzy အတွက် :ref:`supported_distributions` ကို ကြည့်ပါ)
- Zephyr ပံ့ပိုးသော board (ESP32-S3 ကို ရည်ညွှန်းထားသည်)
- ``west`` ကို ထည့်သွင်းပြီး ပြင်ဆင်ထားရမည်


1. ROS 2 workspace ကို build လုပ်ခြင်း
-------------------------------------

.. code:: bash

   mkdir -p ~/zephyr_zenoh_ws/src
   cd ~/zephyr_zenoh_ws/src
   git clone git@github.com:ros-controls/zenbedded.git
   cd ~/zephyr_zenoh_ws
   rosdep install --from-paths src --ignore-src -r -y
   colcon build


2. Demo firmware ကို build နှင့် flash လုပ်ခြင်း
-----------------------------------------------

အလွယ်ကူဆုံးနည်းမှာ Docker development environment ဖြစ်ပြီး module နှင့်
``zenoh-pico`` ပြင်ဆင်ပြီးသား west workspace ကို ပေးသည်
(:ref:`docker_userdoc` ကို ကြည့်ပါ)။

.. code:: bash

   cd /zephyr_ws/demos/sine_wave/sine_wave_tier2
   west build -p always -b esp32s3_devkitc/esp32s3/procpu -S cdc-ecm
   west flash

.. note::

   Standalone host west workspace ကို မပံ့ပိုးသေးပါ -- repository တွင်
   initialize လုပ်ရန် root ``west.yml`` မရှိသေးပါ။


3. Hardware interface ကို လည်ပတ်ခြင်း (ROS 2 host)
--------------------------------------------------

Hardware interface ကို ``ros2_control`` plugin system မှတစ်ဆင့် load လုပ်သည်။
ပါဝင်သည့် စမ်းသပ်မှု suite ဖြင့် စစ်ဆေးနိုင်သည်။

.. code:: bash

   source ~/zephyr_zenoh_ws/install/setup.bash
   colcon test --packages-select zenbedded_hardware_interface

အမှန်တကယ် MCU နှင့် ပေါင်းစည်းရန် ``zenbedded_hardware_interface`` ကို လိုအပ်သော
parameter များပါရှိသည့် ``ros2_control`` URDF တွင် instantiate လုပ်ရမည်။
Parameter အသေးစိတ်အတွက် :ref:`zenbedded_hardware_interface_userdoc` ကို ကြည့်ပါ။


4. အတည်ပြုစစ်ဆေးခြင်း
----------------------

.. code:: bash

   # Verify the plugin is registered
   ros2 control list_hardware_interfaces

   # Monitor Zenoh topics (if MCU is publishing)
   zenohc sub rt/robot/state
