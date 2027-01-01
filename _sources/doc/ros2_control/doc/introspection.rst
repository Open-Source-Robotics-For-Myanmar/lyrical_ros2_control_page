:github_url: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/doc/introspection.rst

ros2_control setup အတွက် Introspection
***************************************

``pal_statistics`` package ကို ပေါင်းစပ်ထားသောကြောင့် ``controller_manager`` node သည် process တစ်ခုအတွင်းရှိ register လုပ်ထားသော variable များကို ``~/introspection_data`` topic များသို့ publish လုပ်သည်။
Default အားဖြင့် ``controller_manager`` ထဲရှိ ``State`` နှင့် ``Command`` interface အားလုံးကို ထည့်သည့်အခါ register လုပ်ပြီး ``ResourceManager`` မှ ဖယ်ရှားသည့်အခါ unregister လုပ်သည်။
Register လုပ်ထားသော entity အားလုံး၏ state ကို ``controller_manager`` の ``update`` cycle တိုင်း၏ အဆုံးတွင် publish လုပ်သည်။ ဥပမာအားဖြင့် synchronous controller/hardware component ပါသော စုံလင်သည့် synchronous ros2_control setup တွင် ``Command`` interface の data သည် hardware component များက hardware ကို command လုပ်ရန် အသုံးပြုသော command ဖြစ်သည်။

Register လုပ်ထားသော variable အားလုံးကို topic သုံးခုဖြင့် publish လုပ်သည်။ ``~/introspection_data/full``, ``~/introspection_data/names`` နှင့် ``~/introspection_data/values`` ဖြစ်သည်။
- ``~/introspection_data/full`` topic သည် full introspection data နှင့် name/value များကို message တစ်ခုထဲတွင် publish လုပ်သည်။ Command line မှ variable နှင့် အချက်အလက်များကို စောင့်ကြည့်ရန် အသုံးဝင်သည်။
- ``~/introspection_data/names`` topic သည် register လုပ်ထားသော variable 名များကို publish လုပ်သည်။ Variable ကို register/unregister လုပ်သည့်အချိန်တိုင်းသာ publish လုပ်သည်။
- ``~/introspection_data/values`` topic သည် register လုပ်ထားသော variable တန်ဖိုးများကို publish လုပ်သည်။

Subscriber အနည်းဆုံးတစ်ခုရှိပါက ``~/introspection_data/full`` နှင့် ``~/introspection_data/values`` topic များကို update cycle တိုင်းတွင် asynchronously publish လုပ်သည် (ပိတ်ရန် :ref:`disabling_introspection` ကို ကြည့်ပါ)။

``~/introspection_data/full`` topic ကို custom visualization tool ပေါင်းစပ်ရန် သို့မဟုတ် command line မှ variable များကို စောင့်ကြည့်ရန် အသုံးပြုနိုင်သည်။ ``~/introspection_data/names`` နှင့် ``~/introspection_data/values`` topic များကို data visualization အတွက် `PlotJuggler <https://github.com/PlotJuggler/PlotJuggler>`_ သို့မဟုတ် `RQT plot <http://wiki.ros.org/rqt_plot>`_ ကဲ့သို့ tool များတွင် အသုံးပြုသည်။

.. note::
  Data frequency မြင့်ပါက ``~/introspection_data/names`` နှင့် ``~/introspection_data/values`` topic ကို အသုံးပြုရန် အကြံပြုသည်။ ထို့ကြောင့် လွှဲပြောင်းပြီး သိမ်းဆည်းရမည့် data အရေအတွက်ကို လျှော့နိုင်သည်။

.. _monitoring_and_tuning:

အထက်ဖော်ပြပါ introspection data အပြင် ``controller_manager`` သည် hardware component များ၏ read/write cycle execution time နှင့် periodicity တို့နှင့် controller များ၏ update cycle statistic များကိုလည်း publish လုပ်သည်။ ၎င်း variable statistic များကို register လုပ်ပြီး ``~/statistics`` topic တွင် publish လုပ်ပြီး အကျဉ်းချုပ်ကို ``/diagnostics`` topic တွင်လည်း publish လုပ်သည်။

Register လုပ်ထားသော variable အားလုံးကို topic သုံးခုဖြင့် publish လုပ်သည်။ ``~/statistics/full``, ``~/statistics/names`` နှင့် ``~/statistics/values`` ဖြစ်သည်။
- ``~/statistics/full`` topic သည် full introspection data နှင့် name/value များကို message တစ်ခုထဲတွင် publish လုပ်သည်။ Command line မှ variable နှင့် အချက်အလက်များကို စောင့်ကြည့်ရန် အသုံးဝင်သည်။
- ``~/statistics/names`` topic သည် register လုပ်ထားသော variable 名များကို publish လုပ်သည်။ Variable ကို register/unregister လုပ်သည့်အချိန်တိုင်းသာ publish လုပ်သည်။
- ``~/statistics/values`` topic သည် register လုပ်ထားသော variable တန်ဖိုးများကို publish လုပ်သည်။

ဤ topic ကို realtime loop の behavior ကို introspect လုပ်ရန် အဓိက အသုံးပြုသည်။ Deadline တင်းကျပ်စွာ မဖြည့်မရှောင်ပြုရသော hardware အတွက် အလွန်အရေးကြီးပြီး ecosystem အတွင်း မည်သည့် component က realtime loop တွင် အချိန်ပိုယူနေသည်ကို သိရှိရန်လည်း အသုံးဝင်သည်။

.. _disabling_introspection:

Publishing ကို ပိတ်ခြင်း
=========================

