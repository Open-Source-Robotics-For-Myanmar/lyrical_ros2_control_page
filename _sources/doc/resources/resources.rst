.. _resources:

အရင်းအမြစ်များ (Resources)
==========================

*ros2_control ၏ အပ်ဒိတ်များအတွက် ROSCon တင်ဆက်မှုများနှင့် ဗီဒီယိုများကိုလည်း စစ်ဆေးကြည့်ရှုရန် မမေ့ပါနှင့် - ၎င်းတို့ကို ဤနေရာတွင် မဖော်ပြထားပါ။*

``resources`` folder ရှိ အရင်းအမြစ်များကို CC-BY license |CC-BY|_ အောက်တွင် အသုံးပြုနိုင်ပါသည်။
မူလစာရေးသူများကို စာရွက်စာတမ်းများတွင် သို့မဟုတ် အောက်ပါစာရင်းတွင် အမည်ဖော်ပြထားပါသည်။

Documentation သို့ တင်သွင်းသော မည်သည့်ဖိုင်မဆို ``CC-BY My Name (ros2_control/company_name)`` ကဲ့သို့ သင့်အမည်နှင့် (ကုမ္ပဏီအမည် မသက်ဆိုင်ပါက) ``ros2_control`` အဖွဲ့အစည်းကို ဖော်ပြပြီး "licensed" လုပ်ထားရပါမည်။

တင်ဆက်မှုများ (Presentations)
-------------------------------


2026-10 OSS Europe 2026
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

:download:`တင်ဆက်မှု - Zenbedded: ros2_control ကို Embedded ကမ္ဘာနှင့် ပိုမိုနီးကပ်စေခြင်း <presentations/2026-10_OSS2026_Zenbedded.pdf>`

  အကျဉ်းချုပ်:
    Robot Operating System (ROS) သည် ရိုဘော့ software များတည်ဆောက်ရန် de facto စံဖြစ်သော open-source middleware ဖြစ်ပြီး စံချိန်မီ messaging, tooling နှင့် ပြန်လည်အသုံးပြုနိုင်သော component များကို ပံ့ပိုးပေးပါသည်။ ``ros2_control`` သည် ဟာ့ဒ်ဝဲနှင့် မသက်ဆိုင်သော (hardware-agnostic) ထိန်းချုပ်မှု ဖရိမ်းဝက်ဖြစ်ပြီး ရိုဘော့များအတွက် ထိန်းချုပ်မှုစနစ်များကို modular စုစည်းခြင်း၊ controller များ မျှဝေခြင်းနှင့် real-time စွမ်းဆောင်ရည်တို့ကို အဓိကထားပါသည်။

    ``ros2_control`` ကို embedded system များသို့ ယူဆောင်ခြင်းဆိုသည်မှာ များသောအားဖြင့် လေးလံသော DDS serialization နှင့် bridge process တစ်ခုကို microcontroller များပေါ်တွင် တပ်ဆင်ခြင်းကို ဆိုလိုပါသည်။ Zenbedded က ဤပြဿနာကို ဖြေရှင်းပေးပါသည်။ ၎င်းသည် ``ros2_control`` အတွက် အထူးတည်ဆောက်ထားသော Zephyr, Zenoh နှင့် ROS 2 တို့ကို ပေါင်းစပ်ထားသည့် monolithic ဖရိမ်းဝက်တစ်ခုဖြစ်ပါသည်။ ကျွန်ုပ်တို့သည် transport, RTOS client library နှင့် host ဘက်ရှိ ``hardware_interface`` plugin တို့ကို repository တစ်ခုတည်းတွင် စုစည်းထားပါသည်။

    Wire ပေါ်တွင် ကျွန်ုပ်တို့သည် အလွှာများစွာပါသော (multi-tier) transport ကို အသုံးပြုပြီး အမျိုးမျိုးသော အဆင့်များကို ရွေးချယ်နိုင်ပါသည်။ သင့် control loop လိုအပ်ချက်ပေါ်မူတည်၍ ROS မှ အပြည့်အဝ မြင်နိုင်သော်လည်း အနည်းငယ်နှေးသော ရွေးချယ်မှု သို့မဟုတ် အပြည့်အဝ binary-encoded ဖြစ်ပြီး မြန်ဆန်သော ရွေးချယ်မှုအကြား ရွေးနိုင်ပါသည်။

    Zephyr-class ဟာ့ဒ်ဝဲပေါ်တွင် ``ros2_control`` လည်ပတ်ရန်အတွက် ပုံစံတစ်ခုနှင့် ROS နှင့် ``ros2_control`` အသုံးပြုခြင်း၏ ခံစားချက်ကို ရရှိသွားပါမည်။ ESP32 ပေါ်တွင် တကယ့် inverted pendulum တစ်ခုကို ဟန်ချက်ညီစေသည့် stack ကို demo ပြသမည်ဖြစ်ပြီး latency သည် မတ်မတ်ရပ်ခြင်းနှင့် လဲကျခြင်းအကြား ကွာခြားချက်ဖြစ်ပါသည်။

  *တင်ဆက်သူ - Christoph Fröhlich*

  စာရေးသူများ:
    - Christoph Fröhlich (AIT Austrian Institute of Technology GmbH)
    - Eneji Peacemaker Ohieku
    - Shahazad Abdulla
    - Kamalkant Thangaraju
    - Krzysztof Pochwała (Flytronic)
    - Dr. Bence Magyar (Locus Robotics)


2026-09 ROSCon 2026
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

