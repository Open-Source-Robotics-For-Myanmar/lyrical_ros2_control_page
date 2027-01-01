========================
Zenbedded Sine လှိုင်း Demo
==========================

Zephyr RTOS တွင် Zenbedded အသုံးပြု၍ **Tier 1** (native ROS 2 CDR serialization) နှင့်
**Tier 2** (``ros2_control`` အတွက် အမြန် throughput packed numeric schema) နှစ်မျိုးစလုံးကို ပြသသည့်
အစအဆုံး end-to-end demo ဖြစ်သည်။

Firmware သည် sinusoidal လှိုင်း signal (``position = amplitude * sin(2 * pi * f * t)``) ကို ဖန်တီးပြီး
real-time တွင် လှိုင်း amplitude ကို ချိန်ညှိရန် command များကို လက်ခံသည်။

.. code-block:: text

    ┌─────────────────────────────────┐                       ┌──────────────────────────────────────────────┐
    │ ESP32-S3 (Zephyr)               │   Zenoh (tcp/7447)    │ Host PC (ROS 2)                              │
    │                                 │ <───────────────────> │                                              │
    │ - sine_wave_tier1 (ROS 2 CDR)   │  Wi-Fi / USB CDC ECM  │ • rqt_plot / ros2 topic echo                 │
    │ - sine_wave_tier2 (No-CDR POD)  │                       │ • zenbedded_hardware_interface (ros2_control)│
    └─────────────────────────────────┘                       └──────────────────────────────────────────────┘

ဖွဲ့စည်းပုံ ပုံစံများ
---------------------

- **Tier 1 (``sine_wave_tier1``)**:
  - ``JointStateCodec`` (``sensor_msgs/msg/JointState``) နှင့် ``JointCommandCodec`` (``control_msgs/msg/JointCommand``) ဖြင့် စံ ROS 2 message များကို ထည့်သွင်းသည်။
  - Host PC တွင် custom hardware interface မလိုဘဲ စံ ROS 2 node၊ CLI command (``ros2 topic echo``) နှင့် ``rqt_plot`` နှင့် တိုက်ရိုက် သဟဇာတဖြစ်သည်။
  - Host-side ``sine_wave_tier1`` C++ commander node (50 Hz) နှင့် တွဲသုံးသည်။

- **Tier 2 (``sine_wave_tier2``)**:
  - ``interface_schema.yaml`` မှ ထုတ်လုပ်သော zero-copy packed numeric C struct အသုံးပြုသည်။
  - ချောမွေ့သော ``ros2_control`` ပေါင်းစည်းမှုအတွက် ``zenbedded_hardware_interface`` နှင့် တိုက်ရိုက် ဆက်သွယ်သည်။
  - Host-side ``sine_wave_tier2`` (``SineWaveTier2Controller``) controller plugin (50 Hz) နှင့် တွဲသုံးသည်။

Hardware ပံ့ပိုးမှု
-----------------

.. list-table::
   :header-rows: 1
   :widths: 30 35 35

   * - ဘုတ်ချပ်
     - ပစ်မှတ် အမျိုးအစား
     - ပံ့ပိုးသော Transport
   * - **ESP32-S3 DevKitC**
     - ``esp32s3_devkitc/esp32s3/procpu``
     - USB CDC ECM (``-S cdc-ecm``), Wi-Fi (``-S wifi``) သို့မဟုတ် Dual Transport (``-S cdc-ecm -S wifi``)

လိုအပ်ချက်များ & Zenoh Router
----------------------------

Host PC တွင် Zenoh router ကို စတင်ပါ:

.. code-block:: bash

    export RMW_IMPLEMENTATION=rmw_zenoh_cpp
    export ZENOH_CONFIG_OVERRIDE='mode="peer";listen/endpoints=["tcp/0.0.0.0:7447"]'
    export RUST_LOG=zenoh=debug
    ros2 run rmw_zenoh_cpp rmw_zenohd

.. note::

    ဤ demo အတွက် ROS 2 command လုပ်သော host terminal တိုင်း (router၊ launch file،
    ``ros2 topic`` CLI) တွင် ``export RMW_IMPLEMENTATION=rmw_zenoh_cpp`` လိုအပ်သည်။
    အမြဲသုံးရန် ၎င်းကို ``~/.bashrc`` တွင် ထည့်ပါ။

Firmware Target Locator ကို ပြင်ဆင်ခြင်း
----------------------------------------

Firmware ၏ မူလတန်ဖိုးသည် ``prj.conf`` တွင် ``127.0.0.1:7447`` ဖြစ်သည်။

- **USB CDC ECM**: USB carrier စတင်သည့်အခါ static peer IP ``192.0.2.1:7447`` ကို အလိုအလျောက် အသုံးပြုသည်။
- **Wi-Fi**: Local network တွင် host PC ၏ IP address လိုအပ်သည် (Linux တွင် ``ip addr``၊ Windows တွင် ``ipconfig`` ဖြင့် ရှာပါ)။

