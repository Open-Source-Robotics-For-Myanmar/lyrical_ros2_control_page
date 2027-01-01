:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_7/doc/userdoc.rst

.. _ros2_control_demos_example_7_userdoc:

ဥပမာ ၇: ၆ DOF စက်ရုပ်အတွက် ပြည့်စုံသော သင်တန်း
==========================================

ros2_control သည် အထွေထွေ robotics application များအတွက် စီစဉ်ထားသော realtime control framework ဖြစ်သည်။ Hardware နှင့် ဆက်သွယ်ခြင်းနှင့် အသုံးပြုသူသတ်မှတ် controller command များကို မေးမြန်းခြင်းအတွက် စံ c++ interface များ ရှိသည်။ ၎င်း interface များသည် code modularity နှင့် စက်ရုပ်ပေါ်မူတည်မနေသော design ကို မြှင့်တင်သည်။ controller မည်သည့်အမျိုးအစားအသုံးပြုမည်၊ စက်ရုပ်တွင် joint မည်မျှရှိမည်နှင့် ၎င်းတို့၏ kinematic structure စသည့် application-specific အသေးစိတ်များကို YAML parameter configuration ဖိုင်နှင့် Universal Robot Description File (URDF) ဖြင့် သတ်မှတ်သည်။ နောက်ဆုံးတွင် ros2_control framework ကို ROS 2 launch ဖိုင်မှတဆင့် ဖြန့်ကျက်သည်။


ဤသင်တန်းတွင် ros2_control အစိတ်အပိုင်းတစ်ခုစီကို အသေးစိတ် ဖော်ပြမည်-

1. ros2_control အနှစ်ချုပ်
2. URDF ရေးသားခြင်း
3. hardware interface ရေးသားခြင်း
4. controller ရေးသားခြင်း

ros2_control အနှစ်ချုပ်
--------------------------

ros2_control က hardware interfacing ကို abstraction လုပ်ရန် ``state_interfaces`` နှင့် ``command_interfaces`` ကို မိတ်ဆက်သည်။ ``state_interfaces`` သည် joint encoder ကဲ့သို့ sensor reading ကို ကိုယ်စားပြုသော read-only data handle များဖြစ်သည်။ ``command_interface`` များသည် joint velocity reference သတ်မှတ်ခြင်းကဲ့သို့ hardware command ပေးသော read/write data handle များဖြစ်သည်။ ``command_interfaces`` ကို တစ်ခုတည်းပိုင်သည်—controller တစ်ခုက interface ကို "claim" လုပ်ပါက release မလုပ်မချင်း အခြား controller က အသုံးမပြုနိုင်ပါ။ Interface နှစ်မျိုးလုံးကို name နှင့် type ဖြင့် သီးခြားသတ်မှတ်သည်။ ရရှိနိုင်သော state နှင့် command interface အားလုံး၏ name/type ကို YAML configuration ဖိုင်နှင့် URDF ဖိုင်တွင် သတ်မှတ်သည်။

ros2_control က စက်ရုပ်ပေါ်မူတည်မနေသော ထိန်းချုပ်မှုအတွက် ``ControllerInterface`` နှင့် ``HardwareInterface`` class များကို ပေးသည်။ initialization ကာလတွင် controller များက လိုအပ်သော ``state_interfaces`` နှင့် ``command_interfaces`` ကို ``ControllerInterface`` မှတဆင့် တောင်းဆိုသည်။ hardware driver များက ``HardwareInterface`` မှတဆင့် ၎င်းတို့ကို ပေးသည်။ ros2_control က controller မစမီ တောင်းဆိုထားသော interface အားလုံး ရရှိနိုင်ကြောင်း သေချာစေသည်။ ဤ interface ပုံစံက vendor များကို runtime တွင် ဖွင့်တင်နိုင်သော hardware-specific driver များ ရေးသားခွင့်ပေးသည်။

အဓိက program က realtime read, update, write loop ဖြစ်သည်။ read call ကာလတွင် ``HardwareInterface`` ကိုလိုက်နာသော hardware driver များက hardware မှရသော နောက်ဆုံးတန်ဖိုးများဖြင့် ၎င်းတို့၏ ``state_interfaces`` ကို update လုပ်သည်။ update call တွင် controller များက update လုပ်ထားသော ``state_interfaces`` မှ command တွက်ချက်ပြီး ၎င်းတို့၏ ``command_interfaces`` သို့ ရေးသည်။ နောက်ဆုံး write call တွင် hardware driver များက ``command_interfaces`` မှ တန်ဖိုးဖတ်ပြီး hardware သို့ ပို့သည်။ ``ros2_control_node`` က အဓိက loop ကို realtime thread တွင် လုပ်ဆောင်ပြီး ROS publisher၊ subscriber၊ service များနှင့် ဆက်သွယ်ရန် ဒုတိယ non-realtime thread လည်း လုပ်ဆောင်သည်။

URDF ရေးသားခြင်း
--------------------------

