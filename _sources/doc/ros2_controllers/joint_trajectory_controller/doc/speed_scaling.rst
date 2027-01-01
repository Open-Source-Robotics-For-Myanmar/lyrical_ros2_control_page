.. _jtc_speed_scaling:

Speed scaling
=============

``joint_trajectory_controller`` (JTC) သည် trajectory execution speed ကို dynamically scaling လုပ်နိုင်သည်။
ဆိုလိုသည်မှာ scaling factor :math:`{f}` ကို 1 ထက်နိမ့် သတ်မှတ်ပါက control step တစ်ခုစီတွင် execution は :math:`{\Delta_t}` controller cycle time 内 :math:`{f \cdot \Delta_t}` အတိုင်းသာ ဆက်လုပ်မည်။

Speed scaling နည်းလမ်းများ
------------------------

ပုံမှန်အားဖြင့် speed scaling feature တွင် On-Robot scaling နှင့် On-Controller scaling ဟူ၍ နည်းလမ်းနှစ်မျိုးရှိသည်။ နှစ်မျိုး အယူအဆအရ ကွဲပြားသောကြောင့် မှန်ကန်စွာ configure လုပ်ရန် ကွာခြားချက်ကို နားလည်ရမည်။

On-Robot speed scaling
~~~~~~~~~~~~~~~~~~~~~~

ဤ scaling နည်းလမ်းသည် robot の teach pendant သို့မဟုတ် safety feature မှတိုက်ရိုက် scaling ပေးနိုင်သော robots အတွက်ဖြစ်သည်။ ဥပမာ `Universal Robots manipulators <https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver>`_။

hardware interface သည် speed scaling ကို state interface ဖြင့် controller ဖတ်နိုင်အောင် report လုပ်ရမည်။ လိုအပ်ပါက hardware 上 speed scaling value သတ်ရန် command interface ကို ROS topic ဖြင့် သတ်မှတ်နိုင်သည်။

ဤ documentation အတွင်း အသုံးပြုသူသတ်မှတ် scaling နှင့် safety-limited scaling နှစ်မျိုးကို တူညီသော "hardware scaling factor" အဖြစ် သတ်မှတ်သည်။

ဤ setup 内 hardware သည် ROS controller မှ ပေးသော command ကို (ဥပမာ joint configuration :math:`{\theta}` ကို :math:`{\Delta_t}` စက္ကန့်အတွင်း ရောက်ရန်) အတိုင်း လုပ်သည်။ scaling factor 0.5 ဖြစ်လျှင် robot သည် ပစ်မှတ် configuration の တစ်ဝက်သာ ရောက်မည် (acceleration/deceleration အကျိုးသက်ရောက်မှု မတွက်)။

အောက်ပါ plot သည် hardware-scaled execution နှင့် speed scaling ကို မသိသော controller ပါသော joint တစ်ခု၏ trajectory execution ကို ပြသည်-

.. image:: traj_without_speed_scaling.png
   :alt: Trajectory with a hardware-scaled-down execution with a non-scaled controller

graph 内 joint တစ်ခုကို target point သို့ ရွေ့ပြီး မူလနေရာသို့ ပြန်လာသော trajectory ကို ပြသည်။ teach pendant 上 joint speed ကို အလွန်နိမ့်သတ်ထားသောကြောင့် speed scaling (black line) activate ဖြစ်ပြီး joint speed (green line) ကို ကန့်သတ်သည်။ ရလဒ်အနေဖြင့် target trajectory (light blue) ကို robot မ execute ဘဲ pink trajectory ကို execute သည်။ light blue line နှင့် pink line အကြား vertical distance က control cycle တစ်ခုစီ၏ path error ဖြစ်သည်။ တချို့နေရာတွင် path deviation ကို 300 degrees ကျော်ပြီး -6 radians target point ကို ရောက်မလာမည်။

scaled version trajectory controller သုံးပါက ယခင် diagram 的 motion အောက်ပါအတိုင်း ဖြစ်သည်-

