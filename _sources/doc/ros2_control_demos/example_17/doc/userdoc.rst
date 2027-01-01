:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_17/doc/userdoc.rst

.. _ros2_control_demos_example_17_userdoc:

ဥပမာ ၁၇: Diagnostics နှင့် status message ထုတ်ပြန်သော Hardware Component ပါသော RRBot
========================================================================================

ဤဥပမာသည် ``ros2_control`` framework အတွင်းရှိ ROS 2 လုပ်ဆောင်ချက်များဖြင့် hardware component တစ်ခုမှ diagnostics နှင့် status message များကို မည်သို့ ထုတ်ပြန်မည်ကို ပြသသည်။

ဤဥပမာသည် အခြေခံအားဖြင့် Example 1 နှင့် တူသော်လည်း status information ထုတ်ပြန်ရန် နည်းလမ်းသုံးမျိုးကို ပြသသော ပြုပြင်ထားသော hardware interface plugin ပါဝင်သည်-

1. မူလ node ပေါ်ရှိ စံ ``diagnostic_updater`` ကို အသုံးပြု၍ ``/diagnostics`` topic သို့ ထုတ်ပြန်ခြင်း။
2. Controller Manager၏ Executor ဖြင့် ပုံမှန်မဟုတ်သော သီးခြား topic တစ်ခုသို့ ထုတ်ပြန်ရန် custom ROS 2 node ထည့်ခြင်း။
3. framework က စီမံသော မူလ publisher ကို အသုံးပြု၍ ``HardwareStatus`` message ဖြင့် ထုတ်ပြန်ခြင်း။ structured message ထုတ်ပြန်လိုပါက ဤနည်းကို အကြံပြုသည်။

မှတ်ချက်: အထက်ဖော်ပြထားသော structured message များသည် `hardware_status roadmap <https://github.com/ros-controls/roadmap/blob/master/design_drafts/hardware_status.md>`__ ကို ရည်ညွှန်းသည်။

အသေးစိတ်အတွက် :ref:`Diagnostic Publisher အကောင်အထည်ဖော်မှုအသေးစိတ် <diagnostic_publisher_implementation>` နှင့် :ref:`Hardware Status Publisher အကောင်အထည်ဖော်မှုအသေးစိတ် <hardware_status_publisher_implementation>` ကို ကြည့်ပါ။

*example_17* အတွက် hardware interface plugin တွင် interface တစ်ခုသာ ပါဝင်အကောင်အထည်ဖော်ထားသည်။

* ဆက်သွယ်မှုကို robot control box နှင့် ဆက်သွယ်ရန် proprietary API ဖြင့် လုပ်ဆောင်သည်။
* joint အားလုံး၏ ဒေတာကို တစ်ပြိုင်နက် ဖလှယ်သည်။
* ဥပမာ- KUKA RSI

*RRBot* URDF ဖိုင်များကို ``description/urdf`` ဖိုင်တွဲတွင် တွေ့နိုင်သည်။

.. include:: ../../doc/run_from_docker.rst

သင်တန်းအဆင့်များ
--------------------------
Example 1 နှင့်အလားတူ အခြေခံအဆင့်များကို လိုက်နာပါ။ အသေးစိတ်ကို အောက်တွင် ကြည့်နိုင်သည်-
:ref:`ဥပမာ ၁: RRBot System Position Only <ros2_control_demos_example_1_userdoc>`။

ဤသင်တန်းသည် မတူညီသော နည်းလမ်းနှစ်မျိုးဖြင့် diagnostics ထုတ်ပြန်သော hardware interface ပါဝင်ခြင်းဖြင့် ကွဲပြားသည်-

