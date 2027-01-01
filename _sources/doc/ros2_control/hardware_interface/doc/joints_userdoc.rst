:github_url: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/hardware_interface/doc/joints_userdoc.rst

.. _joints_userdoc:


ros2_control အတွက် အဆစ် Kinematics
---------------------------------------------------------

ဤစာမျက်နှာသည် ros2_control အကြောင်းအရာအတွင်းရှိ joint kinematics အားပုံစံပြအကျဉ်းချုပ်ပေးရန်ဖြစ်သည်။ ထိုအကြောင်းအရာကို မိတ်ဆက်ဖော်ပြခြင်းနှင့် ros2_control အတွင်းရှိ လက်ရှိအကောင်အထည်ဖော်မှုကို ရှင်းလင်းပြသရန် ရည်ရွယ်သည်။

အမည်နာမသတ်မှတ်ချက်
############

လွတ်လပ်စွာလှုပ်ရှားနိုင်သော အတိုင်းအတာ (Degrees of Freedom, DoF)
  `wikipedia <https://en.wikipedia.org/wiki/Degrees_of_freedom_(mechanics)>`__ အရ:

    ရူပဗေဒတွင် စက်ပိုင်းဆိုင်ရာစနစ်တစ်ခု၏ လွတ်လပ်စွာလှုပ်ရှားနိုင်သော အတိုင်းအတာ (DoF) ဆိုသည်မှာ ထိုစနစ်၏ ပုံစံ သို့မဟုတ် အခြေအနေကို သတ်မှတ်သော independent parameter အရေအတွက်ဖြစ်သည်။

အဆစ် (Joint)
  Joint ဆိုသည်မှာ link နှစ်ခုကို ဆက်ပေးသည့် ဆက်စပ်ပုံစံဖြစ်သည်။ ROS ecosystem တွင် အများဆုံးတွေ့ရသော type သုံးမျိုးမှာ Revolute (အနေအထားကန့်သတ်ချက်ရှိသော hinge joint)၊ Continuous (အနေအထားကန့်သတ်ချက်မရှိသော continuous hinge) နှင့် Prismatic (ဝင်ရိုးတစ်လျှောက် ရွေ့လျားနိုင်သော sliding joint) တို့ဖြစ်သည်။

  အထွေထွေအားဖြင့် joint များကို actuated သို့မဟုတ် non-actuated (passive) အဖြစ် ခွဲခြားနိုင်သည်။ Passive joint ဆိုသည်မှာ ကိုယ်ပိုင် actuation စနစ်မရှိဘဲ ပြင်ပ အားတစ်ခုခု သို့မဟုတ် အခြား joint တို့၏ လှုပ်ရှားမှုကြောင့် ရွေ့လျားသော joint ဖြစ်သည်။ Pendulum ကဲ့သို့ passive joint တစ်ခုတွင် DoF တစ်ခု ရှိနိုင်သည်။ တစ်နည်းအားဖြင့် ၎င်းသည် DoF သုညရှိသော parallel kinematic mechanism တစ်ခု၏ အစိတ်အပိုင်းလည်း ဖြစ်နိုင်သည်။

Serial Kinematics (အစဉ်လိုက် Kinematics)
  Serial kinematics ဆိုသည်မှာ manipulator တစ်ခု၏ joint တစ်ခုစီသည် တစ်ခုနှင့်တစ်ခု အပြန်အလှန် လွတ်လပ်စွာ လှုပ်ရှားနိုင်ပြီး joint အရေအတွက်နှင့် kinematic chain၏ DoF အရေအတွက် တူညီသည့် joint အစီအစဉ်ကို ဆိုလိုသည်။

  ယင်း၏ အများသိသော နမူနာမှာ revolute joint ခြောက်ခုပါရှိသော industrial robot ဖြစ်ပြီး 6-DoF ရှိသည်။ Joint တစ်ခုစီကို သီးခြား actuate လုပ်နိုင်သောကြောင့် end-effector ကို workspace အတွင်းရှိ မည်သည့်နေရာနှင့် မည်သည့် orientation သို့မဆို ရွှေ့နိုင်သည်။

Kinematic Loop (ပိတ်ကွင်း Kinematics)
  ကွဲပြားသောအနေဖြင့် closed-loop mechanism ဟုလည်း ခေါ်သော kinematic loop တွင် kinematic chain တစ်ခုအတွင်း ချိတ်ဆက်ထားသော joint အများအပြားကို ပေါင်းစည်း၍ actuate လုပ်သည်။ ဒါဟာ joint များသည် တစ်ဦးနှင့်တစ်ဦး ဆက်နွယ်နေပြီး တစ်ခုချင်း လွတ်လပ်စွာ မရွေ့နိုင်သည့်အဓိပ္ပါယ်ဖြစ်သည်။ အထွေထွေအားဖြင့် DoF အရေအတွက်သည် joint အရေအတွက်ထက် နည်းသည်။
  ဤဖွဲ့စည်းပုံသည် end-effector ကို kinematic chain အများဖြင့် base သို့ ချိတ်ဆက်ထားသည့် parallel kinematic mechanism များတွင် တွေ့ရလေ့ရှိသည်။

  နမူနာတစ်ခုမှာ link လေးခုနှင့် joint လေးခုပါသော four-bar linkage ဖြစ်သည်။ ဤစနစ်တွင် joint လေးခုရှိသော်လည်း actuator တစ်ခု သို့မဟုတ် နှစ်ခုသာရှိ၍ DoF တစ်ခု သို့မဟုတ် နှစ်ခုသာ ရှိနိုင်သည်။ ထို့အပြင် actuated joint တစ်ခု (သို့မဟုတ် နှစ်ခု) နှင့် passive joint သုံးခု (သို့မဟုတ် နှစ်ခု) ပါဝင်ပြီး စက်၏ kinematic constraint များကို လိုက်နာရသည်ဟု ဆိုနိုင်သည်။