:download:`တင်ဆက်မှု - ros-controls ပရောဂျက် အပ်ဒိတ် 2026 <presentations/ROSCon2026-talk_ros-controls-project-update.pdf>`

  အကျဉ်းချုပ်:
    ros2_control ပရောဂျက် အပ်ဒိတ်သည် နောက်ထပ်တစ်နှစ်ထပ်မံပြန်လာပြီး ထုတ်ဝေမှုများစွာနှင့် merge လုပ်ထားသော pull request များစွာတို့ ရှိပါသည်။ Bence သည် ယခင်နှစ် ROSCon နောက်ပိုင်း ထွက်ရှိခဲ့သောအရာများ၊ ယခုနှစ် ကျွန်ုပ်တို့လုပ်ဆောင်ခဲ့သော နွေရာသီပရောဂျက်များနှင့် သင်ယူထားသော policy များသည် stack ထဲသို့ ဝင်ရောက်လာသည်နှင့်အမျှ ဖရိမ်းဝက်သည် မည်သည့်ဘက်သို့ ဦးတည်နေသည်ကို ရှင်းပြမည်ဖြစ်ပါသည်။ စောင့်ကြည့်ပါ၊ ဤတင်ဆက်မှုသည် လမ်းကြောင်းအတိုင်း အပြည့်အဝ မနေနိုင်ပါ။

  *တင်ဆက်သူ - Dr. Bence Magyar*

  စာရေးသူများ:
    - Dr. Bence Magyar (Locus Robotics)


2026 ROSCon လက်တွေ့သင်တန်း: ros2_control ချဲ့ထွင်ခြင်း - Async ဟာ့ဒ်ဝဲ Driver များမှ RL Inference Engine များအထိ
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

.. toctree::
   :hidden:

   roscon2026_workshop.rst

:download:`တင်ဆက်မှု - Scaling ros2_control: From Async Hardware Drivers to RL Inference Engines <presentations/ROSCon2026_Workshop_From-async-hw-drivers-to-RL-inference-engines.pdf>`


အကျဉ်းချုပ်:
  ဤလက်တွေ့သင်တန်းသည် တစ်ပြိုင်နက်တည်း လုပ်ဆောင်မှု (synchronicity) ၏ အတားအဆီးကို ချိုးဖျက်ပါသည်။ I/O ပိတ်ဆို့မှုများကို ရှောင်ရှားနိုင်သော Asynchronous Hardware Interface များကို ဒီဇိုင်းဆွဲပုံနှင့် RL Policy Model များကို (ONNX/Torch မှတစ်ဆင့်) non-blocking controller များအဖြစ် deploy လုပ်ပုံကို သင်ယူရမည်ဖြစ်ပါသည်။ ကျွန်ုပ်တို့သည် အခြေခံ tutorial များကို ကျော်လွန်ပြီး ထုတ်လုပ်မှုအဆင့် (production-grade) စိန်ခေါ်မှုများဖြစ်သည့် thread-safe data ဖလှယ်မှု၊ inference jitter စီမံခန့်ခွဲမှု၊ driver များနှင့် controller များကို ရိုဘော့ controller များနှင့် တစ်ပြိုင်နက်တည်းဖြစ်စေရန် ချိန်ညှိခြင်းနှင့် real-time တည်ငြိမ်မှုကို ထိန်းသိမ်းခြင်းတို့ကို ကိုင်တွယ်ပါမည်။

  ဤလက်တွေ့သင်တန်းသည် ros2_control ကို သင့်ထုတ်လုပ်မှုစနစ်များထဲသို့ ပေါင်းစပ်ပုံနှင့် RL policy များကို ဟာ့ဒ်ဝဲပေါ်တွင် deploy လုပ်ပုံကို ပြသပါမည်။

:doc:`လက်တွေ့သင်တန်း စာမျက်နှာ <roscon2026_workshop>`

  စာရေးသူများ:
    - Dr. Bence Magyar (Locus Robotics)
    - Sai Kishor Kothakota (PAL Robotics)
    - Christoph Fröhlich (AIT Austrian Institute of Technology GmbH)
    - Dr. Denis Stogl (b»robotized)
    - Marq Rasmussen (KUKA Robotics)

2025-10 ROSCon 2025
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

.. toctree::
   :hidden:

:download:`တင်ဆက်မှု - ros-controls ပရောဂျက် အပ်ဒိတ် <presentations/2025-10_ROSCon2025_talk_ ros-controls_project_update.pdf>`

  အကျဉ်းချုပ်:
    ယခင်နှစ် ROSCon နောက်ပိုင်း ros2_control တွင် ပြောင်းလဲမှုများနှင့် အပ်ဒိတ်များစွာ ရှိခဲ့ပါသည်။ Maintainer အရေအတွက် နှစ်ဆတိုးလာပြီး ros-controls သည် ယခု OSRA ပရောဂျက်ဖြစ်လာပြီး စောင့်မျှော်နေရသော feature အချို့ကို merge လုပ်နိုင်ခဲ့ပါပြီ! 2025 မှစ၍ လအတော်ကြာ အပြင်းအထန် ဖွံ့ဖြိုးတိုးတက်မှုနှင့် bug အနည်းငယ်ပြီးနောက် အပြည့်အစုံ async component များ၊ variant များအတွက် ပံ့ပိုးမှု၊ component တိုင်းမှ URDF သို့ ဝင်ရောက်ခွင့်၊ controller များလည်း အသုံးပြုနိုင်သော ဟာ့ဒ်ဝဲအလွှာပေါ်ရှိ integrated joint limiter များကို ခံစားနိုင်ပါပြီ။ ထို့အပြင် မျှဝေထားသော CMake သတ်မှတ်ချက်များနှင့် ကြိုတင်သတ်မှတ်ထားသော CI action များပါသော သီးသန့် repository ကဲ့သို့ အသေးစိတ်များစွာ ရှိပါသည်။ တင်ဆက်မှုကို နားထောင်ပြီး အနာဂတ်တွင် အချိန်သက်သာစေပါ!

`မှတ်တမ်း <https://vimeo.com/1136205235>`__

  *တင်ဆက်သူ - Dr. Denis Stogl*

  စာရေးသူများ:
    - Dr. Bence Magyar (Locus Robotics)
    - Dr. Denis Stogl (b»robotized)


2025-09-26 ROSCon UK လက်တွေ့သင်တန်း: စိတ်ကြိုက် ရိုဘော့ Driver များနှင့် ထိန်းချုပ်မှု ရေးသားခြင်း လက်တွေ့သင်တန်း (ROSCon 2025 Singapore)
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

