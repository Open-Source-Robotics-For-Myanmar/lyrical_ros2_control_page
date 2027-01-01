================================
Zenbedded ပြောင်းပြန် Pendulum Demo
==================================

Stepper မောင်းနှင်သော Furuta (rotary) ပြောင်းပြန် pendulum အချိန်ညှိစနစ် ဖြစ်သည်။
Zephyr RTOS လည်ပတ်သော ESP32-S3 က AS5600 သံလိုက်ထောင့် encoder ကို ဖတ်ပြီး
stepper motor ကို ထိန်းချုပ်ရာတွင် host PC မှ
non-linear energy-shaping swing-up နှင့် LQR balancing controller ကို
``ros2_control`` framework အတွင်း လည်ပတ်စေသည်။

ဖွဲ့စည်းပုံ
-----------

Demo သည် ပေါင်းစည်းထားသော ``ros2_control`` stack အောက်တွင် လုပ်ဆောင်မှု tier သုံးမျိုးကို ပံ့ပိုးသည်။

- **Tier 1 (ROS 2 CDR Topic များ)**: ESP32-S3 firmware က ``ZenbeddedClient`` ကို
  ``JointStateCodec`` နှင့် ``JointCommandCodec`` တို့နှင့် အသုံးပြုပြီး စံ ROS 2 CDR topic
  (``/zenbedded/inverted_pendulum/state`` နှင့်
  ``/zenbedded/inverted_pendulum/cmd``) မှတစ်ဆင့် ဆက်သွယ်သည်။ Host တွင်
  ``InvertedPendulumTier1Hardware`` က ဤ topic များကို တိုက်ရိုက် ``ros2_control`` ထဲသို့ ထပ်ဆင့်ပေးသည်။
- **Tier 2 (အမြင့်ဆုံး စွမ်းဆောင်ရည် Packed Binary)**: Firmware က ``interface_schema.yaml`` ဖြင့်
  ထိန်းညှိထားသော အရွယ်တစ်သိန်း C-struct payload ကို Zenoh ပေါ်တွင် တိုက်ရိုက် ဖလှယ်သည်။
  Host တွင် ``ZenbeddedHardware`` က binary buffer များကို ``ros2_control`` သို့ ပေါင်းစည်းပေးသည်။
- **Mock Hardware (In-Process Simulation)**: Coulomb friction နှင့် motor torque saturation ပါဝင်သော
  coupled 2-DOF Lagrangian dynamics ကို software ဖြင့် simulate လုပ်ပြီး
  physical hardware မလိုဘဲ development နှင့် automated testing ပြုလုပ်နိုင်သည်။

Tier အားလုံးတွင် တူညီသော controller (``inverted_pendulum_controller``),
joint state broadcaster, robot state publisher နှင့် RViz 3D visualization များ
တစ်မျိုးတည်း လည်ပတ်သည်။

.. code-block:: text

    ┌──────────────────────┐   USB CDC-ECM / Wi-Fi   ┌─────────────────────────────┐
    │ ESP32-S3 (Zephyr)    │ <─────────────────────> │ Host PC (ROS 2)             │
    │ • AS5600 Encoder     │         Zenoh           │ • zenohd (tcp/7447)         │
    │ • Stepper (TMC/A4988)│     (Tier 1 or 2)       │ • ros2_control_node         │
    │ • NeoPixel Status LED│                         │ • inverted_pendulum_ctrl    │
    └──────────────────────┘                         │ • robot_state_pub + RViz2   │
                                                     └─────────────────────────────┘

လိုအပ်ချက်များ
-------------

1. Git LFS 3D Mesh
~~~~~~~~~~~~~~~~~~

URDF model က RViz တွင် မြင်ကွင်းဖော်ရန် အသေးစိတ် STL mesh အသုံးပြုသည်။
Binary mesh များကို pull လုပ်ထားရမည်။

.. code-block:: bash

    git lfs pull

``demos/inverted_pendulum/inverted_pendulum_ros/meshes/`` ရှိ file များသည်
132-byte pointer text file မဟုတ်ဘဲ (တစ်ခုစီ megabyte အနည်းငယ်ရှိသော) binary STL ဖြစ်ကြောင်း စစ်ပါ။

2. Zenoh Router
~~~~~~~~~~~~~~~

``RMW_IMPLEMENTATION=rmw_zenoh_cpp`` ဖြင့် ROS 2 လည်ပတ်သောအခါ network တွင်
Zenoh router လည်ပတ်နေရမည်။

.. code-block:: bash

    zenohd -l tcp/0.0.0.0:7447

နောက်တစ်နည်း:

.. code-block:: bash

    export ZENOH_CONFIG_OVERRIDE='mode="peer";listen/endpoints=["tcp/0.0.0.0:7447"]'
    ros2 run rmw_zenoh_cpp rmw_zenohd

3. Host NTP အချိန် Sync (Chrony)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Host နှင့် MCU အကြား microsecond အဆင့် timestamp sync ရှိစေရန်
host Chrony daemon ကို local subnet များအတွက် ပေးစေပါ။
``/etc/chrony/chrony.conf`` တွင်။

.. code-block:: text

    allow 192.0.2.0/24
    allow 127.0.0.1

ESP32 က NTP server သို့ ချိတ်ဆက်နိုင်ရန် ``127.0.0.1`` ကို
(``ip addr`` ဖြင့် တွေ့ရသည့်) သင့် Wi-Fi subnet ဖြင့် အစားထိုးပါ။

ပြီးလျှင် service ကို restart လုပ်ပါ။

.. code-block:: bash

    sudo systemctl restart chrony

Firmware တပ်ဆင်ခြင်း (ESP32-S3)
-------------------------------

Firmware က Zephyr snippet များမှတစ်ဆင့် USB CDC-ECM (USB ပေါ် ကြိုးတပ် Ethernet)
နှင့် Wi-Fi transport နှစ်မျိုးစလုံးကို ပံ့ပိုးသည်။

.. note::

   Wi-Fi build အတွက် ``prj.conf`` တွင် ``CONFIG_ZENBEDDED_ZENOH_LOCATOR="<HOST_IP>:7447"`` ကို သတ်မှတ်ပါ။

1. Firmware Build လုပ်ခြင်း
~~~~~~~~~~~~~~~~~~~~~~~~~~

Tier 1 (USB CDC-ECM ပေါ် ROS 2 Topic):

.. code-block:: bash

    west build -b esp32s3_devkitc/esp32s3/procpu -p always \
      demos/inverted_pendulum/inverted_pendulum_tier1 -S cdc-ecm

Tier 2 (USB CDC-ECM ပေါ် Zenbedded Binary):

.. code-block:: bash

    west build -b esp32s3_devkitc/esp32s3/procpu -p always \
      demos/inverted_pendulum/inverted_pendulum_tier2 -S cdc-ecm

Wi-Fi ဖွင့်ရန် ``-S wifi`` ကို အသုံးပြုပါ။ Concurrent dual transport
(USB CDC-ECM ဦးစားပေး၊ Wi-Fi fallback) အတွက် snippet နှစ်မျိုးစလုံးကို ပေးပါ။

.. code-block:: bash

    # Dual Transport (USB CDC-ECM ဦးစားပေး၊ Wi-Fi fallback)
    west build -b esp32s3_devkitc/esp32s3/procpu -p always \
      demos/inverted_pendulum/inverted_pendulum_tier2 -S cdc-ecm -S wifi

2. Flash နှင့် Monitor
~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

    west flash
    west espressif monitor

3. Wi-Fi Credential (Wi-Fi သုံးပါက)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Serial console တွင် network credential ကို NVS သို့ သိမ်းပါ။

.. code-block:: text

    wifi cred add -s "YourSSID" -k 1 -p "YourPassword"

4. LED အခြေအနေ Code များ
~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - LED အရောင်
     - အဓိပ္ပါယ်
   * - အပြာ (တင်းတင်း)
     - Initialization: peripheral များ စတင်ပြီး network IP နှင့် boot-time
       encoder zero ကို ရယူသည်။ LED အပြာတင်းတင်း ဖြစ်နေလျှင် Zenoh connection
       မပြီးစီးပါ (Troubleshooting ကို ကြည့်ပါ)။
   * - အစိမ်း မှိန်တောက် (250 ms တစ်ကြိမ်)
     - Zenoh session လည်ပတ်နေပြီး state publish နှင့် control command လုပ်ဆောင်နေသည်။

Host စတင်ခြင်း (ROS 2)
----------------------

1. ROS 2 Workspace ကို Build လုပ်ခြင်း
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

    source /opt/ros/lyrical/setup.bash
    colcon build --packages-select zenbedded_inverted_pendulum zenbedded_hardware_interface --symlink-install
    source install/setup.bash

2. Stack ကို Launch လုပ်ခြင်း
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Tier 1 (Topic-Based Hardware Interface + RViz):

.. code-block:: bash

    ros2 launch zenbedded_inverted_pendulum inverted_pendulum.launch.py tier:=1

Tier 2 (Zenoh Binary Hardware Interface + RViz):

.. code-block:: bash

    ros2 launch zenbedded_inverted_pendulum inverted_pendulum.launch.py tier:=2

