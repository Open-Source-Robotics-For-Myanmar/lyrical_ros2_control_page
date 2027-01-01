MuJoCo ROS 2 Control Plugin များ
============================

``mujoco_ros2_control_plugins`` ပက်ကေ့ဂျ်က ``mujoco_ros2_control`` の လုပ်ဆောင်ချက်ကို
ချဲ့ထွင်ရန် plugin interface ပေးသည်။ core ပက်ကေ့ဂျ်ကို မရှုပ်ထွေးစေဘဲ
modular、optional အင်္ဂါရပ်များကို ခွဲထား၍ အသုံးပြုနိုင်သည်။

.. note::

   ဤinterface က MuJoCo မော်ဒယ်နှင့် data အချက်အလက်ကို အသုံးပြုရန် အလွယ်တကူ ပေးသည်။
   အသုံးပြုသူက ၎င်း data ကို မှန်ကန်စွာ ကိုင်တွယ်ပြီး အရေးကြီးအချက်အလက်များကို မပြောင်းလဲရန် တာဝန်ယူရမည်။


ရရှိနိုင်သော Plugin များ
-----------------

HeartbeatPublisherPlugin
~~~~~~~~~~~~~~~~~~~~~~~~

စက္ကန့်တိုင်း heartbeat message ကို ``/mujoco_heartbeat`` topic တွင် publish လုပ်သော ရိုးရှင်းသော demo plugin ဖြစ်သည်။

.. list-table::
   :widths: 25 75
   :header-rows: 0

   * - **Topic**
     - ``mujoco_heartbeat`` (``std_msgs/String``)
   * - **ကြိမ်နှုန်း**
     - 1 Hz
   * - **Message ပုံစံ**
     - ``"MuJoCo ROS2 Control Heartbeat #N | Simulation time: Xs"``

**ဥပမာ: heartbeat ကို စောင့်ကြည့်ခြင်း**

.. code-block:: bash

   # Terminal 1: mujoco_ros2_control simulation ကို စတင်ခြင်း
   ros2 launch mujoco_ros2_control_demos 01_basic_robot.launch.py

   # Terminal 2: heartbeat message များကို echo လုပ်ခြင်း
   ros2 topic echo /mujoco_heartbeat

.. _camera_plugin:

CameraPlugin
~~~~~~~~~~~~

camera plugin အသုံးပြုပါက MJCF ထဲတွင် ပါဝင်သော ``camera`` များ၏ RGB-D image နှင့် camera info များကို ROS topic သို့ အလိုအလျောက် publish လုပ်မည်။

camera の ``name`` attribute က frame နှင့် topic name များ၏ မူလတန်ဖိုးကို သတ်မှတ်သည်:

- Frame: ``<name>_frame``
- Topic များ: ``<name>/camera_info``, ``<name>/color``, ``<name>/depth``

ဥပမာ MJCF တွင်:

.. code-block:: xml

   <camera name="camera" fovy="58" mode="fixed" resolution="640 480" pos="0 0 0" quat="0 0 0 1"/>

plugin ကို ထည့်သွင်းပါက အောက်ပါ topic များကို publish လုပ်မည်:

.. code-block:: bash

   $ ros2 topic info /camera/camera_info
   Type: sensor_msgs/msg/CameraInfo
   $ ros2 topic info /camera/color
   Type: sensor_msgs/msg/Image
   $ ros2 topic info /camera/depth
   Type: sensor_msgs/msg/Image

frame နှင့် topic name များကို yaml configuration ဖြင့် override လုပ်နိုင်သည်။
plugin configuration တွင် camera မည်မျှပင် ပါဝင်နိုင်သည်။

**ဥပမာ configuration**

.. code-block:: yaml

    mujoco_camera_plugin:
      type: "mujoco_ros2_control_plugins/CameraPlugin"
      # camera အားလုံးကို အတူတူသော rate တွင် publish လုပ်သည်
      camera_publish_rate: 5.0
      camera:
        frame_name: camera_color_optical_frame
        info_topic: /camera_topic/color/camera_info
        image_topic: /camera_topic/color/image_raw
        depth_topic: /camera_topic/aligned_depth_to_color/image_raw


.. note::

MuJoCo の camera coordinate စည်းမျဉ်းများသည် ROS နှင့် မတူပါ။
အသေးစိတ်အတွက် MuJoCo documentation ကို ကြည့်ပါ။

Headless Rendering
^^^^^^^^^^^^^^^^^^

camera rendering ကို headless environment (display မပါ) တွင် အထောက်အပံ့ပြုသည်။
display ရရှိမရှိကို စနစ်က အလိုအလျောက် သိရှိသည်:

* Display ရှိ: OpenGL context ဖန်တီးရန် GLFW အသုံးပြုသည် (မူလအပြုအမူ)
* Display မရှိ: GPU-accelerated headless rendering အတွက် EGL သို့ ပြန်သုံးသည်

ၤင်းက headless mode တွင်လည်း (ဥပမာ server၊ Docker container သို့မဟုတ် CI environment) camera topic များကို publish လုပ်နိုင်စေသည်။

.. note::
   EGL က သင့်တော်သော GPU driver နှင့် EGL library များ ထည့်သွင်းထားရန် လိုအပ်သည် (ဥပမာ Ubuntu တွင် libegl1-mesa)။
   GLFW နှင့် EGL နှစ်ခုစလုံး initialize မအောင်မြင်ပါက camera publishing ကို သတိပေးချက်ဖြင့် ပိတ်မည်။


ExternalWrenchPlugin
~~~~~~~~~~~~~~~~~~~~~

