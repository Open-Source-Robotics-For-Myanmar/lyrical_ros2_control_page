.. _documentation_home:

ros2_control documentation မှ ကြိုဆိုပါသည်!
==================================================

.. raw:: html

   <p style="color: #0B3D91; font-size: 1.05em; font-style: italic; letter-spacing: 0.5px; text-align: center; margin: 0.5em 0 1.5em 0;">
     R O M &nbsp; D Y N A M I C S &nbsp; C o . , &nbsp; L t d &nbsp; မှ ဘာသာပြန်သည်။ &nbsp; ( ၂၀၂၇ )
   </p>

.. toctree::
   :hidden:

   doc/resources/roscon2026_workshop.rst
   doc/getting_started/getting_started.rst
   doc/ros2_control/doc/index.rst
   doc/ros2_controllers/doc/controllers_index.rst
   doc/embedded_integration.rst
   doc/ros2_control_demos/doc/index.rst
   doc/utilities.rst
   doc/simulators/simulators.rst
   doc/release_notes/release_notes.rst
   doc/migration/migration.rst
   doc/api_list/api_list.rst
   doc/supported_robots/supported_robots.rst
   doc/resources/resources.rst
   doc/contributing/contributing.rst
   doc/governance/governance.rst
   doc/acknowledgements/acknowledgements.rst
   doc/statistics.rst
   doc/documentation_downloads.rst

ros2_control သည် (`ROS 2 <https://docs.ros.org/en/rolling/>`_) ကို အသုံးပြု၍ ရိုဘော့များကို (အချိန်နှင့်တပြေးညီ) ထိန်းချုပ်ရန် ဖရိမ်းဝပ်တစ်ခု ဖြစ်ပါသည်။
၎င်း၏ ပက်ကေ့ချ်များသည် ``ROS`` (`Robot Operating System <https://wiki.ros.org>`_) တွင် အသုံးပြုခဲ့သော `ros_control <http://wiki.ros.org/ros_control>`_ ပက်ကေ့ချ်များကို ပြန်လည်ရေးသားထားခြင်း ဖြစ်ပါသည်။
ros2_control ၏ ရည်ရွယ်ချက်မှာ ဟာ့ဒ်ဝဲအသစ်များ ပေါင်းစပ်ရာတွင် လွယ်ကူစေရန်နှင့် မူလ၏ အားနည်းချက်အချို့ကို ကျော်လွှားရန် ဖြစ်ပါသည်။

သင်သည် control theory နှင့် မရင်းနှီးသေးပါက ဤလက်စွဲစာအုပ်တွင် အသုံးပြုထားသော ဝေါဟာရများကို နားလည်ရန် (ဥပမာ `Wikipedia <https://en.wikipedia.org/wiki/Control_theory>`_ တွင်) အကြိုလေ့လာထားပါ။


``ros2_control`` Repository များ
-------------------------------------------
ဤဖရိမ်းဝပ်သည် `ros-controls`_ GitHub အဖွဲ့အစည်းအောက်တွင် ထားရှိသော အောက်ပါ GitHub repository များဖြင့် ဖွဲ့စည်းထားပါသည်-

* `ros2_control`_ - ဖရိမ်းဝက်၏ အဓိက interface များနှင့် component များ၊
* `ros2_controllers`_ - အသုံးများသော controller များဖြစ်သည့် forward command controller, joint trajectory controller, differential drive controller စသည်တို့၊
* `control_toolbox`_ - controller များအသုံးပြုသော အသုံးများသည့် control theory implementation များ (ဥပမာ PID)၊
* `realtime_tools`_ - realtime ပံ့ပိုးမှုအတွက် ယေဘုယျ toolkit၊ ဥပမာ realtime buffer များနှင့် publisher များ၊
* `control_msgs`_ - အသုံးများသော message များ၊
* `kinematics_interface`_ - C++ kinematics framework များ အသုံးပြုရန်၊
* `gz_ros2_control`_ - Gazebo အတွက် plugin၊
* `topic_based_hardware_interfaces`_ - simulator များနှင့် ROS topic အခြေပြု ဆက်သွယ်မှုကိုသာ ပံ့ပိုးသော အခြား ဟာ့ဒ်ဝဲများအတွက် hardware_interface များ၊
* `mujoco_ros2_control`_ - MuJoCo အတွက် plugin၊
* `onnxruntime_vendor`_ - `ONNX Runtime <https://onnxruntime.ai/>`_ အတွက် vendor package။


ထို့အပြင် documentation နှင့် project management အတွက် အောက်ပါ (မထုတ်ဝေသေးသော) ပက်ကေ့ချ်များလည်း သက်ဆိုင်ပါသည်-

* `ros2_control_demos`_ - ချောမွေ့စွာ စတင်နိုင်ရန် အသုံးများသော အခြေအနေများအတွက် နမူနာ implementation များ၊
* `roadmap`_ - ပရောဂျက်အတွက် စီမံကိန်းနှင့် ဒီဇိုင်း စာရွက်စာတမ်းများ၊
* `ros2_control_ci`_ - Ubuntu, RHEL နှင့် Debian CI အလုပ်များအတွက် ပြန်လည်အသုံးပြုနိုင်သော GitHub action များနှင့် Docker image များ၊
* `.github`_ - issue template များကဲ့သို့ GitHub အဖွဲ့အစည်းတစ်ခုလုံးအတွက် ဖိုင်များ၊
* `ros2_control_cmake`_ - ပရောဂျက်အတွက် CMake macro များ၊
* `control.ros.org`_ - ဤ documentation စာမျက်နှာ။

