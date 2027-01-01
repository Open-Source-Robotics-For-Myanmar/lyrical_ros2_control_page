Hardware Interface Configuration
=================================

Plugin
------

MuJoCo hardware interface ကို ``ros2_control`` plugin အဖြစ် ပါဝင်ပေးထားသည်။
၎င်းကို URDF တွင် သတ်မှတ်ပြီး launch 時 တရားဝင် MJCF ကို ညွှန်ပါ:

.. code-block:: xml

   <ros2_control name="MujocoSystem" type="system">
     <hardware>
       <plugin>mujoco_ros2_control/MujocoSystemInterface</plugin>

       <!-- Path to the MuJoCo scene XML -->
       <param name="mujoco_model">$(find my_description)/description/scene.xml</param>

       <!-- Optional: load PID gains from a ROS parameters YAML file.
            Enables position/velocity PID control for velocity, motor, and custom actuators. -->
       <param name="pids_config_file">$(find my_description)/config/pids.yaml</param>

       <!-- Optional: override the Simulate App speed scaling.
            Allows running faster than real time (e.g. 5.0 = 500%). Omit or set <0
            to use the rate requested from the App window. -->
       <param name="sim_speed_factor">5.0</param>

       <!-- Optional: apply a named keyframe from the MJCF as the initial state.
            Has no effect if override_start_position_file is also set. -->
       <param name="initial_keyframe">optional_frame</param>

       <!-- Optional: load the full MuJoCo model state from a file saved via
            'Copy state' in the Simulate window. Mutually exclusive with initial_value
            on state interfaces. Ignored if the string is empty. -->
       <param name="override_start_position_file">$(find my_description)/config/start_positions.xml</param>

       <!-- Optional: topic from which the MJCF XML is read when mujoco_model is not set.
            Defaults to /mujoco_robot_description. -->
       <param name="mujoco_model_topic">/mujoco_robot_description</param>

       <!-- Optional: run the simulator without a GUI window. Defaults to false. -->
       <param name="headless">false</param>

       <!-- Optional: name of a body for the viewer camera to track on startup. When set, the
            camera starts in tracking mode instead of the default free camera. -->
       <param name="camera_tracked_body">base_link</param>

       <!-- Optional: how position PID controllers (from pids_config_file) compute their derivative term.
            "derivative_on_error" (default) lets the PID controller differentiate the position error itself
            from successive samples; "derivative_on_measurement" instead feeds it the negated feedback velocity
            directly. Velocity PID is unaffected either way. -->
       <param name="position_pid_type">derivative_on_error</param>

       <!-- Optional: name of a MuJoCo free joint whose odometry is published as a
            nav_msgs/Odometry message. -->
       <param name="odom_free_joint_name">floating_base_joint</param>
       <param name="odom_topic">/simulator/floating_base_state</param>
     </hardware>
   ...

ROS parameter များဖြင့် parameter ကို override လုပ်ခြင်း
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

အောက်ပါ ``<hardware><param>`` entry များကို simulator node ဖြစ်သော
``mujoco_ros2_control_node`` တွင် အမည်တူ ROS parameter အဖြစ်လည်း သတ်မှတ်နိုင်သည်။
ROS parameter က URDF တန်ဖိုးထက် ဦးစားပေးသောကြောင့် run တစ်ခုချင်းစီတွင် URDF ကို ပြောင်းရန် မလိုအပ်ပါ။

.. list-table::
   :header-rows: 1
   :widths: 35 15 50

   * - Parameter
     - အမျိုးအစား
     - သတ်မှတ်မထားပါက မူလ
   * - ``mujoco_model``
     - string
     - မရှိ (အစား ``mujoco_model_topic`` အသုံးပြု)
   * - ``mujoco_model_topic``
     - string
     - ``/mujoco_robot_description``
   * - ``headless``
     - bool
     - ``false``
   * - ``position_pid_type``
     - string
     - ``derivative_on_error``
   * - ``sim_speed_factor``
     - double
     - ``-1`` (App window က တောင်းဆိုထားသော rate ကို အသုံးပြု)
   * - ``initial_keyframe``
     - string
     - ဗလာ (keyframe မရှိ)
   * - ``override_start_position_file``
     - string
     - ဗလာ (မအသုံးပြု)
   * - ``camera_tracked_body``
     - string
     - ဗလာ (မူလ free camera)
   * - ``odom_free_joint_name``
     - string
     - ``floating_base_joint``
   * - ``odom_topic``
     - string
     - ``/simulator/floating_base_state``

၎င်းကို ``ros2_control_node`` သို့ ပေးပို့သော parameters ဖိုင်တွင် ထည့်နိုင်သည်:

.. code-block:: yaml

   mujoco_ros2_control_node:
     ros__parameters:
       headless: true
       sim_speed_factor: 2.0

သို့မဟုတ် command line မှ ပေးနိုင်သည်:

.. code-block:: bash

   ros2 run mujoco_ros2_control ros2_control_node --ros-args -p headless:=true -p sim_speed_factor:=2.0

.. note::

   အထက်ပါ ဇယားရှိ parameter များကိုသာ override လုပ်နိုင်သည်။ ``pids_config_file`` ကို URDF မှသာ ဖတ်သည်။
   ၤင်းက ROS parameter ကို သိမ်းဆည်းသော node ကို ဖန်တီးရန် အသုံးပြုသောကြောင့်ဖြစ်သည်။ joint၊ sensor နှင့် actuator တစ်ခုစီရှိ
   ``<param>`` entry များ (ဥပမာ ``mujoco_type`` သို့မဟုတ် ``mujoco_sensor_name``) က URDF-only ဖြစ်သည်။
   hardware initialize လုပ်စဉ် ROS parameter ကို တစ်ကြိမ်သာ ဖတ်သဖြင့် runtime တွင် ပြောင်းလဲ၍ မရပါ။

compatibility လိုအပ်ချက်များကြောင့် အနည်းငယ် ပြင်ဆင်ထားသော ``ros2_control`` node လိုအပ်သည်။
၎င်းသည် upstream node နှင့် executable တစ်မျိုးတည်းဖြစ်ပြီး parameter အတူတူကို လက်ခံသည်:

.. code-block:: python

   control_node = Node(
       # ဤပက်ကေ့ဂျ်ရှိ node ကို အသုံးပြုခြင်း
       package="mujoco_ros2_control",
       executable="ros2_control_node",
       output="both",
       parameters=[
           {"use_sim_time": True},
           controller_parameters,
       ],
   )

.. note::

လိုအပ်သော ပြောင်းလဲမှုများ ပါဝင်မည့် နောက်တစ်ကြိမ် ``ros2_control`` upstream release အပြီးတွင်
custom node ကို ဖယ်ရှားနိုင်သည်။