နာမည်တပ် MuJoCo body များတွင် external wrench (force + torque) တစ်ခု သို့မဟုတ် အများကို
ပြင်ဆင်နိုင်သော duration ဖြင့် ROS 2 service မှ အသုံးချသည်။ wrench များကို call တစ်ခုတွင်
တစ်ပြိုင်နက် ပို့နိုင်ပြီး တစ်ခုချင်း လွတ်လပ်စွာ သက်တမ်းကုန်နိုင်သည်။

.. list-table::
   :widths: 25 75
   :header-rows: 0

   * - **Service**
     - ``~/apply_wrench`` (``mujoco_ros2_control_msgs/srv/ApplyExternalWrench``)
   * - **Topic**
     - ``~/wrench_markers`` (``visualization_msgs/msg/MarkerArray``)

Service Request
^^^^^^^^^^^^^^^

request တွင် ``mujoco_ros2_control_msgs/ExternalWrenchArray`` အမျိုးအစားရှိ
တစ်ခုတည်းသော ``wrenches`` field ပါဝင်ပြီး ``ExternalWrench`` message array ကို သိမ်းသည်။
array ရှိ wrench အားလုံးကို atomically စစ်ဆေးသည်။ body name မသိပါက request တစ်ခုလုံးကို
ပယ်ချပြီး မည်သည့် wrench မဆို မသက်ရောက်စေပါ။

array ရှိ ``ExternalWrench`` တစ်ခုစီတွင်:

.. list-table::
   :widths: 30 30 40
   :header-rows: 1

   * - Field
     - အမျိုးအစား
     - ဖော်ပြချက်
   * - ``wrench.header.frame_id``
     - ``string``
     - MuJoCo body name (MJCF ``<body name="...">`` နှင့် တူရမည်)
   * - ``wrench.wrench.force``
     - ``geometry_msgs/Vector3``
     - **body (link) frame** တွင် ဖော်ပြသော linear force [N]။ simulation step တိုင်းတွင် body နှင့်အတူ လှည့်သည်။
   * - ``wrench.wrench.torque``
     - ``geometry_msgs/Vector3``
     - **body (link) frame** တွင် ဖော်ပြသော angular moment [N·m]။ simulation step တိုင်းတွင် body နှင့်အတူ လှည့်သည်။
   * - ``application_point``
     - ``geometry_msgs/Point``
     - **body (link) frame** တွင် force အသုံးချမည့်အမှတ် (body frame origin နှင့် ဆက်စပ်၍ မီတာ)။
       Zero → body frame origin တွင် အသုံးချသည်။
   * - ``duration``
     - ``builtin_interfaces/Duration``
     - wrench active ဖြစ်သည့်အချိန်။ Zero → simulation step တစ်ခု။
   * - ``ramp_down_duration``
     - ``builtin_interfaces/Duration``
     - wrench က duration အဆုံးတွင် အပြည့် magnitude မှ သုညသို့ linear ramp-down လုပ်သည့် duration။
       Zero → ramp-down မရှိ။

Service Response
^^^^^^^^^^^^^^^^

.. list-table::
   :widths: 20 20 60
   :header-rows: 1

   * - Field
     - အမျိုးအစား
     - ဖော်ပြချက်
   * - ``success``
     - ``bool``
     - model တွင် body name မတွေ့ပါက ``false``
   * - ``message``
     - ``string``
     - လူဖတ်နိုင်သော အခြေအနေ သို့မဟုတ် error ဖော်ပြချက်

.. note::

   service call က array ရှိ အကြာဆုံး ``duration`` ပြီးဆုံးသည်အထိ **block** လုပ်ပြီး
   response ပြန်ပေးသည်။ ကြာရှည် wrench များအတွက် service ကို terminal သီးခြားမှ ခေါ်ပါ သို့မဟုတ်
   async client အသုံးပြုပါ။

**ဥပမာ: 10 cm offset ဖြင့် X လမ်းကြောင်းအတိုင်း 10 N push ကို 2 စက္ကန့် လုပ်ပြီး 0.5 s ramp-down**

ၤင်းက 10 N constant force ကို 1.5 စက္ကန့် အသုံးချပြီး နောက် 0.5 စက္ကန့်တွင် linear decay လုပ်သည်။

.. code-block:: bash

   ros2 service call /external_wrench/apply_wrench \
     mujoco_ros2_control_msgs/srv/ApplyExternalWrench \
     "{
       wrenches: {
         external_wrenches: [
           {
             wrench: {
               header: {frame_id: 'base_link'},
               wrench: {
                 force:  {x: 10.0, y: 0.0, z: 0.0},
                 torque: {x:  0.0, y: 0.0, z: 0.0}
               }
             },
             application_point: {x: 0.1, y: 0.0, z: 0.0},
             duration: {sec: 2, nanosec: 0},
             ramp_down_duration: {sec: 0, nanosec: 500000000}
           }
         ]
       }
     }"

**ဥပမာ: call တစ်ခုတွင် simultaneous wrench နှစ်ခု အသုံးချခြင်း**

.. code-block:: bash

   ros2 service call /mujoco_ros2_control/my_plugin/apply_wrench \
     mujoco_ros2_control_msgs/srv/ApplyExternalWrench \
     "{
       wrenches: {
         external_wrenches: [
           {
             wrench: {header: {frame_id: 'link_a'}, wrench: {force: {x: 5.0, y: 0.0, z: 0.0}}},
             duration: {sec: 1, nanosec: 0}
           },
           {
             wrench: {header: {frame_id: 'link_b'}, wrench: {force: {x: 0.0, y: -3.0, z: 0.0}}},
             duration: {sec: 1, nanosec: 0}
           }
         ]
       }
     }"