.. toctree::
   :hidden:

   roscon2025_workshop.rst

:doc:`လက်တွေ့သင်တန်း စာမျက်နှာ <roscon2025_workshop>`

  စာရေးသူများ:
    - Christoph Fröhlich (Austrian Institute Of Technology)
    - Sai Kishor Kothakota (PAL Robotics)
    - Dr. Bence Magyar (Locus Robotics)
    - Marq Rasmussen (Locus Robotics)
    - Dr. Denis Stogl (b»robotized)

2024-10 ROSCon 2024
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

.. toctree::
   :hidden:

:download:`တင်ဆက်မှု - ros2_control နှင့် ROS 2 Jazzy တွင် အကြီးအကျယ် အသစ်အရာတစ်ခု လာမည်! <presentations/2024-10_Something_big_is_coming_in_ros2_control_with_ROS_2_Jazzy.pdf>`

  အကျဉ်းချုပ်:
    ros2_control ကို သင်နှစ်သက်သည်ကို ကျွန်ုပ်တို့သိပါသည်၊ သို့သော်… C++ double တန်ဖိုးမဟုတ်သော data ဖြင့် သင့်ရိုဘော့ကို ထိန်းချုပ်လိုဖူးပါသလား? ရိုဘော့ driver များတွင် data သိုလှောင်မှုကို ထိန်းသိမ်းရသည်ကို စိတ်ညစ်ဖူးပါသလား? ၎င်းကို ROS 2 Jazzy တွင် ဖြေရှင်းထားပါပြီ! ယခု ဖရိမ်းဝက်က data သိုလှောင်မှုကို သင့်အတွက် စီမံပေးပြီး သင့်ရိုဘော့သို့ string များပင် ပို့နိုင်စေပါသည်! ထို့အပြင်… နောက်ထပ်အများကြီး ရှိပါသည်! သင့်ဟာ့ဒ်ဝဲမျှော်လင့်သည်ထက် နှေးကွေးစွာ လည်ပတ်သော ခေတ်မီ AI အခြေပြု controller တစ်ခု သို့မဟုတ် inverse dynamics ပါသော အရာတစ်ခု ရှိပါသလား? ပြဿနာမရှိပါ! ဤအင်္ဂါရပ်များနှင့် အခြားအရာများအကြောင်း ပိုမိုလေ့လာလိုပါက ဤတင်ဆက်မှုကို တက်ရောက်ရပါမည်!

`မှတ်တမ်း <https://vimeo.com/1024972003>`__

  *တင်ဆက်သူ - Dr. Bence Magyar*

  စာရေးသူများ:
    - Dr. Bence Magyar (Locus Robotics)
    - Dr. Denis Stogl (Stogl Robotics Consulting)

2024-10-21 ROSCon လက်တွေ့သင်တန်း: Controller များနှင့် ပျော်ရွှင်ခြင်း
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

.. toctree::
   :hidden:

   roscon2024_workshop.rst

အကျဉ်းချုပ်:
  ros2_control ဖရိမ်းဝက်သည် သင်အသုံးပြုနေသော ROS 2 ရိုဘော့စနစ်များအတွက် Kernel တစ်ခုအဖြစ် ဆောင်ရွက်သည်ကို သင်သိပြီးဖြစ်သော်လည်း application ရှုပ်ထွေးမှုများအတွက် အကူအညီလိုအပ်ပါက ဤလက်တွေ့သင်တန်းသည် သင့်အတွက်ဖြစ်ပါသည်။ လက်တွေ့သင်တန်းတွင် စက်မှုလုပ်ငန်းအမျိုးမျိုးမှ ထုတ်ကုန်များတွင် ros2_control controller များကို အသုံးပြုခြင်းနှင့် 24/7 လည်ပတ်စဉ် ပြဿနာအသေးအမွှားများအားလုံးအတွက် ဖြေရှင်းနည်းများကို ပြသထားပါသည်။

  Cascade control နှင့် real-time state estimator များအတွက် အသုံးပြုသော controller chaining နှင့် သင့် control loop များတွင် jitter မရှိဘဲ ရှုပ်ထွေးသော တွက်ချက်မှုများကို လုပ်ဆောင်နိုင်စေသော asynchronous နှင့် "side-load" controller များကဲ့သို့သော concept များကို လက်တွေ့ကျကျ ခြုံငုံသုံးသပ်မှု ရရှိမည်ဖြစ်ပါသည်။ သင်၏ တက်ကြွစွာ ပါဝင်မှုကို ကျွန်ုပ်တို့ မျှော်လင့်ပါသည်!

:doc:`လက်တွေ့သင်တန်း စာမျက်နှာ <roscon2024_workshop>`

  စာရေးသူများ:
    - Dr. Denis Stogl (Stogl Robotics Consulting)
    - Dr. Bence Magyar (Locus Robotics)


2023-10-18 ROSCon လက်တွေ့သင်တန်း: ros2_control ကို အရှိန်မြှင့်အသုံးပြုခြင်း
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

.. toctree::
   :hidden:

   roscon2023_workshop.rst

