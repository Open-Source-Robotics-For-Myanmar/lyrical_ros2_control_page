:github_url: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/hardware_interface/doc/different_update_rates_userdoc.rst

.. _different_update_rates_userdoc:

Hardware Components များ၏ Update Rate များကွာခြားခြင်း
===============================================================================

``ros2_control`` framework သည် hardware component များကို update rate မတူညီစွာ လုပ်ဆောင်ခွင့်ပေးသည်။ Hardware component အချို့ကို ရိုးရာ control loop frequency (``controller_manager`` နှင့်တူ) ထက် မတူသော frequency ဖြင့် လုပ်ဆောင်ရသည့်အခါ အသုံးဝင်သည်။ Communication protocol မျိုးစုံ သို့မဟုတ် sensor မျိုးစုံရှိသော robotic system တစ်ခုတွင် component များ၏ frequency မတူခြင်းသည် သာမာန်ဖြစ်သည်။
Hardware component တစ်ခုကို အခြား component များထက် ပိုမြန်သော rate ဖြင့် လုပ်ဆောင်ရန် လိုအပ်သည့်အခါ အသုံးဝင်သည်။ ဥပမာအားဖြင့် sensor ကို 1000Hz ဖြင့် ဖတ်ရန် လိုပြီး အခြား component များကို 500Hz ဖြင့် လုပ်ဆောင်နိုင်သည်။ ထိုအခါ ``controller_manager`` ၏ control loop frequency သည် 1000Hz ထက်ပိုမြင့်ရမည်။ Hardware component ရှိ ``ros2_control`` tag တွင် ``rw_rate`` parameter ကို ထည့်ခြင်းဖြင့် read/write rate ကို လွယ်ကူစွာ သတ်မှတ်နိုင်သည်။

ဥပမာများ
*****************************
အောက်ပါဥပမာများတွင် ``ros2_control`` URDF မှာ hardware interface အမျိုးအစားမတူများကို update frequency မတူစွာ အသုံးပြုပုံကို ပြထားသည်။
၎င်းတို့ကို hardware component အမျိုးအစား (system, actuator, sensor) များတွင် ပေါင်းစပ်အသုံးပြုနိုင်သည် (:ref:`အသေးစိတ်စာတမ်း <overview_hardware_components>` အတိုင်း)။

Multimodal gripper နှင့် external sensor ပါသော RRBot ကို rate မတူစွာ လည်ပတ်ခြင်း:

.. code-block:: xml

  <ros2_control name="RRBotSystemMutipleGPIOs" type="system" rw_rate="500">
    <hardware>
      <plugin>ros2_control_demo_hardware/RRBotSystemPositionOnlyHardware</plugin>
      <param name="example_param_hw_start_duration_sec">2.0</param>
      <param name="example_param_hw_stop_duration_sec">3.0</param>
      <param name="example_param_hw_slowdown">2.0</param>
    </hardware>
    <joint name="joint1">
      <command_interface name="position">
        <param name="min">-1</param>
        <param name="max">1</param>
      </command_interface>
      <state_interface name="position"/>
    </joint>
    <joint name="joint2">
      <command_interface name="position">
        <param name="min">-1</param>
        <param name="max">1</param>
      </command_interface>
      <state_interface name="position"/>
    </joint>
    <gpio name="flange_digital_IOs">
      <command_interface name="digital_output1"/>
      <state_interface name="digital_output1"/>    <!-- Needed to know current state of the output -->
      <command_interface name="digital_output2"/>
      <state_interface name="digital_output2"/>
      <state_interface name="digital_input1"/>
      <state_interface name="digital_input2"/>
    </gpio>
  </ros2_control>
  <ros2_control name="MultimodalGripper" type="actuator" rw_rate="200">
    <hardware>
      <plugin>ros2_control_demo_hardware/MultimodalGripper</plugin>
    </hardware>
    <joint name="parallel_fingers">
      <command_interface name="position">
        <param name="min">0</param>
        <param name="max">100</param>
      </command_interface>
      <state_interface name="position"/>
    </joint>
    <gpio name="suction">
      <command_interface name="suction"/>
      <state_interface name="suction"/>    <!-- Needed to know current state of the output -->
    </gpio>
  </ros2_control>
  <ros2_control name="RRBotForceTorqueSensor2D" type="sensor" rw_rate="250">
    <hardware>
      <plugin>ros2_control_demo_hardware/ForceTorqueSensor2DHardware</plugin>
      <param name="example_param_read_for_sec">0.43</param>
    </hardware>
    <sensor name="tcp_fts_sensor">
      <state_interface name="fx"/>
      <state_interface name="tz"/>
      <param name="frame_id">kuka_tcp</param>
      <param name="fx_range">100</param>
      <param name="tz_range">100</param>
    </sensor>
    <sensor name="temp_feedback">
      <state_interface name="temperature"/>
    </sensor>
    <gpio name="calibration">
      <command_interface name="calibration_matrix_nr"/>
      <state_interface name="calibration_matrix_nr"/>
    </gpio>
  </ros2_control>

အထက်ဖော်ပြပါဥပမာတွင် RRBot အဆစ်များကို ထိန်းချုပ်သော system hardware component ကို 500 Hz ဖြင့်၊ multimodal gripper ကို 200 Hz ဖြင့်၊ force torque sensor ကို 250 Hz ဖြင့် လည်ပတ်ထားသည်။

.. note::
  အထက်ဖော်ပြပါဥပမာတွင် system, actuator နှင့် sensor hardware component တို့အတွက် ``rw_rate`` parameter ကို 500 Hz, 200 Hz နှင့် 250 Hz ဖြင့် သတ်မှတ်ထားသည်။ ဤ parameter မှာ optional ဖြစ်ပြီး မသတ်မှတ်ပါက default value 0 ကို အသုံးပြုမည်။ ၎င်းအဓိပ္ပါယ်မှာ hardware component သည် ``controller_manager`` နှင့်အတူတူသော rate ဖြင့် လည်ပတ်မည်ဖြစ်သည်။ သို့သော် သတ်မှတ်ထားသော rate က ``controller_manager`` rate ထက်မြင့်ပါက hardware component သည် ``controller_manager`` rate ဖြင့် လည်ပတ်မည်။