ExternalWrench Visualization
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

wrench များ active ဖြစ်နေစဉ် RViz တွင် ပြသရန် arrow marker များကို ``~/wrench_markers`` သို့ publish လုပ်သည်:

- **အနီရောင် arrow** (``external_wrench/force`` namespace) — (body frame ရှိ) application point မှ
  စတင်သော force vector
- **Cyan arrow** (``external_wrench/torque`` namespace) — (body frame ရှိ) application point မှ
  စတင်သော torque vector

marker တစ်ခုစီက body の TF frame ကို ``header.frame_id`` အဖြစ် အသုံးပြုသောကြောင့် RViz က
body ရွှေ့သွားစဉ် မှန်ကန်စွာ လိုက်မည်။
RViz တွင် topic ကို ညွှန်သော ``MarkerArray`` display ထည့်ပြီး body の TF frame များကို broadcast လုပ်ထားကြောင်း အတည်ပြုပါ။

ExternalWrench Parameter များ
^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :widths: 25 15 15 45
   :header-rows: 1

   * - Parameter
     - အမျိုးအစား
     - မူလ
     - ဖော်ပြချက်
   * - ``force_arrow_scale``
     - ``double``
     - ``0.01``
     - force unit တစ်ခုလျှင် arrow အရှည် [m/N]။ 100 N force → 1 m arrow။
   * - ``torque_arrow_scale``
     - ``double``
     - ``0.1``
     - torque unit တစ်ခုလျှင် arrow အရှည် [m/(N·m)]။ 10 N·m torque → 1 m arrow။

**ဥပမာ configuration**

