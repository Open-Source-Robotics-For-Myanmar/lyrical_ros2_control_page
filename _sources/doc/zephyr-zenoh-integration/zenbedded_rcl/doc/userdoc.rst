:github_url: https://github.com/ros-controls/zenbedded/blob/{REPOS_FILE_BRANCH}/zenbedded_rcl/doc/userdoc.rst

.. _zenbedded_rcl_userdoc:

zenbedded_rcl
=============

ROS 2 ဆက်သွယ်မှုအတွက် အဆင့်မြင့် API ပေးသည့် Zephyr RTOS embedded client library ဖြစ်သည်။

.. warning::

   ဤ package သည် **လက်ရှိ တိုးတက်ဖွံ့ဖြိုးဆဲ** ဖြစ်သည်။


လုပ်ဆောင်ချက်များ
----------------

- **Agent-less**: MCU ပေါ်တွင် bridge process မလိုဘဲ Zenoh မှတစ်ဆင့် ROS 2 နှင့် တိုက်ရိုက်ဆက်သွယ်သည်။
- **Double-buffered**: ABA-prevention versioning ပါသော lock-free state/command buffer များဖြင့် control thread အတွက် ဘေးကင်းသည်။
- **ROS-like API**: Buffer များကို publish နှင့် consume လုပ်ရန် ``state()`` / ``command()`` accessor နှင့် ``sync()`` ပါဝင်သည်။ ရွေးချယ်နိုင်သော control thread ကို ``start_thread(control_freq)`` ဖြင့် စတင်သည်။
- **Optimized**: Memory footprint နည်းပြီး Zephyr thread model အတွင်း real-time execution ကို ထောက်ပံ့ရန် ဒီဇိုင်းပြုထားသည်။


တပ်ဆင်ခြင်း
------------

``zenbedded_rcl`` သည် Zephyr module ဖြစ်သည်။ ``zenoh-pico`` ပါဝင်သော west workspace တွင် demo application တစ်ခုအဖြစ် build လုပ်ရမည် (ဥပမာ Docker development environment တွင် အဆင်သင့် workspace အတွင်း ``demos/`` ကို mount လုပ်သည်)။

.. code:: bash

   cd demos/inverted_pendulum
   west build -p always -b esp32s3_devkitc/esp32s3/procpu #your appropriate board
   west flash --esp-device /dev/ttyUSB0
