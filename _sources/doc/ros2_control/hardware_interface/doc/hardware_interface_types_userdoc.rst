:github_url: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/hardware_interface/doc/hardware_interface_types_userdoc.rst

.. _hardware_interface_types_userdoc:

``ros2_control`` Hardware Interface အမျိုးအစားများ
---------------------------------------------------------

``ros2_control`` framework သည် သတ်မှတ် robot သို့မဟုတ် device အတွက် hardware component တစ်ခု ဖန်တီးရာတွင် အသုံးပြုနိုင်သော hardware interface အမျိုးအစားများကို ပေးသည်။
အောက်ပါအပိုင်းများတွင် hardware interface အမျိုးအစားမတူများနှင့် ၎င်းတို့၏ အသုံးပြုပုံကို ဖော်ပြသည်။

အကျဉ်းချုပ်
*****************************
ros2_control တွင် hardware ကို URDF ဖြင့် ဖော်ပြပြီး internal အားဖြင့် parse လုပ်ကာ ``HardwareInfo`` အဖြစ် encapsulate လုပ်သည်။
အဓိပ္ပါယ်ဖွင့်ဆိုချက်ကို `ros2_control repository <https://github.com/ros-controls/ros2_control/blob/master/hardware_interface/include/hardware_interface/hardware_info.hpp>`_ တွင် ရှာနိုင်သည်။
XML tag တစ်ခုစီအတွက် ရရှိနိုင်သော attribute များကို သက်ဆိုင်ရာ struct များတွင် ကြည့်နိုင်သည်။
ဖွဲ့စည်းပုံကို ပြသည့် generic example ကို အောက်တွင် ပေးထားသည်။ ပိုမိုသီးခြားသော ဥပမာများကို အောက်ပါ Example အပိုင်းတွင် ရှာနိုင်သည်။

.. code:: xml

    <ros2_control name="Name_of_the_hardware" type="system">
      <hardware>
        <plugin>library_name/ClassName</plugin>
        <!-- added to hardware_parameters -->
        <param name="example_param">value</param>
      </hardware>
      <joint name="name_of_the_component">
        <!-- `data_type` argument is optional (defaults to double). -->
        <command_interface name="interface_name" data_type="double">
          <!-- All of them are optional. -->
          <param name="min">-1</param>
          <param name="max">1</param>
          <param name="initial_value">0.0</param>
           <!-- Optional. Added to the key/value storage parameters -->
          <param name="own_param_1">some_value</param>
          <param name="own_param_2">other_value</param>
        </command_interface>
        <!-- Short form to define StateInterface. Can be extended like CommandInterface. -->
        <state_interface name="position"/>
      </joint>
    </ros2_control>

Joints
*****************************
``<joint>`` tag သည် physical robot နှင့် actuator の joint များနှင့် ဆက်စပ်သော interface များကို အုပ်စုဖွဲ့သည်။
၎င်းတို့တွင် hardware の goal value များသတ်မှတ်ရန် command interface နှင့် လက်ရှိ state ကို ဖတ်ရန် state interface များ ရှိသည်။

``<ros2_control>`` tag တွင် သတ်မှတ်ထားသော joint အားလုံးသည် :ref:`controller manager <doc/ros2_control/controller_manager/doc/userdoc:subscribers>` က လက်ခံရရှိသော URDF တွင် ပါရှိရမည်။

Joint の state interface များကို :ref:`joint_state_broadcaster <joint_state_broadcaster_userdoc>` ဖြင့် ROS topic အဖြစ် publish လုပ်နိုင်သည်။

Sensors
*****************************
``<sensor>`` tag သည် hardware の internal state ကဲ့သို့ state interface များစွာကို အုပ်စုဖွဲ့ဖော်ပြသည်။

Sensor အမျိုးအစားပေါ်မူတည်၍ ros2_controllers တွင် ပါဝင်သော broadcaster များနှင့် သီးခြား semantic component အချို့ရှိသည်။ အသေးစိတ်ကို :ref:`semantic_components <semantic_components>` တွင် ကြည့်ပါ။

GPIOs
*****************************
``<gpio>`` tag ကို joint သို့မဟုတ် sensor တစ်ခုနှင့် မဆက်စပ်နိုင်သော robotic device の input/output port များကို ဖော်ပြရန် အသုံးပြုသည်။
``<gpio>`` tag ကို parse လုပ်ခြင်းသည် command/state interface များပါသော ``<joint>`` tag နှင့် တူသည်။
Tag တွင် child အနေနှင့် ``<command>`` သို့မဟုတ် ``<state>`` tag အနည်းဆုံးတစ်ခု ပါရမည်။

