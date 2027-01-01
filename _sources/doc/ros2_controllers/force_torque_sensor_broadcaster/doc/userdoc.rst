:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/force_torque_sensor_broadcaster/doc/userdoc.rst

.. _force_torque_sensor_broadcaster_userdoc:

Force Torque Sensor Broadcaster
--------------------------------
robot သို့မဟုတ် sensor の force/torque state interfaces မှ message များကို publish လုပ်သော broadcaster။
publish လုပ်သော message type မှာ ``geometry_msgs/msg/WrenchStamped`` ဖြစ်သည်။

broadcaster သည် filter chain အသုံးပြု၍ force/torque readings များကို filter လုပ်ခြင်းကိုလည်း ထောက်ပံ့ပြီး filter များစွာကို တစ်ဆင့်ပြီးတစ်ဆင့် အသုံးပြုနိုင်သည်။ ဤကိစ္စတွင် နောက်ဆုံးရလဒ်ပါဝင်သော ``_filtered`` suffix ပါသော topic အပိုကို publish လုပ်မည်။ filters အကြောင်း အသေးစိတ်အတွက် `filters package repository <https://github.com/ros/filters>`_ ကို ကြည့်ပါ။
filter မည်မျှပါသော်လည်း filter chain ပြင်ဆင်နည်းအတွက် parameters အပိုင်းကို ကြည့်ပါ။

controller သည် ``ForceTorqueSensor`` semantic component を ထုပ်ပိုးထားသည့် wrapper ဖြစ်သည် (``controller_interface`` package ကို ကြည့်ပါ)။

broadcaster သည် chainable ဖြစ်သည်- configured force/torque axis တစ်ခုစီအတွက် state interface ကို export လုပ်ပြီး filter မလုပ်ထားသော ``wrench`` topic と同じ values ဖြင့် control cycle တိုင်း update လုပ်သည် (ဆိုလိုသည်မှာ ``offset`` နှင့် ``multiplier`` အသုံးပြုပြီးနောက် filter chain မတိုင်မီ)။

Parameters
^^^^^^^^^^^
ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။ ``src`` ဖိုင်တွဲရှိ parameter `definition file <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/force_torque_sensor_broadcaster/src/force_torque_sensor_broadcaster_parameters.yaml>`_ တွင် controller အသုံးပြုသော parameters အားလုံး၏ ဖော်ပြချက်များ ပါဝင်သည်။

interfaces များကို ``sensor_name`` သို့မဟုတ် ``interface_names`` parameter အသုံးပြု၍ နည်းလမ်းနှစ်မျိုးဖြင့် သတ်မှတ်နိုင်သည်။
ဤ parameter နှစ်မျိုးကို တစ်ပြိုင်နက် သတ်မှတ်၍မရပါ။

filter chain ကို ``sensor_filter_chain`` parameter အောက်ရှိ filter စာရင်းအဖြစ် အစဉ်လိုက် သတ်မှတ်ပြီး filter တစ်ခုစီကို ``filterN`` key ဖြင့် ခွဲခြားသည်။ ဒီတွင် ``N`` သည် chain 内ရှိ အနေအထားကို ကိုယ်စားပြုသည် (ဥပမာ ``filter1``, ``filter2`` စသည်)။
filter entry တစ်ခုစီတွင် plugin の ``name`` နှင့် ``type``၊ ထို့အပြင် filter plugin တစ်ခုစီလိုအပ်သော နောက်ထပ် parameters များပါ ရှိရမည်။ chain သည် runtime တွင် filter တိုင်းကို load ရန် `pluginlib <https://github.com/ros/pluginlib>`_ library ကို အသုံးပြုပြီး သတ်မှတ် parameters များကို ပေးပို့သည်။

chain သည် data ကို အစဉ်လိုက် စီမံပြီး filter တစ်ခု၏ output ကို နောက် filter の input အဖြစ် ပေးပို့သည်။

Parameters အပြည့်အစုံ-

.. generate_parameter_library_details:: ../src/force_torque_sensor_broadcaster_parameters.yaml
  parameters_context.yaml

ဤ controller အတွက် နမူနာ parameter file ကို `test directory <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/force_torque_sensor_broadcaster/test/force_torque_sensor_broadcaster_params.yaml>`_ တွင် ရှာတွေ့နိုင်သည်-

.. literalinclude:: ../test/force_torque_sensor_broadcaster_params.yaml
   :language: yaml

Wrench Transformer Node
-----------------------
package သည် standalone ROS 2 node ``wrench_transformer_node`` ကို ပေးပြီး ၎င်းက ``ForceTorqueSensorBroadcaster`` controller မှ publish လုပ်သော wrench messages များကို TF2 အသုံးပြု၍ target frames များသို့ ပြောင်းလဲသည်။ application များက sensor frame မဟုတ်သော coordinate frames 内ရှိ force/torque data လိုအပ်ပါက အသုံးဝင်သည်။

node သည် broadcaster မှ wrench messages (raw သို့မဟုတ် filtered) ကို subscribe လုပ်ပြီး ပြောင်းလဲထားသော များကို target frame တစ်ခုစီအတွက် သီးခြား topics များသို့ publish လုပ်သည်။

Usage
^^^^^
target frames များကို positional arguments အဖြစ် တိုက်ရိုက်ပေး၍ wrench transformer ကို launch နိုင်သည်-

.. code-block:: bash

   ros2 run force_torque_sensor_broadcaster wrench_transformer_node frame1 frame2

target frames များကို ``target_frames`` parameter ဖြင့်လည်း သတ်မှတ်နိုင်သည်-

.. code-block:: bash

   ros2 run force_torque_sensor_broadcaster wrench_transformer_node \
     --ros-args -p target_frames:="['frame1','frame2']"

နှစ်မျိုးလုံးပေးထားပါက positional arguments က parameter value ကို override လုပ်သည်။

Wrench Transformer Parameters
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
wrench transformer သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။ wrench transformer の `parameter definition file <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/force_torque_sensor_broadcaster/src/wrench_transformer_parameters.yaml>`_ တွင် parameters အားလုံး၏ ဖော်ပြချက်များ ပါဝင်သည်။

Parameters အပြည့်အစုံ-

.. generate_parameter_library_details:: ../src/wrench_transformer_parameters.yaml

Topics
^^^^^^
node က အောက်ပါအရာကို subscribe လုပ်သည်-

- ``~/wrench`` (raw wrench messages)။ filtered wrench messages ကို subscribe လုပ်ရန် topic remapping အသုံးပြုပါ- ``ros2 run ... --ros-args -r ~/wrench:=<namespace>/wrench_filtered``

node က publish လုပ်သည်-

- ``<namespace>/<target_frame>/wrench`` for each target frame specified in ``target_frames``

  - node が root namespace (``/``) 内ရှိပါက namespace ကို node name အဖြစ် default သတ်မှတ်သည် (ဥပမာ ``/fts_wrench_transformer/<target_frame>/wrench``)
  - input topic ကို filtered topic သို့ remap လုပ်ထားပါက (name 内တွင် "filtered" ပါဝင်) output topics သည် ``_filtered`` suffix ကို အလိုအလျောက် ပေါင်းထည့်သည် (ဥပမာ ``<namespace>/<target_frame>/wrench_filtered``)
  - ဒါက users ကို ပြောင်းလဲထားသော raw wrench data နှင့် ပြောင်းလဲထားသော filtered wrench data ကို ခွဲခြားနိုင်စေသည်
