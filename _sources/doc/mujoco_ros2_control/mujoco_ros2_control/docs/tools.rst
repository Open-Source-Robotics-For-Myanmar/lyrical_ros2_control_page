URDF မှ MJCF ပြောင်းလဲခြင်း
========================

.. warning::

   ဤtool သည် hacky ဖြစ်ပြီး *အလွန်* စမ်းသပ်ဆိုင်ရာဖြစ်သည်။
   အလုပ်မလုပ်သောအရာများ ရှိနိုင်ကြောင်း မျှော်လင့်ပါ။

MuJoCo က URDF များကို တိုက်ရိုက်မဖတ်နိုင်သောကြောင့် robot description ကို MJCF အဖြစ် ပြောင်းလဲရာတွင် ကူညီရန် URDF မှ MJCF ပြောင်းလဲသည့် helper tool ကို ရေးထားသည်။
၎င်းကို offline သို့မဟုတ် runtime တွင် လုပ်ဆောင်နိုင်သည်။ နမူနာအတွက်
`demo 2 <https://github.com/ros-controls/mujoco_ros2_control/blob/main/mujoco_ros2_control_demos/launch/02_mjcf_generation.launch.py>`_
ကို ကြည့်ပါ။

အထက်ပါ သတိပေးချက်တွင် ဖော်ပြထားသည့်အတိုင်း ထပ်မံပြောပါမည်ဆိုလျှင် ဤtool များသည် အလွန်စမ်းသပ်ဆိုင်ရာဖြစ်သည်။
ၤင်းတို့ကို ကူညီမှုနှင့် စတင်လေ့ကျင့်ရန်အတွက်သာ ရည်ရွယ်ထားပြီး input အားလုံးတွင် တိကျစွာ အလုပ်လုပ်မည် သို့မဟုတ် အသင့်တော်တော် အလုပ်လုပ်မည် မဟုတ်ပါ။

နောက်ထပ် ရှင်းလင်းမှု၊ documentation နှင့် အကြံပြုချက်များကို ဆက်လက်ပြင်ဆင်နေဆဲဖြစ်သည်။

ပြောင်းလဲမှု Tool အသုံးပြုခြင်း
---------------------

လက်ရှိရရှိနိုင်သော tool မှာ ``make_mjcf_from_robot_description`` ဖြစ်ပြီး အောက်ပါနည်းဖြင့် လုပ်ဆောင်နိုင်သည်:

.. code-block:: bash

   ros2 run mujoco_ros2_control make_mjcf_from_robot_description.py

(သို့မဟုတ်)

.. code-block:: bash

   ros2 run mujoco_ros2_control robot_description_to_mjcf.sh

``robot_description_to_mjcf.sh`` ကို ပထမဆုံးလုပ်ဆောင်သည့်အခါ ``$ROS_HOME/ros2_control`` တွင် Python virtual environment ဖန်တီးပြီး လိုအပ်သော dependency အားလုံးကို ထည့်သွင်းသည်။
တပ်ဆင်ပြီးသည်နှင့် script က environment ကို source လုပ်ပြီး ``make_mjcf_from_robot_description.py`` ကို လုပ်ဆောင်သည်။
နောက်တစ်ကြိမ်များတွင် ရှိနေသော virtual environment ကို ပြန်လည်အသုံးပြုသည်။

မူလအနေဖြင့် tool က ``/robot_description`` topic မှ URDF ကို ယူသည်။
သို့သော် လုပ်ဆောင်ချိန်တွင် configuration ပြုလုပ်နိုင်သည်။
option အပြည့်အစုံကို argument parser ထဲမှ ကြည့်နိုင်သည်:

.. code-block:: bash

   $ ros2 run mujoco_ros2_control make_mjcf_from_robot_description.py -h
   usage: make_mjcf_from_robot_description.py [-h] [-u URDF] [-r ROBOT_DESCRIPTION] [-m MUJOCO_INPUTS] [-o OUTPUT] [-p PUBLISH_TOPIC] [-c] [-s] [-f]
                                              [--fuse | --no-fuse] [-a ASSET_DIR] [--scene SCENE]

   Convert a full URDF to MJCF for use in MuJoCo

   options:
     -h, --help            show this help message and exit
     -u URDF, --urdf URDF  Optionally pass an existing URDF file (default: None)
     -r ROBOT_DESCRIPTION, --robot_description ROBOT_DESCRIPTION
                           Optionally pass the robot description string (default: None)
     -m MUJOCO_INPUTS, --mujoco_inputs MUJOCO_INPUTS
                           Optionally specify a defaults xml for default settings, actuators, options, and additional sensors (default: None)
     -o OUTPUT, --output OUTPUT
                           Generated output path (default: mjcf_data)
     -p PUBLISH_TOPIC, --publish_topic PUBLISH_TOPIC
                           Optionally specify the topic to publish the MuJoCo model (default: None)
     -c, --convert_stl_to_obj
                           If we should convert .stls to .objs (default: False)
     -s, --save_only       Save files permanently on disk; without this flag, files go to a temporary directory (default: False)
     -f, --add_free_joint  Adds a free joint before the root link of the robot in the urdf before conversion (default: False)
     --fuse, --no-fuse     Allows MuJoCo to merge static bodies. Use --no-fuse to prevent merging. (default: True)
     -a ASSET_DIR, --asset_dir ASSET_DIR
                           Optionally pass an existing folder with pre-generated OBJ meshes. (default: None)
     --scene SCENE         Optionally pass an existing xml for the scene (default: None)

