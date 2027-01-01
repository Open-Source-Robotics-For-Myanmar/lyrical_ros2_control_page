:github_url: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/hardware_interface/doc/mock_components_userdoc.rst

.. _mock_components_userdoc:

Mock Components
----------------
Mock component များသည် Hardware Component တစ်မျိုး၊ ဆိုလိုသည်မှာ System, Sensor နှင့် Actuator တို့၏ ရိုးရှင်းသော "simulation" များဖြစ်သည်။
Command များကို state များသို့ mirror လုပ်ခြင်းဖြင့် ideal behavior ကို ပေးသည်။
ros2_control framework ကို offline စမ်းသပ်ရန်အတွက် အမှန် hardware အစား သက်ဆိုင်ရာ hardware interface ကို ထည့်သွင်းနိုင်သည်။
အဓိကအားသာချက်မှာ hardware မလိုဘဲ framework အတွင်းရှိ "piping" အားလုံးကို စမ်းသပ်နိုင်ခြင်းဖြစ်သည်။
ဆိုလိုသည်မှာ controller, broadcaster, launch file နှင့် MoveIt ကဲ့သို့ integration များကိုပါ စမ်းသပ်နိုင်သည်။
ရည်ရွယ်ချက်မှာ physical hardware တွင် debugging အချိန်ကို လျှော့ပြီး development ကို မြန်ဆန်စေရန်ဖြစ်သည်။


Generic System
^^^^^^^^^^^^^^
Component က command နှင့် state interface များကို ပံ့ပိုးသည့် ``hardware_interface::SystemInterface`` ကို implement လုပ်သည်။
Hardware component ပိုမိုသိလိုပါက :ref:`အသေးစိတ်စာတမ်း <overview_hardware_components>` ကို ကြည့်ပါ။

ဝိသေသများ:

  - URDF မှ parse လုပ်ထားသော mimic joint ကို ပံ့ပိုးသည် (`URDF wiki <http://wiki.ros.org/urdf/XML/joint>`__ ကို ကြည့်ပါ)
  - Offset ပါနှင့် မပါ command များကို state များသို့ mirror လုပ်ခြင်း
  - External node မှ sensor data သတ်မှတ်ရန် fake command interface (:ref:`forward controller <forward_command_controller_userdoc>` နှင့်ပေါင်း၍)
  - External node မှ sensor data သတ်မှတ်ရန် fake GPIO interface (:ref:`forward controller <forward_command_controller_userdoc>` နှင့်ပေါင်း၍)
  - Async operation (:ref:`asynchronous component <asynchronous_components>` ကို ကြည့်ပါ)။ ``self_paced`` scheduling policy ဖြင့် ``read()`` သည် blocking ``read()`` ရှိ real hardware တစ်ခုကဲ့သို့ ``rw_rate`` တစ် period ကို စောင့်သည်။


Parameters
,,,,,,,,,,

Default တန်ဖိုးပါဝင်သည့် optional parameter အားလုံးပါဝင်သော full example:

.. code-block:: xml

  <ros2_control name="MockHardwareSystem" type="system">
    <hardware>
      <plugin>mock_components/GenericSystem</plugin>
      <param name="calculate_dynamics">false</param>
      <param name="custom_interface_with_following_offset"></param>
      <param name="disable_commands">false</param>
      <param name="mock_gpio_commands">false</param>
      <param name="mock_sensor_commands">false</param>
      <param name="position_state_following_offset">0.0</param>
    </hardware>
    <joint name="joint1">
      <command_interface name="position"/>
      <command_interface name="velocity"/>
      <state_interface name="position">
        <param name="initial_value">3.45</param>
      </state_interface>
      <state_interface name="velocity"/>
      <state_interface name="acceleration"/>
    </joint>
    <joint name="joint2">
      <command_interface name="velocity"/>
      <command_interface name="acceleration"/>
      <state_interface name="position">
        <param name="initial_value">2.78</param>
      </state_interface>
      <state_interface name="position"/>
      <state_interface name="velocity"/>
      <state_interface name="acceleration"/>
    </joint>
    <gpio name="flange_vacuum">
      <command_interface name="vacuum"/>
      <state_interface name="vacuum" data_type="double"/>
    </gpio>
  </ros2_control>

``calculate_dynamics`` အသုံးပြုသည့် ဥပမာကို :ref:`example_2 <ros2_control_demos_example_2_userdoc>` တွင်၊ GPIO interface နှင့်ပေါင်းအသုံးပြုခြင်းကို :ref:`example_10 <ros2_control_demos_example_10_userdoc>` တွင် ကြည့်ပါ။

Component Parameters
####################

calculate_dynamics (optional; boolean; default: false)
  Euler-forward integration သို့မဟုတ် finite difference အသုံးပြု၍ command မှ state များကို တွက်ချက်ခြင်း။

custom_interface_with_following_offset (optional; string; default: "")
  Offset ပါသော command များကို custom interface သို့ mapping လုပ်ခြင်း (``position_state_following_offset`` ကို ကြည့်ပါ)။

disable_commands (optional; boolean; default: false)
  Command များကို state များသို့ mirror လုပ်ခြင်းကို ပိတ်သည်။
  Hardware connection မပျက်သော်လည်း hardware interface မှ feedback မရှိသွားသည့်အခါ error ပြနေခြင်းကို simulation လုပ်ရန် အသုံးဝင်သည်။
  Open loop configuration ကဲ့သို့ feedback မပါဘဲ hardware လည်ပတ်နေသည့် setup ကို စမ်းသပ်ရာတွင်လည်း အသုံးဝင်သည်။

mock_gpio_commands (optional; boolean; default: false)
  External command ဖြင့် GPIO state ကို fake လုပ်ရန် fake command interface များကို ဖန်တီးသည်။
  ထို interface များကို ROS-world မှ access ရရှိရန် :ref:`forward controller <forward_command_controller_userdoc>` က အများအားဖြင့် အသုံးပြုသည်။

mock_sensor_commands (optional; boolean; default: false)
  External command ဖြင့် sensor measurement ကို fake လုပ်ရန် fake command interface များကို ဖန်တီးသည်။
  ထို interface များကို ROS-world မှ access ရရှိရန် :ref:`forward controller <forward_command_controller_userdoc>` က အများအားဖြင့် အသုံးပြုသည်။

position_state_following_offset (optional; double; default: 0.0)
  Command များကို state များသို့ mirror လုပ်သည့်အခါ state တန်ဖိုးများသို့ ထပ်ထည့်မည့် following offset။
  ``custom_interface_with_following_offset`` မရှိပါက offset ကို ``position`` state interface တွင် အသုံးပြုသည်။
  Custom interface သတ်မှတ်ထားပါက ``position`` state တန်ဖိုး + offset ကို ထို interface တွင် အသုံးပြုသည်။

Interface တစ်ခုစီ၏ Parameters
########################

initial_value (optional; double)
  Startup ပြီးချက်ချင်းတွင် state interface အချို့၏ initial value။ ဥပမာ:

  .. code-block:: xml

     <state_interface name="position">
       <param name="initial_value">3.45</param>
     </state_interface>

  မသတ်မှတ်ပါက ``configure`` lifecycle transition အတွင်း joint の state interface များ၏ initial value ကို 0.0 သတ်မှတ်သည်။

  မှတ်ချက်: ဤ parameter ကို joint interface အတွက် gz_ros2_control plugin များနှင့် မျှဝေထားသည်။
  Mock component များတွင် gpio သို့မဟုတ် sensor state interface များ၏ initial value ကိုလည်း သတ်မှတ်နိုင်သည်။