Joint များ
------

``ros2_control`` interface ရှိ joint များကို MJCF တွင် သတ်မှတ်ထားသော actuator များသို့ တိုက်ရိုက် သို့မဟုတ် transmission interface အဖြစ် mapping လုပ်သည်။
joint တစ်ခုကို ``<transmission>`` တွင် ဖော်ပြထားပြီး အမည်တူ joint ကို မောင်းနှင်သော MJCF actuator ပါရှိပါက transmission ကို command နှင့် state နှစ်ခုလုံးတွင် အသုံးပြုသည်။
ဥပမာ ``mechanical_reduction`` 2.0 ပါသော ``SimpleTransmission`` က actuator ကို joint command ထက် နှစ်ဆ မောင်းနှင်ပြီး actuator position ထက် ခြမ်းကို joint state အဖြစ် ဖော်ပြသည်။
``read_only="true"`` ဟု သတ်မှတ်ထားသော transmission actuator ဆိုသည်မှာ transmission က ဖတ်ရုံသာဖြစ်ပြီး အခြား transmission မှ အမိန့်ပေးထားသော coupling input ကဲ့သို့ ဖြစ်သည်။
transmission joint ကို ရယူခြင်းက read-only actuator ၏ control mode ကို ပြောင်းလဲမည် မဟုတ်ပါ (Humble တွင် မရနိုင်သော ``ActuatorInfo::read_only`` ပါဝင်သော ``ros2_control`` ဗားရှင်း လိုအပ်)။
စနစ်သည် actuator အမျိုးအစားနှင့် ရရှိနိုင်သော command interface များအပေါ် မူတည်၍ မတူညီသော joint control mode များကို အထောက်အပံ့ပြုသည်။

MuJoCo ၏ PD-level ``ctrl`` input ကို position၊ velocity သို့မဟုတ် effort ကို တိုက်ရိုက် ထိန်းချုပ်ရန် အသုံးပြုသည်။
velocity၊ motor သို့မဟုတ် စိတ်ကြိုက် actuator များအတွက် ROS parameter ဖြင့် သတ်မှတ်ပါက position သို့မဟုတ် velocity PID ဖန်တီးသည်။
မလိုက်လျောညီထွေသော actuator-interface ပေါင်းစပ်မှုများက startup တွင် error ဖြစ်စေသည်။

အသေးစိတ်အတွက် MuJoCo ၏ `actuation model <https://mujoco.readthedocs.io/en/stable/computation/index.html#geactuation>`_ ကို ကြည့်ပါ။

joint တစ်ခုအတွက် MuJoCo actuator အမျိုးအစားတစ်မျိုးတည်းကိုသာ တစ်ကြိမ်တွင် ထိန်းချုပ်နိုင်ပြီး ၎င်းအမျိုးအစားကို runtime တွင် **မပြောင်းနိုင်**ပါ။
သို့သော် active command interface ကို dynamic အဖြစ် ပြောင်းနိုင်သည်။ actuator အမျိုးအစားက အထောက်အပံ့ပြုသည့် position၊ velocity သို့မဟုတ် effort အကြား ထိန်းချုပ်မှုပြောင်းနိုင်သည်။

ဥပမာ MJCF ရှိ position ထိန်းချုပ် joint:

.. code-block:: xml

   <actuator>
     <position joint="joint1" name="joint1" kp="25000" dampratio="1.0" ctrlrange="0.0 2.0"/>
   </actuator>

အောက်ပါ ``ros2_control`` hardware interface သို့ mapping လုပ်သည်:

.. code-block:: xml

   <joint name="joint1">
     <command_interface name="position"/>
     <!-- Initial values for state interfaces default to 0 if not specified -->
     <state_interface name="position">
       <param name="initial_value">0.0</param>
     </state_interface>
     <state_interface name="velocity"/>
     <state_interface name="effort"/>
   </joint>

**MuJoCo actuator နှင့် ros2_control command interface များအကြား အထောက်အပံ့ပြု mode များ:**

.. list-table::
   :header-rows: 1
   :stub-columns: 1

   * - Command Interface
     - MuJoCo ``position``
     - MuJoCo ``velocity``
     - MuJoCo ``intvelocity``
     - MuJoCo ``motor``, ``general``, etc.
   * - **position**
     - အလိုအလျောက်အထောက်အပံ့
     - PID ဖြင့် အထောက်အပံ့
     - PID ဖြင့် အထောက်အပံ့
     - PID ဖြင့် အထောက်အပံ့
   * - **velocity**
     - အထောက်အပံ့မရှိ
     - အလိုအလျောက်အထောက်အပံ့
     - အလိုအလျောက်အထောက်အပံ့
     - PID ဖြင့် အထောက်အပံ့
   * - **effort**
     - အထောက်အပံ့မရှိ
     - အထောက်အပံ့မရှိ
     - အထောက်အပံ့မရှိ
     - အလိုအလျောက်အထောက်အပံ့

MuJoCo ရှိ ``intvelocity`` actuator က ၎င်း၏ ``ctrl`` input ကို internal position setpoint အဖြစ် ပေါင်းစည်းသည်။
input ကိုယ်တိုင်တွင် velocity အနက်အဓိပ္ပါယ်ရှိသောကြောင့် actuator ၏ integrated-velocity dynamics မပြောင်းဘဲ
ros2_control ``velocity`` command interface သို့ အလိုအလျောက် mapping လုပ်သည်။

.. note::

``torque`` နှင့် ``force`` command/state interface များသည် အနက်အဓိပ္ပါယ်အရ ``effort`` နှင့် ညီမျှပြီး sim အတွင်း အခြေခံ data တစ်မျိုးတည်းသို့ mapping လုပ်သည်။

.. _joint_state_noise:

Joint State Noise
~~~~~~~~~~~~~~~~~

MJCF စံနှုန်းတွင် joint-level noise အတွက် attribute မရှိသောကြောင့် ထုတ်ယူသည့် state interface တစ်ခုစီက standard deviation ကို
``ros2_control`` joint parameter အဖြစ် တိုက်ရိုက်ယူသည်။ ၎င်းတို့မှာ ``position_noise_stddev``, ``velocity_noise_stddev``
နှင့် ``effort_noise_stddev`` ဖြစ်သည်။ တစ်ခုစီ၏ မူလတန်ဖိုးသည် ``0`` (ပိတ်ထား) ဖြစ်ပြီး လွတ်လပ်စွာ သတ်မှတ်သည်။ လိုအပ်သောတန်ဖိုးများကိုသာ သတ်မှတ်ပါ:

.. code-block:: xml

   <joint name="joint1">
     <command_interface name="position"/>
     <state_interface name="position"/>
     <state_interface name="velocity"/>
     <state_interface name="effort"/>
     <param name="position_noise_stddev">0.001</param>
     <param name="velocity_noise_stddev">0.01</param>
     <param name="effort_noise_stddev">0.5</param>
     <!-- အထက်ပါ field သုံးခုလုံးအတွက် သုံးသော "gaussian" (မူလ) သို့မဟုတ် "uniform" -->
     <param name="noise_distribution">gaussian</param>
   </joint>

:ref:`sensor noise <sensor_noise>` ကဲ့သို့ပင် noise ကို ``read()`` တစ်ကြိမ်စီတွင် ၎င်းနှင့်သက်ဆိုင်သော RNG ဖြင့်
``ros2_control`` joint တစ်ခုစီအတွက် အသုံးပြုသည် (``std::random_device`` မှ seed ထုတ်သည်။ seed parameter မရှိ)။
``noise_distribution`` က ပုံစံကို သတ်မှတ်သည် (``uniform`` က ``[-stddev*sqrt(3), stddev*sqrt(3)]`` မှ
ဆွဲယူသည်။ ၎င်း၏ တကယ့် standard deviation က သတ်မှတ်တန်ဖိုးနှင့် တူညီနေမည်)။ controller နှင့် broadcaster များက
ဖတ်သော ထုတ်ယူထားသည့် ``HW_IF_POSITION``/``HW_IF_VELOCITY``/``HW_IF_EFFORT`` state ကိုသာ perturb လုပ်သည်။
MuJoCo ကိုယ်ပိုင် ``qpos``/``qvel``/``qfrc_actuator`` များကို တိုက်ရိုက် မရေးပါ။

.. note::

   ``position_noise_stddev`` နှင့် ``velocity_noise_stddev`` က built-in mujoco_ros2_control position/velocity
   PID များကို အသုံးပြုပါက ထိခိုက်သည်။ noise ပါသော တန်ဖိုးများကို ထို controller များထဲသို့ ပေးပို့သောကြောင့်
   ရလာသော control တန်ဖိုးကို ထိခိုက်စေသည်။ ``effort_noise_stddev`` က MuJoCo စမ်းသပ်ဘက်ကို တိုက်ရိုက် မထိခိုက်စေသော်လည်း
   ros2_control state interface တွင် ပေါ်လာသည်။

.. _plugin_actuators:

Plugin Actuator များ
~~~~~~~~~~~~~~~~

`MuJoCo actuator plugin <https://mujoco.readthedocs.io/en/stable/programming/extension.html>`_ ဖြင့် မောင်းနှင်သော actuator များကို အလိုအလျောက် ရှာဖွေသည်။
ဤအခြေအနေတွင် plugin က control loop ကို ပိုင်ဆိုင်သည်။ hardware interface က မိမိ PIDs ကို မသက်ရောက်စေပါ၊ actuator ၏ gain နှင့် bias parameter များမှ control mode ကို မခန့်မှန်းပါ။
အစား ``ros2_control`` joint တွင် ကြေညာထားသော command interface မည်သည်ကို actuator の ``ctrl`` input သို့ တိုက်ရိုက် ရေးသည်။
control input ကို မည်သို့လုပ်မည်ကို plugin ကသာ ဆုံးဖြတ်သည်။

ဥပမာ,

.. code-block:: xml

   <actuator>
     <plugin joint="joint1" name="joint1" plugin="mujoco.pid" instance="joint1_pid" actdim="2"/>
   </actuator>

.. code-block:: xml

   <joint name="joint1">
     <command_interface name="position"/>
     <state_interface name="position"/>
     <state_interface name="velocity"/>
   </joint>

MuJoCo actuator တစ်ခုတွင် ``ctrl`` input တစ်ခုသာ ရှိပြီး command mode ပြောင်းသွားကြောင်း plugin သို့ အသိမပေးနိုင်သော mechanism မရှိပါ။
ဤအတွက် plugin actuator ဖြင့် မောင်းနှင်သော joint က တိကျစွာ command interface တစ်ခုသာ ကြေညာရမည်။ အများကြီးကြေညာပါက initialization 時 error ဖြစ်မည်။
အသုံးပြုသူများက ကန့်သတ်ချက်များကို နားလည်ပြီး မိမိ plugin implementation ကို သင့်တော်သလို ထိန်းချုပ်သင့်သည်။

Gripper နှင့် Mimic Joint များ
--------------------------

robot gripper များစွာတွင် actuator တစ်ခုက joint အများအပြား၏ အခြေအနေကို မောင်းနှင်သော mimic joint ပါဝင်သည်။
လက်ရှိ implementation တွင် driver များက joint control နှင့် state အချက်အလက်အတွက် motor-type actuator လိုအပ်သည်။
MJCF ရှိ tendon နှင့် အခြား စံမဟုတ်သော joint အမျိုးအစားများကို driver မှ တိုက်ရိုက် ထိန်းချုပ်၍ မရပါ။

parallel jaw mechanism နှင့် အလားတူ mimic joint များအတွက် tendon actuator ကို equality constraint နှင့် ပေါင်းစပ်ရန် အကြံပြုပါသည်။
ဥပမာ စမ်းသပ် robot မှ:

.. code-block:: xml

   <actuator>
     <position tendon="split" name="gripper_left_finger_joint" kp="1000" dampratio="3.0" ctrlrange="-0.09 0.005"/>
   </actuator>
   <tendon>
     <fixed name="split">
       <joint joint="gripper_left_finger_joint" coef="0.5"/>
       <joint joint="gripper_right_finger_joint" coef="-0.5"/>
     </fixed>
   </tendon>
   <equality>
     <joint joint1="gripper_left_finger_joint" joint2="gripper_right_finger_joint" polycoef="0 -1 0 0 0" solimp="0.95 0.99 0.001" solref="0.005 1"/>
   </equality>

tendon name က ``ros2_control`` configuration ရှိ ထိန်းချုပ်နိုင်သော joint နာမည်နှင့် တူညီသည်။
driver များက ၎င်း joint တစ်ခုတည်း၏ control နှင့် state ကို ထုတ်ပေးပြီး simulation က mimic constraint ကို internal ဖြင့် ကျင့်သုံးသည်။

Sensor များ
-------

hardware interface က force-torque sensor (FTS)、 inertial measurement unit (IMU)、 pose sensor နှင့် magnetometer ကို အထောက်အပံ့ပြုသည်။
MuJoCo က ပြည့်စုံသော FTS နှင့် IMU ကို native မော်ဒယ်မလုပ်သောကြောင့် အထောက်အပံ့ပြု MJCF sensor construct များကို ပေါင်း၍ တစ်ခုတည်းသော ``ros2_control`` sensor သို့ mapping လုပ်သည်။