1. hardware component အတွက် **မူလ node** ကို အလိုအလျောက် ပေးထားသည်။ structured diagnostic data ထုတ်ပြန်ရန် ၎င်း node ပေါ်ရှိ စံ ``diagnostic_updater`` library ကို အသုံးပြုသည်။
2. hardware interface အတွင်း **custom ROS 2 node** ကို ဖန်တီးပြီး controller manager ပေးသော executor တွင် ထည့်သည်။ ၎င်းသည် diagnostic မဟုတ်သော topic များအတွက် အသုံးဝင်သည့် ပိုမိုလက်ဖြင့်ထိန်းသော နည်းလမ်းကို ပြသသည်။

အပြင်-

3. :ref:`Hardware Status Publisher အကောင်အထည်ဖော်မှုအသေးစိတ် <hardware_status_publisher_implementation>` တွင် အသေးစိတ်ဖော်ပြထားသော အဆင့်များဖြင့် **မူလ publisher** ကို အလိုအလျောက် ဖန်တီးသည်။

Node နှင့် topic များ-

- မူလ node (``diagnostic_updater`` မှတဆင့်)-

  - hardware component အမည်ဖြင့် သတ်မှတ်သည် (ဥပမာ ``/RRBot``)။
  - စံ ``/diagnostics`` topic သို့ အချိန်အလိုက် ထုတ်ပြန်သည်။
  - ``diagnostic_msgs/msg/DiagnosticArray`` message type ကို အသုံးပြုသည်။

- Custom node-

  - ``<hardware_name>_custom_node`` ဟု အမည်ပေးသည် (ဥပမာ ``/rrbot_custom_node``)။
  - ``/rrbot_custom_status`` topic တွင် ထုတ်ပြန်သည်။
  - ``std_msgs/msg/String`` message type ကို အသုံးပြုသည်။
  - ၂ စက္ကန့်တစ်ကြိမ် message ပို့သည်။

- မူလ Publisher-

  - ``/rrbot/hardware_status`` topic တွင် ထုတ်ပြန်သည်။
  - ``control_msgs/msg/HardwareStatus`` message type ကို အသုံးပြုသည်။
  - ros2_control tag ရှိ ``status_publish_rate`` parameter ဖြင့် သတ်မှတ်ထားသောနှုန်းဖြင့် message ပို့သည်။

Node များ လုပ်ဆောင်နေပြီး diagnostics ကောင်းစွာထုတ်ပြန်နေကြောင်း စစ်ရန်-

.. tabs::

   .. group-tab:: Local

      .. code-block:: shell

         # List available nodes
         ros2 node list

         # You should see something like:
         # /rrbot           (the default node)
         # /rrbot_custom_node (the custom node)
         # /controller_manager
         # /robot_state_publisher

         # List topics and confirm diagnostics topics are available
         ros2 topic list

         # Confirm message type of the diagnostics topic
         ros2 topic info /diagnostics
         # Should show: diagnostic_msgs/msg/DiagnosticArray

         # Confirm message type of the custom status topic
         ros2 topic info /rrbot_custom_status
         # Should show: std_msgs/msg/String

         # Confirm message type of the default publisher topic
         ros2 topic info /rrbot/hardware_status
         # Should show: control_msgs/msg/HardwareStatus

         # Echo the raw messages published by the default node
         ros2 topic echo /diagnostics

         # Echo the messages published by the custom node
         ros2 topic echo /rrbot_custom_status

         # Echo the messages published by default publisher
         ros2 topic echo /rrbot/hardware_status

   .. group-tab:: Docker

      အလုပ်လုပ်နေသော container shell ကို ဦးစွာ ဝင်ပါ-

      .. code-block:: shell

         docker exec -it ros2_control_demos ./entrypoint.sh bash

      ထို့နောက် container အတွင်း တူညီသော command များကို လုပ်ဆောင်ပါ-

      .. code-block:: shell

         ros2 node list
         ros2 topic info /diagnostics
         ros2 topic info /rrbot_custom_status
         ros2 topic info /rrbot/hardware_status
         ros2 topic echo /diagnostics
         ros2 topic echo /rrbot_custom_status
         ros2 topic echo /rrbot/hardware_status

Echo လုပ်ထားသော message များက အောက်ပါအတိုင်းမျိုး ဖြစ်မည်-