အကျဉ်းချုပ်:
  ros2_control ဖရိမ်းဝက်သည် သင်အသုံးပြုနေသော ROS 2 ရိုဘော့စနစ်များအတွက် Kernel တစ်ခုအဖြစ် ဆောင်ရွက်သည်ကို သင်သိပြီးဖြစ်သော်လည်း application ရှုပ်ထွေးမှုများနှင့် ရုန်းကန်နေပါက ဤလက်တွေ့သင်တန်းသည် သင့်အတွက်ဖြစ်ပါသည်။ လက်တွေ့သင်တန်းတွင် စက်မှုလုပ်ငန်းအမျိုးမျိုးမှ ထုတ်ကုန်များတွင် ros2_control အသုံးပြုခြင်းနှင့် 24/7 လည်ပတ်စဉ် ပြဿနာအသေးအမွှားအားလုံးအတွက် ဖြေရှင်းနည်းများကို ပြသထားပါသည်။

  Controller chaining, ဟာ့ဒ်ဝဲကို modular လုပ်ခြင်း၊ ရိုဘော့အများအပြားပါသော ဗိသုကာများနှင့် ရှုပ်ထွေးသောစနစ်များကို debug လုပ်ခြင်းကဲ့သို့သော concept များကို လက်တွေ့ကျကျ ခြုံငုံသုံးသပ်မှု ရရှိမည်ဖြစ်ပါသည်။ ဤလုပ်ဆောင်ချက်များကို ပြသခြင်းအပြင် သင့်ရှုပ်ထွေးသော application ကို ယူဆောင်လာပြီး ros2_control ရှိ ရှိပြီးသားနှင့် လိုအပ်နိုင်သော tooling များအကြောင်း ဆွေးနွေးခြင်းဖြင့် ဆွေးနွေးမှုတွင် သင့်ပါဝင်မှုကို ကျွန်ုပ်တို့ မျှော်လင့်ပါသည်။

:doc:`လက်တွေ့သင်တန်း စာမျက်နှာ <roscon2023_workshop>`

  စာရေးသူများ:
    - Dr. Bence Magyar (Locus Robotics)
    - Dr. Denis Stogl (Stogl Robotics Consulting)


2023-09-19 ROSCon Spain Talk: ros2_control မိတ်ဆက်
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,
:download:`တင်ဆက်မှု - Introduction to ros2_control <presentations/ROSCon_Spain_2023_introduction_to_ros2_control.pdf>`

အကျဉ်းချုပ်:
  ဤတင်ဆက်မှုသည် ပရိသတ်အား ros2_control ဖရိမ်းဝက်ကို မိတ်ဆက်ပေးရန် ရည်ရွယ်ပါသည်။ ၎င်းသည် ဟာ့ဒ်ဝဲနှင့် မသက်ဆိုင်သော ထိန်းချုပ်မှုဖရိမ်းဝက်ဖြစ်ပြီး ရိုဘော့များအတွက် ထိန်းချုပ်မှုစနစ်များကို modular စုစည်းခြင်း၊ controller များ မျှဝေခြင်းနှင့် real-time စွမ်းဆောင်ရည်တို့ကို အဓိကထားပါသည်။ ဖရိမ်းဝက်သည် အစစ်အမှန် သို့မဟုတ် virtual ဟာ့ဒ်ဝဲ interface များ၏ abstraction များအပေါ်တွင် controller-lifecycle နှင့် ဟာ့ဒ်ဝဲ စီမံခန့်ခွဲမှုကို ပံ့ပိုးပေးပါသည်။ ဤတင်ဆက်မှုတွင် hardware interface များ၊ controller များ၊ controller manager များကဲ့သို့သော ros2_control ဂေဟစနစ်အတွင်းရှိ module အမျိုးမျိုးနှင့် ၎င်းတို့ အချင်းချင်း မည်သို့ ဆက်စပ်ပတ်သက်သည်ကို ရှင်းပြထားပါသည်။

`မှတ်တမ်း <https://www.youtube.com/watch?v=YD3EOMfSo-w>`__

  *တင်ဆက်သူ - Sai Kishor Kothakota*

  စာရေးသူများ:
    - Sai Kishor Kothakota (PAL Robotics)

2023-07-07 ROS Developers Day 2023: ros2_control ဖြင့် Mobile Manipulator ကို configure လုပ်ခြင်း
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

`မှတ်တမ်း <https://www.youtube.com/watch?v=LvBjVmZxxDA>`__

`ကုဒ်ပါ GitHub repo <https://github.com/bmagyar/rosdevday2023>`__

TBD - Construct rosject လင့်ခ် ထည့်ရန်


အကျဉ်းချုပ်:
  ဤလက်တွေ့တင်ဆက်မှုတွင် mobile manipulator တစ်ခုကို ros2_control ဖြင့် အဆင့်လိုက် ထည့်သွင်းပုံကို ပြသထားပါသည်။ ဦးစွာ ရိုဘော့ mobile base တစ်ခုကို ယူပြီး URDF တွင် ros2_control simulation ကို ထည့်သွင်းပုံကို ပြသထားပါသည်။ ပြီးလျှင် mobile base ပေါ်သို့ ရိုဘော့လက်မောင်း (robot arm) တစ်ခု ထည့်သွင်းပြီး mobile manipulator ရိုဘော့အဖြစ် ပြောင်းလဲပါသည်။ ရိုဘော့အပိုင်းအစအသစ်များနှင့် ကိုက်ညီစေရန် ရှိပြီးသား ros2_control configuration ကို ချိန်ညှိပါသည်။ နောက်ဆုံးတွင် Gazebo တွင် အသုံးများသော ros2_control controller များကို အသုံးပြု၍ ရိုဘော့ကို ရွှေ့ပြီး rosject ကို အဆုံးသတ်ပါသည်။

  တက်ရောက်သူများ သင်ယူရမည့်အရာများ

  * URDF နှင့် ros2_control ဖြင့် mobile manipulator ကို နမူနာတည်ဆောက်ပုံ
  * ပေးထားသော URDF နှင့် ros2_control ဖြင့် Gazebo simulation ကို configure လုပ်ပုံ

  *တင်ဆက်သူ - Bence Magyar*

  စာရေးသူများ:
    - Dr. Bence Magyar (FiveAI / Bosch)

2023-02 ROS Meetup Munich #5
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,
:download:`တင်ဆက်မှု - ros2_control ပါသော Tricycle Controller <presentations/pixel_robotics_tricycle_controller_with_ros2_control.pdf>`

`Meetup event လင့်ခ် <https://www.meetup.com/robot-operating-system-ros/events/290966049/>`_

  အကျဉ်းချုပ်:
    ဤတင်ဆက်မှုတွင် Pixel Robotics သည် ros2_controllers သို့ ပံ့ပိုးပေးခဲ့သော Tricycle controller အကြောင်းနှင့် အစပိုင်းတွင် ros2_control မိတ်ဆက်ချက်ကို တင်ဆက်ထားပါသည်။

  *တင်ဆက်သူများ - Johannes Plapp & Tony Najjar*

  စာရေးသူများ:
    - Johannes Plapp (Pixel Robotics)
    - Tony Najjar (Pixel Robotics)