နမူနာ URDF နှင့် inputs ဖိုင်ကို
`test_robot.urdf <https://github.com/ros-controls/mujoco_ros2_control/blob/main/mujoco_ros2_control_demos/demo_resources/robot/test_robot.urdf>`_
နှင့်
`test_inputs.xml <https://github.com/ros-controls/mujoco_ros2_control/blob/main/mujoco_ros2_control_demos/demo_resources/mjcf_generation/test_inputs.xml>`_.

.. TODO: စမ်းသပ်လမ်းကြောင်းများကို အပ်ဒိတ်လုပ်ရန်

URDF ကို ပြောင်းလဲရန် repository root မှ အောက်ပါတို့ကို လုပ်ဆောင်ပါ:

.. code-block:: bash

   # လိုအပ်သည့်အခါ dependency များကို လျှင်မြန်စွာ ထည့်သွင်းသည်
   ros2 run mujoco_ros2_control robot_description_to_mjcf.sh \
     --save_only \
     -u mujoco_ros2_control_demos/demo_resources/robot/test_robot.urdf \
     -m mujoco_ros2_control_demos/demo_resources/mjcf_generation/test_inputs.xml \
     -o /tmp/output/

``/tmp/output/`` directory တွင် config package ရှိ သင့်တော်ရာတည်နေရာများသို့ ကူးယူနိုင်သော လိုအပ် asset နှင့် MJCF ဖိုင်များ ပါဝင်မည်။
နောက်ပိုင်းတွင် လိုအပ်သလို ပြင်ဆင်နိုင်သည်။

.. code-block:: bash

   ros2 run mujoco_vendor simulate /tmp/output/mujoco_description_formatted.xml

စမ်းသပ် robot တွင် အထောက်အပံ့ပြုလုပ်ဆောင်ချက်များစွာ ပါဝင်သည်။ ၎င်းကို လမ်းညွှန်အဖြစ် အသုံးပြုရန် အကြံပြုပါသည်။

.. note::

   ``make_mjcf_from_robot_description.py`` script က ``trimesh``, ``mujoco``, ``coacd`` နှင့် ``obj2mjcf`` ကို လိုအပ်သည်။
   ၎င်းတို့ကို စနစ်တစ်ခုလုံးတွင် ထည့်သွင်းထားသင့်သည် သို့မဟုတ် command မလုပ်မီ source လုပ်ထားသော virtual environment တွင် ရရှိသင့်သည်။

.. note::

   ဤစာမျက်နှာသည် robot များအတွက် MJCF ဖန်တီးမှုကို အဓိကထားသည်။
   အရာဝတ္ထုများအတွက် MJCF ကို :doc:`မော်ဒယ်ပြုလုပ်ခြင်းနှင့် ဖန်တီးခြင်း <modeling_tips>` documentation တွင် ကြည့်ပါ။

မှတ်စုများ
-----

.. note::

၎င်းတွင် အကြောင်းပြန်ရှင်းနိုင်သော အလေးချိန်မြင့် non-ROS dependency များစွာ ပါဝင်သည်:

- MuJoCo Python API
- trimesh — တြိကောဏ mesh များကို load လုပ်သုံးသော Python library။
- obj2mjcf — Wavefront OBJ ဖိုင်များကို material အလိုက် MuJoCo mesh အများအပြားအဖြစ် ပြောင်းလဲသည့် tool။
- xml.dom (လက်ရှိရနိုင်မရနိုင် မသေချာ)

အလိုအလျောက်ပြောင်းလဲမှုလုပ်ငန်းစဉ်၏ ကြမ်းကြမ်းတမ်းတမ်း အစီအစဉ်
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- robot description URDF ကို ဖတ်သည်။
- ပြောင်းလဲမှုအတွက် လိုအပ်သော အချက်အလက်ပေးသည့် mujoco tag ကို ထည့်သည်။
- ``package://`` ရှိ package name များကို absolute filepath များသို့ အစားထိုးသည်။

  .. note::

     ထပ်တူ mesh ဖိုင်များသည် output ``assets`` folder ထဲတွင် ပဋိပက္ခမဖြစ်စေရန် ``_N`` နောက်ဆက်ခံရမည်။
     ဥပမာ၊ sim တစ်ခုတည်းတွင် UR robot အမျိုးမျိုး လုပ်ဆောင်ပါက ``shoulder.dae`` ဖိုင်များစွာ ရှိမည်။

- mesh အားလုံး၏ absolute filepath (``<visual>`` နှင့် ``<collision>`` tag နှစ်ခုစလုံးမှ) ကို ဖတ်ပြီး
  လက်ရှိ working directory နှင့် ဆက်စပ်၍ ``mjcf_data/`` အောက်ရှိ ``assets/`` folder တွင် ဖိုင်တည်ဆောက်ကာ
  URDF mesh path များကို ထိုတည်နေရာကို ညွှန်ရန် ပြန်ရေးသည်။

