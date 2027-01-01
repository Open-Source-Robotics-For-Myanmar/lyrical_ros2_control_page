:github_url: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/controller_manager/doc/controller_chaining.rst

.. _controller_chaining:

Controller ချိတ်ဆက်ခြင်း / Cascade ထိန်းချုပ်မှု
==================================================

ဤစာတမ်းသည် `Chaining Controllers ဒီဇိုင်းစာတမ်း <https://github.com/ros-controls/roadmap/blob/master/design_drafts/controller_chaining.md>`__ တွင် ဖော်ပြထားသည့် serial controller chaining အတွက် အနည်းဆုံး လုပ်ဆောင်နိုင်သည့် အကောင်အထည်ဖော်ပုံ (minimal-viable implementation) ကို အဆိုပြုသည်။
Cascade ထိန်းချုပ်မှုသည် controller chaining အမျိုးအစားတစ်ခုဖြစ်သည်။


စာတမ်း၏ ကဏ္ဍနှင့် နောက်ခံအကြောင်းအရာ
-------------------------------------------------------

ဤနည်းလမ်းသည် controller တို့ကို serial အနေဖြင့် ချိတ်ဆက်ခြင်းကိုသာ အဓိကထားပြီး ရှိပြီးသားလုပ်ဆောင်ပုံများကို ပြန်လည်အသုံးပြုရန် ကြိုးစားသည်။
၎င်းသည် `controller တစ်ခု၏ inputs နှင့် outputs <https://github.com/ros-controls/roadmap/blob/master/design_drafts/controller_chaining.md#input--outputs-of-a-controller>`__ နှင့် controller manager အတွင်း၌ ထို interfaces ကို စီမံခန့်ခွဲပုံတို့ကို အာရုံစိုက်သည်။
`controller groups <https://github.com/ros-controls/roadmap/blob/master/design_drafts/controller_chaining.md#controller-group>`__ အယူအဆကို ရှင်းလင်းပြသနိုင်ရန်အတွက်သာ မိတ်ဆက်မည်ဖြစ်ပြီး၊ ထိုအဖွဲ့အတွင်းရှိ controller များကို မည်သည့်အစဉ်ဖြင့်မဆို update လုပ်နိုင်ခြင်းသာ တန်ဖိုးရှိသည်။
ဒါဟာ `controller chaining စာတမ်း <https://github.com/ros-controls/roadmap/blob/master/design_drafts/controller_chaining.md#controller-group>`__ တွင် ဖော်ပြထားသည့် controller group များကို အနာဂတ်တွင် မိတ်ဆက်မည် မဟုတ်ဟု မဆိုလိုပါ။
သို့သော် စာရေးသူက လက်ရှိအဆင့်တွင် ၎င်းတို့ကို ထည့်သွင်းခြင်းသည် မလိုအပ်သော ရှုပ်ထွေးမှုသာ ဖြစ်စေပြီး၊ အနာဂတ်တွင်ပိုမိုရှင်းလင်းသော ဖွဲ့စည်းပုံနှင့် interface များကို ပေးနိုင်မည်ဟု ယူဆသည်။

Controller manager သည် following controller များမတိုင်မီ preceding controller များကို update လုပ်သည်။
Chain ဆက်နွယ်မှုမရှိသော controller များသည် load လုပ်ခဲ့သည့် အစဉ်ကို ဆက်ထိန်းထားသည်။

Motivation, Purpose and Use
---------------------------------

ဤစာတမ်း၏ ရည်ရွယ်ချက်ကို ဖော်ပြရန် `controllers_chaining ဒီဇိုင်းစာတမ်းမှ Example 2 <https://github.com/ros-controls/roadmap/blob/master/design_drafts/controller_chaining.md#example-2>`__ ကို ရှင်းလင်းလုံလောက်သော နမူနာအဖြစ် အာရုံစိုက်ကြည့်ပါ။

.. image:: images/chaining_example2.png
  :alt: Example2


