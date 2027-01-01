.. _roscon2026_workshop:

ROSCon 2026 လက်တွေ့သင်တန်း
=======================

.. figure:: images/ROSCon2026.png
    :figwidth: 40%
    :align: center

Scaling ros2_control: Async ဟာ့ဒ်ဝဲ Driver များမှ RL Inference Engine များအထိ
-------------------------------------------------------------------------------

ဤလက်တွေ့သင်တန်းသည် တစ်ပြိုင်နက်တည်း လုပ်ဆောင်မှု (synchronicity) ၏ အတားအဆီးကို ချိုးဖျက်ပါသည်။ I/O ပိတ်ဆို့မှုများကို ရှောင်ရှားနိုင်သော Asynchronous Hardware Interface များကို ဒီဇိုင်းဆွဲပုံနှင့် RL Policy Model များကို (ONNX/Torch မှတစ်ဆင့်) non-blocking controller များအဖြစ် deploy လုပ်ပုံကို သင်ယူရမည်ဖြစ်ပါသည်။ ကျွန်ုပ်တို့သည် အခြေခံ tutorial များကို ကျော်လွန်ပြီး ထုတ်လုပ်မှုအဆင့် (production-grade) စိန်ခေါ်မှုများဖြစ်သည့် thread-safe data ဖလှယ်မှု၊ inference jitter စီမံခန့်ခွဲမှု၊ driver များနှင့် controller များကို ရိုဘော့ controller များနှင့် တစ်ပြိုင်နက်တည်းဖြစ်စေရန် ချိန်ညှိခြင်းနှင့် real-time တည်ငြိမ်မှုကို ထိန်းသိမ်းခြင်းတို့ကို ကိုင်တွယ်ပါမည်။

ဤလက်တွေ့သင်တန်းသည် ros2_control ကို သင့်ထုတ်လုပ်မှုစနစ်များထဲသို့ ပေါင်းစပ်ပုံနှင့် RL policy များကို ဟာ့ဒ်ဝဲပေါ်တွင် deploy လုပ်ပုံကို ပြသပါမည်။

ကြိုတင်လိုအပ်ချက်များ - ညီလာခံမတိုင်မီ
-----------------------------------------------

1. သင့်လက်တော့ပ်တွင် **Linux အခြေပြု OS** install ထားရန် အကြံပြုပါသည် (အကြံပြုချက် - Ubuntu 24.04)။ အရာအားလုံးကို Docker container များထဲတွင် run မည်ဖြစ်သောကြောင့် local တွင် ROS setup လုပ်ရန် မလိုအပ်ပါ။

2. တက်ရောက်သူများတွင် `docker engine <https://docs.docker.com/engine/install/>`_ နှင့် `docker compose <https://docs.docker.com/compose/install/linux/>`_ plugin install လုပ်ထားရန် လိုအပ်ပါသည်။ Platform အမျိုးမျိုးအတွက် install လုပ်နည်းများကို လင့်ခ်ပေးထားသော စာမျက်နှာများတွင် တွေ့နိုင်ပါသည်။

သင့် setup ကို စစ်ဆေးရန်နှင့် download အများစုကို ကြိုတင်ရယူရန် တတ်နိုင်သမျှ စောစောစီးစီး pull လုပ်ပါ၊ သို့သော် နောက်ဆုံးအပ်ဒိတ်များ ရရှိစေရန် ရက်နီးလာချိန်တွင် ပြန်လည် pull ကြည့်ပါ!

.. code::

  wget https://tinyurl.com/roscontrol2026 -O docker-compose.yaml
  docker compose pull

Copy & paste အတွက် အကောင်းဆုံးအတွေ့အကြုံအတွက် GitHub repository ကို pull လုပ်နိုင်ပါသည်။ အချို့အရာများသည် နောက်ဆုံးသတ်မှတ်ထားခြင်း မရှိသေးသော်လည်း စောစောစီးစီးနှင့် မကြာခဏ pull လုပ်ခြင်းသည် ကောင်းသော အကြံဖြစ်ပါသည်။

.. code::

  git clone https://github.com/ros-controls/roscon2026_control_workshop

တင်ဆက်မှုဆလိုက်များ
------

:download:`တင်ဆက်မှုဆလိုက်များ - ros2_control ကို ချဲ့ထွင်ခြင်း: Async ဟာ့ဒ်ဝဲ Driver များမှ RL Inference Engine များအထိ <presentations/ROSCon2026_Workshop_From-async-hw-drivers-to-RL-inference-engines.pdf>`

လူများ
------

ဤလက်တွေ့သင်တန်းကို ပံ့ပိုးပေးသူများ-

* Dr. Bence Magyar, Principal Software Engineer, `Locus Robotics <https://locusrobotics.com>`_
* Sai Kishor Kothakota, Robotics Engineer, `PAL Robotics <https://pal-robotics.com>`_
* Christoph Fröhlich, `AIT Austrian Institute of Technology GmbH <https://www.ait.ac.at>`_
* Dr.-Ing. Denis Stogl, `b>>robotized <https://en.b-robotized.com/>`_
* Marq Rasmussen, `KUKA Robotics <https://www.kuka.com>`_