- visual နှင့် collision ပုံသဏ္ဍာန်ကို သီးခြားစီ ကိုင်တွယ်သည်:

  - **Visual** ပုံသဏ္ဍာန်ကို rendering အတွက်သာ အသုံးပြုသည် (``visual`` class)။ Visual mesh များသည်
    ရိုးရိုး reference ဖြစ်ပြီး ``.stl``/``.obj`` ကို အတိုင်းထားကာ ``.dae`` ကိုသာ ``.obj`` သို့ ပြောင်းသည်
    (MuJoCo က DAE ဖတ်မရပါ)။ ၎င်းတို့သည် ``assets/visual/`` အောက်တွင် ရှိပြီး **မခွဲဘဲ** ဖြစ်သည်။ အရောင်ကို geom の ``rgba`` အဖြစ် သက်ရောက်စေသည်။
  - **Collision** ပုံသဏ္ဍာန်က physics ကို မောင်းနှင်သည် (``collision`` class)။ Collision *primitive*
    (box/sphere/cylinder/capsule) များကို တိုက်ရိုက် အသုံးပြုသည်။ Collision *mesh* များကိုလည်း
    (whole-mesh collision geom တစ်ခုအဖြစ်) တိုက်ရိုက်အသုံးပြုသည်။ **သို့သော်** ၎င်းတို့၏ link ကို
    ``decompose_mesh`` input တွင် သတ်မှတ်ထားပါက ၎င်းကို obj2mjcf (coacd) ဖြင့်
    တောင်းဆို threshold အရ ``assets/decomposed/`` အောက်တွင် convex-decompose လုပ်သည်။
    ၎င်းကြောင့် decomposition ကို link တစ်ခုစီအတွက် ရွေးချယ်ဖြစ်သည်။
  - Link က ``<collision>`` မသတ်မှတ်ထားပါက ၎င်း၏ ``<visual>`` မှ collision တစ်ခုကို ဖန်တီးသည်။
    visual mesh ကို collision shape အဖြစ် ပြန်အသုံးပြုသည်။ ဤ synthesis က URDF level တွင် ဖြစ်ပြီး
    MuJoCo က fixed-jointed body များကို ပေါင်းစည်းထားသော်လည်း link တစ်ခုစီအတွက် မှန်ကန်စွာ ရှိမည်။
    visual နှင့် collision တစ်ခုတည်းအသုံးပြုသော mesh ကို တစ်ကြိမ်သာ ပြောင်းပြီး နှစ်ခုလုံးအတွက် ပြန်အသုံးပြုသည်။
    (ထို link က decomposition တောင်းဆိုပါက whole mesh ကို render လုပ်ပြီး decomposed piece များကို collision လုပ်သည်)။
  - ``replace_collision`` input (မူလ ``stage="mjcf"``) တွင် နာမည်တပ် link က အထက်ဖော်ပြထားသော
    အားလုံးကို ကျော်ပြီး ၎င်း၏ collision ပုံသဏ္ဍာန် (ရေးသားထား သို့မဟုတ် synthesized) ကို လုံးဝဖယ်ပြီး
    ပြောင်းလဲမည် မဟုတ်ပါ။ အသုံးပြုသူရေးသားသော MJCF fragment (primitive တစ်ခု သို့မဟုတ် အများ၊
    nested sub-body အောက်တွင် အုပ်စုဖွဲ့နိုင်) ကို ၎င်းနေရာတွင် ထည့်သည်။ ``stage="urdf"`` တွင်
    ထို link の ``<collision>`` tag များကို အထက်လုပ်ဆောင်မှုမတိုင်မီ အသုံးပြုသူရေး URDF နေရာများဖြင့်
    အစားထိုးသည်။ ၤင်းတို့ကို conversion ပြီး authored collision အတိုင်း ပေါင်းသည်။ အသေးစိတ်ကို
    :ref:`replace_collision attribute reference <threshold-attribute>`.
  - geom နှစ်မျိုးစလုံးတွင် explicit attribute များကို တိုက်ရိုက် ရေးသည်။ ၤင်းကြောင့် visual/collision
    ခွဲပုံက အသုံးပြုသူပေးသော ``<default class="...">`` block ပေါ် မူတည်မနေပါ:

    - **Visual** geom (``class="visual"``) က render-only ဖြစ်ပြီး လုံးဝမတိုးမိဘဲ မိမိ material သို့မဟုတ် ``rgba`` ကို ထိန်းထားသည်။
    - **Collision** geom (``class="collision"``)၊ primitive နှင့် whole mesh များသည်
      collision လုပ်ပြီး viewer တွင် group toggle ဖြင့် မြင်ရလွယ်စေရန် ``bright_orange`` material ဖြင့် အရောင်ထိုးသည်။
      material ကို ကြိုတင်မသတ်မှတ်ထားပါက ``<asset>`` တွင် အလိုအလျောက် ထည့်သည်။
      ရှိပြီးသားအဓိပ္ပါယ်ဖွင့်ဆိုချက် (ဥပမာ ``mujoco_inputs`` မှ) ကို မပြောင်းပါ။
    - **Decomposed collision** piece (``class="decomposed_collision"``) က အခြား collision geom အတိုင်း collide လုပ်သော်လည်း
      မိမိ viewer group တွင် ရှိပြီး convex decomposition ကို အခြား collision များနှင့် လွတ်လပ်စွာ toggle လုပ်နိုင်သည်။
      အရောင်မထိုးဘဲ obj2mjcf の piece တစ်ခုစီအရောင်ကို ထိန်းထားသဖြင့် individual convex hull များကို ခွဲခြားနိုင်သည်။