.. code-block:: yaml

   # From /diagnostics (showing the default node's output)
   header:
     stamp:
       sec: 1678886401
       nanosec: 123456789
   status:
   - level: 0
     name: "RRBot"
     message: "Hardware is OK"
     hardware_id: ""
     values: []

.. code-block:: shell

   # From /rrbot_custom_status (showing the custom node's output)
   data: RRBot 'RRBot' custom node is alive at 1751087597.146549

.. code-block:: yaml

   # From /rrbot/hardware_status (showing the default publisher's output)
    header:
      stamp:
        sec: 1007
        nanosec: 560488417
      frame_id: ''
    hardware_id: RRBot
    hardware_device_states:
    - header:
        stamp:
          sec: 1761387923
          nanosec: 368924291
        frame_id: joint1
      device_id: joint1
      hardware_status:
      - health_status: 1
        error_domain: []
        operational_mode: 2
        power_state: 3
        connectivity_status: 0
        manufacturer: ''
        model: ''
        firmware_version: ''
        state_details:
        - key: position_state
          value: '0.000000'
      canopen_states: []
      ethercat_states: []
      vda5050_states: []
    - header:
        stamp:
          sec: 1761387923
          nanosec: 368970350
        frame_id: joint2
      device_id: joint2
      hardware_status:
      - health_status: 1
        error_domain: []
        operational_mode: 2
        power_state: 3
        connectivity_status: 0
        manufacturer: ''
        model: ''
        firmware_version: ''
        state_details:
        - key: position_state
          value: '0.000000'
      canopen_states: []
      ethercat_states: []
      vda5050_states: []

.. note::

  custom diagnostics node နှင့် ယင်း၏ timer များကို executor ကို hardware component သို့ အောင်မြင်စွာ ပေးပို့ထားမှသာ ဖန်တီးသည်။ topic သို့မဟုတ် node မမြင်ရပါက hardware plugin ကို ကောင်းစွာအကောင်အထည်ဖော်ထားပြီး controller manager က executor ပေးနေကြောင်း သေချာပါစေ။
.. _hardware_status_publisher_implementation:

Hardware Status Publisher အကောင်အထည်ဖော်မှု အသေးစိတ်
-------------------------------------------------------
**၁. Framework စီမံသော Status Publisher အသုံးပြုခြင်း (HardwareStatus Message အတွက် အကြံပြု)**

   ``ros2_control`` framework က ``control_msgs/msg/HardwareStatus`` message မှတဆင့် စံ hardware status ထုတ်ပြန်ရန် built-in၊ real-time safe နည်းလမ်းကို ပေးသည်။ ၧင်းသည် အသေးစိတ် status message များပေးရန် အရိုးရှင်းဆုံးနှင့် ခိုင်မာဆုံးနည်းဖြစ်သည်။ hardware component တွင် virtual method နှစ်ခု အကောင်အထည်ဖော်ခြင်းဖြင့် ဖွင့်နိုင်သည်။

   a. **init_hardware_status_message ကို override လုပ်ခြင်း**: initialization ကာလတွင် တစ်ကြိမ်သာ ခေါ်သော non-realtime method ဖြစ်သည်။ status message၏ **static structure** သတ်မှတ်ရန် override လုပ်ရမည်။ ၎င်းတွင် ``hardware_id`` သတ်မှတ်ခြင်း၊ ``hardware_device_states`` vector အရွယ်ပြောင်းခြင်း၊ device တစ်ခုစီအတွက် မိမိ၏ status vector (ဥပမာ ``generic_hardware_status``) အရွယ်ပြောင်းခြင်းနှင့် ``device_id`` ကဲ့သို့ static field များဖြည့်ခြင်း ပါဝင်သည်။

      .. code-block:: cpp

         // In rrbot.hpp, add the override declaration:
         hardware_interface::CallbackReturn init_hardware_status_message(
           control_msgs::msg::HardwareStatus & msg_template) override;

         // In rrbot.cpp
         hardware_interface::CallbackReturn RRBotSystemPositionOnlyHardware::init_hardware_status_message(
           control_msgs::msg::HardwareStatus & msg)
         {
           msg.hardware_id = get_hardware_info().name;
           msg.hardware_device_states.resize(get_hardware_info().joints.size());

           for (size_t i = 0; i < get_hardware_info().joints.size(); ++i)
           {
             msg.hardware_device_states[i].device_id = get_hardware_info().joints[i].name;
             // This example uses one generic status per joint
             msg.hardware_device_states[i].generic_hardware_status.resize(1);
           }
           return hardware_interface::CallbackReturn::SUCCESS;
         }

   b. **update_hardware_status_message ကို override လုပ်ခြင်း**: framework ရှိ internal timer မှ ခေါ်သော real-time safe method ဖြစ်သည်။ ၎င်းကို override လုပ်၍ ကြိုတင်ဖွဲ့ထားသော message ရှိ **dynamic value** များကို ဖြည့်ရမည်။ ယေဘုယျအားဖြင့် hardware ၏ internal state variable များ (``read()`` method တွင် update လုပ်ထားသည်) ကို message field များသို့ မိတ္တူကူးသည်။

      .. code-block:: cpp

         // In rrbot.hpp, add the override declaration:
         hardware_interface::return_type update_hardware_status_message(
           control_msgs::msg::HardwareStatus & msg) override;

         // In rrbot.cpp
         hardware_interface::return_type RRBotSystemPositionOnlyHardware::update_hardware_status_message(
           control_msgs::msg::HardwareStatus & msg)
         {
           for (size_t i = 0; i < get_hardware_info().joints.size(); ++i)
           {
             auto & generic_status = msg.hardware_device_states[i].generic_hardware_status;
             // Example: Map internal state to a standard status field
             double position = get_state(get_hardware_info().joints[i].name + "/position");
             if (std::abs(position) > 2.5) // Arbitrary warning threshold
             {
               generic_status.health_status = control_msgs::msg::GenericState::HEALTH_WARNING;
             }
             else
             {
               generic_status.health_status = control_msgs::msg::GenericState::HEALTH_OK;
             }
             generic_status.operational_mode = control_msgs::msg::GenericState::MODE_AUTO;
             generic_status.power_state = control_msgs::msg::GenericState::POWER_ON;
           }
           return hardware_interface::return_type::OK;
         }

   c. **URDF တွင် ဖွင့်ခြင်း**: publisher ကို active လုပ်ရန် URDF ရှိ ``<hardware>`` tag တွင် ``status_publish_rate`` parameter ထည့်ပါ။ 0.0 သတ်မှတ်ပါက လုပ်ဆောင်ချက် ပိတ်မည်။

      .. code-block:: xml

         <ros2_control name="RRBotSystemPositionOnly" type="system">
           <hardware>
             <plugin>ros2_control_demo_example_17/RRBotSystemPositionOnlyHardware</plugin>
             <param name="status_publish_rate">20.0</param> <!-- Defaults to 0.0 Hz -->
           </hardware>
           ...
         </ros2_control>

      ၎င်းသည် ``/rrbot/hardware_status`` topic တွင် publisher တစ်ခု ဖန်တီးမည်။

.. _diagnostic_publisher_implementation:

Diagnostic Publisher အကောင်အထည်ဖော်မှု အသေးစိတ်
--------------------------------------------------

ဤဥပမာသည် hardware component က ROS 2 ဆက်သွယ်ရေး လုပ်ရန် အကြံပြုသော နည်းလမ်းနှစ်မျိုးကို ပြသသည်- မူလ node ပေါ်တွင် စံ ``diagnostic_updater`` အသုံးပြုခြင်းနှင့် Controller Manager၏ executor တွင် ထည့်သွင်းသော သီးခြား custom node ဖန်တီးခြင်း။

**၁. မူလ Node ဖြင့် ``diagnostic_updater`` အသုံးပြုခြင်း (စံနည်းလမ်း)**