URDF ဖိုင်သည် စက်ရုပ်၏ လက္ခဏာများကို ဖော်ပြရန် အသုံးပြုသော စံ XML-based ဖိုင်ဖြစ်သည်။ cycle မရှိသော tree structure ဖြင့် မည်သည့်စက်ရုပ်မဆို ဖော်ပြနိုင်သည်။ Link တစ်ခုစီတွင် parent တစ်ခုသာ ရှိရမည်။ ros2_control အတွက် အဓိက tag သုံးမျိုးမှာ ``link``၊ ``joint`` နှင့် ``ros2_control`` ဖြစ်သည်။ ``joint`` tag က စက်ရုပ်၏ kinematic structure ကို၊ ``link`` tag က dynamic properties နှင့် 3D geometry ကို၊ ``ros2_control`` က hardware နှင့် controller configuration ကို သတ်မှတ်သည်။

ဂျီဩမေတြီ
************

စီးပွားဖြစ်စက်ရုပ်များတွင် ``robot_description`` package များ ရှိပြီးသား ဖြစ်သည်။ ဥပမာ `Universal Robots <https://github.com/UniversalRobots/Universal_Robots_ROS2_Description>`__ ကို ကြည့်ပါ။ သို့သော် ဤသင်တန်းတွင် ဘာမှမရှိဘဲ တစ်ခုတည်ဆောက်နည်းကို အသေးစိတ်ဖော်ပြမည်။

ဦးစွာ စက်ရုပ်၏ 3D model လိုအပ်သည်။ ရှင်းပြရန်အတွက် ယေဘုယျ 6 DOF စက်ရုပ် manipulator ကို အသုံးပြုမည်။

.. figure:: resources/robot.png
  :width: 100%
  :align: center
  :alt: r6bot

  ယေဘုယျ 6 DOF စက်ရုပ် manipulator

စက်ရုပ်၏ link ၆ ခုစလုံးကို ပြုပြင်ပြီး ကိုယ်ပိုင် ``.stl`` နှင့် ``.dae`` ဖိုင်များအဖြစ် ထုတ်ရမည်။ ယေဘုယျအားဖြင့် ``.stl`` 3D model mesh များသည် မြန်ဆန်သော collision checking အတွက် coarse mesh ဖြစ်ပြီး ``.dae`` ဖိုင်များသည် visualization အတွက်သာ ဖြစ်သည်။ ရိုးရှင်းစေရန် မတူညီသော mesh မယူမည်။

လမ်းညွှန်အတိုင်း ``.stl`` ဖိုင်တစ်ခုစီသည် vertex များ၏နေရာကို ကိုယ်ပိုင် reference frame တွင် ဖော်ပြသည်။ စက်ရုပ် geometry အပြည့်အစုံသတ်မှတ်ရန် link တစ်ခုနှင့်တစ်ခုအကြား linear transformation (rotation နှင့် translation) ကို ဖော်ပြရမည်။ Link တစ်ခုစီ၏ 3D model တွင် parent link သို့ချိတ်သော proximal joint axis ကို z-axis ဘက်သို့ စီစဉ်ရမည်။ 3D model origin ကို mesh ၏ အောက်မျက်နှာပြင် xy-plane အပေါ်တွင် ရှိစေရန် ချိန်ရမည်။ အောက်ပါ mesh က အဆိုပါ configuration ကို ပြသည်။

.. figure:: resources/link_1.png
  :width: 400
  :align: center
  :alt: link_1

  Link 1

.. figure:: resources/link_2_aligned.png
  :width: 400
  :align: center
  :alt: link_2_aligned

  Link 2 ကို အညှိလုပ်ထားသည်

mesh တစ်ခုစီကို ပြုပြင်ပြီးနောက် ကိုယ်ပိုင်ဖိုင်အဖြစ် export လုပ်ရမည်။ `Blender <https://www.blender.org/>`__ သည် ``.stl``၊ ``.dae`` ဖိုင်များ import/export လုပ်၍ vertex များ ပြင်ဆင်နိုင်သော open-source 3D modeling software ဖြစ်သည်။ ဤသင်တန်းတွင် Blender ဖြင့် စက်ရုပ် model ပြုလုပ်ထားသည်။

ယခု စက်ရုပ် joint များအကြား transform တွက်ချက်၍ URDF ရေးသားနိုင်သည်။ ဦးစွာ link 2 frame တွင် -90 degree roll ပေးပါ။

.. figure:: resources/link_2_roll.png
  :width: 400
  :align: center
  :alt: link_2_roll

  -90 degree roll ပါသော Link 2

ဥပမာကို ရိုးရှင်းစေရန် pitch မထည့်သေးပါ။ ထို့နောက် +90 degree yaw ပေးပါ။

.. figure:: resources/link_2_roll_yaw.png
  :width: 400
  :align: center
  :alt: link_2_roll_yaw

  -90 degree roll နှင့် 90 degree yaw ပါသော Link 2

နောက်ဆုံး link 2 နှင့် link 1 frame အကြား x-axis တွင် -0.1 meter၊ z-axis တွင် 0.18 meter translation ပေးပါ။ ရလဒ်ကို အောက်တွင် ပြထားသည်။