- visual နှင့် collision ပုံသဏ္ဍာန်ကို သီးခြားစီ ကိုင်တွယ်သည်:

  - ``<visual>`` ပုံသဏ္ဍာန်ကို rendering အတွက်သာ အသုံးပြုသည် (``visual`` class)။
  - ``<collision>`` ပုံသဏ္ဍာန်က physics ကို မောင်းနှင်သည် (``collision`` class)။ Link က
    ``<collision>`` မသတ်မှတ်ထားပါက ၎င်း၏ ``<visual>`` မှ collision ကို synthesized လုပ်ပြီး
    visual mesh ကို collision shape အဖြစ် ပြန်အသုံးပြုသည် (ယခင်အပြုအမူ)။
    ဤ synthesis က URDF level တွင် ဖြစ်ပြီး MuJoCo က fixed-jointed body များကို ပေါင်းထားသော်လည်း
    link တစ်ခုစီအတွက် မှန်ကန်စွာ ရှိနေမည်။

- ပြောင်းလဲမှုအတွက် အသုံးပြုနိုင်သော အသစ် format လုပ်ထားသည့် robot description XML ဖိုင်ကို publish လုပ်သည်။
- အသစ်သော robot description URDF ဖိုင်ကို ပြောင်းလဲသည်။
- MJCF ဗားရှင်းရရှိရန် MuJoCo ပြောင်းလဲမှု tool ကို လုပ်ဆောင်သည်။
- ပိုမိုကောင်းမွန်သော camera နှင့် scene အချက်အလက်ပေးသော မူလ ``scene.xml`` ဖိုင်ကို ကူးယူထည့်သည်။
- ကျန်ရှိသော site၊ item နှင့် အခြား စိတ်ကြိုက် input များကို ထည့်သည်။

URDF အတွင်း MuJoCo Input များ Embed လုပ်ခြင်း
-------------------------------------

MuJoCo သီးသန့်အချက်အလက်ကို URDF အတွင်း (ယေဘုယျအားဖြင့် xacro အတွင်း) တိုက်ရိုက် embed လုပ်နိုင်သည်။
ထို့ကြောင့် URDF → MJCF ပြောင်းလဲမှု script က ၎င်းကို ဖတ်ယူပြီး သက်ဆိုင်သော tag များကို
ဖန်တီးထားသော MJCF ထဲသို့ ထည့်သွင်းနိုင်သည်။ အသေးစိတ်အတွက်
`test_robot.urdf <https://github.com/ros-controls/mujoco_ros2_control/blob/main/mujoco_ros2_control_demos/demo_resources/robot/test_robot.urdf>`_
ကို ကြည့်ပါ။

Top-level container
~~~~~~~~~~~~~~~~~~~~

သင့် xacro/URDF အတွင်း ``<mujoco_inputs>`` element ကို အသုံးပြုပါ။ converter က ဤ element ကို ရှာဖွေပြီး
၎င်း၏ child များကို MJCF အဖြစ် ကူးယူ သို့မဟုတ် လုပ်ဆောင်သည်။

အဓိက sub-element များ
^^^^^^^^^^^^^^^^^

``raw_inputs``
   ဖန်တီးထားသော MJCF ထဲသို့ အပြည့်အဝ ကူးယူမည့် မည်သည့် MJCF XML fragment မဆို။
   ပြောင်းလဲမှုမလိုသော element များအတွက် အသုံးပြုပါ (ဥပမာ ``option``, ``default``,
   ``actuator``, ``tendon``, ``equality``, ရိုးရှင်းသော ``sensor`` အဓိပ္ပါယ်ဖွင့်ဆိုချက်များ စသည်)။
   See ``test_robot.urdf``.

   အောက်ပါ
   body များအကြား contact ကို ဖယ်ရှားနိုင်သည်:
   `contact/exclude tag <https://mujoco.readthedocs.io/en/stable/XMLreference.html#contact-exclude>`_.

