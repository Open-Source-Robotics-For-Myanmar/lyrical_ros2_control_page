:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/motion_primitives_controllers/doc/userdoc.rst

.. _motion_primitives_controllers_userdoc:

motion_primitive_controllers
==========================================

LINEAR_JOINT (PTP/MOVEJ), LINEAR_CARTESIAN (LIN/MOVEL) နှင့် CIRCULAR_CARTESIAN (CIRC/MOVEC) ကဲ့သို့ motion primitives များဖြင့် robots ကို ထိန်းချုပ်ရန် package။

.. warning::
   motion primitive မှ သတ်မှတ်သော motion ကို စီစဉ်ထားသည့်အတိုင်း အတိအကျ လုပ်ဆောင်မည်ဟု အာမမခံပါ။ အထူးသဖြင့် LIN primitives ကဲ့သို့ Cartesian space 内 motions များတွင် inverse kinematics သည် တစ်မျိုးတည်း မဖြစ်တတ်သောကြောင့် robot က ထိုနည်းအတိုင်း အတိအကျ လုပ်ဆောင်မည်ဟု မသေချာပါ။

.. include:: README.md
   :parser: myst_parser.sphinx_

Parameters
----------

ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။ ``src`` ဖိုင်တွဲရှိ parameter `definition file <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/motion_primitives_controllers/src/motion_primitives_forward_controller_parameter.yaml>`__ တွင် ဤ controller အသုံးပြုသော parameters အားလုံး၏ ဖော်ပြချက်များ ပါဝင်သည်။

.. generate_parameter_library_details:: ../src/motion_primitives_forward_controller_parameter.yaml

ဤ controller အတွက် နမူနာ parameter file ကို `test directory <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/motion_primitives_controllers/test/motion_primitives_forward_controller_params.yaml>`__ တွင် ရှာတွေ့နိုင်သည်-

.. literalinclude:: ../test/motion_primitives_forward_controller_params.yaml
   :language: yaml