ကွန်ယက် IP ကို version control တွင် မထည့်ရန် host IP ကို ``extra.conf`` file မှ ပေးပါ။

.. code-block:: ini

    CONFIG_ZENBEDDED_ZENOH_LOCATOR="127.0.0.1:7447"

Build လုပ်ရာတွင် ``-- -DEXTRA_CONF_FILE=extra.conf`` ကို ထည့်ပေးပါ။ *(နောက်တစ်နည်းမှာ local testing အတွင်း prj.conf ကို တိုက်ရိုက် ပြင်နိုင်သည်)*။

Firmware ကို Build နှင့် Flash လုပ်ခြင်း
--------------------------------------

ESP32-S3 DevKitC အတွက် အောက်ပါ command များကို ``zenbedded`` repository ၏ root မှ လုပ်ဆောင်ပါ
(demo path များကို ၎င်းနှင့် ဆက်စပ်ထားသည်)။

.. code-block:: bash

    # နည်းလမ်း A: ကြိုးတပ် USB CDC ECM (USB ပေါ် Ethernet)
    west build -b esp32s3_devkitc/esp32s3/procpu demos/sine_wave/sine_wave_tier1 -p always -S cdc-ecm
    west flash

    # နည်းလမ်း B: ကြိုးမဲ့ Wi-Fi
    west build -b esp32s3_devkitc/esp32s3/procpu demos/sine_wave/sine_wave_tier1 -p always -S wifi -- -DEXTRA_CONF_FILE=extra.conf
    west flash

    # နည်းလမ်း C: Dual Transport တပြိုင်နက် (USB CDC ECM ဦးစားပေး + Wi-Fi fallback)
    west build -b esp32s3_devkitc/esp32s3/procpu demos/sine_wave/sine_wave_tier1 -p always -S cdc-ecm -S wifi -- -DEXTRA_CONF_FILE=extra.conf
    west flash

Tier 2 အတွက် အထက်ပါ build command ရှိ ``sine_wave_tier1`` ကို ``sine_wave_tier2`` ဖြင့် ပြောင်းပါ။

Wi-Fi Configure လုပ်ခြင်း (Wi-Fi Build များသာ)
-----------------------------------------------

Serial monitor (ဥပမာ ``tio /dev/ttyACM1``) ဖွင့်ပြီး Wi-Fi credential ထည့်ပါ။

.. code-block:: text

    wifi cred add -s "<MY_WIFI_SSID>" -k 1 -p "<MY_WIFI_PASSWORD>"
    wifi cred auto_connect

Credential များသည် power cycle ကျော်လွန်၍လည်း NVS တွင် ရှိနေမည်။

Host Controller နှင့် Visualization လည်ပတ်ခြင်း
------------------------------------------------

ROS 2 workspace ကို build လုပ်ပါ:

.. code-block:: bash

    cd <ros2_ws>
    colcon build --packages-select zenbedded_sine_wave zenbedded_hardware_interface
    source install/setup.bash

Tier 1 လုပ်ဆောင်မှု (ROS 2 CDR)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Tier 1 commander နှင့် live visualization ကို launch လုပ်ပါ:

.. code-block:: bash

    ros2 launch zenbedded_sine_wave sine_wave.launch.py tier:=1

၎င်းသည် အောက်ပါအရာများကို launch လုပ်သည်။

1. ``sine_wave_tier1`` (50 Hz ဖြင့် ``control_msgs/msg/JointCommand`` publish လုပ်သော C++ commander)။
2. အလိုအလျောက် graph ဖော်သည့် ``rqt_plot``:
   - ``/zenbedded/sine_wave/state/position[0]`` (firmware sine လှိုင်း)
   - ``/zenbedded/sine_wave/cmd/values[0]`` (command လုပ်ထားသော amplitude)

Tier 2 လုပ်ဆောင်မှု (ros2_control)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Tier 2 ``ros2_control`` stack နှင့် introspection plot ကို launch လုပ်ပါ:

.. code-block:: bash

    ros2 launch zenbedded_sine_wave sine_wave.launch.py tier:=2

၎င်းသည် အောက်ပါအရာများကို launch လုပ်သည်။

1. (``ZenbeddedHardware`` interface ပါသော) ``robot_state_publisher`` နှင့် ``ros2_control_node``။
2. ``joint_state_broadcaster`` နှင့် ``sine_wave_tier2`` (50 Hz controller plugin)။
3. Introspection signal များကိုသာ ပစ်မှတ်ထားသော ``rqt_plot``:
   - ``/controller_manager/introspection_data/values/values[4]`` (``state_interface.sine_wave/position``)
   - ``/controller_manager/introspection_data/values/values[5]`` (``command_interface.sine_wave/amplitude``)
   *(မှတ်ချက်: index 0–3 ကို async publisher diagnostic counter အတွက် ``pal_statistics`` က သီးသန့်ထားရှိသည်)။*

