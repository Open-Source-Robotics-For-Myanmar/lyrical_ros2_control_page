:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/gpio_controllers/doc/userdoc.rst

.. _gpio_controllers_userdoc:

gpio_controllers
=====================

ဤသည်မှာ URDF 内 ``<gpio>`` tag ပါသော GPIO အမျိုးအစား hardware interfaces အတွက် controllers စုစည်းမှုဖြစ်သည်။

gpio_command_controller
-----------------------------
gpio_command_controller က အသုံးပြုသူအား ပေးထားသော GPIO interfaces の command interfaces များကို ထုတ်ဖော်ခွင့်ပေးပြီး configured command interfaces の state interfaces များကို publish လုပ်သည်။

Description of controller's interfaces
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
- ``/<controller_name>/gpio_states`` [``control_msgs/msg/DynamicInterfaceGroupValues``]: ပေးထားသော GPIO interfaces の state interfaces အားလုံးကို publish လုပ်သည်။
- ``/<controller_name>/commands`` [``control_msgs/msg/DynamicInterfaceGroupValues``]: configured command interfaces အတွက် subscriber။


Parameters
^^^^^^^^^^^^^^^^^^^^^^^^

ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။ ``src`` ဖိုင်တွဲရှိ parameter `definition file <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/gpio_controllers/src/gpio_command_controller_parameters.yaml>`_ တွင် controller အသုံးပြုသော parameters အားလုံး၏ ဖော်ပြချက်များ ပါဝင်သည်။

.. generate_parameter_library_details::
  ../src/gpio_command_controller_parameters.yaml

controller သည် အနည်းဆုံး GPIO interface တစ်ခုနှင့် ဆက်စပ်သော command interface names သို့မဟုတ် state interface များကို မျှော်မှန်းသည်။ Command နှင့် State interfaces များသည် မဖြစ်မနေမဟုတ်ပါ။ Command Interface မပါပါက controller သည် broadcaster အဖြစ် လုပ်ဆောင်ပြီး configured GPIO state interfaces များကို set ထားပါက publish လုပ်သည်၊ မဟုတ်ပါက URDF 内ရှိ interface ကို publish လုပ်သည်။

.. note::

  param file 内 state interface မပေးထားပါက controller သည် configured gpio interfaces အတွက် URDF 内ရှိ ros2_control config の state_interfaces ကို အသုံးပြုရန် ကြိုးစားမည်။
  သို့သော် URDF setup ရရှိမှုအပေါ် မူတည်၍ command interfaces များကို configure မလုပ်ပါ။

.. code-block:: yaml

    gpio_command_controller:
      ros__parameters:
        type: gpio_controllers/GpioCommandController
        gpios:
          - Gpio1
          - Gpio2
        command_interfaces:
          Gpio1:
            - interfaces:
              - dig.1
              - dig.2
              - dig.3
          Gpio2:
            - interfaces:
              - ana.1
              - ana.2
        state_interfaces:
          Gpio2:
            - interfaces:
              - ana.1
              - ana.2

အထက်ပါ controller configuration ဖြင့် controller သည် gpios の interfaces အားလုံး၏ commands ကို လက်ခံပြီး Gpio2 の state ကိုသာ publish လုပ်မည်။