ဖွံ့ဖြိုးရေး ဖွဲ့စည်းပုံနှင့် ဆက်သွယ်ရေး
-------------------------------------------
OSRA
   ros-controls ပရောဂျက်ကို `Open Source Robotics Alliance (OSRA) <https://osralliance.org/>`__ က အုပ်ချုပ်ပါသည်။ အသေးစိတ်ကို :ref:`Governance` တွင် ကြည့်ပါ။

မေးခွန်းများ
   ကျေးဇူးပြု၍ `Robotics Stack Exchange <https://robotics.stackexchange.com>`_ ကို အသုံးပြုပြီး သင်၏မေးခွန်းများကို ``ros2_control`` ဖြင့် tag လုပ်ပါ။

PMC အစည်းအဝေး
   ဗုဒ္ဓဟူးနေ့တိုင်း ဒုတိယအပတ်တွင် PMC အစည်းအဝေး ရှိပါသည်။
   အစည်းအဝေးသို့ တက်ရောက်ရန် `ROS Discourse`_ ပေါ်ရှိ ကြေညာချက်ကို ကြည့်ပါ။
   အစည်းအဝေးကို `google groups <https://groups.google.com/forum/#!forum/ros-control-working-group-invites>`_ မှတစ်ဆင့် သို့မဟုတ် Zoom တွင် တိုက်ရိုက် (ကြေညာချက်ကို ကြည့်ပါ) တက်ရောက်နိုင်ပါသည်။
   ဆွေးနွေးလိုသော အကြောင်းအရာအသစ်များ အဆိုပြုရန် သို့မဟုတ် ယခင်အစည်းအဝေးများ၏ မှတ်တမ်းများကို ပြန်လည်သုံးသပ်ရန် `this document <https://docs.google.com/document/d/1818AoYucI2z82awL_-8sAA5pMCV_g_wXCJiM6SQmhSQ/edit?usp=sharing>`_ ကို ကြည့်ပါ။

ပရောဂျက်များ
   အလုပ်များကို ခြေရာခံရန် GitHub `projects under ros-control organization <https://github.com/orgs/ros-controls/projects>`_ ကို အသုံးပြုပါသည်။

Bug report နှင့် feature request များ
   သက်ဆိုင်ရာ repository ရှိ issue tracker ကို အသုံးပြုပါ။
   ပြဿနာ၏ အတိုချုပ် ဖော်ပြချက်ကို ပေးပါ။
   သင်တွေ့ရှိသော ပြဿနာကို ပြန်လည်ဖန်တီးရန် လိုက်နာနိုင်သော အဆင့်အနည်းငယ် စာရင်းကို ဖြစ်နိုင်သမျှ ပေးပါ။
   လည်ပတ်မှုစနစ် (operating system), ROS distribution စသည်တို့နှင့် သက်ဆိုင်သော အချက်အလက်များ ပေးပါ။

အထွေထွေ ဆွေးနွေးမှုများ
   ကျေးဇူးပြု၍ `ROS Discourse`_ ကို အသုံးပြုပါ။


.. _ros2_control: https://github.com/ros-controls/ros2_control
.. _ros2_controllers: https://github.com/ros-controls/ros2_controllers
.. _control_msgs: https://github.com/ros-controls/control_msgs
.. _realtime_tools: https://github.com/ros-controls/realtime_tools
.. _topic_based_hardware_interfaces: https://github.com/ros-controls/topic_based_hardware_interfaces
.. _control_toolbox: https://github.com/ros-controls/control_toolbox
.. _onnxruntime_vendor: https://github.com/ros-controls/onnxruntime_vendor
.. _kinematics_interface: https://github.com/ros-controls/kinematics_interface
.. _ros2_control_demos: https://github.com/ros-controls/ros2_control_demos
.. _gz_ros2_control: https://github.com/ros-controls/gz_ros2_control
.. _mujoco_ros2_control: https://github.com/ros-controls/mujoco_ros2_control
.. _ros2_control_ci: https://github.com/ros-controls/ros2_control_ci
.. _.github: https://github.com/ros-controls/.github
.. _ros2_control_cmake: https://github.com/ros-controls/ros2_control_cmake
.. _control.ros.org: https://github.com/ros-controls/control.ros.org
.. _ros-controls: https://github.com/ros-controls
.. _controller_manager_msgs: https://github.com/ros-controls/ros2_control/tree/{REPOS_FILE_BRANCH}/controller_manager_msgs
.. _Controller Manager: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/controller_manager/src/controller_manager.cpp
.. _ControllerInterface: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/controller_interface/include/controller_interface/controller_interface.hpp
.. _ros2_control node: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/controller_manager/src/ros2_control_node.cpp

.. _Resource Manager: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/hardware_interface/src/resource_manager.cpp
.. _Node Lifecycle Design: https://design.ros2.org/articles/node_lifecycle.html
.. _ros2controlcli: https://github.com/ros-controls/ros2_control/tree/{REPOS_FILE_BRANCH}/ros2controlcli
.. _Hardware Access through Controllers design document: https://github.com/ros-controls/roadmap/blob/master/design_drafts/hardware_access.md
.. _ROS2 Control Components URDF Examples design document: https://github.com/ros-controls/roadmap/blob/master/design_drafts/components_architecture_and_urdf_examples.md
.. _roadmap: https://github.com/ros-controls/roadmap
.. _ROS Discourse: https://discourse.ros.org


----

.. |date| date::
.. |time| date:: %H:%M

|date| ရက်နေ့တွင် |time| GMT အချိန်အတွင်း build လုပ်ထားသည်