.. code-block:: yaml

   /**:
     ros__parameters:
       mujoco_plugins:
         external_wrench:
           type: "mujoco_ros2_control_plugins/ExternalWrenchPlugin"
           force_arrow_scale: 0.01      # 100 N  → 1 m arrow
           torque_arrow_scale: 0.1      # 10 N·m → 1 m arrow

BaseVelocityPlugin
~~~~~~~~~~~~~~~~~~

wheel-ground contact ကို မူတည်မထားဘဲ ``cmd_vel``-style topic မှ ရရှိသော planar body velocity
(``vx``, ``vy``၊ yaw-rate) ဖြင့် mobile သို့မဟုတ် floating-base robot ကို မောင်းနှင်သည်။

wheel-terrain friction/slip မရေမရာဖြစ်သောကြောင့် navigation stack စမ်းသပ်ရန် အခြေခံမကောင်းနိုင်သည်။
ဤ plugin က base body の free-joint velocity ကို စက်ဝန်းတိုင်းတွင် hard **kinematic override**
လုပ်သည်။ (ရွေးချယ်ကောင်း clamp လုပ်ထားသော) planar velocity ကို joint の ``qvel`` ထဲသို့
တိုက်ရိုက် ရေးပြီး driven DOF များအတွက် force/mass dynamics ကို လုံးဝ ကျော်သည်။
tune လုပ်ရသော gain မရှိ၊ convergence delay မရှိ—driven axis များရှိ တကယ့် body velocity က
နောက် simulation step တွင် အမိန့်ပေးထားသော velocity နှင့် တိတိကျကျ တူမည်။

.. warning::

   override က kinematic ဖြစ်သောကြောင့် MuJoCo の contact solver ထက် ပိုမိုဦးစားပေးသည်။
   **wall သို့မဟုတ် obstacle နှင့် တိုးမိခြင်းက base ကို driven axis များတွင် နှေးစေမည် မဟုတ်**—
   ကြားတွင် မည်သည့် contact တွက်ချက်မှုမဆို မခွဲဘဲ စက်ဝန်းတိုင်းတွင် commanded velocity ကို ပြန်သတ်မှတ်သည်။
   base မောင်းနှင်စဉ် ကိုယ်ထိလက်ရောက် realistic collision response လိုပါက ဤ plugin သင့်မည်မဟုတ်။
   trade-off က driven DOF များရှိ momentum-conserving contact ကို ဖယ်ရှားပြီး exact၊
   disturbance-immune velocity tracking ကို ရယူသည်။

planar degree of freedom များသာ မောင်းနှင်သည်: body-frame linear x/y နှင့် yaw-rate (body z ပတ်လည်)။
ဒေါင်လိုက်ရွေ့လျားမှုနှင့် roll/pitch ကို gravity နှင့် contact များပေါ်တွင် လုံးဝထား၍
base က ground ပေါ်သို့ ပုံမှန်ဝင်နေနိုင်သည်။

.. list-table::
   :widths: 25 75
   :header-rows: 0

   * - **Topic**
     - ``cmd_vel`` (``geometry_msgs/msg/Twist`` သို့မဟုတ် ``use_stamped_twist`` ကို သတ်မှတ်ထားပါက
       ``TwistStamped``)

Velocity Override အပြုအမူ
^^^^^^^^^^^^^^^^^^^^^^^^^^

စက်ဝန်းတိုင်းတွင် အမိန့်ပေးထားသော body-frame ``vx``/``vy`` ကို direction မပျက်ဘဲ
``max_linear_velocity`` အတွင်း clamp လုပ်ပြီး body の လက်ရှိ orientation ဖြင့် world frame သို့ လှည့်သည်။
free joint の linear ``qvel`` က world frame တွင် ဖော်ပြသောကြောင့်ဖြစ်သည်။
အမိန့်ပေး yaw-rate ကို ``max_yaw_rate`` အတွင်း clamp လုပ်ပြီး အတိုင်း အသုံးပြုသည်။
free joint の rotational ``qvel`` က body-local frame တွင် ရှိပြီးသားဖြစ်သောကြောင့်ဖြစ်သည်။
ရလာသောတန်ဖိုးကို ``pre_step()`` တွင် ``data->qvel`` ထဲသို့ တိုက်ရိုက် ရေးသည်။
ၤင်းက physics thread ပေါ်တွင် physics step တစ်ခုစီမတိုင်မီ လုပ်ဆောင်သည်။

``cmd_timeout`` စက္ကန့်အတွင်း refresh မလုပ်သော command ကို နောက်ဆုံး velocity ကို ဆက်သွားမထားဘဲ
သုည (safety stop) အဖြစ် သတ်မှတ်သည်။

BaseVelocity Parameter များ
^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :widths: 25 15 15 45
   :header-rows: 1

   * - Parameter
     - အမျိုးအစား
     - မူလ
     - ဖော်ပြချက်
   * - ``body``
     - ``string``
     - *(လိုအပ်)*
     - base の MJCF body name။ ``<freejoint/>`` ပါရမည်။ မပါပါက
       override လုပ်ရန် ``qvel`` မရှိသောကြောင့် ``init()`` fail မည်။
   * - ``cmd_vel_topic``
     - ``string``
     - ``cmd_vel``
     - command topic name။
   * - ``use_stamped_twist``
     - ``bool``
     - ``false``
     - ``geometry_msgs/Twist`` အစား ``geometry_msgs/TwistStamped`` ကို subscribe လုပ်သည်
       (ဥပမာ configuration အချို့တွင် stamped twist ကို မူလ publish လုပ်သော Nav2)။
       parameter ကို ``true`` သတ်မှတ်ထားလည်း header အချက်အလက်ကို internal အသုံးမပြုဘဲ
       plugin 内သို့ message ရရှိသည့်အချိန်ကိုသာ ဦးစားပေးသည်။
   * - ``max_linear_velocity``
     - ``double``
     - ``+inf``
     - အမိန့်ပေး planar speed ``sqrt(vx^2+vy^2)`` [m/s] ကို clamp လုပ်သည်။
       မသတ်မှတ်ပါက (မူလ) command ကို clamp မလုပ်ဘဲ ဖြတ်ခွင့်ပြုသည်။
   * - ``max_yaw_rate``
     - ``double``
     - ``+inf``
     - အမိန့်ပေး yaw-rate [rad/s] ကို clamp လုပ်သည်။ မသတ်မှတ်ပါက မူလအတိုင်း
       clamp မလုပ်ဘဲ ဖြတ်ခွင့်ပြုသည်။
   * - ``cmd_timeout``
     - ``double``
     - ``0.5``
     - နောက်ဆုံး command ရရှိပြီးနောက် သုညအဖြစ် သတ်မှတ်မည့် စက္ကန့်အရေအတွက်။

.. note::

   plugin ကို မိမိ topic/service namespace ပေးရန် အသုံးပြုသော
   ``rclcpp::Node::create_sub_node()`` က *parameters* ကို namespace မလုပ်ပါ—၎င်းတို့သည်
   node-level ဖြစ်သည်။ ထို့ကြောင့် plugin の မိမိ parameter များကို သီးသန့်တည်ဆောက်ထားသော
   ``mujoco_plugins.<instance_name>.`` prefix အောက်တွင် ကြေညာသည် (YAML ရှိ plugin の
   လက်တွေ့ instance key နှင့် ကိုက်ညီ)။ topic/service နည်းမဟုတ်ဘဲ sub-node namespace ကို
   မူတည်မထားပါ။ ၤင်းက ``CameraPlugin``/``RangefinderLidarPlugin``/``Mujoco3dLidarPlugin`` pattern နှင့် တူညီသည်။

**ဥပမာ configuration**

.. code-block:: yaml

   /**:
     ros__parameters:
       mujoco_plugins:
         base_velocity_plugin:
           type: "mujoco_ros2_control_plugins/BaseVelocityPlugin"
           body: base_link
           cmd_vel_topic: /cmd_vel

**ဥပမာ: command line မှ teleop**

.. code-block:: bash

   ros2 topic pub /cmd_vel geometry_msgs/msg/Twist \
     "{linear: {x: 0.5}, angular: {z: 0.2}}" --rate 10

.. note::

floating base の odometry ကို ``mujoco_ros2_control`` ကိုယ်တိုင် သီးခြား publish လုပ်သည်
(parameter ``odom_free_joint_name``၊ မူလ topic ``/simulator/floating_base_state``)။
ဤ plugin က base ကိုသာ မောင်းနှင်ပြီး odometry ကို မpublish လုပ်ပါ။

FreeJointStatePublisherPlugin
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

MuJoCo free-joint body (loose object၊ unattached link စသည်) အားလုံး၏ pose နှင့် velocity ကို
သို့မဟုတ် အသုံးပြုသူရွေးချယ်သော အစုကို အသုံးပြုသူရွေးချယ်နိုင်သော reference frame တွင်
topic တစ်ခုတည်းသို့ publish လုပ်သည်။

.. list-table::
   :widths: 25 75
   :header-rows: 0

   * - **Topic**
     - ``free_joint_states`` (``mujoco_ros2_control_msgs/msg/FreeJointStateArray``)،
       ``topic`` parameter ဖြင့် configuration ပြုနိုင်သည်

publish လုပ်သော entry တစ်ခုစီက ``~/set_free_joint_state`` service と同じ
``FreeJointState`` layout ကို အသုံးပြုသည် (:ref:`simulation_topics_and_services` ကို ကြည့်)။
ရရှိသော message の ``free_joints`` field ကို snapshotted state ပြန်ဖန်တီးရန်
``SetFreeJointState`` request ထဲသို့ တိုက်ရိုက် ပေးနိုင်သည်။

Frame အနက်အဓိပ္ပါယ်
^^^^^^^^^^^^^^^

``frame_id`` ဗလာ (မူလ) ဖြစ်ပါက pose နှင့် twist များကို **world** frame တွင် ဖော်ပြသည်။
အခြား MuJoCo body name ဖြစ်ပါက pose များကို ထို body の လက်ရှိ world pose နှင့် ဆက်စပ်၍
ဖော်ပြပြီး twist များကို ထို body の လက်ရှိ world orientation သို့ လှည့်သည်။
reference body の မိမိ velocity ကို **မနုတ်ပါ**။ ၤင်းက ``~/set_free_joint_state`` က
non-empty ``frame_id`` ကို ဖော်ပြပုံနှင့် တိတိကျကျ တူသည်။ frame ``X`` တွင် publish လုပ်ထားသော
message ကို အမည်တူ ``frame_id`` ဖြင့် ``~/set_free_joint_state`` သို့ ပြန်ပို့၍
အတူတူ world-frame state ကို ပြန်ရနိုင်သည်။

``frame_id`` က မသိသော body ကို ညွှန်ပါက plugin က error log လုပ်ပြီး world frame သို့ ပြန်သွားသည်
(publish လုပ်သော entry များတွင် အသုံးပြုထားသော frame ကို ဖော်ပြရန် ဗလာ ``frame_id`` ပါမည်)။

FreeJointStatePublisher Parameter များ
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :widths: 25 15 15 45
   :header-rows: 1

   * - Parameter
     - အမျိုးအစား
     - မူလ
     - ဖော်ပြချက်
   * - ``frame_id``
     - ``string``
     - ``""``
     - publish လုပ်သော pose/twist တစ်ခုစီကို ဆက်စပ်ဖော်ပြမည့် MuJoCo body name။
       ဗလာဆို world frame ဖြစ်သည်။
   * - ``body_names``
     - ``string[]``
     - ``[]``
     - publish မည့် free-joint body name များ။ ဗလာဆို model ရှိ free-joint body အားလုံး။
       မသိသော သို့မဟုတ် free-joint မဟုတ်သော name က plugin initialization fail ဖြစ်စေသည်။
   * - ``topic``
     - ``string``
     - ``free_joint_states``
     - Output topic name။
   * - ``publish_rate``
     - ``double``
     - ``50.0``
     - Hz ဖြင့် publish ကြိမ်နှုန်း။

**ဥပမာ configuration**

.. code-block:: yaml

   /**:
     ros__parameters:
       mujoco_plugins:
         free_joint_state_publisher:
           type: "mujoco_ros2_control_plugins/FreeJointStatePublisherPlugin"
           frame_id: ""              # world frame; relative pose publishရန် body name သတ်မှတ်
           body_names: []            # ဗလာ = free-joint body အားလုံး
           topic: "free_joint_states"
           publish_rate: 50.0

**ဥပမာ: free-joint body များကို စောင့်ကြည့်ခြင်း**

.. code-block:: bash

   ros2 topic echo /mujoco_ros2_control_node/free_joint_state_publisher/free_joint_states

FtsGravCompPlugin
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

ပေးထားသော parameter များအပေါ် မူတည်၍ force torque sensor အတွက် gravity compensation လုပ်သည်။

ၤင်းက end effector の weight နှင့် center of gravity အပေါ် မူတည်၍ force torque sensor data တွင်
gravity compensation လုပ်နိုင်သော hardware configuration ကို simulation လုပ်ရန် ရည်ရွယ်သည်။
compensation က ``update_read()`` တွင် လုပ်သဖြင့် compensated value များကို
``ros2_control`` force torque sensor state interface က ပြန်ဖော်ပြသည်။
ဥပမာ `Universal Robots Set Payload <https://www.universal-robots.com/manuals/EN/HTML/SW5_22/Content/prod-usr-man/software/PolyScope/content/BasicProgNodes/commandtab_set_payload_en.htm>`_ command ဖြစ်သည်။

မှတ်ပုံတင်ထားသော force torque sensor တစ်ခုစီက `Trigger <https://github.com/ros2/common_interfaces/blob/rolling/std_srvs/srv/Trigger.srv>`_ service ကိုလည်း
ထုတ်ပေးသည်။ ၎င်း၏ နာမည်ကို ``zero_service_name`` parameter ဖြင့် သတ်မှတ်သည်
(မူလ ``<sensor_name>/zero_ft_sensor``၊ အောက်နမူနာအတွက် ``fts_sensor/zero_ft_sensor``)。
၎င်းကို ခေါ်ပါက sensor ကို tare လုပ်သည်။ လက်ရှိဖတ်ထားသော (gravity compensate ပြီး) wrench ကို
မှတ်တမ်းတင်ပြီး နောက်ပိုင်းဖတ်ချက်များမှ နုတ်မည်။
tare offset ကို service response ပြီးနောက် နောက်လာသော ``update_read()`` call တွင် သက်ရောက်မည်။

FtsGravCompPlugin Parameter များ
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

force torque sensor တစ်ခုစီကို base `mujoco_ros2_control_plugins/FtsGravCompPlugin` plugin အောက်ရှိ
top level parameter အဖြစ် သိမ်းသည်။ ၎င်း top level parameter 名称ကို URDF の ros2_control tag 内ရှိ
`mujoco_sensor_name` parameter တွင် တွေ့ရသော name နှင့် တူညီစေရမည်။
ဥပမာ `<param name="mujoco_sensor_name">{sensor_name}</param>`။
top level parameter က mujoco config 内ရှိ `<sensor_name>_force` နှင့် `<sensor_name>_torque`
ဟူသော sensor နှစ်ခုကို မညွှန်ပါက plugin load fail ဖြစ်မည်။

force torque sensor name တစ်ခုစီကို အောက်ဇယား ရှိကျန် parameter များအတွက် namespace အဖြစ် သတ်မှတ်သည်။
အသေးစိတ်အတွက် အောက်ရှိ နမူနာ configuration ကို ကြည့်ပါ။

.. list-table::
   :widths: 15 15 70
   :header-rows: 1

   * - Parameter
     - အမျိုးအစား
     - ဖော်ပြချက်
   * - ``frame_id``
     - ``string``
     - center of mass ကို ဖော်ပြသော mujoco site の name။
   * - ``CoG.pos``
     - ``double[]``
     - `frame_id` site နှင့် ဆက်စပ်၍ center of gravity の တည်နေရာကို မီတာဖြင့် ဖော်ပြသည်။
       vector အရွယ်အစား 3 (x, y, z) ဖြစ်ရမည်။
   * - ``CoG.mass``
     - ``double``
     - gravity compensation အတွက် အသုံးပြုမည့် mass ကို kg ဖြင့်။
   * - ``zero_service_name``
     - ``string``
     - *(optional)* ဤ sensor ကို tare (zero) လုပ်ရန် အသုံးပြုသော ``Trigger`` service name。
       မူလ ``<sensor_name>/zero_ft_sensor``။


**ဥပမာ configuration**

.. code-block:: yaml

   /**:
     ros__parameters:
       mujoco_plugins:
         fts_grav_comp_plugin:
           type: "mujoco_ros2_control_plugins/FtsGravCompPlugin"
           # ပြင်မည့် sensor name။ mujoco sensor များသည်
           # 'fts_sensor_force' နှင့် 'fts_sensor_torque' အတိုင်းဖြစ်သည်
           fts_sensor:
             # CoG ကို ဖော်ပြသော mujoco site
             frame_id: ft_sensor_site
             # 'frame_id' parameter နှင့် ဆက်စပ်၍ center of gravity ကို သတ်မှတ်သည်
             CoG:
               pos:
                 - 0.1 # x in m
                 - 0.0 # y in m
                 - 0.0 # z in m
               mass: 10.0 # mass in kg
             # ft sensor ကို zero လုပ်သော trigger service name
             zero_service_name: /my_sensor/zero_ft_sensor

.. _rangefinder_lidar_plugin:

RangefinderLidarPlugin
~~~~~~~~~~~~~~~~~~~~~~

.. warning::

   ဤ plugin ကို rangefinder အခြေခံ lidar sensor の legacy implementation များကို
   အထောက်အပံ့ပြုရန် ထည့်ထားသည်။ ၤင်းကို မသုံးစေလိုဘဲ အင်္ဂါရပ်နှင့် performance
   ပိုမိုကောင်းမွန်သော 3d lidar plugin သို့ အသုံးပြုရန် ညွှန်ပါသည်။

MuJoCo 3D Lidar Plugin
~~~~~~~~~~~~~~~~~~~~~~

MuJoCo တွင် native lidar support မပါဝင်ပါ။
ဤပက်ကေ့ဂျ်က lidar ကို ``mujoco_extensions`` (``mujoco.plugin.lidar``) 内ရှိ
စိတ်ကြိုက် MuJoCo sensor extension ဖြင့် implementation လုပ်သည်။ ၎င်းက simulation step တိုင်းတွင် ray cast လုပ်ရန်
`mj_multiRay <https://mujoco.readthedocs.io/en/stable/APIreference/APIfunctions.html#mj-multiray>`_ ကို အသုံးပြုသည်။
တွက်ချက်မှုအသေးစိတ်အတွက် extension ပက်ကေ့ဂျ်ကို ကြည့်ပါ။

``Mujoco3dLidarPlugin`` က အခြေခံ sensor を လွှမ်းခြုံပြီး raw data ကို သင့်တော်သော message အဖြစ် ပြောင်းကာ ROS topic သို့ publish လုပ်သည်။
အထူးအားဖြင့် 2D (single-row) နှင့် 3D (multi-row) data များကို
`LaserScan <https://github.com/ros2/common_interfaces/blob/rolling/sensor_msgs/msg/LaserScan.msg>`_ or
`PointCloud2 <https://github.com/ros2/common_interfaces/blob/rolling/sensor_msgs/msg/PointCloud2.msg>`_ message အဖြစ် အသီးသီး publish လုပ်မည်။

``Mujoco3dLidarPlugin`` အသုံးပြုသည့်အခါ ``mujoco.plugin.lidar`` sensor အားလုံး၏ data ကို publish လုပ်မည်။

3D Lidar Parameter များ
^^^^^^^^^^^^^^^^^^^

plugin の yaml တွင် sensor တစ်ခုစီကို name ဖြင့် သီးခြား configuration ပြုနိုင်သည်။
ရရှိနိုင်သော parameter များ:

.. list-table::
   :widths: 25 15 15 45
   :header-rows: 1

   * - Parameter
     - အမျိုးအစား
     - မူလ
     - ဖော်ပြချက်
   * - ``<sensor_name>.frame_name``
     - ``string``
     - ``<sensor_site_name>``
     - URDF 内ရှိ sensor frame name။ မူလ MJCF မှ site name။
   * - ``<sensor_name>.topic``
     - ``string``
     - ``/scan`` or ``/points``
     - message publish မည့် topic name။ 2D sensor အတွက် မူလ ``/scan``၊ 3D sensor အတွက် ``/points``။

.. code-block:: yaml

  /**:
    ros__parameters:
        mujoco_3d_lidar_plugin:
          type: "mujoco_ros2_control_plugins/Mujoco3dLidarPlugin"
          2d_lidar:
            frame_name: "lidar_sensor_frame"
            topic: "/lidar_scan_2d"
          3d_lidar:
            frame_name: "3d_lidar_sensor_frame"
            topic: "/lidar_points_3d"

3D Lidar အသုံးပြုခြင်း
--------------

Plugin များကို ``mujoco_plugins`` အောက်ရှိ ROS 2 parameter များမှ load လုပ်သည်။
plugin entry တစ်ခုစီလိုအပ်သည်:

- unique key (ဥပမာ ``heart_beat_plugin``)
- pluginlib class name ပါသော ``type`` field

.. code-block:: yaml

   /**:
     ros__parameters:
       mujoco_plugins:
         heart_beat_plugin:
           type: "mujoco_ros2_control_plugins/HeartbeatPublisherPlugin"
           update_rate: 1.0

ဤဖိုင်ကို launch file 内ရှိ ``ParameterFile(...)`` မှတစ်ဆင့်
``mujoco_ros2_control`` node ထံ ပေးပို့ပါ။

.. note::

   ဤ repository တွင် ``mujoco_ros2_control_demos/launch/01_basic_robot.launch.py`` က
   ``mujoco_ros2_control_demos/config/mujoco_ros2_control_plugins.yaml`` ကို
   လက်ရှိ load လုပ်ထားပြီးဖြစ်သည်။


သင့်ကိုယ်ပိုင် Plugin ဖန်တီးခြင်း
------------------------

1. Plugin Header ဖန်တီးခြင်း
~~~~~~~~~~~~~~~~~~~~~~~~~~~

``MuJoCoROS2ControlPluginBase`` မှ inherit လုပ်သော header တစ်ခု ဖန်တီးပါ:

.. code-block:: cpp

   #include "mujoco_ros2_control_plugins/mujoco_ros2_control_plugins_base.hpp"

   namespace my_namespace
   {

   class MyCustomPlugin : public mujoco_ros2_control_plugins::MuJoCoROS2ControlPluginBase
   {
   public:
     bool init(rclcpp::Node::SharedPtr node, const mjModel* model, mjData* data) override;

     // လိုအပ်သော method ကို override လုပ်ပါ။ အားလုံးတွင် no-op မူလရှိသည်။
     // ကွာခြားမှုအတွက် အောက်ရှိ "Plugin Lifecycle" ကို ကြည့်ပါ။
     void update_write(const mjModel* model, mjData* data) override;
     void pre_step(mjData* data) override;
     void on_reset(mjData* /*data*/)

     void cleanup() override;

   private:
     // သင့် member variable များ
   };

   }  // namespace my_namespace

