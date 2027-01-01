:github_url: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/hardware_interface/doc/lifecycle_of_a_hardware_component.rst

Hardware Component တစ်ခု၏ Lifecycle
---------------------------------
Method များ၏ ပြန်လည်ပေးမည့်တန်ဖိုး၏ အမျိုးအစားသည်
``rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn`` with the following
အနက်အဓိပ္ပါယ်:

* ``CallbackReturn::SUCCESS``: method execution အောင်မြင်သည်။
* ``CallbackReturn::FAILURE``: method execution မအောင်မြင်၍ lifecycle transition မအောင်မြင်သည်။
* ``CallbackReturn::ERROR``: အရေးကြီးသော error ဖြစ်ပွားပြီး ``on_error`` method တွင် ကိုင်တွယ်ရမည်။

Hardware သည် method တစ်ခုစီနောက် အောက်ပါ state များသို့ transition ပြောင်းလဲသည်။

* **UNCONFIGURED** (``on_init``, ``on_cleanup``):

  Hardware ကို initialize လုပ်ထားသော်လည်း communication စတင်မထားသေးဘဲ interface များကို ``ResourceManager`` ထဲသို့ မထည့်သွင်းရသေးပါ။

* **INACTIVE** (``on_configure``, ``on_deactivate``):

  Hardware နှင့် communication ကို တည်ဆောက်ပြီး hardware component ကို configure လုပ်ထားသည်။
  State များကို ဖတ်နိုင်သော်လည်း (System နှင့် Actuator တို့တွင်သာ) command interface များကို မရနိုင်သေးပါ။

  လက်ရှိအချိန်တွင် ``CommandInterfaces`` မှ လက်ခံရရှိသော command ကို ဆက်လက်အသုံးပြုမည်လား၊ လုံးဝကျော်သွားမည်လားကို hardware component implementation အား ရွေးချယ်ခွင့်ပေးထားသည်။

  .. note::

    ကျွန်ုပ်တို့သည် safety-critical interface များကို ထည့်သွင်းရန် စီစဉ်ထားပြီး `roadmap ရှိ PR <https://github.com/ros-controls/roadmap/pull/51/files>`__ ကို ကြည့်ပါ။ သို့သော် လက်ရှိတွင် command interface အားလုံးရရှိပြီး write လုပ်မည်ဖြစ်ကြောင်း အခြေအနေကို ဖော်ပြထားသည့် `issue <https://github.com/ros-controls/ros2_control/issues/931>`__ ကို ကြည့်နိုင်သည်။

* **FINALIZED** (``on_shutdown``):

  Hardware interface သည် unload/destruction အတွက် အသင့်ဖြစ်သည်။
  Allocate လုပ်ထားသော memory ကို သန့်ရှင်းပေးသည်။

* **ACTIVE** (``on_activate``):

  State များကို ဖတ်နိုင်သည်။

  System and Actuator only:

    Hardware ရှိ power circuit များကို ဖွင့်ထားသောကြောင့် hardware ကို ရွှေ့နိုင်သည်၊ ဥပမာ brake များကို ဖြုတ်ထားသည်။
    Command interface များရရှိပြီး command များကို hardware သို့ ပို့ရမည်။
