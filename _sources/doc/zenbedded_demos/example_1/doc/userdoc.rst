:github_url: https://github.com/ros-controls/zenbedded_demos/blob/{REPOS_FILE_BRANCH}/example_1/doc/userdoc.rst

.. _example_1_servo_joint:

======================
နမူနာ ၁: Servo Joint
=====================

ROS 2 မှ Zenoh ပေါ်တွင် hobby servo ကို မောင်းနှင်သော အနည်းဆုံး end-to-end demo ဖြစ်သည်။
Zephyr RTOS လည်ပတ်သော ESP32-S3 တွင် **Tier 1** (native ROS 2 CDR message) နှင့်
**Tier 2** (``ros2_control`` အတွက် packed numeric schema) နှစ်မျိုးစလုံးကို ပြသသည်။

Tier နှစ်မျိုးစလုံးသည် မူလအတိုင်း servo position ကို host-side sweep profile တူတူဖြင့်
``0`` နှင့် ``pi`` radian ကြားတွင် ရွေ့လျားစေသော်လည်း မတူညီသော মাধ্যমများဖြင့် လုပ်ဆောင်သည်။

- **Tier 1** သည် ``control_msgs/msg/JointCommand`` ကို firmware topic သို့ တိုက်ရိုက် publish လုပ်သည်။
- **Tier 2** သည် ``zenbedded_hardware_interface`` မှတစ်ဆင့် တပ်ဆင်ထားသော
  ``joint_trajectory_controller/JointTrajectoryController`` action interface ကို မောင်းနှင်သည်။

.. code-block:: text

   ┌──────────────────────────────────────┐                       ┌──────────────────────────────────────────────┐
   │ ESP32-S3 (Zephyr)                    │   Zenoh (tcp/7447)    │ Host PC (ROS 2)                              │
   │                                      │ <───────────────────> │                                              │
   │ • example_1_tier1 (ROS 2 CDR)        │  Wi-Fi / USB CDC ECM  │ • example_1_tier1_sweep / rqt_plot           │
   │ • example_1_tier2 (packed schema)    │                       │ • ros2_control + JTC + example_1_tier2_sweep │
   │ • PWM servo (GPIO4)                  │                       │ • zenbedded_hardware_interface               │
   └──────────────────────────────────────┘                       └──────────────────────────────────────────────┘

ဝါယာကြိုးချိတ်ပုံ (ESP32-S3 DevKitC)
------------------------------------

.. list-table::
   :header-rows: 1
   :widths: 45 55

   * - Servo
     - ESP32-S3
   * - အချက်ပြ (လိမ္မော်/အဝါ)
     - GPIO4
   * - VCC (red)
     - 5V (ပြင်ပဖြည့်စွက်အားဖြင့် သုံးရန် အကြံပြု)
   * - GND (brown/black)
     - GND (common)

.. image:: pinout.jpg
   :alt: ESP32-S3 servo wiring pinout
   :width: 480

Firmware ပရိုဂရမ်
----------------

Tier 1 သည် typed ROS 2 ``JointCommand``/``JointState`` message အသုံးပြုပြီး
Tier 2 သည် packed ``ros2_control`` interface schema အသုံးပြုသည်။
``cdc-ecm`` နှင့် ``wifi`` snippet များသည် Zenoh transport ကို ရွေးချယ်ပြီး Tier နှစ်မျိုးစလုံးတွင် အသုံးပြုနိုင်သည်။
Firmware app နှစ်မျိုးစလုံးတွင် enable လုပ်ထားပါက USB CDC ECM ကို အရင် စမ်းပြီးနောက် Wi-Fi သို့ ပြောင်းသည်။

USB CDC ECM ဖြင့် Tier 1 build:

.. code-block:: bash

   west build -b esp32s3_devkitc/esp32s3/procpu zenbedded_demos/example_1/example_1_tier1 -p always -S cdc-ecm
   west flash

Wi-Fi ဖြင့် Tier 2 build:

.. code-block:: bash

   west build -b esp32s3_devkitc/esp32s3/procpu zenbedded_demos/example_1/example_1_tier2 -p always -S wifi
   west flash