.. image:: traj_with_speed_scaling.png
   :alt: Trajectory with a hardware-scaled-down execution with a scaled controller

ROS side trajectory interpolation နှင့် လက်တွေ့ robot execution အကြား deviation သည် အနည်းဆုံးဖြစ်ပြီး robot သည် ယခင်ဥပမာကဲ့သို့ "စောလွန်း" ပြန်မလာဘဲ intermediate setpoint သို့ ရောက်သည်။

Scaling ကို trajectory 内အချိန်ကို virtual scaling ဖြစ်အောင် လုပ်သည်။ controller 100 Hz cycle time ဖြစ်ပါက control cycle တစ်ခုသည် 10 ms။ speed scaling 0.5 ဖြစ်ပါက time step တစ်ခုစီတွင် trajectory ကို 5 ms အတိုင်းသာ forward လုပ်သည်။ 3rd timestep の စတင်အချိန်သည် trajectory 内 30 ms အစား 15 ms ဖြစ်သည်။

Command sampling ကို unscaled case အတိုင်း timestep start နှင့် **full** cycle time 10 ms ဖြင့် လုပ်သည်။ robot က motion command ကို 50% scaling down လုပ်သောကြောင့် တစ်ဝက်သာ execute လုပ်မည်။ ထို့ကြောင့် နောက် control cycle ကို လက်ရှိ start + step time の တစ်ဝက်တွင် စတင်မည်။


On-Controller speed scaling
~~~~~~~~~~~~~~~~~~~~~~~~~~~

သဘောအရ ဤ scaling 内 robot hardware သည် scaling ဖြစ်ပေါ်နေသည်ကို မသိပါ။ JTC က robot သို့ ပို့ရန် scaled-down commands ကို ထုတ်ပေးပြီး robot က တိုက်ရိုက် execute လုပ်နိုင်သည်။

hardware က speed scaling မသိသောကြောင့် speed-scaling ဆိုင်ရာ command/state interfaces မသတ်မှတ်ရဘဲ scaling factor ကို ``~/speed_scaling_input`` topic ဖြင့် တိုက်ရိုက် သတ်မှတ်သည်-

.. code:: console

   $ ros2 topic pub --qos-durability transient_local --once \
     /joint_trajectory_controller/speed_scaling_input control_msgs/msg/SpeedScalingFactor "{factor: 0.5}"


.. note::
   ``~/speed_scaling_input`` topic သည် QoS durability profile ``transient_local`` အသုံးပြုသည်။ ထို့ကြောင့် ထို topic 上 publisher active ရှိနေစဉ် controller ကို restart နိုင်သည်။

.. note::
   လက်ရှိ implementation သည် position-based interfaces အတွက်သာ အလုပ်လုပ်သည်။


Tolerances 上 အကျိုးသက်ရောက်မှု
--------------------

trajectory execute လုပ်စဉ် speed scaling အသုံးပြုပါက execution အတွက် configure လုပ်ထားသော tolerances များလည်း scaling ဖြစ်မည်။

commands များကို scaled trajectory time မှ ထုတ်ပေးသောကြောင့် **path errors** များကို scaled trajectory နှင့် နှိုင်းယှဉ်မည်။

**goal time tolerance** သည် virtual trajectory time ကိုလည်း အသုံးပြုသည်။ ဆိုလိုသည်မှာ constant scaling factor 0.5 ဖြင့် execute လုပ်သော trajectory は နောက်ဆုံး trajectory point の ``time_from_start`` က ဖော်ပြထားသော အချိန်၏ နှစ်ဆ ကြာမည်။ robot က ၎င်းထက်ပိုမကြာပါက
longer than that the goal time tolerance is considered to be met.

application သည် ``time_from_start`` fields 内သတ်ထားသော actual execution time ကို အခြေခံပါက trajectory execution action 周囲တွင် external monitoring ထည့်ရမည်။
