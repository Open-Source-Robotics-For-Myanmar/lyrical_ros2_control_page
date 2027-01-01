:github_url: https://github.com/ros-controls/ros2_control_demos/blob/{REPOS_FILE_BRANCH}/example_18/doc/userdoc.rst

.. _ros2_control_demos_example_18_userdoc:

ros2_control_demo_example_18
================================

.. image:: open_duck_mini.png
   :align: center
   :alt: MuJoCo အတွင်းရှိ Open Duck Mini
   :width: 400

ဤ demo သည် MuJoCo တွင် policy-driven `Open Duck Mini v2 <https://github.com/apirrone/Open_Duck_Mini/tree/v2/mini_bdx/robots/open_duck_mini_v2>`_ ကို လုပ်ဆောင်ပြီး locomotion အတွက် ONNX inference ကိုအသုံးပြုပြီး observation များကို ``state_interfaces_broadcaster`` မှတဆင့် စီးဆင်းပေးသည်။

လိုအပ်ချက်များ- ``mujoco_ros2_control``၊ ROS 2 အတွက် ONNX Runtime ကို ပံ့ပိုးသော `onnxruntime_vendor <https://index.ros.org/p/onnxruntime_vendor/>`_ package၊ သင်ကြားထားသော ONNX model နှင့် ROS 2 (Jazzy တွင် စမ်းသပ်ပြီး)။

စက်ရုပ်ဖော်ပြချက်
------------------

ဤ demo က ``description/`` မှ URDF၊ MuJoCo XML model နှင့် ros2_control configuration ကို အသုံးပြုသည်။

* Mesh များကို `Open_Duck_Mini <https://github.com/apirrone/Open_Duck_Mini/tree/v2/mini_bdx/robots/open_duck_mini_v2>`__ မှ ရယူသည်။
* MuJoCo model (open_duck_mini_v2.xml၊ scene.xml) ကို BAM-tuned actuator parameter များဖြင့် Open_Duck_Playground မှ ပြောင်းလဲအသုံးပြုထားသည်။

Custom hardware interface က ``mjData->contact[]`` မှတဆင့် ခြေထောက်ထိတွေ့မှု detection ကို ထည့်သည်။

အရင်းအမြစ်၊ ဖွဲ့စည်းပုံနှင့် ပြုပြင်မှုများအတွက် `ros2_control_demo_description/openduckmini/README.md <https://github.com/ros-controls/ros2_control_demos/tree/{REPOS_FILE_BRANCH}/ros2_control_demo_description/openduckmini/README.md>`_ ကို ကြည့်ပါ။

ကြိုတင်လိုအပ်ချက်များ
-------------

မှီခိုလိုအပ်ချက်များ
~~~~~~~~~~~~~~~~~~~~

apt မှ MuJoCo နှင့် onnxruntime_vendor package များကို ထည့်သွင်းပါ-

.. code-block:: bash

   sudo apt update
   sudo apt install ros-$ROS_DISTRO-mujoco-ros2-control ros-$ROS_DISTRO-mujoco-ros2-control-msgs ros-$ROS_DISTRO-onnxruntime-vendor

သို့မဟုတ် ရိုးရှင်းစွာ-

.. code-block:: bash

   sudo apt update
   cd ~/ros2_ws # where your ROS 2 workspace is located
   rosdep install --from-paths src --ignore-src -r -y


Model နှင့် workspace
~~~~~~~~~~~~~~~~~~~

``bringup/config/open_duck_mini_controllers.yaml`` ရှိ ``model_path`` မှ ONNX model ကို အသုံးပြုမည် (မူလ: ``onnx_model/open_duck_mini_policy.onnx``)။ ရွေးချယ်မှုများစွာရှိသည်-

* ``onnx_model/open_duck_mini_policy.onnx``: bundled model ကို MuJoCo-to-MuJoCo+ros2_control transfer အတွက် `Open_Duck_Playground <https://github.com/apirrone/Open_Duck_Playground>`_ ဖြင့် သင်ကြားထားသည်။ Python reference (MuJoCo တွင် တိုက်ရိုက် ONNX inference) ဖြင့် validated လုပ်ထားသော model က ရှေ့သို့ အောင်မြင်စွာ လျှောက်သွားသည်။
* Custom policy။ ONNX model ကို ``onnx_model/`` တွင် ထည့်ပြီးမှ ROS 2 workspace ကို build လုပ်ကာ source လုပ်ပြီးမှ လုပ်ဆောင်ပါ။

   * `Open_Duck_Mini <https://github.com/apirrone/Open_Duck_Mini>`_ မှ baseline model ကို အသုံးပြုနိုင်သည် (ဥပမာ ``BEST_WALK_ONNX_2.onnx``)။
   * ကိုယ်ပိုင်တစ်ခု ဖန်တီးလိုပါက `Open_Duck_Playground <https://github.com/apirrone/Open_Duck_Playground>`_ ကို clone လုပ်ပြီး ``uv run playground/open_duck_mini_v2/runner.py`` ကို လုပ်ဆောင်ပါ။ ``playground/common/runner.py`` ရှိ ``policy_params_fn`` က checkpoint တစ်ခုစီတွင် ONNX ထုတ်ပေးသည်။

တည်ဆောက်ခြင်း
-------------