.. figure:: resources/link_2_roll_yaw_trans.png
  :width: 400
  :align: center
  :alt: link_2_roll_yaw_trans

  -90 degree roll၊ 90 degree yaw နှင့် translation ပါသော Link 2


ဖော်ပြထားသောလုပ်ငန်းစဉ်ကို link အားလုံးအတွက် ထပ်လုပ်သည်။

URDF ဖိုင်
************

URDF ဖိုင်ကို ယေဘုယျအားဖြင့် အောက်ပါပုံစံအတိုင်း ဖွဲ့စည်းသည်။

.. code-block:: xml

  <robot name="robot_6_dof">
    <!-- create link fixed to the "world" -->
    <link name="base_link">
      <visual>
        <origin rpy="0 0 0" xyz="0 0 0"/>
        <geometry>
          <mesh filename="package://robot_6_dof/meshes/visual/link_0.dae"/>
        </geometry>
      </visual>
      <collision>
        <origin rpy="0 0 0" xyz="0 0 0"/>
        <geometry>
          <mesh filename="package://robot_6_dof/meshes/collision/link_0.stl"/>
        </geometry>
      </collision>
      <inertial>
        <mass value="1"/>
        <inertia ixx="1.0" ixy="0.0" ixz="0.0" iyy="1.0" iyz="0.0" izz="1.0"/>
      </inertial>
    </link>
    <!-- additional links ... -->
    <link name="world"/>
    <link name="tool0"/>
    <joint name="base_joint" type="fixed">
      <parent link="world"/>
      <child link="base_link"/>
      <origin rpy="0 0 0" xyz="0 0 0"/>
      <axis xyz="0 0 1"/>
    </joint>
    <!-- joints - main serial chain -->
    <joint name="joint_1" type="revolute">
      <parent link="base_link"/>
      <child link="link_1"/>
      <origin rpy="0 0 0" xyz="0 0 0.061584"/>
      <axis xyz="0 0 1"/>
      <limit effort="1000.0" lower="-3.141592653589793" upper="3.141592653589793" velocity="2.5"/>
    </joint>
    <!-- additional joints ... -->
    <!-- ros2 control tag -->
    <ros2_control name="robot_6_dof" type="system">
      <hardware>
        <plugin>
          <!-- {Name_Space}/{Class_Name}-->
        </plugin>
      </hardware>
      <joint name="joint_1">
        <command_interface name="position">
          <param name="min">{-2*pi}</param>
          <param name="max">{2*pi}</param>
        </command_interface>
        <!-- additional command interfaces ... -->
        <state_interface name="position">
          <param name="initial_value">0.0</param>
        </state_interface>
        <!-- additional state interfaces ... -->
      </joint>
      <!-- additional joints ...-->
      <!-- additional hardware/sensors ...-->
    </ros2_control>
  </robot>

* ``robot`` tag က URDF ဖိုင်၏ အကြောင်းအရာအားလုံးကို ဖော်ထားသည်။ မဖြစ်မနေ သတ်မှတ်ရသော name attribute ရှိသည်။
* ``link`` tag က စက်ရုပ်၏ geometry နှင့် inertia property များကို သတ်မှတ်သည်။ ``joint`` tag များက ရည်ညွှန်းမည့် name attribute ရှိသည်။
* ``visual`` tag က visual mesh ရှိ rotation နှင့် translation ကို သတ်မှတ်သည်။ အထက်တွင်ဖော်ပြသည့်အတိုင်း ပြုပြင်ထားပါက ``origin`` tag ကို zeros အဖြစ် ချန်ထားနိုင်သည်။
* ``geometry`` နှင့် ``mesh`` tag များက သတ်မှတ်ထားသော ROS 2 package နှင့်ဆိုင်ရာ 3D mesh ဖိုင်နေရာကို ဖော်ပြသည်။
* ``collision`` tag က ``visual`` tag နှင့် အလားတူသော်လည်း အချို့ application တွင် collision checking အတွက် mesh ကို အသုံးပြုသည်။
* ``inertial`` tag က link ရှိ mass နှင့် inertia ကို သတ်မှတ်သည်။ origin tag က link၏ center of mass ကို ဖော်ပြသည်။ forward/inverse dynamics တွက်ရန် အသုံးပြုသည်။
* ``<!-- additional links ... -->`` comment က link တစ်ခုစီအတွက် ဆက်တိုက် ``link`` tag များ အများအပြားသတ်မှတ်မည်ကို ဖော်ပြသည်။
* ``<link name="world"/>`` နှင့် ``<link name="tool0"/>`` element များ မလိုအပ်ပါ။ သို့သော် စက်ရုပ်အစွန်းရှိ link ကို tool0 အဖြစ် သတ်မှတ်ပြီး base link ကို world frame နှင့် ယှဉ်သတ်မှတ်ခြင်းက လမ်းညွှန်ပုံစံ ဖြစ်သည်။
* ``joint`` tag က စက်ရုပ်၏ kinematic structure ကို သတ်မှတ်သည်။ name နှင့် type ဟူသော လိုအပ် attribute နှစ်ခုရှိသည်။ type က link နှစ်ခုအကြား လုပ်နိုင်သော လှုပ်ရှားမှုကို သတ်မှတ်သည်။
* ``axis`` tag က joint၏ degree of freedom ကို ဖော်ပြသည်။ mesh ပြုပြင်ထားပြီးပါက axis တန်ဖိုးသည် အမြဲ ``"0 0 1"`` ဖြစ်သည်။
* ``limits`` tag က joint ရှိ kinematic/dynamic limit များကို သတ်မှတ်သည်။
* ``ros2_control`` tag က စက်ရုပ်၏ hardware configuration ကို ဖော်ပြသည်။ အထူးသဖြင့် ရရှိနိုင်သော state နှင့် command interface များကို ဖော်ပြသည်။ name၊ type လိုအပ် attribute နှစ်ခုရှိသည်။
* ``hardware`` နှင့် ``plugin`` tag များက ros2_control framework ကို ``HardwareInterface`` လိုက်နာသော hardware driver ကို plugin အဖြစ် dynamic ဖွင့်တင်ရန် ညွှန်သည်။
* နောက်ဆုံးတွင် ``joint`` tag က ဖွင့်တင်ထားသော plugin များပေးမည့် state/command interface ကို သတ်မှတ်သည်။ name attribute ဖြင့် joint ကို သတ်မှတ်ပြီး interface type ကို position၊ velocity၊ acceleration သို့မဟုတ် effort အဖြစ် ဖော်ပြသည်။

