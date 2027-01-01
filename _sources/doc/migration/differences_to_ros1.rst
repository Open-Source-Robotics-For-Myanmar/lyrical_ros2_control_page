.. _diff_to_ros1:

ros_control (ROS 1) နှင့် ကွဲပြားချက်များ
============================================

ဟာ့ဒ်ဝဲဖွဲ့စည်းပုံ - အတန်းအစားများ
----------------------------------

ros_control ဖရိမ်းဝက်သည် မည်သည့်ဟာ့ဒ်ဝဲကိုမဆို ကိုင်တွယ်ရန် ``RobotHW`` class ကို တောင့်တင်းသော ဖွဲ့စည်းပုံအဖြစ် အသုံးပြုပါသည်။
ဤအချက်ကြောင့် sensor, actuator နှင့် tool များကဲ့သို့ ဟာ့ဒ်ဝဲအပိုများကို ရှိပြီးသား ရိုဘော့တွင် ကုဒ်မရေးဘဲ တိုးချဲ့ရန် မဖြစ်နိုင်ပါ။
``CombinedRobotHardware`` က ဤအားနည်းချက်ကို ပြုပြင်ပေးပါသည်။
သို့သော် အထူးသဖြင့် ရိုဘော့များကို ပြင်ပ sensor များနှင့် ပေါင်းစပ်သောအခါ ဤဖြေရှင်းနည်းသည် အကောင်းဆုံးမဟုတ်သေးပါ။

ros2_control ဖရိမ်းဝက်သည် ဟာ့ဒ်ဝဲအမျိုးအစား သုံးမျိုးကို သတ်မှတ်ပါသည်- ``Actuator``, ``Sensor`` နှင့် ``System``။
ဤအခြေခံ component များကို ပေါင်းစပ်အသုံးပြုခြင်းဖြင့် မည်သည့် ရုပ်ပိုင်းဆိုင်ရာ ရိုဘော့ဆဲလ် (ရိုဘော့နှင့် ၎င်းပတ်ဝန်းကျင်) ကိုမဆို ဖော်ပြနိုင်ပါသည်။
ထို့ကြောင့် ရိုဘော့အများအပြား၊ ရိုဘော့- sensor နှင့် ရိုဘော့- gripper ပေါင်းစပ်မှုများကို အလိုအလျောက် ပံ့ပိုးပါသည်။
ဤအကြောင်းကို :ref:`Hardware Components <overview_hardware_components>` အပိုင်းတွင် အသေးစိတ် ဖော်ပြထားပါသည်။

ဟာ့ဒ်ဝဲ ချိတ်ဆက်စနစ်များ
------------------------

ros_control ဖရိမ်းဝက်သည် interface (joint) အမျိုးအစား သုံးမျိုး၊ ဆိုလိုသည်မှာ ``position``, ``velocity`` နှင့် ``effort`` တို့ကိုသာ ခွင့်ပြုပါသည်။ ``RobotHW`` class ကြောင့် ရိုဘော့ကို ထိန်းချုပ်ရန် အခြားအချက်အလက်များကို အသုံးပြုရန် အလွန်ခက်ခဲပါသည်။

ros2_control ချဉ်းကပ်မှုသည် ပုံသေ interface အမျိုးအစားများကို မဖော်ကြွင်းမဲ့ မတောင်းဆိုဘဲ ၎င်းတို့ကို :ref:`ဟာ့ဒ်ဝဲ၏ ဖော်ပြချက် <hardware_description_in_urdf>` တွင် string များအဖြစ် သတ်မှတ်ပါသည်။
စံ controller များ၏ လိုက်ဖက်မှုကို သေချာစေရန် စံ interface များကို `hardware_interface package <https://github.com/ros-controls/ros2_control/blob/master/hardware_interface/include/hardware_interface/types/hardware_interface_type_values.hpp>`__ တွင် ကိန်းသေ (constant) များအဖြစ် သတ်မှတ်ထားပါသည်။

controller များ၏ ဟာ့ဒ်ဝဲအသုံးပြုခွင့်
----------------------------------------------

ros_control တွင် controller များသည် ၎င်းတို့၏ interface (joint) များကို တောင်းဆိုရန် ``RobotHW`` class သို့ တိုက်ရိုက် ဝင်ရောက်နိုင်ခဲ့ပါသည်။
ထို့နောက် ဟာ့ဒ်ဝဲကိုယ်တိုင်က မှတ်ပုံတင်ထားသော interface များနှင့် resource ပဋိပက္ခများကို ကိုင်တွယ်ပေးခဲ့ပါသည်။