Force-Torque Sensor များ
~~~~~~~~~~~~~~~~~~~~

MJCF တွင် ``force`` နှင့် ``torque`` sensor များကို သီးခြား မော်ဒယ်ပြုလုပ်ပြီး နောက်ဆက် ``_force`` နှင့် ``_torque`` ဖြင့် သတ်မှတ်ပါ။
တစ်ခုစီတွင် ရက်ရောက်စွာ မဟုတ်သော ``noise`` attribute (standard deviation၊ N / N*m ဖြင့်) ကို ဖော်ပြ၍ ဆက်ဖတ်ချက်များထဲသို့
zero-mean Gaussian noise ထည့်နိုင်သည်။ အောက်ရှိ :ref:`Sensor Noise <sensor_noise>` ကို ကြည့်ပါ:

.. code-block:: xml

   <sensor>
     <force name="fts_sensor_force" site="ft_frame" noise="0.0"/>
     <torque name="fts_sensor_torque" site="ft_frame" noise="0.0"/>
   </sensor>

၎င်းတို့ကို တစ်ခုတည်းသော ``ros2_control`` sensor သို့ mapping လုပ်ပါ:

.. code-block:: xml

   <sensor name="fts_sensor">
     <param name="mujoco_type">fts</param>
     <!-- mujoco_sensor_name က ros2_control sensor name နှင့် မတူလည်း ရ -->
     <param name="mujoco_sensor_name">fts_sensor</param>
     <!-- မူလ: _force နှင့် _torque -->
     <param name="force_mjcf_suffix">_force</param>
     <param name="torque_mjcf_suffix">_torque</param>
     <state_interface name="force.x"/>
     <state_interface name="force.y"/>
     <state_interface name="force.z"/>
     <state_interface name="torque.x"/>
     <state_interface name="torque.y"/>
     <state_interface name="torque.z"/>
   </sensor>

IMU
~~~

``framequat``၊ ``gyro`` နှင့် ``accelerometer`` ကို တစ်ခုတည်းသော IMU အဖြစ် simulation လုပ်ပါ။ တစ်ခုစီတွင်
ဆက်ဖတ်ချက်များထဲသို့ zero-mean Gaussian noise ထည့်ရန် optional ``noise`` attribute (standard deviation) ကို သတ်မှတ်နိုင်သည်။
အောက်ရှိ :ref:`Sensor Noise <sensor_noise>` ကို ကြည့်ပါ:

.. code-block:: xml

   <sensor>
     <framequat name="imu_sensor_quat" objtype="site" objname="imu_sensor" noise="0.0"/>
     <gyro name="imu_sensor_gyro" site="imu_sensor" noise="0.0"/>
     <accelerometer name="imu_sensor_accel" site="imu_sensor" noise="0.0"/>
   </sensor>

သက်ဆိုင်ရာ ``ros2_control`` sensor သို့ mapping လုပ်ပါ:

.. code-block:: xml

   <sensor name="imu_sensor">
     <param name="mujoco_type">imu</param>
     <!-- mujoco_sensor_name က ros2_control sensor name နှင့် မတူလည်း ရ -->
     <param name="mujoco_sensor_name">imu_sensor</param>
     <!-- မူလ: _quat, _gyro, _accel -->
     <param name="orientation_mjcf_suffix">_quat</param>
     <param name="angular_velocity_mjcf_suffix">_gyro</param>
     <param name="linear_acceleration_mjcf_suffix">_accel</param>
     <state_interface name="orientation.x"/>
     <state_interface name="orientation.y"/>
     <state_interface name="orientation.z"/>
     <state_interface name="orientation.w"/>
     <state_interface name="angular_velocity.x"/>
     <state_interface name="angular_velocity.y"/>
     <state_interface name="angular_velocity.z"/>
     <state_interface name="linear_acceleration.x"/>
     <state_interface name="linear_acceleration.y"/>
     <state_interface name="linear_acceleration.z"/>
   </sensor>

ဤ sensor state interface များသည် စံ ROS 2 broadcaster များဖြင့် အသင့်လျှောက် အလုပ်လုပ်သည်။

Magnetometer
~~~~~~~~~~~~

MJCF တွင် MuJoCo ``magnetometer`` sensor ကို မော်ဒယ်ပြုပါ။ ဆက်ဖတ်ချက်များထဲသို့ zero-mean Gaussian noise
ထည့်ရန် optional ``noise`` attribute (standard deviation) ကို သတ်မှတ်နိုင်သည်။ အောက်ရှိ :ref:`Sensor Noise <sensor_noise>` ကို ကြည့်ပါ:

.. code-block:: xml

   <sensor>
     <magnetometer name="magnetometer_sensor" site="imu_sensor" noise="0.0"/>
   </sensor>

သက်ဆိုင်ရာ ``ros2_control`` sensor သို့ mapping လုပ်ပါ:

.. code-block:: xml

   <sensor name="magnetometer_sensor">
     <param name="mujoco_type">magnetometer</param>
     <!-- mujoco_sensor_name က ros2_control sensor name နှင့် မတူလည်း ရ -->
     <param name="mujoco_sensor_name">magnetometer_sensor</param>
     <state_interface name="magnetic_field.x"/>
     <state_interface name="magnetic_field.y"/>
     <state_interface name="magnetic_field.z"/>
   </sensor>

.. _sensor_noise:

Sensor Noise
~~~~~~~~~~~~

အထက်တွင် အသုံးပြုသော MJCF sensor element တစ်ခုချင်းစီ (``force``, ``torque``, ``framequat``, ``gyro``, ``accelerometer``,
``framepos``, ``magnetometer``) က MuJoCo native ``noise`` attribute ကို လက်ခံသည်။ ၎င်းသည် ဆက်ဖတ်ချက်ထဲသို့
ပေါင်းထည့်သော noise ၏ standard deviation ကို sensor native unit ဖြင့် ဖော်ပြသည်။ မူလ ``0`` (noise မရှိ) ဖြစ်သည်။
noise အားသည် MJCF ဖြင့်သာ ဆုံးဖြတ်သည်။ ဥပမာ:

.. code-block:: xml

   <sensor>
     <force name="fts_sensor_force" site="ft_frame" noise="0.5"/>
     <torque name="fts_sensor_torque" site="ft_frame" noise="0.05"/>
   </sensor>

