:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/battery_state_broadcaster/doc/userdoc.rst

.. _battery_state_broadcaster_userdoc:

Battery State Broadcaster
--------------------------------
*Battery State Broadcaster* သည် ဘက်ထရီအခြေအနေအချက်အလက်ကို ``sensor_msgs/msg/BatteryState`` messages အဖြစ် publish လုပ်သည်။

၎င်းသည် ဘက်ထရီတစ်လုံး သို့မဟုတ် တစ်လုံးထက်ပိုသော ဘက်ထရီများမှ ဘက်ထရီဆိုင်ရာ state interfaces ကို ဖတ်ပြီး စံ ROS 2 message ပုံစံဖြင့် ထုတ်ဖော်သည်။ ထို့ကြောင့် monitoring tools၊ logging systems နှင့် အဆင့်မြင့် decision-making nodes များနှင့် လွယ်ကူစွာ ပေါင်းစပ်အသုံးပြုနိုင်သည်။

Interfaces
^^^^^^^^^^^

configured battery တစ်လုံးစီမှ broadcaster က အောက်ပါ state interfaces များကို ဖတ်နိုင်သည်-

- ``battery_voltage`` *(mandatory)* (double)
- ``battery_temperature`` *(optional)* (double)
- ``battery_current`` *(optional)* (double)
- ``battery_charge`` *(optional)* (double)
- ``battery_percentage`` *(optional)* (double)
- ``battery_power_supply_status`` *(optional)* (double)
- ``battery_power_supply_health`` *(optional)* (double)
- ``battery_present`` *(optional)* (bool)

Published Topics
^^^^^^^^^^^^^^^^^^

broadcaster သည် topics နှစ်ခုကို publish လုပ်သည်-

- ``~/raw_battery_states`` (``control_msgs/msg/BatteryStateArray``)
  configured battery တစ်လုံးစီ၏ raw values များပါဝင်သော **ဘက်ထရီတစ်လုံးစီ၏ state messages** ကို publish လုပ်သည်။

- ``~/battery_state`` (``sensor_msgs/msg/BatteryState``)
  ဘက်ထရီအားလုံး၏ ပေါင်းစပ်အခြေအနေနှင့်ကိုယ်စားပြုသော **အဆင့်မူပေါင်းစည်း ဘက်ထရီ message တစ်ခု** ကို publish လုပ်သည်။

.. list-table::
   :header-rows: 1

   * - Field
     - ``battery_state``
     - ``raw_battery_states``
   * - ``header.frame_id``
     - အလွတ်
     - ဘက်ထရီအမည်
   * - ``voltage``
     - ဘက်ထရီအားလုံး၏ ပျမ်းမျှ
     - ဘက်ထရီ၏ ``battery_voltage`` interface မှ *(mandatory)* (မတိုင်းတာထားပါက NaN)
   * - ``temperature``
     - အပူချိန်အချက်ပြသော ဘက်ထရီများ၏ ပျမ်းမျှ
     - enable ထားပါက ဘက်ထရီ၏ ``battery_temperature`` interface မှ၊ မဟုတ်ပါက nan။
   * - ``current``
     - လျှပ်စီးအားအချက်ပြသော ဘက်ထရီများ၏ ပျမ်းမျှ
     - enable ထားပါက ဘက်ထရီ၏ ``battery_current`` interface မှ၊ မဟုတ်ပါက nan။
   * - ``charge``
     - အားသွင်းမှုပမာဏအချက်ပြသော ဘက်ထရီများ၏ ပေါင်းလဒ်
     - enable ထားပါက ဘက်ထရီ၏ ``battery_charge`` interface မှ၊ မဟုတ်ပါက nan။
   * - ``capacity``
     - ဘက်ထရီအားလုံး၏ ပေါင်းလဒ်
     - ပေးထားပါက ဘက်ထရီ၏ ``capacity`` parameter မှ၊ မဟုတ်ပါက nan။
   * - ``design_capacity``
     - ဘက်ထရီအားလုံး၏ ပေါင်းလဒ်
     - ပေးထားပါက ဘက်ထရီ၏ ``design_capacity`` parameter မှ၊ မဟုတ်ပါက nan။
   * - ``percentage``
     - ရာခိုင်နှုန်းအချက်ပြ/တွက်ချက်သော ဘက်ထရီများ၏ ပျမ်းမျှ
     - enable ထားပါက ဘက်ထရီ၏ ``battery_percentage`` interface မှ၊ မဟုတ်ပါက ``minimum_voltage`` နှင့် ``maximum_voltage`` parameters မှ တွက်ချက်သည်။
   * - ``power_supply_status``
     - အမြင့်ဆုံးဖော်ပြထားသော enum value
     - enable ထားပါက ဘက်ထရီ၏ ``battery_power_supply_status`` interface မှ၊ မဟုတ်ပါက 0 (unknown)။
   * - ``power_supply_health``
     - အမြင့်ဆုံးဖော်ပြထားသော enum value
     - enable ထားပါက ဘက်ထရီ၏ ``battery_power_supply_health`` interface မှ၊ မဟုတ်ပါက 0 (unknown)။
   * - ``power_supply_technology``
     - ဘက်ထရီအားလုံးတူညီပါက ဖော်ပြထားသည့်အတိုင်း၊ မဟုတ်ပါက *Unknown* သတ်မှတ်သည်
     - ပေးထားပါက ဘက်ထရီ၏ ``power_supply_technology`` parameter မှ၊ မဟုတ်ပါက 0 (unknown)။
   * - ``present``
     - True
     - enable ထားပါက ဘက်ထရီ၏ ``battery_present`` interface မှ၊ မဟုတ်ပါက battery voltage value မှန်ကန်လျှင် (NaN မဟုတ်၊ 0.0 မဟုတ်) true။
   * - ``cell_voltage``
     - အလွတ်
     - အလွတ်
   * - ``cell_temperature``
     - အလွတ်
     - အလွတ်
   * - ``location``
     - ဘက်ထရီတည်နေရာအားလုံးကို ဆက်ပေါင်းထားသည်
     - ပေးထားပါက ဘက်ထရီ၏ ``location`` parameter မှ၊ မဟုတ်ပါက အလွတ်။
   * - ``serial_number``
     - ဘက်ထရီ serial number အားလုံးကို ဆက်ပေါင်းထားသည်
     - ပေးထားပါက ဘက်ထရီ၏ ``serial_number`` parameter မှ၊ မဟုတ်ပါက အလွတ်။