``processed_inputs``
   converter က နားလည်ပြီး တရားဝင် MJCF entry များအဖြစ် လုပ်ဆောင်သည့် အဆင်ပြေသော tag များ။
   converter က MJCF element များကို ပြောင်းလဲ သို့မဟုတ် ဖန်တီးရသည့်အခါ အသုံးပြုပါ (ဥပမာ
   camera၊ lidar rangefinder၊ mesh decomposition hint သို့မဟုတ် ရည်ရွယ်ချက်ပြင်ဆင်မှုများ)။
   အဖြစ်များသော processed tag များ (demo converter အထောက်အပံ့):

   - ``decompose_mesh`` (attribute များ: ``mesh_name``, ``threshold``) — ``obj2mjcf``/decompose step
     လုပ်ဆောင်စဉ် mesh decomposition တောင်းဆိုသည်။ mesh ကြီးများကို collision hull ခိုင်မာစွာဖန်တီးရန်
     ခွဲရသည့်အခါ အသုံးဝင်သည်။ gripper finger နှင့် robot က ထိတွေ့မည့် object handle များကဲ့သို့
     အရာများအတွက် အထူးအသုံးဝင်သည်။
   - ``camera`` (attribute များ: ``site``, ``name``, ``fovy``, ``mode``, ``resolution``) —
     ပေးထားသော URDF site (frame) တွင် တပ်ဆင်ထားသည့် camera ကို MJCF ထဲသို့ ထည့်ရန် converter ကို ညွှန်သည်။
     converter က URDF link pose မှ position/quaternion ကို ဖြည့်မည်။ ``resolution`` သည်
     space ဖြင့် ခွဲထားသော ကိန်းပြည့်နှစ်ခု ဖြစ်သည် (ဥပမာ ``640 480``)။
     ROS topic သို့ image များ publish လုပ်မည့်အခါ ``name`` က ``ros2_control`` block ရှိ
     ကြေညာထားသော ``sensor`` name နှင့် တူညီရမည်။
   - ``lidar`` (attribute များ: ``ref_site``, ``sensor_name``, ``min_angle``, ``max_angle``,
     ``angle_increment``) — ``ref_site`` ပတ်ဝန်းကျင်တွင် MJCF ``rangefinder`` sensor အစုကို ဖန်တီးသည်။
     converter က replicate frame အ Y axis ပတ်လည်တွင် rangefinder များကို ``min_angle`` မှ
     ``max_angle`` အတွင်း ``angle_increment`` စတင်ချက်ဖြင့် လှည့်သည်။ ဖန်တီးထားသော rangefinder များကို
     ``sensor_name`` base ဖြင့် အမည်ပေးမည် (ဥပမာ ``rf-01``, ``rf-02``, ...)। ``ros2_control`` အပိုင်းရှိ
     ROS မျက်နှာမူ ``sensor`` entry များကလည်း အမည် base တစ်မျိုးကို အသုံးပြုသင့်သည်။
   - ``modify_element`` (attribute များ: geom အတွက် ``type``, ``name`` သို့မဟုတ် ``mesh`` + ``class``,
     ...မည်သည့် MJCF attribute မဆို...) — ဖန်တီးထားသော MJCF element ကို ``type``
     (ဥပမာ ``joint``, ``body`` သို့မဟုတ် ``geom``) ဖြင့် ရှာပြီး ပေးထားသော attribute များကို
     သတ်မှတ် သို့မဟုတ် အစားထိုးသည်။ ``geom`` အမျိုးအစားအတွက် element များကို ``name`` အစား
     ``mesh`` နှင့် ``class`` ဖြင့် သတ်မှတ်သည်။ ``frictionloss``, ``stiffness``, ``damping``,
     ``gravcomp`` စသည့် physics property များကို ပြင်ဆင်ရာတွင် အသုံးဝင်သည်။
   - ``replace_collision`` (attribute များ: ``link``, မလိုပါက ``stage``; child:
     ``geom``/``body`` element တစ်ခု သို့မဟုတ် အများအပြား၊ သို့မဟုတ် ``stage="urdf"`` ပါသော
     ``collision`` element များ)
     — နာမည်တပ် link ရှိ collision ပုံသဏ္ဍာန် **အားလုံး** (ရေးသားထားသော သို့မဟုတ် visual မှ
     ဖန်တီးထားသော) ကို ဖယ်ရှားပြီး ပေးထားသော MJCF fragment ဖြင့် အစားထိုးသည်။ fragment ကို
     ထို link ရှိ ``<body>`` ထဲသို့ အပြည့်အဝ ကူးယူမည် (သို့မဟုတ် ပြောင်းလဲမှုမတိုင်မီ
     ``stage="urdf"`` တွင် ပေးထားသော URDF collision များဖြင့်)။ capsule ကဲ့သို့ အားဖြန့်
     primitive များဖြင့် အထူး high-cost collision mesh ကို အစားထိုးရန် အသုံးဝင်သည်။
     အောက်တွင် :ref:`replace_collision attribute အညွှန်း <threshold-attribute>` ကို ကြည့်ပါ။



``scene``
   ``asset``, ``worldbody``, ``visual`` နှင့် scene parameter အသေးစားများကဲ့သို့
   scene-level MJCF fragment များ။ ရှိပါက converter က MJCF scene (camera lighting,
   ground texture၊ skybox အဓိပ္ပါယ်ဖွင့်ဆိုချက် စသည်) ထဲသို့ ပေါင်းထည့်မည်။
   scene configuration ပါသော မော်ဒယ်ဖန်တီးရန် ``--scene`` argument ဖြင့် ``scene.xml`` ကို script ထံ ပို့နိုင်သည်။

MuJoCo ``scene`` တွင် gravity ကိုလည်း ပြောင်းနိုင်သည်။ ဥပမာ:

မြေ gravity:

   .. code-block:: xml

      <option gravity="0 0 -9.81">
        <flag contact="enable" />
      </option>

လ Lunar gravity (မြေ gravity ၏ ခြောက်ပုံတစ်ပုံ):

   .. code-block:: xml

      <option gravity="0 0 -1.63">
        <flag contact="enable" />
      </option>

   .. note::