.. note::

   MuJoCo က ``noise`` ကို ``mjModel::sensor_noise`` ထဲသို့ compile လုပ်သော်လည်း မိမိကိုယ်တိုင် မသက်ရောက်စေပါ။
   (``mj_step`` က ``sensordata`` ကို noise-free ထားသည်)။ ယေဘုယျအားဖြင့် ``simulate`` GUI ကဲ့သို့ tool များက
   မြင်ရစေရန် အသုံးပြုသည်။ ဤ hardware interface က ``read()`` တစ်ကြိမ်စီတွင် ၎င်း၏ RNG ကို
   ``ros2_control`` sensor တစ်ခုစီအတွက် အသုံးပြု၍ သက်ရောက်စေသည် (``std::random_device`` မှ seed ထုတ်သဖြင့်
   run တစ်ခုစီတွင် noise sequence မတူနိုင်သည်။ seed parameter မရှိပါ)။

MJCF တွင် noise *ပုံစံ* သတ်မှတ်မှု မရှိပါ။ ``noise`` ဆိုသည်မှာ "zero-mean noise ၏ standard deviation" ကိုသာ
ဆိုလိုသည်။ ထို sensor ရှိ field တစ်ခုစီတွင် အသုံးပြုသော ``ros2_control`` ``noise_distribution`` parameter ဖြင့်
ပုံစံကို ရွေးချယ်ပါ:

.. code-block:: xml

   <sensor name="fts_sensor">
     <param name="mujoco_type">fts</param>
     <param name="mujoco_sensor_name">fts_sensor</param>
     <!-- "gaussian" (မူလ) သို့မဟုတ် "uniform" -->
     <param name="noise_distribution">gaussian</param>
     ...
   </sensor>

``uniform`` က ``[-stddev*sqrt(3), stddev*sqrt(3)]`` မှ ဆွဲယူသောကြောင့် တကယ့် standard deviation က သတ်မှတ်ထားသော
MJCF ``noise`` တန်ဖိုးနှင့် တူညီနေမည်။ distribution ပြောင်းခြင်းသည် noise အားကို မပြောင်းစေဘဲ ပုံစံ
(bounded နှင့် unbounded tail) ကိုသာ ပြောင်းသည်။

IMU အတွက် သတ်မှတ်ထားသော ``noise`` တန်ဖိုးများကို covariance estimate အသုံးပြုသော controller များအတွက်
(ယခင်က အမြဲသုညဖြစ်သော) ထို field covariance state interface (ဥပမာ ``orientation_covariance.0``) ၏
diagonal အဖြစ်လည်း ထုတ်ပေးသည်။

Sensor update rate
~~~~~~~~~~~~~~~~~~

မူလအနေဖြင့် sensor တိုင်း (FTS, IMU、pose、magnetometer) ကို ``read()`` တစ်ကြိမ်စီ (အများအားဖြင့် controller manager rate) တွင် refresh လုပ်သည်။
နှေးသော sensor ကို simulation လုပ်ရန် ``ros2_control`` ``update_rate`` parameter (Hz) ကို သတ်မှတ်ပါ။
state interface များကို simulation time စက္ကန့် ``1/update_rate`` တစ်ကြိမ်သာ refresh လုပ်ပြီး
ကြားကာလတွင် နောက်ဆုံးတန်ဖိုး (noise ပါဝင်) ကို ဆက်သိမ်းထားသည်။

၎င်းက တကယ့် sensor များသည် မိမိ sampling rate သို့မဟုတ် communication bandwidth အားဖြင့်
(ဥပမာ နှေးသော bus ပေါ်တွင် stream လုပ်သော IMU သို့မဟုတ် force/torque sensor) ကန့်သတ်လျက်ရှိသောကြောင့်ဖြစ်သည်။
control loop က sensor ထက် ပိုမြန်ပါက controller က ဆက်ဖတ်ချက်တူကို စက်ဝန်းများစွာ မြင်ရမည်။
သကဲ့သို့ simulation တွင် ပြန်ဖန်တီးရန် ``update_rate`` ကို တကယ့် sensor rate သို့ သတ်မှတ်ပါ။
hardware ပေါ်ကဲ့သို့ stale data ကို controller က စမ်းသပ်ရမည်။

.. code-block:: xml

   <sensor name="imu_sensor">
     <param name="mujoco_type">imu</param>
     <!-- 20 Hz တွင် refresh: 200 Hz controller manager ပါက တန်ဖိုးသည် စက်ဝန်း 10 ခုတိုင်း ပြောင်းမည် -->
     <param name="update_rate">20</param>
     ...
   </sensor>

controller manager rate ကို မခွဲနိုင်သော rate များသည် ပျမ်းမျှကြိမ်နှုန်းကို ထိန်းထားသည် (ဥပမာ 200 Hz တွင် 30 Hz က
စက်ဝန်း 6 ခုနှင့် 7 ခု hold အကြား ပြောင်းသည်)။ ``update_rate`` မရှိခြင်း၊ numeric မဟုတ်ခြင်း သို့မဟုတ်
positive မဟုတ်ခြင်းက MJCF sensor の ``interval`` သို့ (အောက်ကိုကြည့်) ပြန်လည်သုံးသည်။ ၎င်းလည်း မသတ်မှတ်ထားပါက
``read()`` တစ်ကြိမ်စီ refresh လုပ်သည်။ မမှန်သောတန်ဖိုးများသည် warning log မှတ်တမ်းတင်မည်။

**MJCF** ``interval`` **attribute နှင့် ဆက်နွယ်မှု။** MuJoCo >= 3.12 က MJCF sensor သည် မိမိ sampling period
(``interval``၊ စက္ကန့်ဖြင့်) ကို ကြေညာနိုင်သည်။ ``ros2_control`` sensor တွင် ``update_rate`` မရှိပါက
အခြေခံ MJCF sensor များ (ဥပမာ IMU の ``_quat``/``_gyro``/``_accel``) အကြား အကြီးဆုံး ``interval`` ကို
refresh period အဖြစ် အသုံးပြုသည်။ ထို့ကြောင့် နှစ်နေရာတွင်မဆို rate ကို configuration ပြုနိုင်သည်:

.. code-block:: xml

   <!-- MJCF: ros2_control parameter မပါဘဲ 0.05 s တစ်ကြိမ် (20 Hz) refresh -->
   <magnetometer name="magnetometer" site="imu_site" noise="0.01" interval="0.05"/>

ရှင်းလင်းသတ်မှတ်ထားသော ``update_rate`` က ``interval`` ထက် ဦးစားပေးသည်။ MuJoCo က ``interval`` တစ်ခုတည်းဖြင့်
လုပ်ပုံလုပ်နည်းတွင် အပေါ်မှ အဖို့ ``update_rate`` လိုအပ်သေးသည်။ အကြောင်း:

- MuJoCo က history buffer (``nsample`` > 0) ရှိမှသာ interval ကြားက sensor တန်ဖိုးကို ဆက်ထိန်းသည်။
  ``interval`` တစ်ခုတည်းကို သင်ချပ်ပျက်တကယ် မသိမ်းဘဲ step တစ်ခုစီတွင် တန်ဖိုးပြောင်းသည်။