2. Plugin Method များကို implementation လုပ်ခြင်း
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: cpp

   #include "my_custom_plugin.hpp"
   #include <pluginlib/class_list_macros.hpp>

   namespace my_namespace
   {

   bool MyCustomPlugin::init(
     rclcpp::Node::SharedPtr node,
     const mjModel* model,
     mjData* data)
   {
     // သင့် plugin ကို initialize လုပ်ခြင်း
     return true;
   }

   void MyCustomPlugin::update_write(const mjModel* model, mjData* data)
   {
     // control thread 上တွင် ros2_control write() cycle တစ်ကြိမ်စီ ခေါ်သည်။
   }

   void MyCustomPlugin::pre_step(mjData* data)
   {
     // physics thread 上တွင် mj_step မတိုင်မီ ခေါ်သည်။
   }

   void MyCustomPlugin::on_reset(mjData* /*data*/)
   {
     // world reset ပြီးနောက် ခေါ်သည် (ResetWorld service သို့မဟုတ် UI reset)။
   }

   void MyCustomPlugin::cleanup()
   {
     // resource များကို ရှင်းလင်းခြင်း
   }

   } // namespace my_namespace

   PLUGINLIB_EXPORT_CLASS(
     my_namespace::MyCustomPlugin,
     mujoco_ros2_control_plugins::MuJoCoROS2ControlPluginBase
   )

