.. _roscon2024_workshop:

ROSCon 2024 Workshop
====================

**နေရာ - Room 200**

**အချိန် - 13:00-17:00, 21. အောက်တိုဘာ 2024**

ros2_control: Controller များနှင့် ပျော်ရွှင်ခြင်း
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

  .. image:: images/ROSCon2024.png
      :scale: 50%

အကျဉ်းချုပ်
-------

ros2_control ဖရိမ်းဝက်သည် သင်အသုံးပြုနေသော ROS 2 ရိုဘော့စနစ်များအတွက် Kernel တစ်ခုအဖြစ် ဆောင်ရွက်သည်ကို သင်သိပြီးဖြစ်သော်လည်း application ရှုပ်ထွေးမှုများအတွက် အကူအညီလိုအပ်ပါက ဤလက်တွေ့သင်တန်းသည် သင့်အတွက်ဖြစ်ပါသည်။ လက်တွေ့သင်တန်းတွင် စက်မှုလုပ်ငန်းအမျိုးမျိုးမှ ထုတ်ကုန်များတွင် ros2_control controller များကို အသုံးပြုခြင်းနှင့် 24/7 လည်ပတ်စဉ် ပြဿနာအသေးအမွှားများအားလုံးအတွက် ဖြေရှင်းနည်းများကို ပြသထားပါသည်။

Cascade control နှင့် real-time state estimator များအတွက် အသုံးပြုသော controller chaining နှင့် သင့် control loop များတွင် jitter မရှိဘဲ ရှုပ်ထွေးသော တွက်ချက်မှုများကို လုပ်ဆောင်နိုင်စေသော asynchronous နှင့် "side-load" controller များကဲ့သို့သော concept များကို လက်တွေ့ကျကျ ခြုံငုံသုံးသပ်မှု ရရှိမည်ဖြစ်ပါသည်။ သင်၏ တက်ကြွစွာ ပါဝင်မှုကို ကျွန်ုပ်တို့ မျှော်လင့်ပါသည်!

ညီလာခံမတိုင်မီ
-------------------------------

အကြံပြုထားသော စနစ် setup-

* Ubuntu 22.04 သို့မဟုတ် Ubuntu 24.04
* docker engine နှင့် docker compose install လုပ်ထားရမည်

Docker မရှိပါက install လုပ်ရန် `docker ညွှန်ကြားချက်များ <https://docs.docker.com/engine/install/ubuntu>`_ ကို လိုက်နာပါ။

Docker compose မရှိပါက ``sudo apt-get install docker-compose-plugin`` ကို run ပါ သို့မဟုတ် install လုပ်ရန် `docker compose ညွှန်ကြားချက်များ <https://docs.docker.com/compose/install/linux/>`_ ကို လိုက်နာပါ။

Slides များကို `pdf <https://tinyurl.com/ros2control-pdf>`_ နှင့် `pptx <https://tinyurl.com/ros2control-pptx>`_ တွင် ရနိုင်ပါသည်။

Workshop မတိုင်မီ ကျွန်ုပ်တို့အသုံးပြုသော container ကို ကြိုတင် pull လုပ်ထားပါ-

.. code::

   docker pull bmagyar/roscon2024_workshop

လူများ (People)
------

ဤလက်တွေ့သင်တန်းကို ပံ့ပိုးပေးသူများ-

* Dr. Denis Stogl, `Stogl Robotics Consulting <https://stoglrobotics.de>`_
* Dr. Bence Magyar, `Locus Robotics <https://locusrobotics.com>`_