simulation gravity ကို ပြောင်းခြင်းသည် အထက်တွင် ဖော်ပြထားသော ``processed_inputs`` ရှိ gravity compensation ကို မထိခိုက်စေပါ။

Sensor နှင့် ROS mapping
~~~~~~~~~~~~~~~~~~~~~~

- ROS မျက်နှာမူ sensor များကို ``ros2_control`` tag အတွင်း (သို့မဟုတ် robot description
  consumer များမှ မျှော်လင့်သော URDF နေရာမဆို) တွင် သတ်မှတ်ပါ။ camera အတွက် URDF ရှိ
  ``sensor`` name က ``processed_inputs`` တွင် ထည့်ထားသော ``camera`` ``name`` နှင့် တူညီရမည်။
  ၤင်းမှ plugin က MJCF camera ကို ROS topic သို့ mapping လုပ်နိုင်မည် (``test_robot.urdf`` ကို ကြည့်ပါ)။

- Lidar: converter က MJCF ``rangefinder`` sensor များစွာ ဖန်တီးသည်။ lidar အတွက် URDF ``sensor`` က
  ``angle_increment``, ``min_angle``, ``max_angle``, ``range_min``,
  ``range_max`` နှင့် ``laserscan_topic`` parameter များကို ပေးသင့်သည်။ hardware interface က
  ဖန်တီးထားသော rangefinder အစုကို ROS ``LaserScan`` message တစ်ခုအဖြစ် ပေါင်းစည်းမည်။

လက်တွေ့ အကြံပြုချက်များနှင့် စည်းမျဉ်းများ
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- camera နှင့် sensor အတွက် အညွှန်း ``site`` တည်နေရာအဖြစ် URDF/xacro frame (link) များကို အသုံးပြုပါ။
  converter က link pose ကို ဖတ်ပြီး သင့်တော်သလို MJCF object များကို တပ်ဆင်မည်။
- ပြောင်းလဲမှု သို့မဟုတ် ဖန်တီးမှု လိုအပ်သော (mesh၊ camera၊ rangefinder) အရာများအတွက်
  ``raw_inputs`` ကို အနည်းဆုံးထားပြီး ``processed_inputs`` ကို ပိုနှစ်သက်ပါ။ processed input က ရည်ရွယ်ချက်ကို
  မှတ်တမ်းပြုပြီး raw MJCF fragment ကို URDF ထဲသို့ ထည့်ခြင်းထက် ထိန်းသိမ်းရန် ပိုလွယ်သည်။
- sensor တူညီစီမံရာတွင် MJCF sensor name နှင့် URDF ``sensor`` name တို့ ကိုက်ညီကြောင်း သေချာပါ။
  ၎င်းနည်းဖြင် runtime mapping နှင့် topic များကို ဖြေရှင်းသည်။

ကြည့်ရန်နေရာ:

- repository အတွင်း နမူနာအသုံးပြုမှု: `test_robot.urdf <https://github.com/ros-controls/mujoco_ros2_control/blob/main/mujoco_ros2_control_demos/demo_resources/robot/test_robot.urdf>`_။
- demo တွင် အသုံးပြုသော conversion inputs ဖိုင်: `test_inputs.xml <https://github.com/ros-controls/mujoco_ros2_control/blob/main/mujoco_ros2_control_demos/demo_resources/mjcf_generation/test_inputs.xml>`_။

အနည်းဆုံး နမူနာ (camera + lidar)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

MuJoCo input များကို ဖော်ပြလိုသော xacro/URDF နေရာတွင် အောက်ပါ snippet ကို ထည့်ပါ။
ၤင်းက အနည်းငယ်သော ``mujoco_inputs`` block နှင့် MJCF sensor များကို ROS topic သို့ mapping လုပ်သော
ကိုက်ညီသော ``ros2_control`` sensor entry များကို ပြသသည်။

.. code-block:: xml

   <!-- MuJoCo inputs embedded in URDF/xacro -->
   <mujoco_inputs>
     <raw_inputs>
       <!-- simple actuator copied verbatim into MJCF -->
       <actuator>
         <position name="joint1" joint="joint1" kp="1000"/>
       </actuator>
     </raw_inputs>

     <processed_inputs>
       <!-- add a camera attached to the URDF frame 'camera_frame' -->
       <camera site="camera_frame" name="camera" fovy="58" mode="fixed" resolution="640 480"/>

       <!-- generate a set of rangefinders attached to 'lidar_frame' -->
       <lidar ref_site="lidar_frame" sensor_name="rf" min_angle="-0.3" max_angle="0.3" angle_increment="0.025"/>
     </processed_inputs>
   </mujoco_inputs>

   <!-- ROS-facing sensor mappings (example inside ros2_control or globally) -->
   <ros2_control name="MujocoSystem" type="system">
     <!-- camera sensor: name must match processed_inputs camera 'name' -->
     <sensor name="camera">
       <param name="frame_name">camera_color_mujoco_frame</param>
       <param name="image_topic">/camera/color/image_raw</param>
       <param name="info_topic">/camera/color/camera_info</param>
     </sensor>

     <!-- lidar sensor: base name must match processed_inputs 'sensor_name' -->
     <sensor name="lidar">
       <param name="frame_name">lidar_frame</param>
       <param name="angle_increment">0.025</param>
       <param name="min_angle">-0.3</param>
       <param name="max_angle">0.3</param>
       <param name="range_min">0.05</param>
       <param name="range_max">10.0</param>
       <param name="laserscan_topic">/scan</param>
     </sensor>
   </ros2_control>