ဤနမူနာတွင် 'position_tracking' controller ကို 'diff_drive_controller'၊ PID controller နှစ်ခုနှင့် 'robot_localization' controller တို့နှင့် chain ချိတ်လိုသည်။
ထို controller အားလုံးကို အဖွဲ့လိုက် လည်ပတ်ရုံသာမက အလယ်အလတ်ထပ်မံထည့်နိုင်ရန် ပြောင်းလွယ်ပြင်လွယ်သော use-case ကို စဉ်းစားကြည့်ပါ။
အဓိပ္ပါယ်မှာ အောက်ပါအတိုင်းဖြစ်သည်။

  1. Robot စတင်လည်ပတ်စဉ် motor velocity control အလုပ်လုပ်နေမှုကို စစ်ဆေးရန် PID controller များကိုသာ activate လုပ်သည်။
     ဤအဆင့်တွင် PID controller ရဲ့ input ကို topic များဖြင့် ပြင်ပမှလည်း ထိန်းချုပ်နိုင်သည်။
     သို့သော် ဤ controller များသည် virtual interface များကိုလည်း ပေးနိုင်သောကြောင့် ၎င်းတို့ကို chain ချိတ်နိုင်သည်။
  2. ထို့နောက် "diff_drive_controller" ကို activate လုပ်ပြီး PID controller များ၏ virtual input interface များနှင့် ချိတ်ဆက်သည်။
     PID controller များသည် chained mode တွင် ရှိနေကြောင်း သိရှိလာပြီး subscriber မှတစ်ဆင့် ပြင်ပ interface ကို ပိတ်သည်။
     ယခု differential robot ကinematics ကောင်းစွာ လည်ပတ်နေသည်ကို စစ်ဆေးနိုင်သည်။
  3. 'diff_drive_controller' ကို activate လုပ်ပြီးနောက် ၎င်းက 'odom_publisher' နှင့် 'sensor_fusion' controller များအသုံးပြုမည့် 'odom' state interface များကို ထုတ်လွှတ်သည်။
     'odom_publisher' controller ကို activate လုပ်ပြီး 'diff_drive_controller' မှ ထုတ်လွှတ်ထားသည့် 'odom' state interface နှင့် ချိတ်ဆက်သည်။
     'sensor_fusion' controller ကို activate လုပ်ပြီး 'diff_drive_controller' မှ 'odom' state interface နှင့် 'imu' state interface များကို ချိတ်ဆက်သည်။
  4. 'sensor_fusion' controller ကို activate လုပ်ပြီးနောက် ၎င်းက 'robot_localization' controller အသုံးပြုမည့် 'odom' state interface ကို ထုတ်လွှတ်သည်။
     'robot_localization' controller ကို activate လုပ်ပြီး 'sensor_fusion' controller မှ 'odom' state interface နှင့် ချိတ်ဆက်သည်။
     Activate လုပ်ပြီးနောက် 'robot_localization' controller က 'position_tracking' controller အသုံးပြုမည့် 'actual_pose' state interface ကို ထုတ်လွှတ်သည်။
  5. ထို့နောက် "position_tracking" ကို activate လုပ်၍ ပြင်ပ interface ကို ပိတ်မည့် "diff_drive_controller" နှင့် 'actual_pose' state interface ကို ပေးသည့် 'robot_localization' controller တို့နှင့် ချိတ်ဆက်နိုင်သည်။
  6. Controller တစ်ခုကို deactivate လုပ်ပါက ၎င်းမတိုင်မီရှိသော preceding controller အားလုံးကိုလည်း deactivate လုပ်ရမည်။

.. note::

  Reference interface များကို ထုတ်လွှတ်သော controller များကို အခြား controller များက ၎င်းတို့၏ reference interface များကို အသုံးပြုသောအခါ chained mode သို့ ပြောင်းသည်။ အခြား controller များက အသုံးမပြုတော့ပါက subscriber မှ reference များကို ပြန်လည်ရယူရန် chained mode မှ ပြန်လည်ပြောင်းသည်။
  သို့သော် ၎င်းတို့၏ state interface များကို အခြား controller များက အသုံးပြုသောအခါ state interface များကို ထုတ်လွှတ်သော controller များကို chained mode သို့ ပြောင်းခြင်း မလုပ်ပါ။