2022-12 ROS-Industrial Conference 2022
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,
:download:`တင်ဆက်မှု - ros2_control - ROS 2 ထိန်းချုပ်သော ရိုဘော့များအတွက် Kernel <presentations/2022-12_ROS-I_Conference-ros2_control_-_Kernel_for_ROS_2_controlled_robots.pdf>`

  အကျဉ်းချုပ်:
    ros2_control သည် ဟာ့ဒ်ဝဲနှင့် မသက်ဆိုင်သော ထိန်းချုပ်မှုဖရိမ်းဝက်ဖြစ်ပြီး ရိုဘော့များအတွက် ထိန်းချုပ်မှုစနစ်များကို modular စုစည်းခြင်း၊ controller များ မျှဝေခြင်းနှင့် real-time စွမ်းဆောင်ရည်တို့ကို အဓိကထားပါသည်။ ဖရိမ်းဝက်သည် ဟာ့ဒ်ဝဲကို abstraction ပြုလုပ်ခြင်းနှင့် လေးလံသော low-level စီမံခန့်ခွဲမှု (ဥပမာ ဟာ့ဒ်ဝဲ lifecycle, ဆက်သွယ်ရေးနှင့် ဝင်ရောက်ခွင့်ထိန်းချုပ်မှု) ကို ပြုလုပ်ခြင်းဖြင့် ရိုဘော့များအတွက် “kernel” လုပ်ဆောင်ချက်ကို ပံ့ပိုးပေးပါသည်။

  *တင်ဆက်သူ - Dr. Denis Stogl*

  စာရေးသူများ:
    - Dr. Denis Stogl (Stogl Robotics Consulting)


2022-10 ROSCon 2022
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,
:download:`တင်ဆက်မှု - ros2_control အသုံးပြုသူလက်စွဲ <presentations/2022-10_ROSCon2022_A_practitioners_guide_to_ros2_control.pdf>`

  အကျဉ်းချုပ်:
    ros2_control သည် ဟာ့ဒ်ဝဲနှင့် မသက်ဆိုင်သော ထိန်းချုပ်မှုဖရိမ်းဝက်ဖြစ်ပြီး ရိုဘော့များအတွက် ထိန်းချုပ်မှုစနစ်များကို modular စုစည်းခြင်း၊ controller များ မျှဝေခြင်းနှင့် real-time စွမ်းဆောင်ရည်တို့ကို အဓိကထားပါသည်။ ဖရိမ်းဝက်သည် အစစ်အမှန် သို့မဟုတ် virtual ဟာ့ဒ်ဝဲ interface များ၏ abstraction များအပေါ်တွင် controller-lifecycle နှင့် ဟာ့ဒ်ဝဲ စီမံခန့်ခွဲမှုကို ပံ့ပိုးပေးပါသည်။

    ဤတင်ဆက်မှုသည် ros2_control ကို ပိုမိုနက်ရှိုင်းစွာ လေ့လာပြီး feature အသစ်များနှင့် ၎င်းတို့ကို မည်သည့်အတွက် အသုံးပြုနိုင်သည်ကို ပြသထားပါသည်၊ ဥပမာ တိကျသော lifecycle စီမံခန့်ခွဲမှု၊ controller chain လုပ်ခြင်း၊ emergency-stop handler များနှင့် mock component များ။ နောက်ဆုံးတွင် လူသိများသော နမူနာများပေါ်တွင် ros2_control ၏ အသုံးပြုပုံအမျိုးမျိုးကို ပြသထားပါသည်။

`မှတ်တမ်း <https://vimeo.com/showcase/9954564/video/767139648>`__

  *တင်ဆက်သူ - Dr. Bence Magyar*

  စာရေးသူများ:
    - Dr. Bence Magyar (FiveAI Ltd)
    - Dr. Denis Stogl (Stogl Robotics Consulting)


2022-06 ROSCon Fr 2022
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,
:download:`တင်ဆက်မှု - ROS2 အတွက် အကောင်းဆုံး (တစ်ခုတည်းသော) ထိန်းချုပ်မှုဖရိမ်းဝက်တွင် အသစ်ပါဝင်သည့်အရာများ - ros2_control <presentations/2022-06_ROSConFr_What-is-new-in-ros2_control.pdf>`

  အကျဉ်းချုပ်:
    ros2_control သည် real-time စွမ်းဆောင်ရည်နှင့် controller များ မျှဝေခြင်းကို အဓိကထားသော ဟာ့ဒ်ဝဲနှင့် မသက်ဆိုင်သည့် ထိန်းချုပ်မှုဖရိမ်းဝက်တစ်ခုဖြစ်ပါသည်။ ဖရိမ်းဝက်သည် `MoveIt2` နှင့် `Nav2` စနစ်များကဲ့သို့ ပြင်ပဖြေရှင်းနည်းများအတွက် ဟာ့ဒ်ဝဲနှင့် low-level ထိန်းချုပ်မှုကို abstraction ပြုလုပ်ပေးသော အဓိက utility တစ်ခု ဖြစ်လာခဲ့ပါသည်။

    ဤတင်ဆက်မှုသည် ရိုဘော့ဖော်ပြချက် ဖန်တီးခြင်းမှ စ၍ ဟာ့ဒ်ဝဲ driver များ ရေးသားခြင်းနှင့် စံ controller များ configure လုပ်ခြင်းအထိ ros2_control အသုံးပြုရန် လက်တွေ့ကျသော အကြံပြုချက်များကို ပေးထားပါသည်။ Controller chaining ကဲ့သို့သော ခေတ်သစ် feature အချို့ကိုလည်း ပြသမည်ဖြစ်ပါသည်။ ထို့အပြင် ဟာ့ဒ်ဝဲ driver များကို modular ပြန်လည်အသုံးပြုခြင်း၊ ရိုဘော့အများအပြားပါသော ဗိသုကာများနှင့် controller များအတွက် parameter ထည့်သွင်းခြင်းကဲ့သို့သော concept များကို မိတ်ဆက်ပေးမည်ဖြစ်ပါသည်။