.. _threshold-attribute:

Processed inputs attribute အညွှန်း
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

အောက်တွင် အထောက်အပံ့ပြု ``processed_inputs`` tag များနှင့် ၎င်းတို့၏ attribute များကို ဖော်ပြသည်။
ဤattribute များကို demo converter က သိရှိသည်။ converter များက ဤစာရင်းကို ချဲ့နိုင်သည်။

``decompose_mesh``

- လိုအပ်: ``mesh_name`` (string)
- မလိုအပ်: ``threshold`` (float) — convex decomposition threshold; တန်ဖိုးအသေးက decomposition ပိုကျဉ်းစေသည်။
  ဥပမာ: ``<decompose_mesh mesh_name="shoulder_link" threshold="0.05"/>``။

``camera``

- လိုအပ်: ``site`` (string) — camera တပ်ဆင်မည့် URDF link/frame name။
- လိုအပ်: ``name`` (string) — MJCF camera name; ROS mapping အတွက် အသုံးပြုသော URDF ``sensor`` name နှင့် တူရမည်။
- မလိုအပ်: ``fovy`` (int/float) — degrees ဖြင့် ဒေါင်လိုက် field of view (ဥပမာ ``58``)။
- မလိုအပ်: ``mode`` (string) — MJCF camera mode (ပုံမှန်အားဖြင့် ``fixed``)။
- မလိုအပ်: ``resolution`` (string) — ကိန်းပြည့်နှစ်ခု ``"<width> <height>"`` (ဥပမာ ``640 480``)။
- မလိုအပ်: MJCF `camera tag <https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-camera>`_ က အထောက်အပံ့ပြုသော အခြား argument များ။
- မှတ်စု: converter က URDF link pose မှ transform (position + quaternion) ကို ဖြည့်သည်။

``lidar``

- လိုအပ်: ``ref_site`` (string) — rangefinder များတည်နေရာသတ်မှတ်ရန် အသုံးပြုသော URDF frame။
- လိုအပ်: ``sensor_name`` (string) — ဖန်တီးထားသော MJCF rangefinder များ၏ base name (ဥပမာ ``rf`` က
  ``rf-01``, ``rf-02``, ... ကို ဖန်တီးမည်)။ URDF ``sensor`` entry နှင့် ROS mapping များက အမည် base တစ်မျိုးကို ညွှန်သင့်သည်။
- လိုအပ်: ``min_angle`` (float) — radians ဖြင့် စတင်ထောင့်။
- လိုအပ်: ``max_angle`` (float) — radians ဖြင့် ပြီးဆုံးထောင့်။
- လိုအပ်: ``angle_increment`` (float) — ဖန်တီးထားသော rangefinder များအကြား ထောင့်ပေါက်။
- မှတ်စု: converter က ထောင့်အကွာအဝေးတစ်လျှောက် MJCF ``rangefinder`` sensor များစွာ ဖန်တီးသည်။ hardware interface က ၎င်းတို့ကို ROS ``LaserScan`` တစ်ခုအဖြစ် ပေါင်းသည်။

``modify_element``

- လိုအပ်: ``type`` (string) — ဦးတည်မည့် MJCF element အမျိုးအစား (ဥပမာ ``joint``, ``body``, ``geom``)။
- geom မဟုတ်သော element များအတွက် လိုအပ်: ``name`` (string) — ပြင်ဆင်မည့် MJCF element ရှိ name attribute။
- ``geom`` element များအတွက် လိုအပ်: ``mesh`` (string) နှင့် ``class`` (string) — geom element ကို တစ်မူတည်း သတ်မှတ်ရန် ပေါင်းအသုံးပြုသည်။
- အပို attribute: သတ်မှတ် သို့မဟုတ် အစားထိုးလိုသော MJCF attribute များ (ဥပမာ ``frictionloss``, ``damping``, ``gravcomp``, ``solimp``, ``solref``, ... )။
- ဥပမာ: ``<modify_element type="joint" name="joint1" frictionloss="1.0" damping="2.0"/>``။
- ဥပမာ: ``<modify_element type="geom" mesh="link1_mesh" class="collision" friction = "0.1 0.005 0.0001"/>``

``replace_collision``