``diagnostic_updater`` library သည် diagnostics ထုတ်ပြန်ရန် စံ ROS 2 tool ဖြစ်သည်။ timer ဖန်တီးခြင်းနှင့် ``/diagnostics`` topic သို့ ထုတ်ပြန်ခြင်းကို အလိုအလျောက် စီမံသဖြင့် ဦးစားပေးနည်းလမ်း ဖြစ်သည်။ ``HardwareComponentInterface`` က မူလ node ကို access လုပ်နိုင်သော ``get_node()`` method ပေးပြီး ၎င်းကို updater သို့ ပေးပို့သည်။

အဓိကအဆင့်များမှာ-

1. **Updater ဖန်တီးခြင်း**: မူလ node ကို ပေးပြီး ``diagnostic_updater::Updater`` ကို instantiate လုပ်ပါ။ updater က ``/diagnostics`` သို့ publisher နှင့် အချိန်ပေါက် timer (မူလ 1 Hz) ကို အတွင်း၌ ဖန်တီးသည်။
2. **Hardware ID သတ်မှတ်ခြင်း**: hardware component အတွက် unique identifier သတ်မှတ်ပါ။
3. **Diagnostic Task ထည့်ခြင်း**: updater ရှိ internal timer က အချိန်အလိုက် ခေါ်မည့် function ထည့်ပါ။ ထို function က hardware လက်ရှိအခြေအနေဖြင့် ``DiagnosticStatusWrapper`` ကို ဖြည့်သည်။

.. code-block:: cpp

  #include "diagnostic_updater/diagnostic_updater.hpp"

  if (get_node())
  {
    updater_ = std::make_shared<diagnostic_updater::Updater>(get_node());
    updater_->setHardwareID(get_hardware_info().name);

    updater_->add(
      get_hardware_info().name + " Status", this, &RRBotSystemPositionOnlyHardware::produce_diagnostics);
  }

  void RRBotSystemPositionOnlyHardware::produce_diagnostics(
    diagnostic_updater::DiagnosticStatusWrapper & stat)
  {
    // Add status summary
    stat.summary(diagnostic_msgs::msg::DiagnosticStatus::OK, "Hardware is OK");
    // Optionally add key-value pairs
    // stat.add("voltage", "24.1V");
  }


**၂. Executor ဖြင့် Custom Node ဖန်တီးခြင်း (အဆင့်မြင့်နည်းလမ်း)**

Diagnostic မဟုတ်သော topic သို့မဟုတ် သီးခြား node identity လိုအပ်သောအခါ hardware component က ကိုယ်ပိုင် node ဖန်တီး၍ Controller Manager၏ executor တွင် ထည့်နိုင်သည်။

1. **Executor ရည်ညွှန်းချက် လက်ခံခြင်း**: hardware interface ရှိ ``on_init`` method ကို ``HardwareComponentInterfaceParams`` လက်ခံသည့် update လုပ်ထားသော signature ဖြင့် အကောင်အထည်ဖော်ထားသည်။ ၎င်း struct တွင် ``ControllerManager``၏ executor သို့ weak pointer ပါဝင်သည်။

.. code-block:: cpp

      // Get Weak Pointer to Executor from HardwareComponentInterfaceParams
      executor_ = params.executor;

2. **Executor ကို လုံခြုံစွာ အသုံးပြုခြင်း**: executor မသုံးမီ ၎င်း၏ ``weak_ptr`` ကို ``shared_ptr`` သို့ "lock" လုပ်ရမည်။ executor မှန်ကန်နေဆဲဖြစ်ကြောင်း သေချာစေရန် အရေးကြီးသော safety check ဖြစ်သည်။

.. code-block:: cpp

      if (auto locked_executor = executor_.lock())
      {
        // ... executor is valid and can be used here ...
      }
      else
      {
        return hardware_interface::CallbackReturn::ERROR;
      }