3. Plugin XML Descriptor ဖန်တီးခြင်း
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``my_plugins.xml`` ဖန်တီးပါ:

.. code-block:: xml

   <library path="my_plugin_library">
     <class name="my_namespace/MyCustomPlugin"
            type="my_namespace::MyCustomPlugin"
            base_class_type="mujoco_ros2_control_plugins::MuJoCoROS2ControlPluginBase">
       <description>
         သင့် plugin က မည်သည့်လုပ်ဆောင်ချက်ကို ပြုမည်ဆိုသည်။
       </description>
     </class>
   </library>

4. CMakeLists.txt ကို အပ်ဒိတ်လုပ်ခြင်း
~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: cmake

   find_package(mujoco_ros2_control_plugins REQUIRED)

   add_library(my_plugin_library SHARED
     src/my_custom_plugin.cpp
   )

   target_link_libraries(my_plugin_library
     ${mujoco_ros2_control_plugins_TARGETS}
     pluginlib::pluginlib
     # ... other dependencies
   )

   pluginlib_export_plugin_description_file(
     mujoco_ros2_control_plugins
     my_plugins.xml
   )


Plugin Lifecycle
----------------

1. **Initialization** (``init``): plugin load လုပ်သည့်အခါ တစ်ကြိမ်သာ ခေါ်သည်။ parameter ဖတ်ပြီး
   publisher၊ subscriber နှင့် service များ ပြင်ဆင်ရန် အသုံးပြုပါ။