1. အထက်တွင် ဖော်ပြထားသော dependencies များကို ထည့်သွင်းပြီး ROS 2 underlay နှင့် workspace ကို source လုပ်ပါ။

2. example_18 ကို build လုပ်ပါ-

.. code-block:: bash

   cd ~/ros2_ws
   colcon build --symlink-install --packages-select ros2_control_demo_description ros2_control_demo_example_18
   source install/setup.bash

3. (ချန်လှပ်နိုင်) RViz တွင် URDF ကို အတည်ပြုပါ-

.. code-block:: bash

   ros2 launch ros2_control_demo_example_18 view_robot.launch.py gui:=true

လုပ်ဆောင်ခြင်း
--------------

.. code-block:: bash

   ros2 launch ros2_control_demo_example_18 example_18_mujoco.launch.py

အခြား terminal တစ်ခုတွင် (workspace ကို ဦးစွာ source လုပ်ပါ)-

.. code-block:: bash

   ros2 control list_controllers
   python3 $(ros2 pkg prefix ros2_control_demo_example_18)/share/ros2_control_demo_example_18/launch/test_motions.py

စမ်းသပ် script က ``VelocityCommandWithHead`` message များ (``base_velocity`` + ``neck_pitch``၊ ``head_pitch``၊ ``head_yaw``၊ ``head_roll``) ကို 50 Hz ဖြင့် ``/onnx_policy_controller/cmd_velocity_with_head`` သို့ ထုတ်ပြန်သည်။ ဘဲသည် ရှေ့သို့ လျှောက်သွားသည်ကို မြင်ရမည်။

အချိန်သတ်မှတ်ချက်: ``scene.xml`` တွင် 0.002s sim timestep၊ 50 Hz controller။ control update တစ်ခုစီသည် simulation step 10 ခုကို ကျော်ပြီး ရည်ညွှန်းသင်ကြားမှု setup နှင့် ကိုက်ညီသည်။

Design အနှစ်ချုပ်
---------------

အဆင့်မြင့်ပုံစံအရ ဤ demo တွင် အောက်ပါ control structure ကို အသုံးပြုသည်-

* Control လုပ်ငန်းစဉ်: (1) Observation formatter — sensor data (IMU၊ joint state၊ velocity command၊ foot contact) ကို model observation vector သို့ ပြောင်းခြင်း၊ (2) ONNX inference — policy က raw action ထုတ်ခြင်း၊ (3) Action formatter — scale လုပ်၊ joint limit အတွင်း clamp လုပ်၊ rate limit လုပ်ပြီး hardware သို့ ရေးခြင်း။

* ဒေတာစီးဆင်းပုံ: MuJoCo → hardware interface (joint state၊ IMU၊ contact sensor) → state_interfaces_broadcaster → ``/state_interfaces_broadcaster/values`` → OnnxPolicyController (subscribe လုပ်၍ ONNX လုပ်ဆောင်) → command interface → hardware → MuJoCo။ အသုံးပြုသူ command: ``/onnx_policy_controller/cmd_velocity_with_head`` (VelocityCommandWithHead: ``base_velocity`` + head joint position)။

* ဟာ့ဒ်ဝဲ: ``DuckMiniMujocoSystemInterface`` က ``mjData->contact[]`` မှတဆင့် ခြေထောက်ထိတွေ့မှုကို ရှာဖွေသည်။ ``mujoco_type="contact"`` ပါသော sensor များက ``contact_raw`` ကို ဖော်ထုတ်သည်။ MuJoCo model က BAM-tuned actuator parameter နှင့် built-in position actuator များကို အသုံးပြုသည်။

* Observation vector (သင်ကြားမှုနှင့်ကိုက်ညီ): gyro၊ accelerometer၊ velocity command (7D)، joint position/velocity၊ နောက်ဆုံး action သုံးခု၊ motor target၊ ခြေထောက် contact (၂)၊ imitation phase (cos/sin)။ စုစုပေါင်းအရွယ် 17 + 6*N (N=14)။ Imitation phase က သင်ကြားမှုနှင့် ကိုက်ညီရမည် (ဥပမာ period 27 step)။

ONNX ပေါင်းစည်းမှု
----------------

``OnnxPolicyController`` က observation vector ကို joint command သို့ ပြောင်းရန် ONNX Runtime (``onnxruntime_vendor`` package မှတဆင့်) ကို အသုံးပြုသည်။ Observation (float) ကို ``Ort::Value`` tensor သို့ ထည့်ပြီး ONNX session သို့ ပေးပို့ကာ output tensor ရယူသည်။ Model က relative joint position ကို float အဖြစ် ထုတ်သည်။ ၎င်းတို့ကို double သို့ ပြောင်းပြီး ActionProcessor က ``action_scale`` (မူလ 0.25) ဖြင့် scale လုပ်၊ မူလ joint position ထပ်ပေါင်းပြီး ရလာသော absolute position ကို hardware သို့ ပို့သည်။ မူလ position ကို ပထမဆုံး sensor read မှ သို့မဟုတ် controller configuration ရှိ ``default_joint_positions`` မှ ရယူသည်။

လက်ရှိကန့်သတ်ချက်များ
-------------------
အခါအားလျော်စွာ စက်ရုပ် ပြိုကျနိုင်သည်။ နောက်ထပ် model fine-tuning သို့မဟုတ် domain randomization ဖြင့် ခိုင်မာမှုကို မြှင့်နိုင်သည်။