In-Process Simulation (Mock Hardware + ကာလစဉ် Random Kicks ပါသော RViz):

.. code-block:: bash

    # Mူလအတိုင်း ကာလစဉ် random disturbance kick ကို ဖွင့်ထားသည်။
    ros2 launch zenbedded_inverted_pendulum inverted_pendulum.launch.py use_mock_hardware:=true

    # Disturbance kick ကို ပိတ်ရန်:
    ros2 launch zenbedded_inverted_pendulum inverted_pendulum.launch.py use_mock_hardware:=true enable_kicking:=false

Headless Mode (RViz ပိတ်ရန်):

.. code-block:: bash

    ros2 launch zenbedded_inverted_pendulum inverted_pendulum.launch.py tier:=2 use_rviz:=false

Hardware ဝါယာကြိုးချိတ်ပုံ & Pinout
-----------------------------------

AS5600 12-Bit Magnetic Encoder (I2C)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :header-rows: 1
   :widths: 20 25 55

   * - အချက်ပြ
     - ESP32 GPIO
     - မှတ်ချက်
   * - SDA
     - GPIO1
     - Internal pull-up enable၊ 400 kHz Fast-Mode
   * - SCL
     - GPIO2
     - Internal pull-up enable၊ 400 kHz Fast-Mode
   * - VCC
     - 3.3V
     - 3V3 rail သို့ ချိတ်ပါ
   * - GND
     - GND
     - Ground ပေါင်း

Stepper Driver (TMC2209)
~~~~~~~~~~~~~~~~~~~~~~~~

Demo တွင် GPIO ထိန်းချုပ်သော microstepping pin ပါရှိသည့် TMC2209 driver ကို ချိတ်ပြီး
overlay တွင် 32 microstep အဖြစ် သတ်မှတ်ထားသည် (``micro-step-res = <32>`` နှင့် တူညီသည်)။

.. list-table::
   :header-rows: 1
   :widths: 20 25 55

   * - အချက်ပြ
     - ESP32 GPIO
     - မှတ်ချက်
   * - EN
     - GPIO4
     - Enable output (active low)
   * - M0
     - GPIO5
     - Microstepping ရွေးချယ်မှု 0
   * - M1
     - GPIO6
     - Microstepping ရွေးချယ်မှု 1
   * - STEP
     - GPIO7
     - Step pulse output
   * - DIR
     - GPIO8
     - Direction output (overlay တွင် ``invert-direction`` ဖြင့် ပြောင်းပြန်ထားသည်)
   * - VMOT
     - Motor V+
     - 100 µF capacitor ပါသော ပြင်ပ 12V-24V power
   * - GND
     - GND
     - ESP32 နှင့် common ground

Legacy A4988 mapping (EN = GPIO13, STEP = GPIO3, DIR = GPIO8) သည်
board overlay တွင် comment လုပ်ထားသော ``a4988`` node အဖြစ် ရှိနေသေးသည်။

အခြေအနေ LED (WS2812 NeoPixel)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :header-rows: 1
   :widths: 20 25 55

   * - အချက်ပြ
     - ESP32 GPIO
     - မှတ်ချက်
   * - DIN
     - GPIO48
     - ESP32-S3 DevKitC ရှိ on-board NeoPixel data line

ပြဿနာရှာဖွေပြင်ဆင်ခြင်း
--------------------------

- **RViz တွင် robot model မမြင်ရ သို့မဟုတ် အဖြူရောင် ဖြစ်ခြင်း**:
  Git LFS binary STL ကို pull လုပ်ထားကြောင်း (``git lfs pull``) နှင့် RobotModel
  display ရှိ ``Durability Policy`` ကို ``Transient Local`` ထားကြောင်း စစ်ပါ။
- **Controller manager က robot_description ကို စောင့်နေတာ ရပ်မသွားခြင်း**:
  ``rmw_zenoh_cpp`` အသုံးပြုချိန်တွင် ``zenohd -l tcp/0.0.0.0:7447`` လည်ပတ်နေကြောင်း သေချာပါ။
- **MCU ရှိ LED အပြာရောင် တင်းတင်းဖြစ်နေလျှင်**:
  MCU မှ Zenoh router ကို resolve မလုပ်နိုင်ခြင်း သို့မဟုတ် ချိတ်မဆက်နိုင်ခြင်း ဖြစ်သည်။
  USB CDC-ECM အတွက် host interface (``enx...`` သို့မဟုတ် ``usb0``) တွင်
  IP ``192.0.2.1/24`` ရှိကြောင်း စစ်ပါ။