`မှတ်တမ်း <https://peertube.laas.fr/w/dAmVEo9GrJLrcwLpashtZe>`__

  *တင်ဆက်သူ - Dr. Denis Stogl*

  စာရေးသူများ:
    - Dr. Denis Stogl (Stogl Robotics Consulting)


2021-10 ROS World 2021
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,
:download:`တင်ဆက်မှု - ros2_control - ros_control ၏ အနာဂတ် <presentations/2021-10_ROS_World_2021-ros2_control_The_future_of_ros_control.pdf>`

  အကျဉ်းချုပ်:
    ros2_control သည် real-time စွမ်းဆောင်ရည်နှင့် controller များ မျှဝေခြင်းကို အဓိကထားသော ရိုဘော့နှင့် မသက်ဆိုင်သည့် ထိန်းချုပ်မှုဖရိမ်းဝက်တစ်ခုဖြစ်ပါသည်။ ဖရိမ်းဝက်သည် controller lifecycle နှင့် ဟာ့ဒ်ဝဲ resource စီမံခန့်ခွဲမှုအပြင် ဟာ့ဒ်ဝဲ interface များ၏ abstraction များကို ပံ့ပိုးပေးပါသည်။

    Controller များသည် manipulation လမ်းကြောင်းစီမံခြင်း (`moveit2`) နှင့် ကိုယ်ပိုင်အုပ်ချုပ်သော သွားလာမှု (`nav2`) ကဲ့သို့သော ရိုဘော့ပြဿနာများအတွက် ပြင်ပဖြေရှင်းနည်းများအတွက် ROS interface များကို ဖော်ထုတ်ပေးပါသည်။ Modular ဒီဇိုင်းကြောင့် သုတေသနနှင့် စက်မှုလုပ်ငန်းအသုံးပြုမှုနှစ်ခုလုံးအတွက် သင့်တော်ပါသည်။ Mobile base နှင့် လက်မောင်းဖြင့် ဖွဲ့စည်းထားသော ros2_control ပံ့ပိုးသည့် ရိုဘော့တစ်ခုသည် အပိုကုဒ် မလိုအပ်ဘဲ controller configuration ဖိုင်အနည်းငယ်ဖြင့်သာ အသင့်ဖြစ်ပါသည်။

`မှတ်တမ်း <https://vimeo.com/649654948>`__

  *တင်ဆက်သူ - Dr. Bence Magyar*

  စာရေးသူများ:
    - Dr. Bence Magyar (FiveAI Ltd)
    - Denis Stogl (Stogl Robotics Consulting)


:download:`တင်ဆက်မှု - ရိုဘော့ကို ROS 2 ဖြင့် လည်ပတ်စေခြင်း - UR manipulator များကို အသုံးပြုသော ဖြစ်ရပ်လေ့လာချက် <presentations/2021-10_ROS_World-Making_a_robot_ROS_2_powered.pdf>`

  အကျဉ်းချုပ်:
    ros2_control နှင့် MoveIt 2 ထုတ်ဝေပြီးနောက် ROS 2 Foxy တွင် ROS 1 နှင့် အလားတူ လုပ်ဆောင်ချက်များဖြင့် ရိုဘော့ကို လည်ပတ်စေရန် လိုအပ်သော “ပါဝင်ပစ္စည်းများ” အားလုံး နောက်ဆုံးတွင် ရရှိသွားပါပြီ။ Universal Robot ၏ manipulator များအတွက် driver ကို ROS 2 ဖြင့် ရိုဘော့များကို မည်သို့လည်ပတ်စေနိုင်သည့် လက်တွေ့လောကနမူနာအဖြစ် တင်ပြထားပါသည်။ Driver အတွင်း position နှင့် velocity command များအတွက် multi-interface ပံ့ပိုးမှုကို မည်သို့အကောင်အထည်ဖော်ရမည်နှင့် teach pendant တွင် သတ်မှတ်ထားသော factor များကို လေးစားလိုက်နာရင်း controller များ scaling ကို မည်သို့ပံ့ပိုးရမည်ကို ပြသထားပါသည်။ နောက်ဆုံးတွင် ဤလက်တွေ့လောကနမူနာသည် ros2_control ၏ real-time control loop တွင် joint နှင့် မသက်ဆိုင်သော input/output များကို ပံ့ပိုးနိုင်ရန် ဖွံ့ဖြိုးတိုးတက်မှုကို မည်သို့လွှမ်းမိုးသည်ကို ပြသထားပါသည်။

`မှတ်တမ်း <https://vimeo.com/649651707/46a3be27ed>`__

  *တင်ဆက်သူ - Denis Štogl*

  စာရေးသူများ:
    - Denis Štogl (PickNik Inc.)
    - Dr. Nathan Brooks (PickNik Inc.)
    - Lovro Ivanov (PickNik Inc.)
    - Dr. Andy Zelenak (PickNik Inc.)
    - Rune Søe-Knudsen (Universal Robots)