ကီးဝေါ့ "gpio" ကို အလွယ်တကူ သုံးနိုင်ရန် ရွေးထားသည်။
တိတိကျကျအားဖြင့် digital signal အတွက် အသုံးပြုသော်လည်း electrical analog, digital signal သို့မဟုတ် မည်သည့် physical value ကိုမဆို ဖော်ပြနိုင်သည်။

``<gpio>`` tag ကို hardware component အမျိုးအစားသုံးခု၊ ဆိုလိုသည်မှာ system, sensor သို့မဟုတ် actuator ၏ child အဖြစ် အသုံးပြုနိုင်သည်။

``<gpio>`` tag ဖြင့် implement လုပ်သော port များသည် application-specific ဖြစ်လေ့ရှိသောကြောင့် ros2_control framework အတွင်း generic publisher မရှိပါ။ Application တစ်ခုစီအတွက် custom GPIO controller ကို implement လုပ်ရမည်။ ဥပမာအဖြစ် demo repository の :ref:`GPIO controller example <ros2_control_demos_example_10_userdoc>` ကို ကြည့်ပါ။

Hardware Groups
*****************************
Hardware Component Group များသည် စနစ်ရှုပ်ထွေးရာတွင် error ကိုင်တွယ်ခြင်းနှင့် fault tolerance အတွက် အရေးကြီးသော အဖွဲ့အစည်းပုံစံဖြစ်သည်။ Manipulator အတွင်းရှိ actuator ကဲ့သို့ ဆက်စပ် hardware component များကို အုပ်စုဖွဲ့ခြင်းဖြင့် error detect ပြီး တုံ့ပြန်ရန် unified framework တစ်ခုကို ပြုလုပ်နိုင်သည်။

Hardware Component Group များသည် ဆက်စပ် hardware component များအကြား error propagate လုပ်ရာတွင် အဓိကအခန်းကဏ္ဍယူသည်။ Manipulator system တွင် actuator များကို အုပ်စုဖွဲ့ပါက error ပျံ့နှံ့နိုင်သည်။ Group အတွင်း actuator တစ်ခု မအောင်မြင်ပါက error ကို အခြား actuator များသို့ပို့ပြီး system တစ်ခုလုံးတွင် ဖြစ်နိုင်သောပြဿနာကို ထုတ်လွှင့်နိုင်သည်။ Default အားဖြင့် actuator error များကို ၎င်းတို့၏ hardware component အတွင်းသာ ကန့်သတ်ပြီး အခြားအရာများကို မထိခိုက်စေပါ။ သက်ဆိုင်ရာ ros2_control configuration တွင် ``<ros2_control>`` block တစ်ခုစီရှိ ``<group>`` tag က hardware component အုပ်စုဖွဲ့မှုကို ပြသပြီး system အတွင်း error propagate mechanism ကို ဖွင့်ပေးသည်။

Data Types
*****************************
Default အားဖြင့် command/state interface များသည် ``double`` data type ကို အသုံးပြုသည်။
သို့သော် ``<command_interface>`` နှင့် ``<state_interface>`` tag များတွင် optional ``data_type`` argument ဖြင့် အခြား data type များကို သတ်မှတ်နိုင်သည်။
အောက်ပါ data type များကို ပံ့ပိုးပြီး မသတ်မှတ်ပါက default initial value ကို ဖော်ပြထားသည်။

* double (default): NaN
* float32: NaN
* bool: false
* uint8: 255
* int8: 127
* uint16: 65535
* int16: 32767
* uint32: 4294967295
* int32: 2147483647
* uint64: 18446744073709551615
* int64: 9223372036854775807

``uint64`` နှင့် ``int64`` ကို double သို့ cast မလုပ်နိုင်ပါ။ အဘယ်ကြောင့်ဆိုသော် double က 64-bit တန်ဖိုးတိုင်းကို တိကျစွာ မဖော်ပြနိုင်သောကြောင့်ဖြစ်သည်။
ထို့ကြောင့် ယင်း data type ရှိ interface များကို introspection တွင် publish မလုပ်ပါ။