Cycle တိုင်းတွင် register လုပ်ထားသော တန်ဖိုးများကို ကူးယူခြင်းသည် realtime loop တွင် အချိန်ယူပြီး publisher thread တစ်ခုစီသည် subscriber မရှိသော်လည်း CPU အနည်းငယ် အသုံးပြုသည်။ Resource ကန့်သတ်ထားသော target များတွင် မလိုသောအရာကို ``controller_manager`` parameter ``publish_introspection_data`` နှင့် ``publish_statistics`` ဖြင့် ပိတ်နိုင်သည်။ ၎င်းနှစ်ခုစလုံး၏ default တန်ဖိုးသည် ``true`` ဖြစ်ပြီး startup တွင်သာ သတ်မှတ်နိုင်သည်။

.. code-block:: yaml

  controller_manager:
    ros__parameters:
      publish_introspection_data: false  # ~/introspection_data topics
      publish_statistics: false          # ~/statistics topics

Topic များသည် ထုတ်ပြန်ထားဆဲဖြစ်သော်လည်း မည်သည့် data ကိုမျှ publish မလုပ်ပါ။ ``/diagnostics`` topic ကို မထိခိုက်စေပါ။

Controller နှင့် Hardware Component の Internal Variable များကို Introspect လုပ်နည်း
============================================================================

Controller သို့မဟုတ် hardware component の member variable မည်သည့်တစ်ခုကိုမဆို introspection အတွက် register လုပ်နိုင်သည်။ Controller သို့မဟုတ် hardware component အသုံးပြုနိုင်သရွေ့ variable の lifetime လည်း ရှိနေရမည်မှာ အလွန်အရေးကြီးသည်။

.. note::
  Variable の lifetime ကို မမှန်ကန်စွာ စီမံပါက ဖတ်ရန် ကြိုးစားချိန်တွင် အဆိုးဆုံးအခြေအနေနှင့် segmentation fault ဖြစ်နိုင်သည်။

Variable ကို Introspection အတွက် Register လုပ်နည်း
---------------------------------------------

1. Controller သို့မဟုတ် hardware component header file တွင် လိုအပ်သော header များကို include လုပ်ပါ။

   .. code-block:: cpp

     #include <hardware_interface/introspection.hpp>

2. Controller သို့မဟုတ် hardware component の configure method တွင် variable ကို register လုပ်ပါ။

   .. code-block:: cpp

     void MyController::on_configure()
     {
       ...
       // Register the variable for introspection (disabled by default)
       // The variable is introspected only when the controller is active and
       // then deactivated when the controller is deactivated.
       REGISTER_ROS2_CONTROL_INTROSPECTION("my_variable_name", &my_variable_);
       ...
     }

3. Default အားဖြင့် controller/hardware component の register လုပ်ထားသော variable အားလုံး၏ introspection ကို active ဖြစ်သည့်အခါသာ ဖွင့်ပြီး controller/hardware component ကို deactivate လုပ်သည့်အခါ ပိတ်သည်။

   .. note::
      If you want to keep the introspection active even when the controller or hardware component is not active, you can do that by calling ``this->enable_introspection(true)`` in the ``on_configure`` and ``on_deactivate`` method of the controller or hardware component after registering the variables.

Introspect လုပ်နိုင်သော Entity အမျိုးအစားများ
-------------------------------------------

- double သို့ cast လုပ်နိုင်သော variable မည်သည့်တစ်ခုမဆို register လုပ်ရန် သင့်တော်သည်။
- double သို့ cast လုပ်နိုင်သော တန်ဖိုးကို ပြန်လည်ပေးသော function လည်း register လုပ်ရန် သင့်တော်သည်။
- စာရင်းအင်းပုံစံရှိ variable များကို ၎င်းတို့၏ internal variable တိုင်းအတွက် introspection သတ်မှတ်ထားခြင်းဖြင့် register လုပ်နိုင်သည်။
- Custom type の introspection ကို `custom introspection function <https://github.com/pal-robotics/pal_statistics/blob/humble-devel/pal_statistics/include/pal_statistics/registration_utils.hpp>`_ သတ်မှတ်ခြင်းဖြင့် လုပ်နိုင်သည်။

  .. note::
    Variable များကို introspection အတွက် register လုပ်ခြင်းသည် real-time safe မဟုတ်ပါ။ Variable များကို ``on_configure`` method တွင်သာ register လုပ်ရန် အကြံပြုသည်။


Data Visualization
*******************

ROS topic များကို ပြသနိုင်သော tool မည်သည့်တစ်ခုမဆိုဖြင့် data ကို visualization လုပ်နိုင်သည်။ ထို့ကြားတွင် high-resolution live data သို့မဟုတ် bag data ကိုကြည့်ရန် `PlotJuggler <https://github.com/PlotJuggler/PlotJuggler>`_ ကို အကြံပြုသည်။

1. Command line မှ ``ros2 run plotjuggler plotjuggler`` လုပ်၍ ``PlotJuggler`` ကို ဖွင့်ပါ။

   .. image:: images/plotjuggler.png
      :alt: PlotJuggler

2. ros2bag file မှ import လုပ်ခြင်း သို့မဟုတ် ``Streaming`` header အောက်ရှိ ``ROS2 Topic Subscriber`` option ဖြင့် ROS2 topic ကို live subscribe လုပ်ခြင်းဖြင့် data ကို visualize လုပ်ပါ။

3. Popup window မှ topic ``~/introspection_data/names`` နှင့် ``~/introspection_data/values`` ကို ရွေးပါ။

   .. image:: images/plotjuggler_select_topics.png
      :alt: PlotJuggler Select Topics

4. ထို့နောက် စိတ်ဝင်စားသော variable များကို ရွေးပြီး plot ထဲသို့ drag လုပ်ပါ။

   .. image:: images/plotjuggler_visualizing_data.png
      :alt: PlotJuggler Visualizing Data
