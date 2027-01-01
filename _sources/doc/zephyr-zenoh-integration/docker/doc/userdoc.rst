:github_url: https://github.com/ros-controls/zenbedded/blob/{REPOS_FILE_BRANCH}/docker/doc/userdoc.rst

.. _docker_userdoc:

Docker
======

Local တွင် dependency မထည့်သွင်းဘဲ Zenbedded နှင့် အလုပ်လုပ်နိုင်ရန် Docker အခြေခံ development environment ဖြစ်သည်။


အသုံးပြုနည်း
-------------

.. code:: bash

   docker compose up -d
   docker compose exec -it dev-env bash


ပါဝင်သည့်အရာများ
----------------

Image အား ``ros:lyrical-ros-base`` ကို အခြေခံပြီး အောက်ပါအရာများကို ထပ်ဖြည့်ထားသည်။

- ``ros-lyrical-ros2-control``, ``ros-lyrical-ros2-controllers``
- ``rmw_zenoh_cpp`` (ROS 2 middleware)
- Zephyr SDK 1.0.1 (ESP32 ပါဝင်သည်။ ``xtensa-espressif_esp32_zephyr-elf``,
  ``xtensa-espressif_esp32s3_zephyr-elf``) နှင့် ARM toolchain
- ``west`` နှင့် Zephyr Python dependency
- ``zenoh-pico`` (via ``west.yml`` manifest)

Container တွင် သတ်မှတ်ထားသော environment variable များ:

- ``ZEPHYR_BASE=/zephyr_ws/zephyr``
- ``ZEPHYR_SDK_INSTALL_DIR=/zephyr_ws/zephyr-sdk-1.0.1``
- ``RMW_IMPLEMENTATION=rmw_zenoh_cpp``


Volume mount များ
-----------------

- ``zenbedded_transport`` → ROS 2 workspace ``/ros2_ws/src/`` နှင့် Zephyr
  workspace ``/zephyr_ws/``
- ``zenbedded_hardware_interface`` → ROS 2 workspace ``/ros2_ws/src/``
- ``zenbedded_rcl`` → Zephyr workspace ``/zephyr_ws/``
- ``zenbedded_common`` → Zephyr workspace ``/zephyr_ws/``
- ``demos/`` → Zephyr workspace ``/zephyr_ws/``

Networking တွင် ``host`` mode ကို အသုံးပြုပြီး container ကို privileged အဖြစ်
လည်ပတ်စေသည် (USB-based flashing အတွက်)။