3. **Node ဖန်တီး၍ ထည့်ခြင်း**: locked scope အတွင်း စံ ``rclcpp::Node`` ဖန်တီးသည်။ ဖန်တီးသော node အသစ်ကို ``ControllerManager``၏ executor တွင် ထည့်သည်။ ၎င်း node ရှိ callback များကို တူညီသော multi-threaded executor ဖြင့် လုပ်ဆောင်နိုင်သည်။

.. code-block:: cpp

      // Inside the `if (auto locked_executor = ...)` block
      custom_status_node_ = std::make_shared<rclcpp::Node>(get_hardware_info().name + "_custom_node");
      locked_executor->add_node(custom_status_node_->get_node_base_interface());


4. **Status Message ထုတ်ပြန်ခြင်း**: custom node အသစ်တွင် publisher နှင့် အချိန်ပေါက် wall timer တစ်ခု ဖန်တီးသည်။ timer callback က status message ကို အချိန်အလိုက် ထုတ်ပြန်ပြီး node က အဓိက control loop နှင့်အတူ လုပ်ဆောင်နေကြောင်း ပြသသည်။

.. code-block:: cpp

      // Inside the `if (auto locked_executor = ...)` block
      custom_status_publisher_ =
        custom_status_node_->create_publisher<std_msgs::msg::String>("rrbot_custom_status", 10);

      custom_status_timer_ = custom_status_node_->create_wall_timer(
        2s, [this](){ /* ... lambda to publish message ... */ });

**၃. (အပို) Custom Publisher ပါသော မူလ Node အသုံးပြုခြင်း**

ဤနည်းကို ဥပမာတွင် အကောင်အထည်မဖော်ထားသော်လည်း အသုံးဝင်သော ရွေးချယ်မှု ဖြစ်သည်။

.. code-block:: cpp

    // Get Default Node added to executor
    auto default_node = get_node();
    if (default_node)
    {
        default_status_publisher_ = default_node->create_publisher<std_msgs::msg::String>("rrbot_default_status", 10);
        using namespace std::chrono_literals;
        default_status_timer_ = default_node->create_wall_timer(2.5s, [this](){ /* ... */ });
    }


real-time control loop ကို မနှောင့်ယှက်ဘဲ ကိုယ်ပိုင် ROS ဆက်သွယ်ရေး လုပ်ရန်လိုသော hardware component များအတွက် ဤပုံစံကို အကြံပြုသည်။

ဤ demo တွင် အသုံးပြုသော ဖိုင်များ
-------------------------

* Launch ဖိုင်: `rrbot.launch.py <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/bringup/launch/rrbot.launch.py>`__
* Controller များ၏ YAML ဖိုင်:

  * `rrbot_controllers.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/bringup/config/rrbot_controllers.yaml>`__
  * `rrbot_jtc.yaml <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/bringup/config/rrbot_jtc.yaml>`__

* URDF ဖိုင်: `rrbot.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/description/urdf/rrbot.urdf.xacro>`__

  * ဖော်ပြချက်: `rrbot_description.urdf.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/urdf/rrbot_description.urdf.xacro>`__
  * ``ros2_control`` tag: `rrbot.ros2_control.xacro <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_1/description/ros2_control/rrbot.ros2_control.xacro>`__

* RViz ပြင်ဆင်သတ်မှတ်မှု: `rrbot.rviz <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/rrbot/rviz/rrbot.rviz>`__
* ဟာ့ဒ်ဝဲ interface plugin: `rrbot.cpp <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_17/hardware/rrbot.cpp>`__


ဤ demo မှ controller များ
--------------------------
  * ``Joint State Broadcaster`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/joint_state_broadcaster>`__): :ref:`doc <joint_state_broadcaster_userdoc>`
  * ``Forward Command Controller`` (`ros2_controllers repository <https://github.com/ros-controls/ros2_controllers/tree/{REPOS_FILE_BRANCH}/forward_command_controller>`__): :ref:`doc <forward_command_controller_userdoc>`