URDF ဖိုင်ကို ရိုးရှင်းစေရန် macro သတ်မှတ်ရန် ``xacro`` ကို အသုံးပြုသည်။ `ဤသင်တန်း <https://docs.ros.org/en/{DISTRO}/Tutorials/Intermediate/URDF/Using-Xacro-to-Clean-Up-a-URDF-File.html>`__ ကို ကြည့်ပါ။ ဤသင်တန်းစက်ရုပ်အတွက် xacro ဖိုင်အပြည့်အစုံကို `ဤနေရာ <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_7/description/urdf/r6bot.urdf.xacro>`__ တွင် ရနိုင်သည်။ URDF ကို ``xacro`` ဖြင့် generate ပြီးနောက် kinematic chain အတည်ပြုရန် ``urdf_to_graphviz`` tool ကို အသုံးပြုနိုင်သည်။ အောက်ပါတို့ကို လုပ်ဆောင်ပါ-

.. code-block:: bash

  xacro description/urdf/r6bot.urdf.xacro > r6bot.urdf
  urdf_to_graphviz r6bot.urdf r6bot

၎င်းသည် စက်ရုပ်၏ kinematic chain ပြသသော ``r6bot.pdf`` ကို ဖန်တီးမည်။


Hardware interface ရေးသားခြင်း
-----------------------------

ros2_control တွင် hardware system component များကို ``HardwareInterface`` public interface ကိုလိုက်နာသော အသုံးပြုသူသတ်မှတ် driver plugin များဖြင့် ပေါင်းစည်းသည်။ URDF တွင်ဖော်ပြထားသော hardware plugin များကို initialization ကာလတွင် pluginlib interface ဖြင့် dynamic ဖွင့်တင်သည်။ ``ros2_control_node`` လုပ်ဆောင်ရန် ``robot_description`` ဟူသော parameter သတ်မှတ်ရမည်။ ၎င်းကို ယေဘုယျအားဖြင့် ros2_control launch file တွင် လုပ်သည်။

အောက်ပါ code block များသည် hardware interface အသစ်ရေးသားရန် လိုအပ်ချက်များကို ရှင်းပြမည်။

ဤသင်တန်းရှိ စက်ရုပ်အတွက် hardware plugin က ``hardware_interface::SystemInterface`` မှဆင်းသက်သော ``RobotSystem`` class ဖြစ်သည်။ ``SystemInterface`` သည် စက်ရုပ် system တစ်ခုလုံးအတွက် စီစဉ်ထားသော hardware interface ဖြစ်သည်။ ဥပမာ UR5 က ဤ interface ကို အသုံးပြုသည်။ ``RobotSystem`` က အောက်ပါ public method များကို အကောင်အထည်ဖော်ရမည်-

1. ``on_init``
2. ``on_configure``
3. ``read``
4. ``write``

lifecycle ပြောင်းလဲမှုအတွက် အကောင်အထည်ဖော်နိုင်သော နောက်ထပ် method များ ရှိသော်လည်း ဤသင်တန်း စက်ရုပ်အတွက် မလိုအပ်ပါ။

.. code-block:: c++

  using CallbackReturn = rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn;
  #include "hardware_interface/types/hardware_interface_return_values.hpp"

  class RobotSystem : public hardware_interface::SystemInterface {
      public:
      CallbackReturn on_init(hardware_interface::HardwareComponentInterfaceParams & params) override;
      CallbackReturn on_configure(const rclcpp_lifecycle::State & previous_state) override;
      return_type read(const rclcpp::Time &time, const rclcpp::Duration &period) override;
      return_type write(const rclcpp::Time & /*time*/, const rclcpp::Duration & /*period*/) override;
      // private members
      // ...
  }