2. **Update read** (``update_read``၊ optional): state ကို ``ros2_control`` ထံ မပေးမီ
   control thread 上တွင် ``ros2_control`` ``read()`` cycle တစ်ကြိမ်စီ ခေါ်သည်။
   ``data`` တွင် လက်ရှိ control state (``time``၊ ``qpos``၊ ``qvel``၊ ``act``၊ ``qfrc_actuator``、
   ``sensordata``၊ ``ctrl``) ကို physics step တစ်မျိုးတည်းမှ သိမ်းသည်။
   ``site_xpos`` ကဲ့သို့ derived quantity များသည် stale ဖြစ်နိုင်သဖြင့် လိုအပ်ပါက
   ``data`` 上တွင် ``mj_kinematics()`` ခေါ်ပါ။ Plugin များကို အစဉ်လိုက် လုပ်ဆောင်ပြီး
   တစ်ခုစီက ယခင် plugin の ပြောင်းလဲမှုကို မြင်သည်။ ရလာသောတန်ဖိုးကို state interface က ပြန်ဖော်သည်။
   ``FtsGravCompPlugin`` က ဤ hook ကို အသုံးပြုသည်။
3. **Update write** (``update_write``၊ optional): command များကို simulation သို့ မပို့မီ
   control thread 上တွင် ``ros2_control`` ``write()`` cycle တစ်ကြိမ်စီ ခေါ်သည်။
   ၤင်းက ``ctrl``/``qfrc_applied`` ကို ဖတ်ပြီး ပြန်ရေးနိုင်သည်။ ``data`` က live data မဟုတ်ဘဲ
   မကြာသေးမီ snapshot ဖြစ်သည်။ physics step တိတိမလိုသောအရာ (sensor data publish၊ trigger servicing)
   အတွက် အသုံးပြုပါ။ ဤပက်ကေ့ဂျ်ရှိ plugin အများ (``CameraPlugin``၊ lidar plugin များ、
   ``HeartbeatPublisherPlugin``、``FreeJointStatePublisherPlugin``) က ဤ hook တစ်ခုတည်း အသုံးပြုသည်。
   ``update`` ကို deprecated လုပ်ထားသည်။ ယခင်က ``update_write`` ဟု ခေါ်သောအရာဖြစ်ပြီး
   မူလ ``update_write`` က ယခုလည်း ၎င်းသို့ forward လုပ်သောကြောင့် ရှိပြီးသား plugin များ အလုပ်လုပ်နေမည်။
   override အမည်ကို ``update_write`` သို့ ပြောင်းပါ။