ros2_control တွင် ``ResourceManager`` သည် ဖရိမ်းဝက်အတွင်း ရရှိနိုင်သော interface များ၏ အခြေအနေကို စီမံပြီး controller များကို ဟာ့ဒ်ဝဲသို့ ဝင်ရောက်ခွင့်ပေးပါသည်။
ထို့အပြင် controller များသည် ဟာ့ဒ်ဝဲသို့ တိုက်ရိုက် ဝင်ရောက်ခွင့် မရှိတော့ဘဲ ၎င်းတို့၏ interface များကို ``ControllerManager`` တွင် မှတ်ပုံတင်ပါသည်။

ros2_control သို့ ပြောင်းရွှေ့ခြင်း လမ်းညွှန်
===============================================

RobotHardware မှ Component များသို့
------------------------------------
#. ``RobotHW`` ၏ implementation ကို ယခုအသုံးမပြုတော့ပါ။
   ၎င်းကို `SystemInterface`_ class သို့ ပြောင်းရွှေ့သင့်ပြီး ပိုမိုအသေးစိတ်လိုပါက `SensorInterface`_ နှင့် `ActuatorInterface`_ ကို အသုံးပြုပါ။
   သင့်တော်သော မဟာဗျူဟာကို ရွေးချယ်ရန် အထက်ပါ "ဟာ့ဒ်ဝဲ component များ" ဖော်ပြချက်ကို ကြည့်ပါ။
#. သင့်အခြေအနေအတွက် မည်သည့် component အမျိုးအစား သင့်တော်သည်ကို ဆုံးဖြတ်ပါ။ ``RobotHW`` ကို component အများအပြားအဖြစ် ခွဲထုတ်ရန် အဓိပ္ပာယ်ရှိနိုင်ပါသည်။
#. `ActuatorInterface`_, `SensorInterface`_ သို့မဟုတ် `SystemInterface`_ class များကို အောက်ပါအတိုင်း implement လုပ်ပါ-

   #. Constructor တွင် သင့်ဟာ့ဒ်ဝဲနှင့် ဆက်သွယ်ရန် လိုအပ်သော variable များအားလုံးကို initialize လုပ်ပါ သို့မဟုတ် မူလတန်ဖိုးကို သတ်မှတ်ပါ။
   #. Configure function တွင် parse လုပ်ထားသော URDF အပိုင်းအစမှ (ဆိုလိုသည်မှာ `HardwareInfo`_ ဖွဲ့စည်းပုံမှ) သင့်ဟာ့ဒ်ဝဲလိုအပ်သော parameter များအားလုံးကို ဖတ်ပါ။ ဤနေရာတွင် URDF ရှိ joint နှင့် interface အားလုံးတွင် ခွင့်ပြုထားသော တန်ဖိုးများ သို့မဟုတ် တန်ဖိုးပေါင်းစပ်မှု ရှိမရှိကို cross-check လုပ်နိုင်ပါသည်။
   #. ``export_*_interfaces`` function များကို အသုံးပြု၍ သင့်ဟာ့ဒ်ဝဲသို့ အဝင်/အထွက် interface များကို သတ်မှတ်ပါ။
      အမည်များမှာ ``<joint>/<interface>`` ပုံစံဖြစ်ပါသည် (ဥပမာ ``joint_a2/position``)။
      ၎င်းကို `HardwareInfo`_ ဖွဲ့စည်းပုံမှ ထုတ်ယူနိုင်သည် သို့မဟုတ် သင့်လျော်ပါက hard-code လုပ်နိုင်ပါသည်။
   #. သင့်ဟာ့ဒ်ဝဲအတွက် ``start()`` နှင့် ``stop()`` method များကို implement လုပ်ပါ။
      ၎င်းတွင် များသောအားဖြင့် command များလက်ခံရန် ဟာ့ဒ်ဝဲအခြေအနေကို ပြောင်းခြင်း သို့မဟုတ် command stream ကို ရပ်ရန် မတိုင်မီ ဘေးကင်းသောအခြေအနေသို့ သတ်မှတ်ခြင်းတို့ ပါဝင်ပါသည်။
      ဆက်သွယ်မှုကို စတင်ခြင်းနှင့် ရပ်တန့်ခြင်းလည်း ပါဝင်နိုင်ပါသည်။
   #. ဟာ့ဒ်ဝဲနှင့် command များ ဖလှယ်ရန် ``read()`` နှင့် ``write()`` method များကို implement လုပ်ပါ။
      ဤ method များသည် ROS 1 ရှိ ``RobotHW`` class ရှိ သက်ဆိုင်ရာ method များနှင့် တူညီပါသည်။
   #. .cpp ဖိုင်၏ အဆုံးတွင် ``PLUGINLIB_EXPORT_CLASS`` macro ကို မမေ့ပါနှင့်။