.. note::

  ဤစာတမ်းတွင် *preceding* နှင့် *following* controller ဟူသော အသုံးအနှုန်းများကို အသုံးပြုသည်။ Controller A က controller B ရဲ့ reference interface (*inputs*) ကို claim လုပ်ခြင်း (*A ကို output ကို ချိတ်ဆက်ခြင်း*) ပြုလျှင် A သည် B မတိုင်မီ *preceding* ဖြစ်သည်ဟု ဆိုလိုသည်။ ဤကဏ္ဍ၏ အစပိုင်းရှိ နမူနာပုံတွင် 'diff_drive_controller' သည် 'pid left wheel' နှင့် 'pid right wheel' တို့မတိုင်မီ *preceding* controller ဖြစ်သည်။ ထို့ကြောင့် 'pid left wheel' နှင့် 'pid right wheel' တို့သည် 'diff_drive_controller' နောက်မှ လိုက်သော *following* controller များဖြစ်သည်။

အကောင်အထည်ဖော်မှု
--------------

Controller Base-Class: ChainableController
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

``ChainableController``သည် ``ControllerInterface`` class ကို အခြေခံပြီး ``virtual std::vector<hardware_interface::CommandInterface::SharedPtr> on_export_reference_interfaces_list() = 0`` method နှင့် ``virtual std::vector<hardware_interface::StateInterface::SharedPtr> on_export_state_interfaces_list()`` method ကို ပေါင်းထည့်သည်။
အခြား controller များက **precede လုပ်နိုင်သော** controller တိုင်းသည် ၎င်းတို့၏ reference interface အားလုံးကို ထုတ်လွှတ်ရန် ``on_export_reference_interfaces_list()`` ကို implement လုပ်ရမည်။ ``on_export_state_interfaces_list()`` ကို state interface များကို ထုတ်လွှတ်သည့် controller သာ override လုပ်ရန်လိုပြီး၊ တစ်ခါတည်းမသတ်မှတ်လည်းရသည်။
လွယ်ကူစေရန် အခုအတွက် controller တစ်ခု၏ reference interface အားလုံးကို အခြား controller များက အသုံးပြုမည်ဟု ယူဆသည်။ သို့သော် controller က ထုတ်လွှတ်သော state interface များကို controller အများအပြားက လိုအပ်သလို တစ်ကြိမ်တည်းတွင် အသုံးပြုနိုင်သည်။
ဒါကြောင့် reference interface များကို exclusive combination ဖြင့် မလုပ်ဆောင်သင့်ပါ။ Exclusivity လိုအပ်ပါက controller များကို အမျိုးမျိုး ဖန်တီးပါ။

``ChainableController`` base class က အခြား controller မှ အသုံးပြုနေသည် (chained mode) ဟူသော internal flag ကို သတ်မှတ်ပြီး chained mode activate/deactivate ဖြစ်ချိန်တွင် controller သီးခြားလုပ်ဆောင်ချက်များကို implement လုပ်သည့် ``virtual void on_set_chained_mode(bool activate) = 0`` ကို ခေါ်သော ``void set_chained_mode(bool activate)`` ကို implement လုပ်ထားသည်။ ဥပမာ subscriber များကို deactivate လုပ်ခြင်းဖြစ်သည်။