:download:`တင်ဆက်မှု - ROS2 ရှိ Online Trajectory Generation နှင့် Admittance Control <presentations/2021-10_ROS_World-Admittance_Control_in_ROS2.pdf>`

  အကျဉ်းချုပ်:
    ROS1 မှ ROS2 သို့ အဆင့်မြှင့်ရန် အဓိကအကြောင်းရင်းများထဲမှ တစ်ခုမှာ realtime အလုပ်များအတွက် ပိုမိုသင့်တော်ခြင်း ဖြစ်ပါသည်။ စက်မှုလုပ်ငန်းသုံး ရိုဘော့များနှင့် tool ထည့်သွင်းခြင်းကဲ့သို့သော realtime ထိတွေ့မှုအလုပ်များကို ကိုင်တွယ်ရန် ROS2 controller အသစ်တစ်ခု ဖွံ့ဖြိုးတိုးတက်မှုကို ဆွေးနွေးထားပါသည်။ Admittance controller သည် trajectory များနှင့် single-waypoint streaming command များကို ကိုင်တွယ်ပြီး MoveIt နှင့် teleoperation framework များစွာနှင့် လိုက်ဖက်ပါသည်။ အလုပ်၏ တစ်စိတ်တစ်ပိုင်းတွင် ပတ်ဝန်းကျင်နှင့် ထိတွေ့မှုအား (interaction force) ကန့်သတ်ရင်း kinematic limit များ (position/velocity/acceleration/jerk) ကို လိုက်နာစေရန် ပါဝင်ပါသည်။ နောက်ဆုံးတွင် admittance controller ၏ လက်တွေ့ကျသော အကြံပြုချက်များနှင့် နမူနာများကို ပေးထားပါသည်။ ကျွန်ုပ်တို့၏ booth တွင် live demo ပြသမည်ဖြစ်ပါသည်။

`မှတ်တမ်း <https://vimeo.com/649652452/682bd92e95>`__

  *တင်ဆက်သူ - Dr. Andy Zelenak*

  စာရေးသူများ:
    - Dr. Andy Zeleank (PickNik Inc.)
    - Denis Štogl (PickNik Inc.)


2021-10-07 Weekly Robotics Meetup #13
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,
:download:`Meetup တင်ဆက်မှု - ros2_control ဖြင့် စတင်ခြင်း <presentations/2021-1_WR_Meetup_Getting_started_with_ros2_control.pdf>`

  အကျဉ်းချုပ်:
    ros2_control သည် real-time စွမ်းဆောင်ရည်နှင့် controller များ မျှဝေခြင်းကို အဓိကထားသော ရိုဘော့နှင့် မသက်ဆိုင်သည့် ထိန်းချုပ်မှုဖရိမ်းဝက်တစ်ခုဖြစ်ပါသည်။ ဖရိမ်းဝက်သည် controller lifecycle နှင့် ဟာ့ဒ်ဝဲ resource စီမံခန့်ခွဲမှုအပြင် ဟာ့ဒ်ဝဲ interface များ၏ abstraction များကို ပံ့ပိုးပေးပါသည်။

    Controller များသည် manipulation လမ်းကြောင်းစီမံခြင်း (`moveit2`) နှင့် ကိုယ်ပိုင်အုပ်ချုပ်သော သွားလာမှု (ROS2 navigation stack) ကဲ့သို့သော ရိုဘော့ပြဿနာများအတွက် ပြင်ပဖြေရှင်းနည်းများအတွက် ROS interface များကို ဖော်ထုတ်ပေးပါသည်။ အခြားတစ်ဖက်တွင် ဟာ့ဒ်ဝဲ component များသည် ရိုဘော့ဟာ့ဒ်ဝဲအတွက် စည်းလုံးညီညွတ်သော interface ကို ပံ့ပိုးပြီး စံချိန်မီ life-cycle နှင့် ဝင်ရောက်ခွင့် စီမံခန့်ခွဲမှုကို ဖွင့်လှစ်ပေးပါသည်။ Modular ဒီဇိုင်းကြောင့် ros2_control သည် သုတေသနနှင့် စက်မှုလုပ်ငန်းအသုံးပြုမှုနှစ်ခုလုံးအတွက် သင့်တော်ပါသည်။ ဥပမာ mobile base နှင့် လက်မောင်းဖြင့် ဖွဲ့စည်းထားသော ros2_control ပံ့ပိုးသည့် ရိုဘော့တစ်ခုသည် အပိုကုဒ် မလိုအပ်ဘဲ controller configuration ဖိုင်အနည်းငယ်ဖြင့်သာ အသင့်ဖြစ်ပါသည်။

    ဤတင်ဆက်မှုတွင် ros2_control ဖရိမ်းဝက်၏ concept များကို ros(1)_control ဖရိမ်းဝက်နှင့် နှိုင်းယှဉ်ပြီး လက်တွေ့အသုံးပြုပုံ နမူနာများကို ပြသမည်ဖြစ်ပါသည်။

`မှတ်တမ်း <https://www.youtube.com/watch?v=9AsDmPJWcnQ>`__

  *တင်ဆက်သူများ - Dr. Bence Magyar နှင့် Denis Štogl*

  စာရေးသူများ:
    - Dr. Bence Magyar (FiveAI Ltd)
    - Denis Stogl (Stogl Robotics Consulting)


2021-06 ROSDevDay 2021
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,
`တင်ဆက်မှု ပစ္စည်းများ <https://github.com/bmagyar/rosdevday-presentation>`_

`မှတ်တမ်း <https://www.youtube.com/watch?v=5OfOPcu8Erw>`_

  *တင်ဆက်သူများ - Dr. Bence Magyar နှင့် Denis Štogl*

  စာရေးသူများ:
    - Dr. Bence Magyar (FiveAI Ltd)
    - Denis Stogl (Stogl Robotics Consulting)

2021-05 ROSCon Fr 2021
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,
:download:`တင်ဆက်မှု - ros2_control ဖြင့် စတင်ခြင်း <presentations/2021-06_RosConFR_Getting_started_with_ros2_control.pdf>`

  အကျဉ်းချုပ်:
    ဤတင်ဆက်မှုသည် အခြေခံ concept များနှင့် ရိုးရှင်းသော implementation နမူနာအချို့အကြောင်း အမြန်ခြုံငုံသုံးသပ်ချက်ကို ပေးထားပါသည်။ ရိုးရှင်းသော Hardware Abstraction Layer (SystemComponent) နှင့် forwarding controller တစ်ခုကို implement လုပ်ပုံကို ပြသထားပါသည်။ ပြီးလျှင် command topic ၏ အမျိုးအစားကို ပြောင်းလဲခြင်းကို ရည်မှန်းချက်အဖြစ်ထား၍ controller ကို ပြုပြင်ခြင်းကိုလည်း လေ့လာပါသည်။