4. **Pre-step** (``pre_step``၊ optional): loop က step များကို batch လုပ်ကာ catch up လုပ်သည့်အခါ
   outer iteration တစ်ခုတွင် အကြိမ်များစွာ အပါအဝင် ``mj_step`` မတိုင်မီ physics thread 上တွင် ခေါ်သည်။
   ``data`` က live simulation data ဖြစ်သည်။ ခွဲထားသော command buffer မရှိဘဲ တိုက်ရိုက် ဖတ်ရေးနိုင်ပြီး
   မပြောင်းထားသော entry က နောက်ဆုံးတန်ဖိုးကို ဆက်ထားမည်။ ဤသည်ကို physics step တစ်ခုတည်းအတွက်
   လိုအပ်သောအရာ (ဥပမာ ``BaseVelocityPlugin`` の kinematic velocity override) တွင် အသုံးပြုပါ။
   simulation mutex ကို ဖိထားလျက် လုပ်ဆောင်သောကြောင့် ၤင်းတွင် block လုပ်ပါက physics loop နှင့် native viewer နှစ်ခုစလုံး ရပ်တန့်မည်။
5. **On Reset** (``on_reset``၊ optional): ResetWorld service သို့မဟုတ် UI reset မှ simulation reset လုပ်သည့်အခါ ခေါ်သည်။
   ၤင်းက plugin များကို world state reset ဖြစ်သွားကြောင်း သိစေပြီး သင့်တော်သောလုပ်ဆောင်ချက်ကို လုပ်နိုင်စေသည်။
6. **Cleanup** (``cleanup``): shutdown 時 ခေါ်သည်။ ``init`` တွင် ရယူထားသော resource များကို လွှတ်သည်။

optional hook များ၏ မူလအပြုအမူသည် ဘာမျှမလုပ်ခြင်းဖြစ်သည်။ လိုက်လျောညီသောတစ်ခု (သို့မဟုတ် နှစ်ခု၊ သို့မဟုတ် ဘာမှမလုပ်) ကို implementation လုပ်ပါ။
တရားဝင်အညွှန်းအတွက် ``mujoco_ros2_control_plugins_base.hpp`` 内ရှိ
``MuJoCoROS2ControlPluginBase`` の class doc comment ကို ကြည့်ပါ။


တည်ဆောက်ခြင်း
--------

ဤပက်ကေ့ဂျ်သည် ``mujoco_ros2_control`` workspace の အစိတ်အပိုင်းဖြစ်သည်:

.. code-block:: bash

   colcon build --packages-select mujoco_ros2_control_plugins
