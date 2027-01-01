:github_url: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/hardware_interface/doc/asynchronous_components.rst

.. _asynchronous_components:

Hardware Component များကို Asynchronously လည်ပတ်ခြင်း
============================================

``ros2_control`` framework သည် hardware component များကို asynchronously လည်ပတ်ခွင့်ပေးသည်။ Hardware component အချို့ကို thread သို့မဟုတ် executor မတူပြီး လည်ပတ်ရန် လိုအပ်သည့်အခါ အသုံးဝင်သည်။ ဥပမာ sensor တစ်ခုက ဒေတာဖတ်ရန် အချိန်ကြာသဖြင့် ``controller_manager`` control loop တို့၏ periodicity ကို ထိခိုက်စေနိုင်သည်။ ထိုအခြေအနေတွင် control loop ကို မပိတ်ဆို့စေရန် sensor ကို thread သို့မဟုတ် executor မတူသို့ ရွှေ့၍ လည်ပတ်နိုင်သည်။

Parameters
-----------

Hardware component ကို asynchronously လည်ပတ်ရန် ``ros2_control`` hardware configuration တွင် အောက်ပါ parameter များကို သတ်မှတ်နိုင်သည်။

* ``is_async``: (optional) ``true`` သတ်မှတ်ပါက hardware component ကို asynchronously လည်ပတ်မည်။ Default တန်ဖိုးသည် ``false`` ဖြစ်သည်။

``ros2_control`` tag အောက်တွင် asynchronous hardware component ၏ အောက်ပါ parameter များကို သတ်မှတ်ရန် ``properties`` tag ကို ထည့်နိုင်သည်။

* ``thread_priority``: (optional) Hardware component ကို လည်ပတ်သည့် thread の priority။ တန်ဖိုးသည် 0 မှ 99 အတွင်းရှိ integer ဖြစ်သည်။ Default တန်ဖိုးသည် 50 ဖြစ်သည်။
* ``affinity``: (optional) Hardware component ကို လည်ပတ်သည့် thread の CPU affinity။ တန်ဖိုးသည် CPU core ID စာရင်းဖြစ်သည်။ Default တန်ဖိုးသည် empty list ဖြစ်ပြီး thread ကို မည်သည့် CPU core တွင်မဆို လည်ပတ်နိုင်သည်။
* ``scheduling_policy``: (optional) Hardware component ကို လည်ပတ်သည့် thread の scheduling policy။ အောက်ပါတန်ဖိုးများအနက် တစ်ခုဖြစ်သည်။

  * ``synchronized`` (default): Thread ကို main controller_manager thread နှင့် synchronized လည်ပတ်စေသည်။ Hardware component の read/write call များကို trigger လုပ်ရန် controller_manager က တာဝန်ယူသည်။
  * ``detached``: Thread ကို main controller_manager thread မှ လွတ်လပ်စွာ လည်ပတ်စေသည်။ Hardware component သည် read/write call များကို trigger လုပ်မည့် timing ကို ကိုယ်တိုင်စီမံသည်။
  * ``self_paced``: Thread ကို main controller_manager thread မှ လွတ်လပ်စွာ လည်ပတ်စေသည်။ Hardware component の blocking ``read()`` က timing ကို သတ်မှတ်သည်။ ဥပမာ robot မှ နောက် message ကို စောင့်သည့် ``read()`` ဖြစ်သည်။

* ``print_warnings``: (optional) ``true`` သတ်မှတ်ပါက thread သည် timing လိုအပ်ချက်ကို မပြည့်မီပါက warning ကို print လုပ်မည်။ Default တန်ဖိုးသည် ``true`` ဖြစ်သည်။

.. note::
  Thread priority ကို hardware component ကို asynchronously လည်ပတ်သည့်အခါတွင်သာ အသုံးပြုသည်။
  Hardware component ကို asynchronously လည်ပတ်သည့်အခါ FIFO scheduling policy ကို အသုံးပြုသည်။

.. note::
  Asynchronous component များအတွက် ``read_cycle/periodicity`` နှင့် ``write_cycle/periodicity`` statistic နှင့်
  diagnostic များကို async thread က အမှန်တကယ် လုပ်ဆောင်သည့် cycle မှ တိုင်းတာခြင်းဖြစ်ပြီး
  ``controller_manager`` က component ကို trigger လုပ်သည့်နှုန်းမှ တိုင်းတာခြင်းမဟုတ်ပါ။ Async ``read`` + ``write`` cycle သည် ၎င်း၏ period ထက် ကျော်လွန်ပါက
  အစီရင်ခံသော periodicity သည် အသင့်အတင့် ကျဆင်းမည် (ဥပမာ cycle တိုင်း overruns ဖြစ်သည့် ``rw_rate="2000"`` component တစ်ခုသည် ~1 kHz ဖြင့် အစီရင်ခံသည်)။

ဥပမာများ
---------

အောက်ပါဥပမာများတွင် hardware interface အမျိုးအစားမတူများကို ``ros2_control`` URDF ဖြင့် synchronously နှင့် asynchronously အသုံးပြုပုံကို ပြထားသည်။
၎င်းတို့ကို hardware component အမျိုးအစား (system, actuator, sensor) များတွင် ပေါင်းစပ်အသုံးပြုနိုင်သည် (:ref:`အသေးစိတ်စာတမ်း <overview_hardware_components>` အတိုင်း)။

Multimodal gripper နှင့် external sensor ပါသော RRBot:

.. code-block:: xml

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
      <command_interface name="digital_output1"/>
      <state_interface name="digital_output1"/>    <!-- Needed to know current state of the output -->
      <command_interface name="digital_output2"/>
      <state_interface name="digital_output2"/>
      <state_interface name="digital_input1"/>
      <state_interface name="digital_input2"/>
    </gpio>
  </ros2_control>
  <ros2_control name="MultimodalGripper" type="actuator" is_async="true">
    <properties>
      <async affinity="[2,4]" scheduling_policy="synchronized" print_warnings="true" thread_priority="30"/>
    </properties>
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
  </ros2_control>
  <ros2_control name="RRBotForceTorqueSensor2D" type="sensor" is_async="true">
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

အထက်ဖော်ပြပါဥပမာတွင် အောက်ပါ component များကို သတ်မှတ်ထားသည်။

* အဆစ်နှစ်ခုနှင့် GPIO component ပါသည့် synchronously လည်ပတ်သော ``RRBotSystemMutipleGPIOs`` အမည်ရှိ system hardware component။
* Thread priority 30 ဖြင့် asynchronously လည်ပတ်သော joint ပါသည့် ``MultimodalGripper`` အမည်ရှိ actuator hardware component။
* Default thread priority 50 ဖြင့် asynchronously လည်ပတ်သော sensor နှစ်ခုနှင့် GPIO component ပါသည့် ``RRBotForceTorqueSensor2D`` အမည်ရှိ sensor hardware component။