ဥပမာအားဖြင့် PID controller များသည် virtual interface တစ်ခုဖြစ်သော ``pid_reference`` ကို export လုပ်ပြီး chained mode တွင် ရှိလျှင် subscriber ``<controller_name>/pid_reference`` ကို ရပ်သည်။ 'diff_drive_controller' controller သည် virtual interface စာရင်းများဖြစ်သော ``<controller_name>/v_x``, ``<controller_name>/v_y`` နှင့် ``<controller_name>/w_z`` ကို export လုပ်ပြီး topic ``<controller_name>/cmd_vel`` နှင့် ``<controller_name>/cmd_vel_unstamped`` အတွက် subscriber များကို ရပ်သည်။ ၎င်း၏ publisher များကို ဆက်လက်လည်ပတ်စေနိုင်သည်။

အမည်နာမသတ်မှတ်ချက်
^^^^^^^^^^^^^^

``ros2_control`` အတွင်း၌ interface နှစ်မျိုးရှိသည်။ ၎င်းတို့မှာ ``CommandInterface`` နှင့် ``StateInterface`` ဖြစ်သည်။

- ``CommandInterface`` ကို Read-Write အမျိုးအစား interface အဖြစ် သုံး၍ အဖိုးများကို ရယူရန်နှင့် သတ်မှတ်ရန် အသုံးပြုသည်။ ယင်း၏ အဓိကသုံးစွဲပုံမှာ hardware ကို command values ပို့ရန်ဖြစ်သည်။
- ``StateInterface`` ကို Read-Only အမျိုးအစား interface အဖြစ် သုံး၍ အဖိုးများကို ရယူနိုင်သည်။ ယင်း၏ အဓိကသုံးစွဲပုံမှာ hardware မှ လက်ရှိ state အဖိုးများကို ရယူရန်ဖြစ်သည်။

ဤ interface များကို hardware ကို command ပို့နိုင်သည့် functional controller သို့မဟုတ် controller chain အဖြစ် လုပ်ဆောင်ရန် controller အတွင်းရှိ ကွဲပြားသောနေရာများတွင် အသုံးပြုသည်။

- ``ControllerInterface`` class တွင် သတ်မှတ်ထားသော ``virtual InterfaceConfiguration command_interface_configuration() const`` method ကို controller အသုံးပြုသော command interface များကို သတ်မှတ်ရန် အသုံးပြုသည်။ ဤ interface များကို hardware ကို command ပို့ရန် သို့မဟုတ် အခြား controller ၏ exported reference interface ကို အသုံးပြုရန် အသုံးပြုသည်။ ``controller_manager`` သည် ဤ configuration ကို အသုံးပြု၍ ``ResourceManager`` မှ command interface များကို claim လုပ်သည်။
- ``ControllerInterface`` class တွင် သတ်မှတ်ထားသော ``virtual InterfaceConfiguration state_interface_configuration() const`` method ကို controller အသုံးပြုသော state interface များကို သတ်မှတ်ရန် အသုံးပြုသည်။ ဤ interface များကို hardware မှ လက်ရှိ state အဖိုးများကို ရယူရန် သို့မဟုတ် အခြား controller မှ exported လုပ်ထားသည့် state interface များကို ရယူရန် အသုံးပြုသည်။ ``controller_manager`` သည် ဤ configuration ကို အသုံးပြု၍ ``ResourceManager`` မှ state interface များကို claim လုပ်သည်။
- ``ChainableController`` class တွင် သတ်မှတ်ထားသော ``std::vector<hardware_interface::CommandInterface::SharedPtr> on_export_reference_interfaces_list()`` method ကို controller က ထုတ်လွှတ်သော reference interface များကို သတ်မှတ်ရန် အသုံးပြုသည်။ ဤ interface များကို အခြား controller များက controller ကို command ပို့ရန် အသုံးပြုသည်။
- ``ChainableController`` class တွင် သတ်မှတ်ထားသော ``std::vector<hardware_interface::StateInterface::SharedPtr> on_export_state_interfaces_list()`` method ကို controller က ထုတ်လွှတ်သော state interface များကို သတ်မှတ်ရန် အသုံးပြုသည်။ ဤ interface များကို အခြား controller များက controller မှ လက်ရှိ state အဖိုးများကို ရယူရန် အသုံးပြုသည်။