`မှတ်တမ်း <https://peertube.laas.fr/w/sDPKwTWP6gAr5h1CcZPnbJ>`__

  *တင်ဆက်သူ - Dr. Bence Magyar*

ပုံကြမ်းများ (Diagrams)
-------------------------
ပုံများနှင့် ရင်းမြစ်ဖိုင်များအတွက် folder။
တည်းဖြတ်ရန် `diagrams.net <http://diagrams.net>`_ ကို အသုံးပြုပါ။

`ros2_control <https://github.com/ros-controls/control.ros.org/blob/master/doc/resources/diagrams/ros2_control.drawio>`_ - ``ros2_control`` နှင့် ဆက်စပ်သော ပုံကြမ်းများ စုစည်းမှု။

  - ခြုံငုံသုံးသပ်ချက် ပုံကြမ်းများ
  - MoveIt2 နှင့် ပေါင်းစပ်ခြင်း
  - class diagram များ
  - lifecycle diagram များ
  - command နှင့် state interface နမူနာများ
  - mobile manipulator ဗိသုကာများ
  - Force-Control ဗိသုကာများ


ပုံများ (Images)
----------------
Documentation အတွက်လည်း အသုံးဝင်နိုင်သော တင်ဆက်မှုများအတွက် ထုတ်လုပ်ထားသော ပုံများ။

ros2_control ခြုံငုံသုံးသပ်ချက်
  .. image:: images/ros2_control_overview.png

ros2_control ရိုဘော့ကို MoveIt2 နှင့် ပေါင်းစပ်ခြင်း
  .. image:: images/ros2_control_robot_integration_with_moveit2.png

ရှုပ်ထွေးသော controller နှင့် semantic component များ၏ ဗိသုကာ-
  .. image:: images/complex_controllers_and_semantic_components.png

Command နှင့် state interface များ၏ ဗိသုကာ-
  .. image:: images/command_and_state_interfaces.png

Hardware interface များ၏ lifecycle-
  .. image:: images/hardware_interface_lifecycle.png

ros2_control ကို MoveIt2 နှင့် ပေါင်းစပ်ခြင်း
  .. image:: images/ros2_control_robot_integration_with_moveit2.png

Chained controller များပါသော Controller ဗိသုကာ - admittance controller နမူနာ
  .. image:: images/ros2_control_mobile_manipulator_control_arch_admittance_chaining.png

Chained controller များပါသော Controller ဗိသုကာ - admittance controller နမူနာ (URDF)
  .. image:: images/ros2_control_mobile_manipulator_controllers_admittance_chaining.png

Chained controller မပါသော Controller ဗိသုကာ - admittance controller နမူနာ
  .. image:: images/ros2_control_mobile_manipulator_control_arch_admittance_without_chaining.png

Chained controller များပါသော Controller ဗိသုကာ - mobile base controller နမူနာ
  .. image:: images/ros2_control_mobile_manipulator_control_arch_base_chaining.png

Chained controller များပါသော Controller ဗိသုကာ - mobile base controller နမူနာ (URDF)
  .. image:: images/ros2_control_mobile_manipulator_controllers_base_chaining.png

Chained controller မပါသော Controller ဗိသုကာ - admittance controller နမူနာ
  .. image:: images/ros2_control_mobile_manipulator_control_arch_base_without_chaining.png

Controller ဗိသုကာ - ခြုံငုံသုံးသပ်ချက်
  .. image:: images/ros2_control_mobile_manipulator_control_arch_convoluted_controllers.png

Controller ဗိသုကာ - URDF
  .. image:: images/ros2_control_mobile_manipulator_controllers_convoluted_controllers.png

Hardware ဗိသုကာ - ဟာ့ဒ်ဝဲသို့ သီးခြားဆက်သွယ်မှု (modular ဟာ့ဒ်ဝဲ)
  .. image:: images/ros2_control_mobile_manipulator_control_arch_independent_hardware.png

Hardware ဗိသုကာ - ဟာ့ဒ်ဝဲသို့ သီးခြားဆက်သွယ်မှု (modular ဟာ့ဒ်ဝဲ) (URDF)
  .. image:: images/ros2_control_mobile_manipulator_control_arch_independent_hardware_urdf.png

Hardware ဗိသုကာ - Arm မှတစ်ဆင့် gripper ဆက်သွယ်မှု
  .. image:: images/ros2_control_mobile_manipulator_control_arch_gripper_through_arm_comms.png

Hardware ဗိသုကာ - Arm မှတစ်ဆင့် gripper ဆက်သွယ်မှု (URDF)
  .. image:: images/ros2_control_mobile_manipulator_control_arch_gripper_through_arm_comms_urdf.png

Hardware ဗိသုကာ - ဟာ့ဒ်ဝဲသို့ တစ်စုတစ်စည်းတည်း ဆက်သွယ်မှု
  .. image:: images/ros2_control_mobile_manipulator_control_arch_monolitic_hardware.png

Hardware ဗိသုကာ - ဟာ့ဒ်ဝဲသို့ တစ်စုတစ်စည်းတည်း ဆက်သွယ်မှု (URDF)
  .. image:: images/ros2_control_mobile_manipulator_control_arch_monolitic_hardware_urdf.png

Hardware ဗိသုကာ - controller manager တစ်ခုတည်းတွင် ဟာ့ဒ်ဝဲများစွာ
  .. image:: images/ros2_control_mobile_manipulator_control_arch_multi_robots_in_one_controller_manager.png

နမူနာဖိုင်များ - ros2_control - "Controlko" mobile manipulator
  .. image:: images/ros2_control_mobile_manipulator.png

နမူနာဖိုင်များ - ros2_control - "Controlko" mobile manipulator (URDF)
  .. image:: images/ros2_control_mobile_manipulator_controllers.png

.. |CC-BY| image:: https://i.creativecommons.org/l/by/4.0/88x31.png
.. _CC-BY: https://creativecommons.org/licenses/by/4.0/