Launch Argument များ
~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :header-rows: 1
   :widths: 25 35 40

   * - Argument
     - မူလတန်ဖိုး
     - ဖော်ပြချက်
   * - ``tier``
     - ``1``
     - Architecture tier: ROS 2 CDR topic အတွက် ``'1'``၊ ``ros2_control`` hardware interface အတွက် ``'2'``
   * - ``use_rqt_plot``
     - ``true``
     - ``rqt_plot`` GUI ကို စတင်သည် (headless / terminal-only execution အတွက် ``false``)
   * - ``introspection_topic``
     - ``/controller_manager/introspection_data/values``
     - Tier 2 ``rqt_plot`` အတွက် အခြေခံ introspection topic

အဆင်ပြေစေသော Launch Alias များ
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Dedicated shorthand launch file များကိုလည်း အသုံးပြုနိုင်သည်။

.. code-block:: bash

    # Tier 1 လည်ပတ်ရန်
    ros2 launch zenbedded_sine_wave sine_wave_tier1.launch.py

    # Tier 2 လည်ပတ်ရန်
    ros2 launch zenbedded_sine_wave sine_wave_tier2.launch.py

လက်ဖြင့် စမ်းသပ်ခြင်း & CLI စစ်ဆေးခြင်း
---------------------------------------

Publish လုပ်ထားသော state ကို real-time echo လုပ်ပါ။

.. code-block:: bash

    ros2 topic echo /zenbedded/sine_wave/state

လက်ဖြင့် amplitude command publish လုပ်ပါ (Tier 1):

.. code-block:: bash

    ros2 topic pub -1 /zenbedded/sine_wave/cmd control_msgs/msg/JointCommand "{header: {frame_id: 'sine_wave'}, joint_names: ['sine_wave'], interface_name: 'amplitude', values: [12.5]}"

Host Time Synchronization (Chrony တပ်ဆင်ခြင်း)
----------------------------------------------

Tier 1 တွင် microcontroller သည် timestamp ကို ``header.stamp`` တွင် ထည့်သွင်းထားသော
စံ ``sensor_msgs/msg/JointState`` message များကို publish လုပ်သည်။
Time-axis offset မရှိဘဲ state နှင့် command topic တို့ကို တစ်ပြိုင်နက် chart ပုံဖော်ရန်
``rqt_plot`` ကဲ့သို့ ROS 2 tool များအတွက် microcontroller clock ကို host Unix epoch clock နှင့် sync လုပ်ရမည်။

Firmware သည် boot တွင် Zephyr ၏ SNTP client အသုံးပြုပြီး လက်ရှိ transport locator
(ဥပမာ USB CDC ECM ပေါ်ရှိ ``192.0.2.1`` သို့မဟုတ် host Wi-Fi IP) မှ host IP address ကို ရယူကာ
POSIX ``CLOCK_REALTIME`` ကို ပြင်ဆင်သည်။

Host တွင် Chrony ကို Configure လုပ်ခြင်း
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Host laptop တွင် Chrony ကို ထည့်သွင်းပါ။

   .. code-block:: bash

       sudo apt install chrony

2. အောက်ပါစာကြောင်းများကို ``/etc/chrony/chrony.conf`` တွင် ထည့်၍ USB CDC subnet
   နှင့် local network မှ NTP client တောင်းဆိုချက်များကို ခွင့်ပြုပါ။

   .. code-block:: text

       # USB CDC ECM subnet မှ NTP query ကို ခွင့်ပြုပါ
       allow 192.0.2.0/24

       # Local LAN / Wi-Fi subnet မှ query ကို ခွင့်ပြုပါ
       allow 127.0.0.1

       # Internet upstream ချိတ်ဆက်မထားချိန်တွင်လည်း local time ကို ပေးပါ
       local stratum 10

   ESP32 က NTP server သို့ ချိတ်ဆက်နိုင်ရန် ``127.0.0.1`` ကို
   (``ip addr`` ဖြင့် တွေ့မြင်ရသည့်) သင့် Wi-Fi subnet ဖြင့် အစားထိုးပါ။

3. Chrony ကို systemd service အဖြစ် နောက်ခံတွင် အမြဲလည်ပတ်စေပါ။

   .. code-block:: bash

       sudo systemctl enable --now chrony
       sudo systemctl restart chrony

4. Chrony လည်ပတ်နေပြီး time ပေးနေကြောင်း စစ်ဆေးပါ။

   .. code-block:: bash

       chronyc tracking
