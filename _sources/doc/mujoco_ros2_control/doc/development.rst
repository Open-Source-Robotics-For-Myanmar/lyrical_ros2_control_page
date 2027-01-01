တီထွင်သူများ လမ်းညွှန်
================

ဤပက်ကေ့ဂျ်ကို လိုက်လျောညီထွေသော မည်သည့်စနစ်တွင်မဆို colcon workspace အဖြစ် "ပုံမှန်" တည်ဆောက်နိုင်သည်။
သို့သော် ဤပက်ကေ့ဂျ်တွင် တီထွင်သူများကို လုံးဝခွဲထားသော စနစ်ပတ်ဝန်းကျင်တွင် အလုပ်လုပ်နိုင်စေသော ကိုယ့်အကြောင်းကိုယ်ပြည့်စုံ workflow နှစ်ခု ပါရှိသည်။
၎င်းသည် အထောက်အပံ့ပြု workflow များနှင့် တသမတ်တည်းဖြစ်စေရန် အာမခံပြီး၊ သီးခြား ROS၊ apt သို့မဟုတ် pip dependency များကို စက်တွင်းတွင် ထည့်သွင်းရန် မလိုအပ်တော့ပေ။

Pixi တီထွင်ရေးလုပ်ငန်းစဉ်
--------------------------

`pixi <https://pixi.sh/latest/installation/>`_ နှင့် `robostack <https://robostack.github.io>`_ လုပ်ငန်းစဉ်ကိုလည်း ပံ့ပိုးထားသည်။
လုပ်ငန်းစဉ်သည် `pixi-build-ros <https://prefix-dev.github.io/pixi-build-backends/backends/pixi-build-ros/>`_ backend ကို အသုံးပြုပြီး
dependency အားလုံး (ROS အပါအဝင်) ကို ခွဲထားသော virtual environment တွင် ထည့်သွင်းသည်။
လုပ်ငန်းစဉ်သည် လက်ရှိတွင် Jazzy နှင့်သာ တွဲဖက်လုပ်ဆောင်နိုင်သည်။

လုပ်ဆောင်ရန် pixi ကို ထည့်သွင်းထားကြောင်း အတည်ပြုပါ။
ထို့နောက် repository root မှ:

.. code-block:: bash

   # ပတ်ဝန်းကျင်ကို ထည့်သွင်းခြင်း
   pixi install --frozen

   # build ပတ်ဝန်းကျင်ကို ပြင်ဆင်ခြင်း
   pixi run setup-colcon

   # ပက်ကေ့ဂျ်ကို တည်ဆောက်ခြင်း
   pixi run build

   # စမ်းသပ်မှုများကို လုပ်ဆောင်ခြင်း
   pixi run test

pixi သည် ထည့်သွင်းထားသော ပက်ကေ့ဂျ်ပတ်ဝန်းကျင်ကို source လုပ်သော interactive shell ကိုလည်း ပံ့ပိုးသည်။

.. code-block:: bash

   # Interactive shell ပတ်ဝန်းကျင်ကို စတင်ပြီး ပုံမှန်အတိုင်း လုပ်ဆောင်ခြင်း
   pixi shell

   # ပုံမှန်အတိုင်း တည်ဆောက်ခြင်း
   colcon build

   # ထို့နောက် environment ကို source လုပ်ပြီး စမ်းသပ် application ကို စတင်ခြင်း
   source install/setup.bash
   ros2 launch mujoco_ros2_control_demos demo.launch.py

pixi နှင့် ROS အကြောင်း အသေးစိတ်သိလိုပါက documentation သို့မဟုတ် အောက်ပါ
`blog post <https://jafarabdi.github.io/2025/08/23/ros2-pixi-dev/>`_.

Docker တီထွင်ရေးလုပ်ငန်းစဉ်
----------------------------

ဤပရောဂျက်တွင် ခွဲထားသော ပတ်ဝန်းကျင်အတွင်း တီထွင်ရေးနှင့် စမ်းသပ်ရေးအတွက် ``docker-compose.yml`` နှင့် ``docker/Dockerfile`` ပါဝင်သည်။

.. note::

container သည် host UI ကို အသုံးပြုနိုင်စေရန် docker ကို ``xhost +local:docker`` ဖြင့် xhost အသုံးပြုခွင့်ပေးရန် လိုအပ်နိုင်သည်။

.. code-block:: bash

   docker compose build

service ကို အောက်ပါကွပ်မျက်နှာများဖြင့် စတင်နိုင်သည်:

.. code-block:: bash

   # shell တစ်ခုတွင် service ကို စတင်ခြင်း (သို့မဟုတ် detached အနေဖြင့် စတင်ခြင်း)
   docker compose up

   # အခြား shell မှ ဆက်သွယ်ခြင်း
   docker compose exec dev bash

၎င်းသည် source code ကို colcon workspace တွင် mount လုပ်ထားသော container ကို စတင်ပေးမည်။
၎င်းနေရာမှ source ကို ပြင်ဆင်၊ တည်ဆောက်၊ စမ်းသပ် သို့မဟုတ် ပုံမှန်အတိုင်း အသုံးပြုနိုင်သည်။
ဥပမာ ပါဝင်သော စမ်းသပ် scene ကို အောက်ပါကဲ့သို့ စတင်နိုင်သည်:

.. code-block:: bash

   # ပါဝင်သော mujoco simulate application ဖြင့် စမ်းသပ်ခြင်း
   /opt/ros/${ROS_DISTRO}/opt/mujoco_vendor/bin/simulate ${ROS_WS}/src/mujoco_ros2_control/mujoco_ros2_control_demos/demo_resources/scene.xml

   # သို့မဟုတ် စမ်းသပ် ROS control interface ကို စတင်ခြင်း
   ros2 launch mujoco_ros2_control_demos demo.launch.py

.. note::

container များအတွင်း rendering context များသည် ရှုပ်ထွေးနိုင်သည်။

အသုံးပြုသူ၏ host OS သို့မဟုတ် GPU ကို ပံ့ပိုးရန် compose file ကို ပြင်ဆင်ရန် လိုအပ်နိုင်သည်။
အသေးစိတ်အတွက် compose file ရှိ မှတ်ချက်များကို ကြည့်ပါ။