- MuJoCo က မိမိကိုယ်တိုင် ``noise`` မသက်ရောက်စေပါ။ ဤ interface က ``read()`` တွင် ထည့်သည်။
  ``update_rate`` gate သာ noise ပါသောတန်ဖိုးကို ဆက်ထိန်းသည်။ မပါပါက control cycle တစ်ခုစီတွင် noise အသစ်ထုတ်မည်။

``interval`` က ပေးသောအရာမှာ sampling ကြားတွင် sensor computation ကို ကျော်သွားခြင်းနှင့်
``ros2_control`` state interface တစ်ခုတည်းမဟုတ်ဘဲ ``mjData::sensordata`` consumer အားလုံး
(plugin၊ simulate UI) အတွက် တန်ဖိုးကို တသမတ်တည်း ထိန်းထားခြင်းဖြစ်သည်။ ``nsample`` ကိုလည်း
သတ်မှတ်ထားပါက MuJoCo က မိမိ schedule ဖြင့် sampling လုပ်ပြီး ဤ interface ၏ schedule နှင့်
phase မတူနိုင်သဖြင့် latency အပိုဆောင်း period တစ်ခုအထိ ပေါင်းနိုင်သည်။

.. warning::

   Camera နှင့် lidar sensor များကို base interface တွင် မအထောက်အပံ့ပြုပဲ
   ``mujoco_ros2_control_plugins`` အဖြစ် ပေးသည်။ အသေးစိတ်အတွက်
   :ref:`CameraPlugin <camera_plugin>` နှင့် :ref:`RangefinderLidarPlugin <rangefinder_lidar_plugin>` ကို ကြည့်ပါ။

.. _simulation_topics_and_services:

Simulation Topic နှင့် Service များ
================================

Topic များ
------

``/mujoco_actuators_states`` (``sensor_msgs/msg/JointState``)
   ၎င်းတို့၏ interface ကို ``ros2_control`` မှ ထုတ်ပြန်ထားမထားမခွဲဘဲ internal MuJoCo joint အားလုံး၏ အချက်အလက်ကို ပေးသည်။

``/clock`` (``rosgraph_msgs/msg/Clock``)
   MuJoCo simulation step တစ်ခုစီမှ ခြေရာခံထားသော internal physics clock ပါဝင်သည်။

Service များ
--------

``~/set_pause`` (``mujoco_ros2_control_msgs/srv/SetPause``)
   simulation ကို ရပ်တန့် သို့မဟုတ် ပြန်လည်စတင်သည်။

   - ရပ်တန့်ရန် ``paused`` ကို ``true``၊ ပြန်စရန် ``false`` သတ်မှတ်ပါ။
   - blocking မရှိဘဲ ချက်ချင်း ပြန်ပေးသည်။ တောင်းဆိုထားသော အခြေအနေတွင် ရှိပြီးသားဖြစ်လည်း ``success = true`` ပြန်ပေးသည်။
   - ပြန်စတင်သည့်အခါ physics loop က wall-clock reference ကို အလိုအလျောက် ပြန်တည့်အောင် sync လုပ်ပြီး catch-up step မများ လုပ်မည်မဟုတ်ပါ။

   .. code-block:: bash

      # simulation ကို ရပ်တန့်ခြင်း
      ros2 service call /ros2_control_node/set_pause mujoco_ros2_control_msgs/srv/SetPause "{paused: true}"

      # simulation ကို ပြန်စခြင်း
      ros2 service call /ros2_control_node/set_pause mujoco_ros2_control_msgs/srv/SetPause "{paused: false}"

``~/reset_world`` (``mujoco_ros2_control_msgs/srv/ResetWorld``)
   simulation state ကို reset လုပ်ပြီး restore လုပ်ထားသော state အပေါ် joint တစ်ခုစီ၏ state override ကို ရွေးချယ်ကောင်း ပြုလုပ်သည်။

   - မလိုအပ်သော ``keyframe`` string field ဗလာဖြစ်ပါက startup 時 ဖမ်းယူထားသော state (joint position၊ velocity နှင့် control value များ) သို့ ပြန် restore လုပ်သည်။
   - ``keyframe`` name ပေးပါက MJCF ရှိ သတ်မှတ်နာမည် keyframe ကို အသုံးပြုသည်။
   - ``state_overrides`` (``mujoco_ros2_control_msgs/SimulationState``): restore လုပ်ထားသော state အပေါ် ရွေးချယ်နိုင်သော override —
     MuJoCo joint name ဖြင့် key လုပ်ထားသော single-DOF (hinge/slide) joint အတွက် ``joint_states``၊
     ၎င်းမောင်းနှင်သော body name ဖြင့် key လုပ်ထားသော free joint အတွက် ``free_joints``။
     ခွဲပုံက representation ကိုလိုက်သည်။ ``joint_states`` က raw scalar joint coordinate ကို သိမ်းပြီး
     ``free_joints`` က frame-relative Cartesian pose နှင့် twist ကို သိမ်းသည်။ Ball နှင့် အခြား multi-DOF joint များက
     နှစ်မျိုးစလုံးမညီသဖြင့် အထောက်အပံ့မရှိပါ။
   - ``joint_states`` တွင် ``position`` နှင့် ``velocity`` တစ်ခုစီသည် ဗလာဖြစ်ရမည် သို့မဟုတ် ``name`` နှင့် အရှည်တူရမည်။
     ၤင်းဖြင့် field တစ်ခုကို ဖော်ပြထားသော joint အားလုံး သို့မဟုတ် တစ်ခုမျှ မသတ်မှတ်နိုင်သည်။
     ဗလာ array က ၎င်း field ကို reset တန်ဖိုးအတိုင်း ထားမည်။ ``effort`` ကို အထောက်အပံ့မပြုပဲ ဗလာဖြစ်ရမည်။
   - ``free_joints`` တွင် entry များသည် အောက်ပါ ``~/set_free_joint_state`` service တို့အတိုင်း အတိအကျ လုပ်ဆောင်သည်။
     ကွာခြားချက်မှာ reset ပြီးနောက်နှင့် ``joint_states`` override ရေးပြီးနောက်တွင်သာ
     ``pose``/``twist`` ``frame_id`` ကို body pose များနှင့် resolve လုပ်သည်။
     ၤင်းကြောင့် reset မတိုင်မီ အရာရှိရာအစား reset ပြီးနောက် အခြား body တည်နေရာနှင့် ဆက်စပ်၍ အရာတစ်ခုကို တည်နေရာချနိုင်သည်။
   - ``success`` နှင့် လူဖတ်နိုင်သော ``message`` ပြန်ပေးသည်။

   .. note::

      single-DOF joint သတ်မှတ်ရန် သီးခြား service မရှိပါ။ free-joint body များနှင့် မတူဘဲ articulated joint များကို
      actuator ဖြင့် မောင်းနှင်လေ့ရှိသောကြောင့် ၎င်းကို ရေးရာတွင် hardware interface の command interface ကို ပြန် sync လုပ်ပြီး
      PID များကို reset လုပ်ရမည်။ ထို reconciliation ကို reset အတွင်းသာ လုပ်သောကြောင့် ၤင်း capability ကို ဤနေရာတွင် ထားသည်။

   .. code-block:: bash

      # startup state သို့ reset
      ros2 service call /ros2_control_node/reset_world mujoco_ros2_control_msgs/srv/ResetWorld "{}"

      # နာမည်တပ် MJCF keyframe သို့ reset
      ros2 service call /ros2_control_node/reset_world mujoco_ros2_control_msgs/srv/ResetWorld "{keyframe: 'home'}"

      # keyframe သို့ reset၊ cabinet door ကို ဖွင့်ပြီး "box_1" ကို စားပွဲပေါ်တွင် ထားခြင်း
      ros2 service call /ros2_control_node/reset_world mujoco_ros2_control_msgs/srv/ResetWorld \
        "{keyframe: 'home',
          state_overrides: {
            joint_states: {name: ['door_hinge'], position: [1.57]},
            free_joints: [
              {name: 'box_1', pose: {header: {frame_id: 'table'}, pose: {position: {z: 0.4}}}}
            ]
          }
        }"

   .. important::

      service call ကာလတွင် controller များ active ဖြစ်ပါက robot က မူလအခြေအနေသို့ reset ပြီး
      ချက်ချင်း ယခင်အမိန့်ပေးထားသော တည်နေရာသို့ ပြန်ရောက်နိုင်သည်။ ၤင်း service မခေါ်မီ active joint controller များကို deactivate လုပ်ပါ။
      ထိန်းချုပ်ထားသော joint ကို ဦးတည်သော ``state_overrides.joint_states`` တွင်လည်း အလားတူဖြစ်သည်။
      hardware interface က reset အစိတ်အပိုင်းအဖြစ် command interface ကို override position သို့ ပြန် sync လုပ်သော်လည်း
      active controller က နောက် update တွင် joint များကို အခြားတည်နေရာသို့ အမိန့်ပေးနိုင်သေးသည်။