URDF တွင် ``RobotSystem`` ကို ဖော်ပြထားပါက ros2_control initialization ကာလတွင် ``on_init`` method ကို တစ်ကြိမ် ခေါ်သည်။ ဤ method တွင် စက်ရုပ် hardware ဆက်သွယ်မှုကို စီစဉ်ပြီး dynamic memory ခွဲပေးရမည်။ ဤသင်တန်းစက်ရုပ်ကို simulation လုပ်ထားသဖြင့် တိုက်ရိုက်ဆက်သွယ်မှု မတည်ဆောက်ပါ။

.. code-block:: c++

  CallbackReturn RobotSystem::on_init(hardware_interface::HardwareComponentInterfaceParams & params) {
      if (hardware_interface::SystemInterface::on_init(params) != CallbackReturn::SUCCESS) {
          return CallbackReturn::ERROR;
      }
      // setup communication with robot hardware
      // ...
      return CallbackReturn::SUCCESS;
  }

``on_init`` လုပ်ဆောင်ပုံသည် URDF ပေါ်မူတည်၍ ကွဲပြားနိုင်သည်။ ``SystemInterface::on_init(info)`` ခေါ်ဆိုမှုက URDF အချက်အလက်ဖြင့် ``info`` object ကို ဖြည့်သည်။ ဥပမာ ``info`` တွင် joint၊ sensor၊ gpio စသည် fields ရှိသည်။ sensor field အမည်သည် ``tcp_force_torque_sensor`` ဖြစ်ပါက ``on_init`` က ထို sensor နှင့် ဆက်သွယ်ရန် ကြိုးစားရမည်။ မအောင်မြင်ပါက error တန်ဖိုး ပြန်ပေးမည်။

``RobotSystem`` ရှိ ros2_control lifecycle ကာလတွင် ``on_configure`` method ကို တစ်ကြိမ် ခေါ်သည်။ hardware အခြေအနေကို ကိုယ်စားပြုသော state နှင့် command interface များအတွက် မူလတန်ဖိုးများ သတ်မှတ်သည် (ဥပမာ joint angle ကိုဖော်ပြသော double)။

.. code-block:: c++

  CallbackReturn RobotSystem::on_configure(
    const rclcpp_lifecycle::State & /*previous_state*/)
      // setup communication with robot hardware
      // ...
      return CallbackReturn::SUCCESS;
  }

``read`` method သည် ros2_control loop ရှိ အဓိက method ဖြစ်သည်။ အဓိက loop တွင် hardware component အားလုံးကို လှည့်ပြီး ``read`` method ကို ခေါ်သည်။ realtime thread တွင် လုပ်ဆောင်သဖြင့် realtime ကန့်သတ်ချက်များကို လိုက်နာရမည်။ ``read`` က ``state_interfaces`` တန်ဖိုးများကို update လုပ်သည်။ ဒေတာတန်ဖိုးများသည် class member variable ကို ညွှန်ပြီး sensor တန်ဖိုးများဖြင့် ဖြည့်ကာ export လုပ်ထားသော ``StateInterface`` object တစ်ခုစီကို update လုပ်သည်။

.. code-block:: c++

  return_type RobotSystem::read(const rclcpp::Time & time, const rclcpp::Duration &period) {
      // read hardware values for state interfaces, e.g joint encoders and sensor readings
      // ...
      return return_type::OK;
  }

``write`` method လည်း ros2_control loop ရှိ အဓိက method ဖြစ်သည်။ realtime loop တွင် ``update`` ပြီးနောက် ခေါ်သည်။ realtime ကန့်သတ်ချက်ကိုလည်း လိုက်နာရမည်။ ``write`` က ``command_interfaces`` ဒေတာတန်ဖိုးများကို update လုပ်သည်။ ``read`` နှင့်မတူဘဲ export လုပ်ထားသော ``CommandInterface`` object များက ညွှန်ထားသော ဒေတာတန်ဖိုးကို access လုပ်ပြီး သက်ဆိုင်ရာ hardware သို့ ပို့သည်။ ဥပမာ hardware က TCP ဖြင့် joint velocity သတ်မှတ်နိုင်ပါက ၎င်း method က သက်ဆိုင်ရာ ``command_interface`` ဒေတာကို access လုပ်ပြီး တန်ဖိုးပါ packet ပို့သည်။

.. code-block:: c++

  return_type write(const rclcpp::Time & time, const rclcpp::Duration & period) {
      // send command interface values to hardware, e.g joint set joint velocity
      // ...
      return return_type::OK;
  }

နောက်ဆုံး ros2_control plugin အားလုံးတွင် ဖိုင်အဆုံး၌ အောက်ပါ code ကြောင်းနှစ်ကြောင်း ရှိရမည်-

.. code-block:: c++

  #include "pluginlib/class_list_macros.hpp"

  PLUGINLIB_EXPORT_CLASS(robot_6_dof_hardware::RobotSystem, hardware_interface::SystemInterface)

