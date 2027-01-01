.. _roscon2025_workshop:

ROSCon 2025 လက်တွေ့သင်တန်း
=======================


.. list-table::
    :widths: 50 50
    :align: center

    * - .. figure:: images/ROSCon2025.png

      - .. figure:: images/ROSConUK2025.png
          :figwidth: 75%

ros2_control: စိတ်ကြိုက် ရိုဘော့ Driver များ ရေးသားခြင်း
----------------------------------------------------------

ros2_control သည် ``MoveIt2`` နှင့် ``Nav2`` စနစ်များကဲ့သို့ ပြင်ပဖြေရှင်းနည်းများအတွက် ဟာ့ဒ်ဝဲနှင့် low-level ထိန်းချုပ်မှုကို abstraction ပြုလုပ်ပေးသော ဟာ့ဒ်ဝဲနှင့် မသက်ဆိုင်သည့် ထိန်းချုပ်မှုဖရိမ်းဝက်တစ်ခုဖြစ်ပါသည်။

ဤလက်တွေ့သင်တန်းသည် ros2_control ဖြင့် ရိုဘော့ driver များ ရေးသားခြင်းကို လက်တွေ့ကျကျ နက်ရှိုင်းစွာ လေ့လာနိုင်စေပါသည်။ Differential drive ရိုဘော့ကို implement လုပ်ထားသော embedded board တစ်ခုကို လက်တွေ့ပေါင်းစပ်ပုံကို မိတ်ဆက်ပေးပါမည်။

ထို့အပြင် အသုံးပြုရလွယ်ကူခြင်း၊ ပြောင်းလွယ်ပြင်လွယ်မှုနှင့် ကြောက်ကြစရာမလိုသော ခိုင်မာမှုတို့အတွက် ros2_control အသုံးပြုသည့် နယ်ပယ်မျိုးစုံမှ နမူနာများနှင့် အကောင်းဆုံးအလေ့အကျင့်များကို ပြသပါမည်။

ကြိုတင်လိုအပ်ချက်များ - ညီလာခံမတိုင်မီ
-----------------------------------------------

1. သင့်လက်တော့ပ်နှင့် ချိတ်ဆက်နိုင်သော **USB-C cable တစ်ခု ယူဆောင်လာပါ**! ၎င်းသည် power နှင့် data နှစ်မျိုးလုံးကို ပံ့ပိုးရပါမည်။

2. သင့်လက်တော့ပ်တွင် **Linux အခြေပြု OS** install ထားရန် အကြံပြုပါသည် (အကြံပြုချက် - Ubuntu 22.04 သို့မဟုတ် 24.04)။ အရာအားလုံးကို Docker container များထဲတွင် run မည်ဖြစ်သောကြောင့် local တွင် ROS setup လုပ်ရန် မလိုအပ်ပါ။

3. တက်ရောက်သူများတွင် `docker engine <https://docs.docker.com/engine/install/>`_ နှင့် `docker compose <https://docs.docker.com/compose/install/linux/>`_ plugin install လုပ်ထားရန် လိုအပ်ပါသည်။ Platform အမျိုးမျိုးအတွက် install လုပ်နည်းများကို လင့်ခ်ပေးထားသော စာမျက်နှာများတွင် တွေ့နိုင်ပါသည်။

သင့် setup ကို စစ်ဆေးရန်နှင့် download အများစုကို ကြိုတင်ရယူရန် တတ်နိုင်သမျှ စောစောစီးစီး pull လုပ်ပါ၊ သို့သော် နောက်ဆုံးအပ်ဒိတ်များ ရရှိစေရန် ရက်နီးလာချိန်တွင် ပြန်လည် pull ကြည့်ပါ!

.. code::

  wget https://tinyurl.com/roscontrol2025 -O docker-compose.yaml
  docker compose pull

Copy & paste အတွက် အကောင်းဆုံးအတွေ့အကြုံအတွက် GitHub repository ကို pull လုပ်နိုင်ပါသည်။ အချို့အရာများသည် နောက်ဆုံးသတ်မှတ်ထားခြင်း မရှိသေးသော်လည်း စောစောစီးစီးနှင့် မကြာခဏ pull လုပ်ခြင်းသည် ကောင်းသော အကြံဖြစ်ပါသည်။

.. code::

  git clone https://github.com/ros-controls/roscon2025_control_workshop

တင်ဆက်မှုဆလိုက်များ
------

:download:`တင်ဆက်မှုဆလိုက်များ - ros2_control: ရိုဘော့ Driver များဖြင့် ပျော်ရွှင်ခြင်း <presentations/ROSCon2025-Workshop_Fun_with_Robot_Drivers.pdf>`

လူများ
------

ဤလက်တွေ့သင်တန်းကို ပံ့ပိုးပေးသူများ-

* Dr.-Ing. Denis Stogl, `b>>robotized <https://en.b-robotized.com/>`_
* Dr. Bence Magyar, `Locus Robotics <https://locusrobotics.com>`_
* Marq Rasmussen, `Locus Robotics <https://locusrobotics.com>`_
* Sai Kishor Kothakota, `PAL Robotics <https://pal-robotics.com>`_
* Christoph Fröhlich, `Austrian Institute Of Technology <https://www.ait.ac.at>`_