Wi-Fi build အတွက် Zephyr shell တွင် credential သတ်မှတ်ပါ:

.. code-block:: text

   wifi cred add -s "<SSID>" -k 1 -p "<PASS>"
   wifi cred auto_connect

Firmware ``prj.conf`` တွင် ``CONFIG_ZENBEDDED_ZENOH_LOCATOR="<HOST_IP>:7447"`` ကို သတ်မှတ်ပြီး
``example_1_ros/urdf/example_1.urdf`` တွင် ``zenoh_endpoint`` ကို ``tcp/<HOST_IP>:7447`` သို့ သတ်မှတ်ပါ။
``<HOST_IP>`` သည် Zenoh router လည်ပတ်သော host ဖြစ်သည်။

Host တပ်ဆင်ခြင်း
----------------

Zenoh router ကို စတင်ပါ:

.. code-block:: bash

   export RMW_IMPLEMENTATION=rmw_zenoh_cpp
   ros2 run rmw_zenoh_cpp rmw_zenohd

Workspace ကို build နှင့် source လုပ်ပါ:

.. code-block:: bash

   cd <ros2_ws>
   colcon build --packages-select zenbedded_example_1 zenbedded_hardware_interface
   source install/setup.bash
   export RMW_IMPLEMENTATION=rmw_zenoh_cpp

Demo လည်ပတ်ခြင်း
----------------

Launch နှစ်မျိုးစလုံးသည် မူလအတိုင်း ``0`` နှင့် ``pi`` radian ကြားကို sweep လုပ်သည်။

Tier 1 သည် ``JointCommand`` ကို တိုက်ရိုက် publish လုပ်ပြီး command/state ကို graph ပုံဖော်သည်။

.. code-block:: bash

   ros2 launch zenbedded_example_1 example_1_tier1.launch.xml

Tier 2 သည် ``ros2_control``၊ ``zenbedded_hardware_interface`` နှင့် JTC action client ကို အသုံးပြုသည်။

.. code-block:: bash

   ros2 launch zenbedded_example_1 example_1_tier2.launch.xml

Launch Argument များ
~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :header-rows: 1
   :widths: 25 20 55

   * - Argument
     - မူလတန်ဖိုး
     - ဖော်ပြချက်
   * - ``use_sweep``
     - ``true``
     - အလိုအလျောက် 0 မှ ``pi`` sweep node ကို လည်ပတ်စေသည်
   * - ``use_rqt_plot``
     - ``true``
     - command/state မြင်ကွင်းအတွက် ``rqt_plot`` ကို စတင်သည်

လက်ဖြင့် ထိန်းချုပ်ခြင်း
------------------------

လက်ဖြင့် command ပို့ရန် အလိုအလျောက် sweep ကို ``use_sweep:=false`` ဖြင့် ပိတ်ပါ။
Launch တစ်ခုစီကို terminal တစ်ခုတွင် လည်ပတ်ပြီး အောက်ပါ command ကို terminal အမှားတစ်ခုတွင် လုပ်ဆောင်ပါ။

လက်ဖြင့် Tier 1 command (radian):

.. code-block:: bash

   ros2 launch zenbedded_example_1 example_1_tier1.launch.xml use_sweep:=false

.. code-block:: bash

   ros2 topic pub -1 /zenbedded/example_1/cmd control_msgs/msg/JointCommand "{header: {frame_id: 'servo_joint'}, joint_names: ['servo_joint'], interface_name: 'position', values: [1.57]}"

လက်ဖြင့် Tier 2 command (radian, JTC မှတစ်ဆင့်):

.. code-block:: bash

   ros2 launch zenbedded_example_1 example_1_tier2.launch.xml use_sweep:=false

.. code-block:: bash

   ros2 action send_goal /servo_position_controller/follow_joint_trajectory control_msgs/action/FollowJointTrajectory "{trajectory: {joint_names: ['servo_joint'], points: [{positions: [1.57], time_from_start: {sec: 1}}]}}"