``PLUGINLIB_EXPORT_CLASS`` က ``pluginlib`` ဖြင့် plugin library ဖန်တီးသော c++ macro ဖြစ်သည်။

Plugin ဖော်ပြချက်ဖိုင် (hardware)
**********************************

plugin description ဖိုင်သည် plugin library name၊ class type၊ namespace၊ description နှင့် interface type ကို ဖော်ပြသော လိုအပ်သော XML ဖိုင်ဖြစ်သည်။ ROS 2 က plugin များကို အလိုအလျောက် ရှာဖွေ၍ load လုပ်နိုင်စေသည်။ အောက်ပါပုံစံဖြင့် ဖွဲ့စည်းသည်။


.. code-block:: xml

  <library path="{Library_Name}">
    <class
      name="{Namespace}/{Class_Name}"
      type="{Namespace}::{Class_Name}"
      base_class_type="hardware_interface::SystemInterface">
    <description>
      {Human readable description}
    </description>
    </class>
  </library>


``library`` tag ရှိ ``path`` attribute က အသုံးပြုသူသတ်မှတ် hardware plugin ရှိ cmake library name ကို ညွှန်သည်။ XML ဖိုင်အပြည့်အစုံအတွက် `ဤနေရာ <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_7/ros2_control_demo_example_7.xml>`__ ကို ကြည့်ပါ။

ဟာ့ဒ်ဝဲအတွက် CMake library
**************************

hardware plugin ကို ros2_control တွင် ရရှိစေရန် ယေဘုယျ CMake template ကို အောက်တွင် ပြထားသည်။ plugin source code ဖြင့် cmake library တစ်ခု ဖန်တီးသည်။ ထို့ပြင် compile definition ထပ်တိုးနှင့် cmake export macro (``pluginlib_export_plugin_description_file``) ထည့်ရမည်။ ``CMakeLists.txt`` အပြည့်အစုံအတွက် `ဤနေရာ <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_7/CMakeLists.txt>`__ ကို ကြည့်ပါ။

.. code-block:: cmake

  add_library(
      robot_6_dof_hardware
      SHARED
      src/robot_hardware.cpp
  )

.. # include and link dependencies
.. # ...

.. # Causes the visibility macros to use dllexport rather than dllimport, which is appropriate when building the dll but not consuming it.
.. target_compile_definitions(robot_6_dof_hardware PRIVATE "HARDWARE_PLUGIN_DLL")
.. # export plugin
.. pluginlib_export_plugin_description_file(robot_6_dof_hardware hardware_plugin_plugin_description.xml)
.. # install libraries
.. # ...


Controller ရေးသားခြင်း
--------------------------

ros2_control တွင် controller များကို ``ControllerInterface`` public interface ကိုလိုက်နာသော plugin အဖြစ် အကောင်အထည်ဖော်သည်။ hardware interface များကဲ့သို့ ဖွင့်တင်မည့် controller plugin များကို ROS parameter ဖြင့် သတ်မှတ်သည်။ ယေဘုယျအားဖြင့် YAML parameter ဖိုင်ကို ``ros2_control_node`` သို့ ပေးခြင်းဖြင့် လုပ်သည်။ hardware interface နှင့်မတူဘဲ controller များတွင် အခြေအနေအနည်းငယ်ရှိသည်-

1. Unconfigured
2. Inactive
3. Active
4. Finalized

အခြေအနေပြောင်းလဲမှုကာလတွင် interface method အချို့ကို ခေါ်သည်။ အဓိက control loop ကာလတွင် controller သည် active အခြေအနေဖြစ်သည်။

အောက်ပါ code block များသည် controller အသစ်ရေးသားရန် လိုအပ်ချက်များကို ရှင်းပြမည်။

ဤသင်တန်းစက်ရုပ်အတွက် controller plugin က ``controller_interface::ControllerInterface`` မှဆင်းသက်သော ``RobotController`` class ဖြစ်သည်။ ``RobotController`` က အောက်ပါ public method များကို အကောင်အထည်ဖော်ရမည်-

1. ``command_interface_configuration``
2. ``state_interface_configuration``
3. ``update``

အောက်ပါ method များသည် `managed node <https://design.ros2.org/articles/node_lifecycle.html>`__ transition callback ဖြစ်သည်။ Override များသည် optional ဖြစ်ပြီး ဤဥပမာတွင် ``on_configure``၊ ``on_activate`` နှင့် ``on_deactivate`` ကိုသာ အသုံးပြုသည်။
controller lifecycle node က shutdown အခြေအနေသို့ ပြောင်းလဲသောအခါ ``on_cleanup`` နှင့် ``on_shutdown`` ကို ခေါ်သည်။ memory deallocation နှင့် cleanup ကို စီမံရမည်။ state transition ကာလတွင် managed node တွင် အမှားရှိပါက ``on_error`` ကို ခေါ်သည်။

1. ``on_configure``
2. ``on_activate``
3. ``on_deactivate``
4. ``on_cleanup``
5. ``on_error``
6. ``on_shutdown``