အတွင်းပိုင်း Resource စီမံခန့်ခွဲမှု
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Chainable controller ကို configure လုပ်ပြီးနောက် controller manager က ``export_reference_interfaces`` နှင့် ``export_state_interfaces`` method ကို ခေါ်ပြီး controller မှ ထုတ်လွှတ်ထားသည့် reference/state interface များ၏ ownership ကို လက်ခံသည်။
ဤလုပ်ငန်းစဉ်သည် ``ResourceManager`` နှင့် hardware interface တို့တွင် လုပ်ဆောင်သည့်ပုံစံနှင့် တူညီသည်။
Controller manager က interface တစ်ခု၏ "claimed" အခြေအနေကို vector တစ်ခုတွင် ထိန်းသိမ်းထားသည် (``ResourceManager`` တွင် လုပ်သည့်ပုံစံနှင့် တူသည်)။


Chain Controller များကို Activate နှင့် Deactivate လုပ်ခြင်း
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Chain လုပ်ထားသည့် controller များကို တစ်ပြိုင်နက် သို့မဟုတ် သင့်လျော်သော အစဉ်ဖြင့် activate/deactivate လုပ်ရမည်။
နောက်တွင်ရှိသော following controller များကို precede controller activate ရန် မတိုင်မီ activate လုပ်ရမည်ဟု ဆိုလိုသည်။
Deactivate လုပ်ရာတွင် inverse rule ကို အသုံးပြုရသည်။ following controller ကို deactivate မလုပ်မီ preceding controller အားလုံးကို deactivate လုပ်ရမည်။
Chain တစ်ခု၏ လင့်ခ်အသစ်ကို ထည့်ခြင်း သို့မဟုတ် အလယ်ပိုင်းတွင် chain ကို ဖြတ်ခြင်း မပြုနိုင်သည့် အဓိပ္ပါယ်ဖြင့် စဉ်းစားနိုင်သည်။
Chain controller များကို controller_manager မှ ပေးသော ``switch_controllers`` service အတွင်းရှိ ``activate_controllers`` သို့မဟုတ် ``deactivate_controllers`` field များဖြင့် စာရင်းတစ်ခုအဖြစ်သတ်မှတ်၍လည်း activate/deactivate လုပ်နိုင်သည်။
Controller_manager ရဲ့ ``spawner`` ကို ``--activate-as-group`` argument ဖြင့် ခေါ်ပြီး chain ၏ controller အားလုံးကို တစ်ခေါ်တည်းတွင် activate လုပ်နိုင်သည်။


Debugging အထွက်များ
----------------------------

- ထုတ်လွှတ်သော controller inactive အခြေအနေတွင် ရှိပါက reference interface များသည် ``unavailable`` နှင့် ``unclaimed`` ဖြစ်သည်။
- Controller active ဖြစ်သော်လည်း အခြား controller နှင့် chained mode မဟုတ်ပါက reference interface များသည် ``available`` နှင့် ``unclaimed`` ဖြစ်သည်။ (Controller သည် subscriber မှ reference များကို ရယူသည်။)
- Controller active ဖြစ်ပြီး အခြား controller များနှင့် chained mode တွင် ရှိပါက reference interface များသည် ``available`` နှင့် ``claimed`` ဖြစ်သည်။ (Controller သည် chain လုပ်ထားသော controller များမှ reference များကို ရယူသည်။)


အထွေထွေမှတ်ချက်
----------------------------

- Controller အမျိုးအစားအသစ်ဖြစ်သော ``ChainableController`` ကို ထည့်သွင်းရန် မလိုအပ်ဘူးဟု ထင်ရသည်။ ``ControllerInterface`` class အတွင်း ``export_reference_interfaces()`` နှင့် ``export_state_interfaces()`` method များကို default result ``interface_configuration_type::NONE`` ဖြင့် ထည့်သွင်းခြင်းလည်း ဖြစ်နိုင်သည်။