``~/step_simulation`` (``mujoco_ros2_control_msgs/srv/StepSimulation``)
   ရပ်ထားသော simulation ကို physics step အရေအတွက်တိကျစွာ တိုး၍ step အားလုံး ပြီးဆုံးသည်အထိ block လုပ်သည်။

   - ``steps`` (``uint32``): လုပ်ဆောင်မည့် physics step အရေအတွက်။ ≥ 1 ဖြစ်ရမည်။
   - တောင်းဆိုထားသော step အားလုံးပြီးဆုံးသည်၊ simulation diverge ဖြစ်သည် သို့မဟုတ် timeout ရောက်သည်အထိ block လုပ်သည်။
   - ``success`` နှင့် လူဖတ်နိုင်သော ``message`` ပြန်ပေးသည်။
   - ဤ service မခေါ်မီ **simulation ကို ရပ်ထားရမည်**။ simulation လုပ်ဆောင်နေပါက ``success = false`` ချက်ချင်း ပြန်ပေးသည်။
   - Timeout: ပိုကြီးသောတန်ဖိုး — 30 s သို့မဟုတ် 10 ms × ``steps``။

   .. code-block:: bash

      # simulation ကို physics step 100 ဆင့် တိုးခြင်း
      ros2 service call /ros2_control_node/step_simulation mujoco_ros2_control_msgs/srv/StepSimulation "{steps: 100}"

