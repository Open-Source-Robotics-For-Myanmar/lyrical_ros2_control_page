.. _roscon2023_workshop:

ROSCon 2023 လက်တွေ့သင်တန်း
====================

**နေရာ - Imperial 9**

**အချိန် - 13:00-17:00, 18. အောက်တိုဘာ 2023**

ros2_control ကို အရှိန်မြှင့်အသုံးပြုခြင်း
^^^^^^^^^^^^^^^^^^^^^^^^

  .. image:: images/ROSCon2023.jpg
      :scale: 50%

အကျဉ်းချုပ်
-------

ros2_control ဖရိမ်းဝက်သည် သင်အသုံးပြုနေသော ROS 2 ရိုဘော့စနစ်များအတွက် Kernel တစ်ခုအဖြစ် ဆောင်ရွက်သည်ကို သင်သိပြီးဖြစ်သော်လည်း application ရှုပ်ထွေးမှုများနှင့် ရုန်းကန်နေပါက ဤလက်တွေ့သင်တန်းသည် သင့်အတွက်ဖြစ်ပါသည်။ လက်တွေ့သင်တန်းတွင် စက်မှုလုပ်ငန်းအမျိုးမျိုးမှ ထုတ်ကုန်များတွင် ros2_control အသုံးပြုခြင်းနှင့် 24/7 လည်ပတ်စဉ် ပြဿနာအသေးအမွှားအားလုံးအတွက် ဖြေရှင်းနည်းများကို ပြသထားပါသည်။

Controller chaining, ဟာ့ဒ်ဝဲကို modular လုပ်ခြင်း၊ ရိုဘော့အများအပြားပါသော ဗိသုကာများ၊ parameter ထည့်သွင်းခြင်းနှင့် ရှုပ်ထွေးသောစနစ်များကို debug လုပ်ခြင်းကဲ့သို့သော concept များကို လက်တွေ့ကျကျ ခြုံငုံသုံးသပ်မှု ရရှိမည်ဖြစ်ပါသည်။ ဤလုပ်ဆောင်ချက်များကို ပြသခြင်းအပြင် သင့်ရှုပ်ထွေးသော application ကို ယူဆောင်လာပြီး ros2_control ရှိ ရှိပြီးသားနှင့် လိုအပ်နိုင်သော tooling များအကြောင်း ဆွေးနွေးခြင်းဖြင့် ဆွေးနွေးမှုတွင် သင့်ပါဝင်မှုကို ကျွန်ုပ်တို့ မျှော်လင့်ပါသည်။

တင်ဆက်မှုဆလိုက်များ
------

:download:`တင်ဆက်မှု - ros2_control - ros2_control on Steroids <presentations/ROSCon2023_Workshop_ros2_control_on_Steroids.pdf>`

ညီလာခံမတိုင်မီ
-------------------------------

အကြံပြုထားသော စနစ် setup-

* Ubuntu 20.04 သို့မဟုတ် Ubuntu 22.04
* docker engine နှင့် docker compose install လုပ်ထားရမည်

Docker မရှိပါက install လုပ်ရန် `docker ညွှန်ကြားချက်များ <https://docs.docker.com/engine/install/ubuntu>`_ ကို လိုက်နာပါ။

Docker compose မရှိပါက ``sudo apt-get install docker-compose-plugin`` ကို run ပါ သို့မဟုတ် install လုပ်ရန် `docker compose ညွှန်ကြားချက်များ <https://docs.docker.com/compose/install/linux/>`_ ကို လိုက်နာပါ။

ပြီးပါက အောက်ပါအတိုင်း run ပြီး workshop container ၏ နောက်ဆုံး version ကို ရယူပါ-

``docker pull bmagyar/roscon2023_workshop:latest``

ယခု workspace ကို setup လုပ်ရန် သင်ထားလိုသောနေရာတွင် အောက်ပါ command များကို run ပါ-

  .. code-block:: shell

    mkdir -p ws/src
    cd ws/src
    git clone https://github.com/ros-controls/roscon2023_control_workshop
    vcs import --input roscon2023_control_workshop/roscon2023_control_workshop.ci.repos .


Dependency အားလုံး setup လုပ်ထားပါက local တွင် run နိုင်ပါသည်။
အခြားရွေးချယ်မှုမှာ dependency အားလုံးပါဝင်ပြီး workspace ကို compile ရန် အသင့်ဖြစ်နေသော container ကို အသုံးပြုခြင်းဖြစ်ပါသည်။ ယခင်နှင့် terminal တူညီသော terminal ကို (သို့မဟုတ် ``ws/src`` တွင် ထားသော terminal အသစ်တစ်ခုကို) အသုံးပြု၍ run ပါ-

  .. code-block:: shell

    docker compose -f roscon2023_control_workshop/docker/docker-compose.yaml run dev
    tmux
    source /opt/ros/rolling/setup.bash
    colcon build --symlink-install
    source install/setup.bash


``CTRL+B`` နှင့် ``"`` ကိုနှိပ်ပြီး ``CTRL+B`` နှင့် ``%`` ကိုနှိပ်ခြင်းဖြင့် ``tmux`` တွင် terminal နောက်ထပ် ၂ ခု ဖွင့်ပါ။

``CTRL+B`` နှင့် ``ARROW`` ခလုတ်များကို အသုံးပြု၍ tmux အတွင်း သွားလာနိုင်ပါသည်။

လူများ
------

ဤလက်တွေ့သင်တန်းကို ပံ့ပိုးပေးသူများ-

* Denis Stogl
* Bence Magyar