ဥပမာများ
*****************************
အောက်ပါဥပမာများတွင် ``ros2_control`` URDF မှာ hardware interface အမျိုးအစားမတူများကို အသုံးပြုပုံကို ပြထားသည်။
၎င်းတို့ကို hardware component အမျိုးအစားမတူ (system, actuator, sensor) များတွင် ပေါင်းစပ်အသုံးပြုနိုင်သည် (:ref:`အသေးစိတ်စာတမ်း <overview_hardware_components>` အတိုင်း)။

1. GPIO interface များစွာပါသော robot

   - RRBot System
   - Digital: input 4 ခု၊ output 2 ခု (bool)
   - Analog: input 2 ခု၊ output 1 ခု (uint16)
   - Flange ရှိ Vacuum valve (bool)


  .. code:: xml

    <ros2_control name="RRBotSystemMutipleGPIOs" type="system">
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
        <command_interface name="digital_output1" data_type="bool"/>
        <state_interface name="digital_output1" data_type="bool"/>    <!-- Needed to know current state of the output -->
        <command_interface name="digital_output2" data_type="bool"/>
        <state_interface name="digital_output2" data_type="bool"/>
        <state_interface name="digital_input1" data_type="bool"/>
        <state_interface name="digital_input2" data_type="bool"/>
      </gpio>
      <gpio name="flange_analog_IOs">
        <command_interface name="analog_output1" data_type="uint16"/>
        <state_interface name="analog_output1" data_type="uint16">    <!-- Needed to know current state of the output -->
          <param name="initial_value">3.1</param>  <!-- Optional initial value for mock_hardware -->
        </state_interface>
        <state_interface name="analog_input1" data_type="uint16"/>
        <state_interface name="analog_input2" data_type="uint16"/>
      </gpio>
      <gpio name="flange_vacuum">
        <command_interface name="vacuum" data_type="bool"/>
        <state_interface name="vacuum" data_type="bool"/>    <!-- Needed to know current state of the output -->
      </gpio>
    </ros2_control>

2. Electrical နှင့် suction အသုံးပြု၍ ကိုင်ဆွဲနိုင်သော gripper

   - Multimodal gripper
   - 1-DoF parallel gripper
   - suction ဖွင့်/ပိတ်

  .. code:: xml

    <ros2_control name="MultimodalGripper" type="actuator">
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

3. Temperature feedback နှင့် calibration ပြင်ဆင်နိုင်သော Force-Torque-Sensor

   - 2D FTS
   - °C ဖြင့် temperature feedback
   - Calibration matrix သုံးမျိုး၊ ဆိုလိုသည်မှာ calibration range သုံးမျိုးမှ ရွေးချယ်မှု

  .. code:: xml

    <ros2_control name="RRBotForceTorqueSensor2D" type="sensor">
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

4. အုပ်စုတစ်ခုတည်းတွင် hardware component များစွာပါသော robot : ``Group1``

   - RRBot System 1 နှင့် 2
   - Digital: စုစုပေါင်း input 4 ခု၊ output 2 ခု
   - Analog: စုစုပေါင်း input 2 ခု၊ output 1 ခု
   - Flange ရှိ vacuum valve (ဖွင့်/ပိတ်)
   - Group: Group1

  .. code:: xml

    <ros2_control name="RRBotSystem1" type="system">
      <hardware>
        <plugin>ros2_control_demo_hardware/RRBotSystemPositionOnlyHardware</plugin>
        <group>Group1</group>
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
      <gpio name="flange_analog_IOs">
        <command_interface name="analog_output1"/>
        <state_interface name="analog_output1">    <!-- Needed to know current state of the output -->
          <param name="initial_value">3.1</param>  <!-- Optional initial value for mock_hardware -->
        </state_interface>
        <state_interface name="analog_input1"/>
        <state_interface name="analog_input2"/>
      </gpio>
      <gpio name="flange_vacuum">
        <command_interface name="vacuum"/>
        <state_interface name="vacuum"/>    <!-- Needed to know current state of the output -->
      </gpio>
    </ros2_control>
    <ros2_control name="RRBotSystem2" type="system">
      <hardware>
        <plugin>ros2_control_demo_hardware/RRBotSystemPositionOnlyHardware</plugin>
        <group>Group1</group>
        <param name="example_param_hw_start_duration_sec">2.0</param>
        <param name="example_param_hw_stop_duration_sec">3.0</param>
        <param name="example_param_hw_slowdown">2.0</param>
      </hardware>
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