``~/set_free_joint_state`` (``mujoco_ros2_control_msgs/srv/SetFreeJointState``)
   MuJoCo free-joint object (ဥပမာ manipulable prop) တစ်ခု သို့မဟုတ် အများ၏ pose နှင့် velocity ကို
   call တစ်ကြိမ်တည်းတွင် တိုက်ရိုက် သတ်မှတ်သည်။ တစ်ခုစီကို ၎င်း free joint က မောင်းနှင်သော body name ဖြင့် သတ်မှတ်သည်။
   object pose ကို teleport သို့မဟုတ် reset လုပ်ရာတွင် အသုံးဝင်သည်။

   - ``free_joints`` (``mujoco_ros2_control_msgs/FreeJointState[]``): သတ်မှတ်မည့် free-joint
     body စာရင်း။ entry တစ်ခုစီတွင်:

     - ``name`` (``string``): target free joint က မောင်းနှင်သော MuJoCo body name။
     - ``pose`` (``geometry_msgs/PoseStamped``): လိုချင်သော pose။ သတ်မှတ်မထားသော ``orientation`` က
       identity ဖြစ်သည်။ ``pose.header.frame_id`` က reference frame ကို ရွေးသည်။ ဗလာ (မူလ) ဆိုလျှင်
       world frame ဖြစ်သည်။ အခြား MuJoCo body name သတ်မှတ်ပါက ၎င်း body の လက်ရှိ world pose ပေါ်တွင်
       ``pose.pose`` ကို ပေါင်းစပ်ပြီး object ကို link နှင့် ဆက်စပ်၍ တည်နေရာချနိုင်သည်။
       သင့်ကိုယ်တိုင် world pose မတွက်ဘဲ ထားနိုင်သည်။ ``pose.header.stamp`` ကို မအသုံးပြုပါ။
     - ``twist`` (``geometry_msgs/TwistStamped``): လိုချင်သော velocity။ မူလ (တန်ဖိုးအားလုံး zero)
       ထားပါက object သည် pose အသစ်တွင် ရပ်သွားမည်။ ``twist.header.frame_id`` က
       ``pose.header.frame_id`` အတိုင်း reference frame ကို ရွေးသော်လည်း **လွတ်လပ်စွာ** ဖြစ်သည်။
       သတ်မှတ်ပါက ထို body の လက်ရှိ world orientation ဖြင့် ``twist.twist`` ကို world frame သို့ လှည့်သည်။
       reference body の မိမိ velocity ကို မပေါင်းပါ။ ``twist.header.stamp`` ကို မအသုံးပြုပါ။

   - ``pose`` နှင့် ``twist`` ကို **လွတ်လပ်စွာ** resolve လုပ်သည်။ ၎င်းတို့သည် မတူညီသော body ကို
     ညွှန်နိုင်သည်၊ သို့မဟုတ် တစ်ခု world-frame ဖြစ်ပြီး အခြားတစ်ခု relative ဖြစ်နိုင်သည်။
   - အသုံးချမှုသည် **စာရင်းတစ်ခုလုံးအတွက် atomic** ဖြစ်သည်။ မရေးမီ entry တစ်ခုစီကို
     (body ရှိမရှိ၊ free joint ဖြင့် မောင်းနှင်ထားမရှိ၊ ``pose``/``twist`` ``frame_id`` က သိသော body ကို
     ညွှန်မရှိ) စစ်ဆေးသည်။ entry တစ်ခု ပျက်ကွက်ပါက *entry အားလုံးအတွက်* data မပြောင်းဘဲ
     ``success = false`` ပြန်ပေးသည်။ ``message`` က မမှန်သော entry ကို index နှင့် body name ဖြင့် ဖော်ပြမည်။
   - စာရင်းတွင် body name တစ်မျိုးစီ ထပ်တလဲလဲရှိပါက entry များကို အစဉ်လိုက် အသုံးချသည်။ နောက်ဆုံး entry က အနိုင်ရသည်။
   - free-joint object တစ်ခုချင်းစီ၏ လက်ရှိ state ကို *ကြည့်ရန်* ``mujoco_ros2_control_plugins`` ရှိ
     ``FreeJointPlugin`` ကို ကြည့်ပါ (၎င်း၏ ``free_joint_states`` topic တွင် publish လုပ်သည်)။

   .. code-block:: bash

      # "box_1" ကို identity orientation ဖြင့် (x=0, y=0, z=1) သို့ teleport လုပ်ပြီး အနားယူအောင်
      ros2 service call /ros2_control_node/set_free_joint_state \
        mujoco_ros2_control_msgs/srv/SetFreeJointState \
        "{free_joints: [{name: 'box_1', pose: {pose: {position: {x: 0.0, y: 0.0, z: 1.0}}}}]}"

      # "box_1" ကို "gripper_link" body အထက် 10 cm၊ link frame အတွင်း တည်နေရာချပြီး
      # world-frame velocity ပေးခြင်း
      ros2 service call /ros2_control_node/set_free_joint_state \
        mujoco_ros2_control_msgs/srv/SetFreeJointState \
        "{free_joints: [{name: 'box_1',
                         pose: {header: {frame_id: 'gripper_link'}, pose: {position: {z: 0.1}}},
                         twist: {twist: {linear: {x: 0.2}}}}]}"

      # "box_1" နှင့် "box_2" ကို atomic call တစ်ခုတည်းတွင် teleport
      ros2 service call /ros2_control_node/set_free_joint_state \
        mujoco_ros2_control_msgs/srv/SetFreeJointState \
        "{free_joints: [
          {name: 'box_1', pose: {pose: {position: {x: 0.0, y: 0.0, z: 1.0}}}},
          {name: 'box_2', pose: {pose: {position: {x: 1.0, y: 0.0, z: 1.0}}}}
        ]}"

Debugging
=========

simulator က လုပ်ဆောင်မှုကို ရပ်တန့်ပြီး controlled step-by-step အနေဖြင့် တိုးတက်စေရန် နည်းလမ်းများစွာ ပေးသည်။
robot state စစ်ဆေးခြင်း၊ controller output အတည်ပြုခြင်း သို့မဟုတ် အခါခါဖြစ်သော ပြဿနာပြန်ဖန်တီးခြင်းတွင် အသုံးဝင်သည်။

Simulation ကို ရပ်တန့်ခြင်း
----------------------

MuJoCo Simulate ဝင်းဒိုးရှိ **Pause** ခလုတ်ကို နှိပ် (သို့မဟုတ် **Space** နှိပ်)၍ physics loop ကို ရပ်တန့်ပါ။
ရပ်တန့်ထားပါက simulation clock ရပ်သွားပြီး တိတိကျကျ တောင်းဆိုမှသာ physics step များကို လုပ်မည်။

ကီးဘုတ်ဖြင့် တစ်ဆင့်ချင်း Step လုပ်ခြင်း
---------------------------------

simulation ဝင်းဒိုးကို focus လုပ်ထားပြီး **ရပ်တန့်** နေစဉ် **right arrow key** (``→``) ကို နှိပ်၍
simulation ကို physics step တစ်ခုတိတိ တိုးပါ။
key ကို ဖိထားပါက simulation ကို တစ်ကြိမ်တည်း step တစ်ခုစီဖြင့် ဆက်လက်တိုး၍ frame-by-frame အနှေးစစ်ဆေးနိုင်သည်။

simulation ဝင်းဒိုး၏ အပေါ်ညာဘက်ရှိ status overlay က လက်ရှိအခြေအနေ (``Running`` / ``Paused``)
နှင့် လုပ်ဆောင်ပြီးသော physics step အရေအတွက်ကို ပြသည်။

ROS 2 Service ဖြင့် တစ်ဆင့်ချင်း Step လုပ်ခြင်း
-----------------------------------

``~/step_simulation`` service က command line သို့မဟုတ် test/debug script များမှ
programmatic step-by-step ထိန်းချုပ်မှုကို ပေးသည်။ reproducible physics step အစဉ်လိုအပ်သော
automated testing scenario များတွင် အထူးအသုံးဝင်သည်။

.. code-block:: bash

   # UI သို့မဟုတ် set_pause service မှ simulation ကို ဦးစွာ ရပ်တန့်ပြီး၊ ထို့နောက်:

   # physics step တစ်ခု တိုးခြင်း
   ros2 service call /ros2_control_node/step_simulation mujoco_ros2_control_msgs/srv/StepSimulation "{steps: 1}"

   # step 500 တိုးခြင်း (ပြီးဆုံးသည်အထိ block)
   ros2 service call /ros2_control_node/step_simulation mujoco_ros2_control_msgs/srv/StepSimulation "{steps: 500}"

service call က တောင်းဆိုထားသော step အားလုံး လုပ်ဆောင်ပြီး၊ simulation diverge ဖြစ်ပြီး သို့မဟုတ် timeout ရောက်သည်အထိ block လုပ်သည်။
စဉ်ဆက်မပြတ် service call များကို အပို sync မလိုဘဲ pipeline လုပ်နိုင်စေသည် (command ပို့ → N ကြိမ် step → state ဖတ် → ပြန်လုပ်)။

.. note::

   ``~/step_simulation`` က simulation ကို **ရပ်တန့်** ထားရန် လိုအပ်သည်။ simulation လုပ်ဆောင်နေစဉ် ခေါ်ပါက
   step မလုပ်ဘဲ ``success: false`` ကို ချက်ချင်း ပြန်ပေးသည်။
