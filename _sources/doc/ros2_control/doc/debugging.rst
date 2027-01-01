:github_url: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/doc/debugging.rst

Debugging
^^^^^^^^^

Controller နှင့် hardware component အားလုံးသည် ``controller_manager`` ထဲသို့ load လုပ်ထားသော plugin များဖြစ်သည်။ ထို့ကြောင့် debugger ကို ``controller_manager`` တွင် attach လုပ်ရမည်။ Robot သို့မဟုတ် machine တွင် ``controller_manager`` instance များစွာ လည်ပတ်နေပါက debug လိုသော hardware component သို့မဟုတ် controller နှင့် ဆက်စပ်သော ``controller_manager`` တွင် debugger ကို attach လုပ်ရမည်။

လုပ်ဆောင်ပုံ
******************

* စနစ်တွင် ``xterm``, ``gdb`` နှင့် ``gdbserver`` ကို install လုပ်ပါ

  .. code-block:: bash

    sudo apt install xterm gdb gdbserver

* "debug" သို့မဟုတ် "release with debug information" build ဖြင့် လည်ပတ်ကြောင်း သေချာပါစေ။
  ဒါကို ``colcon build`` သို့ ``--cmake-args -DCMAKE_BUILD_TYPE=RelWithDebInfo`` ပေးခြင်းဖြင့် လုပ်နိုင်သည်။
  Release build များတွင် compiler က ဆိုင်ရာ line ကို optimize လုပ်ထားသောကြောင့် breakpoint အချို့သည် မျှော်မှန်းထားသလို မလုပ်မည်ကို သတိပြုပါ။ ထိုအခါ full Debug build (``--cmake-args -DCMAKE_BUILD_TYPE=Debug``) ကို အကြံပြုသည်။

* Debugger attach လုပ်ထားသော controller manager ကို လည်ပတ်ရန် launch file ကို ပြင်ဆင်ပါ။

  * Version A: gdb CLI ဖြင့် တိုက်ရိုက်လည်ပတ်ခြင်း:

    Launch file ထဲရှိ ``controller_manager`` node entry တွင် ``prefix=['xterm -e gdb -ex run --args']`` ကို ထည့်ပါ။
    ``ros2launch`` အလုပ်လုပ်ပုံကြောင့် သတ်မှတ် node ကို သီးခြား terminal instance တွင် လည်ပတ်ရမည်။

  * Version B: gdbserver ဖြင့် လည်ပတ်ခြင်း:

    Launch file ထဲရှိ ``controller_manager`` node entry တွင် ``prefix=['gdbserver localhost:3000']`` ကို ထည့်ပါ။
    ထို့နောက် gdb CLI instance သို့မဟုတ် သင့်စိတ်ကြိုက် IDE တစ်ခုကို ထို ``gdbserver`` instance တွင် attach လုပ်နိုင်သည်။
    Path များကို မှန်ကန်စွာ resolve လုပ်နိုင်ရန် workspace ကို source လုပ်ထားသော terminal မှ debugger ကို စတင်ပါ။

  Launch file entry ဥပမာ:

  .. code-block:: python

    # Obtain the controller config file for the ros2 control node
    controller_config_file = get_package_file("<package name>", "config/controllers.yaml")

    controller_manager = Node(
        package="controller_manager",
        executable="ros2_control_node",
        parameters=[controller_config_file],
        output="both",
        emulate_tty=True,
        remappings=[
            ("~/robot_description", "/robot_description")
        ],
        prefix=['xterm -e gdb -ex run --args']  # or prefix=['gdbserver localhost:3000']
    )

    ld.add_action(controller_manager)

Exception ကို ဖမ်းခြင်း
************************

* Controller manager သည် system တစ်ခုလုံး crash မဖြစ်စေရန် controller/hardware component များမှ ပစ်ချသည့် exception အများစုကို default အားဖြင့် ဖမ်းသည်။ သို့သော် exception အမျိုးအစားနှင့် message ကို console တွင် print လုပ်သည်။
  Debugger က exception ကို မဖမ်းနိုင်ခြင်းနှင့် exception message က root cause ကို မသိနိုင်လောက်အောင် မရှင်းလင်းခြင်းကြောင့် debugging လုပ်ရန် ခက်ခဲစေနိုင်သည်။
  Controller manager node တွင် ``handle_exceptions`` parameter ကို ``false`` သတ်မှတ်ခြင်းဖြင့် ဤအပြုအမူကို ပိတ်နိုင်သည်။ ထိုသို့ပြုလုပ်ပါက exception များသည် controller manager သို့ propagate ဖြစ်ပြီး debugger က ဖမ်းနိုင်သည် (သို့မဟုတ်) normal execution အတွင်း stacktrace print လုပ်၍ crash ဖြစ်နိုင်သည်။

  Controller manager config file ဥပမာ:

  .. code-block:: yaml

    controller_manager:
      ros__parameters:
        update_rate: 1000
        handle_exceptions: false

နောက်ထပ် မှတ်ချက်များ
*****************

* Plugin Debugging

  Plugin ကို load လုပ်ပြီးမှသာ breakpoint ထည့်နိုင်သည်။ ros2_control context အရ controller / hardware component ကို load လုပ်ပြီးနောက်တွင် ဖြစ်သည်။

* Debug build များ

  It's often practical to include debug information only for the specific package you want to debug.
  ``colcon build --packages-select [package_name] --cmake-args -DCMAKE_BUILD_TYPE=RelWithDebInfo`` or ``colcon build --packages-select [package_name] --cmake-args -DCMAKE_BUILD_TYPE=Debug``

* Realtime

  .. warning::

    Controller の ``update/on_activate/on_deactivate`` method နှင့် hardware component の ``read/write/on_activate/perform_command_mode_switch`` method များအားလုံးသည် realtime update loop context တွင် လည်ပတ်သည်။ ထိုနေရာတွင် breakpoint ထည့်ခြင်းကြောင့် အဆိုးဆုံးအခြေအနေနှင့် hardware ကိုပင် ပျက်စီးစေနိုင်သည်။

  အတွေ့အကြုံအရ real-time context အတွက် အဓိပ္ပါယ်ရှိသော log များကို (သတိဖြင့်) အသုံးပြုခြင်း သို့မဟုတ် နောက်ထပ် debug state interface များ (controller ဖြစ်ပါက publisher များ) ထည့်ခြင်းက ပိုကောင်းနိုင်သည်။

သို့သော် full backtrace ကို ရရှိနိုင်သောကြောင့် controller_manager နှင့် plugin ကို gdb ဖြင့် လည်ပတ်ခြင်းသည် segfault ကဲ့သို့ error များကို debugging လုပ်ရာတွင် အလွန်အသုံးဝင်သေးသည်။

ရည်ညွှန်းချက်များ
***********

* `ROS 2 and GDB <https://juraph.com/miscellaneous/ros2_and_gdb/>`_
* `Using GDB to debug a plugin <https://stackoverflow.com/questions/10919832/how-to-use-gdb-to-debug-a-plugin>`_
* `GDB CLI Tutorial <https://sourceware.org/gdb/onlinedocs/refcard.pdf>`_
