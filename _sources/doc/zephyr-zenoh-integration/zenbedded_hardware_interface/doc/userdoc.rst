:github_url: https://github.com/ros-controls/zenbedded/blob/{REPOS_FILE_BRANCH}/zenbedded_hardware_interface/doc/userdoc.rst

.. _zenbedded_hardware_interface_userdoc:

zenbedded_hardware_interface
============================

Zenoh မှတစ်ဆင့် microcontroller များနှင့် ဆက်သွယ်သော ``ros2_control`` ``SystemInterface`` implementation ဖြစ်သည်။
Zenoh subscriber မှ sensor state ကို ဖတ်ပြီး joint command ကို Zenoh publisher သို့ ရေးသည်။


တပ်ဆင်ခြင်း
-------------

Workspace ကို ``colcon`` ဖြင့် source မှ build လုပ်ပါ:

.. code:: bash

   mkdir -p ~/zephyr_zenoh_ws/src
   cd ~/zephyr_zenoh_ws/src
  git clone git@github.com:ros-controls/zenbedded.git
   cd ~/zephyr_zenoh_ws
   rosdep install --from-paths src --ignore-src -r -y
   colcon build


လုပ်ဆောင်ချက်များ
----------------

- Agent-less ဆက်သွယ်မှု -- MCU တွင် ROS 2 bridge process မလိုအပ်ပါ
- ``realtime_tools::RealtimeThreadSafeBox`` အသုံးပြုသည့် real-time safe state buffer
- Host နှင့် firmware အကြား wire-format သဟဇာတဖြစ်စေရန်
  (``zenbedded_transport`` မှတစ်ဆင့်) YAML-driven interface schema
- ပြင်ဆင်နိုင်သော Zenoh endpoint၊ mode (client/peer) နှင့် topic key
- Schema YAML မှ interface များကို dynamic အဖြစ် ကြေညာသည်


Parameter များ
---------------

အောက်ပါ parameter များကို ``ros2_control`` URDF ``<param>`` tag များမှ ဖတ်သည်။

.. list-table::
   :header-rows: 1

   * - Parameter
     - အမျိုးအစား
     - လိုအပ်မှု
     - မူလတန်ဖိုး
     - ဖော်ပြချက်
   * - ``zenoh_endpoint``
     - string
     - yes
     - --
     - Zenoh endpoint (ဥပမာ ``tcp/127.0.0.1:7447``)
   * - ``state_topic``
     - string
     - yes
     - --
     - MCU state publication အတွက် Zenoh key expression
   * - ``command_topic``
     - string
     - yes
     - --
     - Host command publication အတွက် Zenoh key expression
   * - ``schema_path``
     - string
     - yes
     - --
     - Interface schema YAML file တည်နေရာ
   * - ``zenoh_mode``
     - string
     - no
     - ``"client"``
     - Zenoh session mode (``"client"`` သို့မဟုတ် ``"peer"``)

နမူနာ URDF snippet:

.. code:: xml

   <ros2_control name="ZenbeddedSystem" type="system">
     <hardware>
       <plugin>zenbedded::ZenbeddedHardware</plugin>
       <param name="zenoh_endpoint">tcp/192.168.1.100:7447</param>
       <param name="zenoh_mode">client</param>
       <param name="state_topic">rt/robot/state</param>
       <param name="command_topic">rt/robot/command</param>
       <param name="schema_path">$(find zenbedded_hardware_interface)/config/interface_schema.yaml</param>
     </hardware>
     <joint name="motor_arm">
       <state_interface name="position"/>
       <command_interface name="position"/>
     </joint>
     <joint name="pendulum_axis">
       <state_interface name="position"/>
     </joint>
   </ros2_control>


နမူနာ schema (``config/interface_schema.yaml``)
------------------------------------------------

.. code:: yaml

   state_interfaces:
     motor_arm:
       position: float32
     pendulum_axis:
       position: float32
   command_interfaces:
     motor_arm:
       position: float32

၎င်းသည် ``zenbedded_transport`` မှတစ်ဆင့် အောက်ပါ packed C struct ကို ထုတ်ပေးသည်။

.. code:: c

   typedef struct {
     float motor_arm_position;
     float pendulum_axis_position;
   } zenbedded_state_t;

   typedef struct {
     float motor_arm_position;
   } zenbedded_command_t;


Real-time safe state access
---------------------------

Zenoh callback မှလာသော state update များကို
``realtime_tools::RealtimeThreadSafeBox<std::vector<uint8_t>>`` တွင် ရေးသွင်းထားသည်။
Network callback ကို ပိတ်ဆို့မထားဘဲ real-time control loop က နောက်ဆုံး state snapshot ကို
ဖတ်နိုင်စေသည်။
