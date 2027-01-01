:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/forward_command_controller/doc/userdoc.rst

.. _forward_command_controller_userdoc:

forward_command_controller
==========================

command မျိုးစုံကို forward လုပ်သော controllers များစုစည်းမှု။

forward_command_controller and multi_interface_forward_command_controller
#########################################################################
controller နှစ်မျိုးစလုံးသည် ``std_msgs::msg::Float64MultiArray`` ကို interfaces စုတစ်စုသို့ forward လုပ်သည်။ parameterize နည်းမှာ အောက်ပါအတိုင်း ဖြစ်သည်- ``forward_command_controller/ForwardCommandController`` က joint တစ်ခုစီအတွက် interface type တစ်မျိုးသာ claim လုပ်သော်လည်း (``joint[i] + "/" + interface_name``)၊ ``forward_command_controller/MultiInterfaceForwardCommandController`` က ``interface_names`` parameter 内 သတ်မှတ်ထားသော interfaces အားလုံး၏ ပေါင်းစပ်ကို claim လုပ်သည် (``joint[i] + "/" + interface_names[j]``)။

Hardware interface type
-----------------------

ဤ controller ကို joints အထိသာမက မည်သည့် command interface အမျိုးအစားအတွက်မဆို အသုံးပြုနိုင်သည်။


ROS 2 interface of the controller
---------------------------------

Topics
^^^^^^^

~/commands (input topic) [std_msgs::msg::Float64MultiArray]
  ပစ်မှတ် joint commands

Parameters
^^^^^^^^^^^^^^

ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။

   .. tabs::

      .. group-tab:: forward_command_controller

        .. generate_parameter_library_details:: ../src/forward_command_controller_parameters.yaml

      .. group-tab:: multi_interface_forward_command_controller

        .. generate_parameter_library_details:: ../src/multi_interface_forward_command_controller_parameters.yaml