Parameters
^^^^^^^^^^^
ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။
parameter `definition file <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/battery_state_broadcaster/src/battery_state_broadcaster_parameters.yaml>`_ တွင် parameter အပြည့်အစုံနှင့် ဖော်ပြချက်များ ပါဝင်သည်။

List of parameters
=========================
.. generate_parameter_library_details:: ../src/battery_state_broadcaster_parameters.yaml

Example Parameter File
=========================

ဤ controller အတွက် နမူနာ parameter file ကို `test directory <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/battery_state_broadcaster/test/battery_state_broadcaster_params.yaml>`_ တွင် ရရှိနိုင်သည်-

.. literalinclude:: ../test/battery_state_broadcaster_params.yaml
   :language: yaml

Migration for ``ipa320/ros_battery_monitoring`` users
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

ယခင်က ``ipa320/ros_battery_monitoring package`` မှ ``battery_state_broadcaster`` ကို အသုံးပြုခဲ့ပါက ဤ package သို့ တိုက်ရိုက်ပြောင်းနိုင်သည်။ နောက်ပြန် compatibility အတွက် ``sensor_name`` ဖြင့် configuration ပုံစံကို ဆက်လက်ထောက်ပံ့သော်လည်း အနာဂတ် release တွင် ဖျက်ပစ်နိုင်သည်။

setup ကို new ``battery_state_broadcaster`` configuration နှင့် လိုက်လျောညီထွေဖြစ်စေရန်-

1. hardware interface name ကို ``voltage`` မှ ``battery_voltage`` သို့ ပြင်ပါ။

2. controller parameters ကို အောက်ပါပုံစံမှ

  .. code-block:: yaml

    battery_state_broadcaster:
      ros__parameters:
        sensor_name: "battery_state"
        design_capacity: 100.0
        # https://github.com/ros2/common_interfaces/blob/rolling/sensor_msgs/msg/BatteryState.msg
        power_supply_technology: 2

  အောက်ပါပုံစံသို့ ပြောင်းပါ-

  .. code-block:: yaml

    battery_state_broadcaster:
      ros__parameters:
        batteries: ["battery_state"]
        battery_state:
          design_capacity: 100.0
          power_supply_technology: 2

**Notes**:

- Parameters တွင် sensor_name **သို့မဟုတ်** batteries ကို တစ်မျိုးတစ်မျိုး ထည့်ရမည်။
- နှစ်မျိုးလုံး အလွတ်ဖြစ်ပါက broadcaster က configure လုပ်ရာတွင် မအောင်မြင်မည်။
- နှစ်မျိုးလုံး သတ်မှတ်ထားပါက broadcaster က error ပြမည်။