- လိုအပ်: ``link`` (string) — collision ပုံသဏ္ဍာန် အစားထိုးမည့် URDF link name။
- မလိုအပ်: ``stage`` (``mjcf`` | ``urdf``, မူလ ``mjcf``) — အစားထိုးမည့်အဆင့်:

  - ``mjcf``: MJCF ဖန်တီးပြီးနောက်။ Child များမှာ MJCF ``geom``/``body`` element များ ဖြစ်သည်။
    MuJoCo က parent ထဲသို့ ပေါင်းစည်းထားသော fixed joint ရှိ link (မူလ ``--fuse``) ကိုလည်း
    အထောက်အပံ့ပြုသည်။ fragment ကို link နာမည်ဖြင့် သတ်မှတ်ထားသော ``<body>`` ထဲတွင် ထည့်၍
    ထို fixed joint pose သို့ fixed-joint pose အတွင်း တည်နေရာချသည်။ root link ကို world
    ထဲသို့ ပေါင်းစည်းထားပါက (free joint မပါ) ဦးတည်၍ မလုပ်နိုင်သည်။ ၎င်းအတွက် ``--no-fuse`` အသုံးပြုပါ။
  - ``urdf``: နောက်ထပ်လုပ်ဆောင်မှုမတိုင်မီ URDF အတွင်း တိုက်ရိုက်။ Child များမှာ URDF
    ``<collision>`` element တစ်ခု သို့မဟုတ် အများအပြား (``origin`` + ``geometry`` ပါဝင်သော
    ``box``/``sphere``/``cylinder``/``mesh``) ဖြစ်ပြီး link ရှိ ``<collision>`` tag အားလုံးကို
    အစားထိုးသည်။ Mesh ကို အခြား collision အတိုင်း ပြောင်းလဲပြီး fixed link များကို ပုံမှန်ပေါင်းသည်။
    ၤင်းက ``--use_collision_tags`` ပါမှသာ အသုံးဝင်သည်။ မပါပါက tag ကို မလျှော့လိုက်ပြီး
    မှတ်စုတစ်ချက် ပြသမည်။ ရေးသားထားသော collision အားလုံးကို ဖယ်ပစ်သည့်အတွက်ဖြစ်သည်။

  tag တစ်ခုက အဆင့်နှစ်မျိုးကို အပြန်အလှန် မပေါင်းစပ်ပါ။ child တစ်ခုချင်းစီက ၎င်း၏ ``stage`` နှင့်
  တူညီရမည်။ မတူပါက ပြောင်းလဲမှု မအောင်မြင်ပါ။ link တစ်ခုက ``replace_collision`` tag တစ်ခုတွင်သာ
  ပါဝင်နိုင်သည်။
- လိုအပ် (``stage="mjcf"``): plain MJCF attribute syntax အသုံးပြုသော child ``geom`` နှင့်/သို့မဟုတ်
  ``body`` element တစ်ခု သို့မဟုတ် အများအပြား (``type``, ``size``, ``pos``/``quat``,
  သို့မဟုတ် capsule/cylinder အတွက် ``fromto``)။ nested ``body`` က မိမိ geom များကို
  နာမည်ဖြင့် အုပ်စုဖွဲ့ရန် fixed sub-body ဖြစ်ပြီး ပါဝင်သော ``joint`` အပါအဝင် အပြည့်အဝ ကူးယူသည်။
- child ``geom`` တစ်ခုချင်းစီ (nested ``body`` အတွင်းပါဝင်သော) ကို link ရှိ MJCF ``<body>`` ထဲသို့
  အတိုင်းအတာ အပြည့်အဝ ကူးယူသည်။ converter က ထည့်သော attribute တစ်ခုတည်းမှာ
  ``geom`` ကလည်း တစ်ခုမထားသေးမှသာ ``class="collision"`` ဖြစ်သည်။
- ``stage="mjcf"`` တွင် link ရှိ မူရင်း collision ပုံသဏ္ဍာန် (ရေးသားထားသော ``<collision>`` tag
  သို့မဟုတ် ``<visual>`` မှ ဖန်တီးထားသော) အားလုံးကို ဖယ်ရှားပြီး ပြောင်းလဲမည် မဟုတ်ပါ၊
  ``--use_collision_tags`` ရှိမရှိ မထည့်ပါ။
- ဥပမာ — link collision ကို capsule နှစ်ခုဖြင့် အစားထိုးခြင်း:

  .. code-block:: xml

     <replace_collision link="forearm">
       <geom type="capsule" fromto="0 0 0 0 0 0.3" size="0.04"/>
       <geom type="capsule" fromto="0 0 0.3 0.1 0 0.3" size="0.03"/>
     </replace_collision>

- ဥပမာ — named nested sub-body အောက်တွင် geom များကို အုပ်စုဖွဲ့ခြင်း:

  .. code-block:: xml

     <replace_collision link="leg_left_1_link">
       <geom name="left_foot6_collision" class="foot_capsule" fromto="-0.0985 0.007 0 0.122 0.0065 0"/>
       <body name="leg_left_ankle_link">
         <geom name="leg_left_ankle_collision" class="collision" size="0.03" fromto="-0.04 0 0.03 0.02 0 0.03"/>
       </body>
     </replace_collision>

- ဥပမာ — URDF stage တွင် link collision များကို အစားထိုးခြင်း (``--use_collision_tags`` လိုအပ်)။

  .. code-block:: xml

     <replace_collision link="forearm" stage="urdf">
       <collision>
         <origin xyz="0 0 0.15"/>
         <geometry><cylinder radius="0.04" length="0.3"/></geometry>
       </collision>
       <collision>
         <geometry><mesh filename="package://my_robot/meshes/forearm_simple.stl"/></geometry>
       </collision>
     </replace_collision>