.. code-block:: c++

  class RobotController : public controller_interface::ControllerInterface {
      public:
      controller_interface::InterfaceConfiguration command_interface_configuration() const override;
      controller_interface::InterfaceConfiguration state_interface_configuration() const override;
      controller_interface::return_type update(const rclcpp::Time &time, const rclcpp::Duration &period) override;
      controller_interface::CallbackReturn on_init() override;
      controller_interface::CallbackReturn on_configure(const rclcpp_lifecycle::State &previous_state) override;
      controller_interface::CallbackReturn on_activate(const rclcpp_lifecycle::State &previous_state) override;
      controller_interface::CallbackReturn on_deactivate(const rclcpp_lifecycle::State &previous_state) override;
  // private members
  // ...
  }

controller plugin ကို dynamic ဖွင့်တင်ပြီးနောက် ``on_init`` ကို ချက်ချင်းခေါ်သည်။ controller တစ်သက်တာတွင် တစ်ကြိမ်သာခေါ်သဖြင့် controller တစ်သက်တာအတွက် လိုအပ်သော memory ကို ခွဲပေးရမည်။ ထို့ပြင် ``joints``၊ ``command_interfaces``၊ ``state_interfaces`` parameter တန်ဖိုးများကို declare လုပ်ပြီး access လုပ်ရမည်။ နောက် method နှစ်ခုအတွက် ထို parameter များလိုအပ်သည်။

.. code-block:: c++

  using CallbackReturn = rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn;

  controller_interface::CallbackReturn on_init(){
      // declare and get parameters needed for controller initialization
      // allocate memory that will exist for the life of the controller
      // ...
      return CallbackReturn::SUCCESS;
  }

controller ကို inactive အခြေအနေသို့ သတ်မှတ်ပြီးနောက် ``on_configure`` ကို ချက်ချင်းခေါ်သည်။ controller ကို ပထမဆုံး စတင်သောအခါနှင့် restart လုပ်သောအခါ ဖြစ်ပေါ်သည်။ ဤ method တွင် reconfigure လုပ်နိုင်သော parameter များကို ဖတ်ရမည်။ publisher နှင့် subscriber များလည်း ဖန်တီးရမည်။

.. code-block:: c++

  controller_interface::CallbackReturn on_configure(const rclcpp_lifecycle::State &previous_state){
      // declare and get parameters needed for controller operations
      // setup realtime buffers, ROS publishers, and ROS subscribers
      // ...
    return CallbackReturn::SUCCESS;
  }

``on_configure`` ပြီးနောက် ``command_interface_configuration`` ကို ခေါ်သည်။ controller လုပ်ဆောင်ရန်လိုအပ်သော command interface များကို ဖော်ပြသည့် ``InterfaceConfiguration`` object များစာရင်းကို ပြန်ပေးသည်။ command interface များကို name နှင့် interface type ဖြင့် သီးခြား identifier လုပ်သည်။ ဖွင့်တင်ထားသော hardware interface က တောင်းဆိုထားသော interface မပေးပါက controller မအောင်မြင်ပါ။

.. code-block:: c++

  controller_interface::InterfaceConfiguration command_interface_configuration(){
      controller_interface::InterfaceConfiguration conf;
      // add required command interface to `conf` by specifying their names and interface types.
      // ..
      return conf
  }

နောက်တွင် ယခင် method နှင့်တူသော ``state_interface_configuration`` ကို ခေါ်သည်။ ကွာခြားချက်မှာ လုပ်ဆောင်ရန်လိုအပ်သော state interface ကို ကိုယ်စားပြုသော ``InterfaceConfiguration`` object များစာရင်းကို ပြန်ပေးခြင်း ဖြစ်သည်။

.. code-block:: c++

  controller_interface::InterfaceConfiguration state_interface_configuration() {
      controller_interface::InterfaceConfiguration conf;
      // add required state interface to `conf` by specifying their names and interface types.
      // ..
      return conf
  }

controller active ဖြစ်သောအခါ ``on_activate`` ကို တစ်ကြိမ် ခေါ်သည်။ controller restart ကာလတွင် reset reference ကို safe value သတ်မှတ်ခြင်းကဲ့သို့ လုပ်ဆောင်ရမည်။ controller-specific safety check များလည်း လုပ်ရမည်။ active ဖြစ်သောအခါ ``command_interface_configuration`` နှင့် ``state_interface_configuration`` ကိုလည်း ထပ်ခေါ်သည်။

.. code-block:: c++

  controller_interface::CallbackReturn on_activate(const rclcpp_lifecycle::State &previous_state){
    // Handle controller restarts and dynamic parameter updating
    // ...
    return CallbackReturn::SUCCESS;
  }