URDF
#############

URDFသည် ROS တွင် robot kinematics ကို ဖော်ပြရန် အဓိကအသုံးပြုသည့် format ဖြစ်သည်။ သို့သော် mimic joint ကို ခြွင်းချက်ထားပြီး serial kinematic chain များကိုသာ ပံ့ပိုးသည်။ အသေးစိတ်အတွက် `URDF specification <http://wiki.ros.org/urdf/XML/joint>`__ ကို ကြည့်ပါ။

URDF တွင် mimic joint ကို အောက်ပါပုံစံဖြင့် သတ်မှတ်နိုင်သည်။

  .. code-block:: xml

    <joint name="right_finger_joint" type="prismatic">
      <axis xyz="0 1 0"/>
      <origin xyz="0.0 -0.48 1" rpy="0.0 0.0 0.0"/>
      <parent link="base"/>
      <child link="finger_right"/>
      <limit effort="1000.0" lower="0" upper="0.38" velocity="10"/>
    </joint>
    <joint name="left_finger_joint" type="prismatic">
      <mimic joint="right_finger_joint" multiplier="1" offset="0"/>
      <axis xyz="0 1 0"/>
      <origin xyz="0.0 0.48 1" rpy="0.0 0.0 3.1415926535"/>
      <parent link="base"/>
      <child link="finger_left"/>
      <limit effort="1000.0" lower="0" upper="0.38" velocity="10"/>
    </joint>

Mimic joint များသည် လက်တွေ့ကမ္ဘာကို abstract လုပ်ထားသည့် ဖော်ပြချက်များဖြစ်သည်။ ဥပမာအားဖြင့် အောက်ပါအရာများကို ဖော်ပြရန် အသုံးပြုနိုင်သည်။

* Joint position နှင့် velocity များအကြား linear ဆက်နွယ်မှုရှိသော ရိုးရှင်းသည့် closed-loop kinematics
* Belt နှင့် pulley system သို့မဟုတ် telescope arm ကဲ့သို့ belt ဖြင့် ချိတ်ဆက်ထားသော link များ
* Passive joint တို့၏ ရိုးရှင်းသော မော်ဒယ်၊ ဥပမာ end-effector မှာ အမြဲအောက်သို့ ညွှန်နေသော pendulum
* Actuated joint အုပ်စုအတော်ကြီးကို abstract လုပ်ထားသော ဖော်ပြချက်။ Joint အများအပြားကို low-level control loop များဖြင့် တိုက်ရိုက်ထိန်းချုပ်ပြီး တစ်ပြိုင်တည်းလှုပ်ရှားစေသည်။ လက်တွေ့ဥပမာမပေးဘဲဆိုလျှင် ကိုယ်စီ၏ power electronics ပါရှိသော်လည်း setpoint တစ်ခုတည်းဖြင့် command လုပ်သော motor အများအပြားကို ဆိုလိုသည်။

URDF တွင် သတ်မှတ်ထားသော mimic joint များကို resource manager က parse လုပ်ပြီး hardware component များက အသုံးပြုနိုင်သော ``HardwareInfo`` type ရှိ class variable တွင် သိမ်းဆည်းသည်။ Mimic joint များတွင် command interface မရှိရသော်လည်း state interface ရှိနိုင်သည်။

.. code-block:: xml

  <ros2_control>
    <joint name="right_finger_joint">
      <command_interface name="effort"/>
      <state_interface name="position"/>
      <state_interface name="velocity"/>
      <state_interface name="effort"/>
    </joint>
    <joint name="left_finger_joint">
      <state_interface name="position"/>
      <state_interface name="velocity"/>
      <state_interface name="effort"/>
    </joint>
  </ros2_control>

တရားဝင် ဖြန့်ချိထားသော package များအနက် အောက်ပါ package များသည် ဤအချက်အလက်ကို အသုံးပြုနေပြီဖြစ်သည်။

* :ref:`mock_components (generic system) <mock_components_userdoc>`
* :ref:`gz_ros2_control <gz_ros2_control>`

URDF သည် kinematics ကိုသာ သတ်မှတ်သောကြောင့် mimic tag ကို ros2_control တွင် အသုံးပြုသည့် hardware interface type မှ လွတ်လပ်စေရမည်။ ဆိုလိုသည်မှာ ဤအချက်အလက်ကို အောက်ပါအတိုင်း အဓိပ္ပါယ်ဖွင့်ဆိုသည်။