#. pluginlib အတွက် .xml library ဖော်ပြချက် ဖန်တီးပါ၊ ဥပမာအတွက် `RRBotSystemPositionOnlyHardware <https://github.com/ros-controls/ros2_control_demos/blob/master/example_1/ros2_control_demo_example_1.xml>`_ ကို ကြည့်ပါ။


Controller ပြောင်းရွှေ့ခြင်း
----------------------------
ပြောင်းရွှေ့ထားသော controller ၏ အကောင်းဆုံးနမူနာမှာ `JointTrajectoryController`_ ဖြစ်ပါသည်။
အချိန်နှင့်တပြေးညီ အရေးပါသော method များကို ထိုသို့ အမှတ်အသားပြုထားပါသည်။

#. `ControllerInterface`_ class ကို အောက်ပါအတိုင်း implement လုပ်ပါ-

   #. Member variable များရှိပါက constructor တွင် initialize လုပ်ပါ။
   #. ``init()`` method တွင် controller ၏ lifecycle ကို initialize လုပ်ရန် ဦးစွာ ``ControllerInterface::init()`` ကို ခေါ်ပါ။ ထို့နောက် ၎င်းတို့၏ မူလတန်ဖိုးများနှင့်အတူ parameter အားလုံးကို ကြေညာပါ။
   #. ``state_interface_configuration()`` နှင့် ``command_interface_configuration()`` method များကို implement လုပ်ပါ။
   #. Controller အတွက် ``update()`` function ကို ဒီဇိုင်းဆွဲပါ။ (**real-time**)
   #. လိုအပ်သော lifecycle management method များကို ထည့်ပါ (ကျန်များမှာ ရွေးချယ်နိုင်သည်)-
         * ``on_configure()`` - parameter များကို ဖတ်ပြီး controller ကို configure လုပ်ပါ။
         * ``on_activate()`` - controller ကို activate (စတင်) လုပ်သောအခါ ခေါ်ပါသည် (**real-time**)
         * ``on_deactivate()`` - controller ကို deactivate (ရပ်တန့်) လုပ်သောအခါ ခေါ်ပါသည် (**real-time**)
   #. နောက်ဆုံးအနေဖြင့် .cpp ဖိုင်၏ အဆုံးတွင် ``PLUGINLIB_EXPORT_CLASS`` macro ကို ထည့်ရန် မမေ့ပါနှင့်။
#. pluginlib အတွက် .xml library ဖော်ပြချက် ဖန်တီးပါ၊ ဥပမာအတွက် `joint_trajectory_plugin.xml <https://github.com/ros-controls/ros2_controllers/blob/master/joint_trajectory_controller/joint_trajectory_plugin.xml>`_ ကို ကြည့်ပါ။


.. _ActuatorInterface: https://github.com/ros-controls/ros2_control/blob/master/hardware_interface/include/hardware_interface/actuator_interface.hpp
.. _SensorInterface: https://github.com/ros-controls/ros2_control/blob/master/hardware_interface/include/hardware_interface/sensor_interface.hpp
.. _SystemInterface: https://github.com/ros-controls/ros2_control/blob/master/hardware_interface/include/hardware_interface/system_interface.hpp
.. _HardwareInfo: https://github.com/ros-controls/ros2_control/blob/master/hardware_interface/include/hardware_interface/hardware_info.hpp
.. _JointTrajectoryController: https://github.com/ros-controls/ros2_controllers/blob/master/joint_trajectory_controller/src/joint_trajectory_controller.cpp
.. _ControllerInterface: https://github.com/ros-controls/ros2_control/blob/master/controller_interface/include/controller_interface/controller_interface.hpp