``update`` method သည် အဓိက control loop ပါဝင်သော method ဖြစ်သည်။ realtime control loop ပါဝင်သဖြင့် realtime ကန့်သတ်ချက်ကို လိုက်နာရမည်။ controller က state interface မှဖတ်ပြီး reference ဖတ်ကာ control output တွက်ရမည်။ ယေဘုယျအားဖြင့် reference ကို ROS 2 subscriber မှ access လုပ်သည်။ subscriber က non-realtime thread တွင် လုပ်ဆောင်သဖြင့် realtime buffer ဖြင့် message ကို realtime thread သို့ လွှဲသည်။ realtime buffer သည် thread safety ရှိပြီး realtime thread မပိတ်ဆို့စေရန် mutex ပါသော ROS message pointer ဖြစ်သည်။ တွက်ချက်ထားသော control output ကို command interface သို့ ရေးပြီး hardware ကို ထိန်းချုပ်သည်။

.. code-block:: c++

  controller_interface::return_type update(const rclcpp::Time &time, const rclcpp::Duration &period){
    // Read controller inputs values from state interfaces
    // Calculate controller output values and write them to command interfaces
    // ...
    return controller_interface::return_type::OK;
  }

controller ရပ်သောအခါ ``on_deactivate`` ကို ခေါ်သည်။ ဤဥပမာတွင် အလွတ်ဖြစ်သည်-

.. code-block:: c++

  controller_interface::CallbackReturn on_deactivate(const rclcpp_lifecycle::State &previous_state){
      // The controller should be properly shutdown during this
      // ...
      return CallbackReturn::SUCCESS;
  }


Plugin ဖော်ပြချက်ဖိုင် (controller)
************************************

controller ကို library အဖြစ် export လုပ်သောကြောင့် plugin description ဖိုင် လိုအပ်ပါသေးသည်။ controller plugin description ဖိုင်ကို အောက်ပါပုံစံဖြင့် ဖွဲ့စည်းသည်။ XML ဖိုင်အပြည့်အစုံအတွက် `ဤနေရာ <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_7/ros2_control_demo_example_7.xml>`__ ကို ကြည့်ပါ။


.. code-block:: xml

  <library path="{Library_Name}">
    <class
      name="{Namespace}/{Class_Name}"
      type="{Namespace}::{Class_Name}"
      base_class_type="controller_interface::ControllerInterface">
    <description>
      {Human readable description}
    </description>
    </class>
  </library>


Controller အတွက် CMake library
******************************

controller plugin တည်ဆောက်သော CMake ဖိုင်တွင် plugin ကို သတ်မှတ်ရမည်။ ``CMakeLists.txt`` ဖိုင်အပြည့်အစုံအတွက် `ဤနေရာ <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/example_7/CMakeLists.txt>`__ ကို ကြည့်ပါ။


.. code-block:: cmake

  add_library(
      r6bot_controller
      SHARED
      src/robot_controller.cpp
  )

.. # include and link dependencies
.. # ...

.. # Causes the visibility macros to use dllexport rather than dllimport, which is appropriate when building the dll but not consuming it.
.. target_compile_definitions(r6bot_controller PRIVATE "CONTROLLER_PLUGIN_DLL")
.. # export plugin
.. pluginlib_export_plugin_description_file(r6bot_controller robot_6_dof_controller_plugin_description.xml)
.. # install libraries
.. # ...



ဥပမာကို launch လုပ်ခြင်း
--------------------------

workspace ကို ဦးစွာ build လုပ်ပြီး သင်တန်းဥပမာအပြည့်အစုံကို လုပ်ဆောင်နိုင်သည်။

.. code-block:: shell

  git clone -b {REPOS_FILE_BRANCH} https://github.com/ros-controls/ros2_control_demos.git
  cd ros2_control_demos
  colcon build --symlink-install
  source install/setup.bash

စက်ရုပ်ကို ကြည့်ရန် terminal ဖွင့်ပြီး ``ros2_control_demo_example_7`` package မှ ``view_r6bot.launch.py`` ဖိုင်ကို launch လုပ်ပါ။

.. code-block:: shell

  ros2 launch ros2_control_demo_example_7 view_r6bot.launch.py

``joint_state_publisher_gui`` ဖြင့် joint တစ်ခုစီ၏နေရာကို ယခု ပြောင်းနိုင်သည်။

နောက်တစ်ဆင့် launch file ရှိ process ကို ရပ်ပြီး ထိန်းချုပ်ထားသော စက်ရုပ် simulation ကို စတင်ပါ။
terminal ဖွင့်ပြီး ``ros2_control_demo_example_7`` package မှ ``r6bot_controller.launch.py`` ဖိုင်ကို launch လုပ်ပါ။

.. code-block:: shell

  ros2 launch ros2_control_demo_example_7 r6bot_controller.launch.py

နောက်ဆုံး terminal အသစ်ဖွင့်ပြီး အောက်ပါ command ကို လုပ်ဆောင်ပါ-

.. code-block:: shell

  ros2 launch ros2_control_demo_example_7 send_trajectory.launch.py

RViz တွင် သင်တန်းစက်ရုပ်သည် အဝိုင်းလှည့်ရွေ့နေသည်ကို မြင်ရမည်။

.. figure:: resources/trajectory.gif
  :align: center
  :width: 100%
  :alt: trajectory

Trajectory follow ဥပမာ