* **position = multiplier * other_joint_position + offset**
* **velocity = multiplier * other_joint_velocity**

URDF ကို မပြင်ဘဲ mimic joint behavior ကို မည်သည့်အကြောင်းပြချက်ဖြင့်မဆို deactivate လုပ်လိုပါက XML ရဲ့ ``<ros2_control>`` section အတွင်းရှိ joint tag မှာ ``mimic=false`` attribute ကို သတ်မှတ်နိုင်သည်။

.. code-block:: xml

  <joint name="left_finger_joint" mimic="false">
    <state_interface name="position"/>
    <state_interface name="velocity"/>
    <state_interface name="effort"/>
  </joint>

Transmission Interface (Transmission အင်တာဖေ့စ်)
#######################
စက်ပိုင်းဆိုင်ရာ transmission များသည် effort/flow variable များကို ၎င်းတို့၏ မြှောက်လဒ် (power) က လှိုင်းမပြောင်းမီဖြစ်စေရန် ပြောင်းလဲပေးသည်။ Linear နှင့် rotational domain များအတွက် effort variable များမှာ force နှင့် torque ဖြစ်သည်။ flow variable များမှာ linear velocity နှင့် angular velocity တို့ဖြစ်သည်။

Robotics တွင် actuator နှင့် joint များအကြား transmission ကို ထည့်သွင်းခြင်းသည် သာမန်ဖြစ်သည်။ ၎င်း interface တွင် transformation ရဲ့ input နှင့် output space ကို ခွဲခြားသိရှိရန် အမည်သတ်မှတ်ချက်ကို လိုက်နာထားသည်။ ပေးထားသော interface များသည် actuator နှင့် joint space များအကြား effort, velocity နှင့် position တို့အတွက် bidirectional mapping ကို လုပ်ဆောင်သည်။ Position သည် power variable မဟုတ်သော်လည်း actuator နှင့် joint တို့၏ zero position ကွာဟမှုကို ပြသည့် integration constant တစ်ခုနှင့် velocity map ကို အသုံးပြု၍ mapping ကို အကောင်အထည်ဖော်နိုင်သည်။

``transmission_interface`` က custom hardware component များက integrate လုပ်၍ load လုပ်နိုင်သော base class နှင့် plugin implementation အချို့ကို ပေးသည်။ ၎င်းတို့ကို hardware component သို့မဟုတ် gazebo plugin တစ်ခုခုက အလိုအလျောက် မload လုပ်ပါ။ Actuator reading ကို joint reading သို့ map လုပ်ရန် သင့်လျော်သော transmission interface ကို hardware component တစ်ခုစီက လိုက်အပ်လုပ်ရမည်။

လက်ရှိတွင် အောက်ပါ implementation များကို အသုံးပြုနိုင်သည်။

* ``SimpleTransmission``: reduction ratio ကိန်းသေရှိပြီး dynamics အပိုမပါသော ရိုးရှင်းသည့် transmission။
* ``DifferentialTransmission``: actuator နှစ်ခုနှင့် joint နှစ်ခုပါသော differential transmission။
* ``FourBarLinkageTransmission``: actuator နှစ်ခုနှင့် joint နှစ်ခုပါသော four-bar-linkage transmission။

အသေးစိတ်သိလိုပါက :ref:`example_8 <ros2_control_demos_example_8_userdoc>` သို့မဟုတ် `transmission_interface <http://docs.ros.org/en/{DISTRO}/p/transmission_interface/index.html>`__ documentation ကို ကြည့်ပါ။

Closed-Loop Kinematic Chain များကို simulation လုပ်ခြင်း
#######################################
Closed-loop kinematic chain ကို simulation လုပ်ရန် simulation plugin အပေါ်မူတည်၍ မတူညီသော နည်းလမ်းများကို အသုံးပြုနိုင်သည်။ အောက်ပါစာရင်းသည် အသုံးပြုနိုင်သော simulation plugin များနှင့် ၎င်းတို့၏ စွမ်းရည်ကို အကျဉ်းချုပ်ဖော်ပြသည်။

gazebo_ros2_control:
  * mimic joint
  * URDF အတွင်းရှိ ``<gazebo>`` tag များဖြင့် closed-loop kinematics ကို ပံ့ပိုးသည်။ ဥပမာ `ဒီနေရာ <http://classic.gazebosim.org/tutorials?tut=kinematic_loop>`__ တွင် ကြည့်ပါ။

gz_ros2_control:
  * mimic joint
  * Closed-loop kinematics ကို တိုက်ရိုက် မပံ့ပိုးရသေးသော်လည်း custom plugin တစ်ခုတွင် ``DetachableJoint`` ကို အသုံးပြု၍ အကောင်အထည်ဖော်နိုင်သည်။ ဤအကြောင်းအရာ၏ နောက်ဆုံးအခြေအနေကို `ဒီ issue <https://github.com/gazebosim/gz-physics/issues/25>`__ တွင် လိုက်ပါနိုင်သည်။
