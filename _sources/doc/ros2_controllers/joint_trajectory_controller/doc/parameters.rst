:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/joint_trajectory_controller/doc/parameters.rst

.. _parameters:

Parameters အကြောင်း အသေးစိတ်
^^^^^^^^^^^^^^^^^^^^^^^^

ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။ ``src`` ဖိုင်တွဲရှိ parameter `definition file <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/joint_trajectory_controller/src/joint_trajectory_controller_parameters.yaml>`_ တွင် controller အသုံးပြုသော parameters အားလုံး၏ ဖော်ပြချက်များ ပါဝင်သည်။


Parameters စာရင်း
=========================

.. generate_parameter_library_details::
  ../src/joint_trajectory_controller_parameters.yaml
  parameters_context.yaml

နမူနာ parameter file
=========================

.. generate_parameter_library_default::
  ../src/joint_trajectory_controller_parameters.yaml
