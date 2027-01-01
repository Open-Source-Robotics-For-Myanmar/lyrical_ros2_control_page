:github_url: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/controller_manager/doc/running_controllers_asynchronously.rst

.. _running_controllers_asynchronously:

Controller များကို Asynchronous အနေဖြင့် လည်ပတ်ခြင်း
====================================================

``ros2_control`` framework က controller များကို asynchronous အနေဖြင့် လည်ပတ်စေနိုင်သည်။
Controller တစ်ခု၏ ``update()`` method တွင် blocking call များ ပါဝင်သောအခါ သို့မဟုတ် controller manager၏ control loop period ကို ထိခိုက်စေမည့် အလုပ်လုပ်ချိန် ပိုကြာသောအခါ ဤနည်းလမ်းကို အသုံးပြုသည်။ ဤသို့မလုပ်ပါက control loop၏ လုပ်ဆောင်မှုကာလမတည်မငြိမ်ဖြစ်ပြီး overruns ဖြစ်နိုင်သည်။

ဥပမာအားဖြင့် controller manager၏ ``update_rate`` ကို 100Hz သတ်မှတ်ထားပါက controller အားလုံး၏ ``update()`` call များနှင့် hardware component များ၏ ``read()`` နှင့် ``write()`` call များ၏ အလုပ်လုပ်ချိန်ပေါင်းသည် 10ms အောက်တွင် ရှိရမည်။ Controller တစ်ခု၏ အလုပ်လုပ်ချိန် 15ms လိုအပ်ပါက စနစ်၏ update rate တစ်ခုလုံးကို မထိခိုက်စေဘဲ synchronous အနေဖြင့် လည်ပတ်မရနိုင်ပါ။
ထိုကဲ့သို့သော controller ကို asynchronous အနေဖြင့် လည်ပတ်စေခြင်းဖြင့် dedicated thread တစ်ခုပေါ်တွင် main control loop ကို မပိတ်ဆို့စေဘဲ လည်ပတ်နိုင်သည်။

.. note::
  Async update ပံ့ပိုးမှုသည် controller implementation တစ်ခုချင်းစီတွင် မျက်နှာစာမလိုအပ်ပါ။
  ရှိပြီးသား controller များကို ``is_async`` parameter ကို ``true`` သတ်မှတ်ခြင်းဖြင့်သာ asynchronous အနေဖြင့် လည်ပတ်စေနိုင်သည်။

Parameters (ကန့်သတ်ချက်များ)
--------------------------

အောက်ပါ parameter များကို controller တစ်ခုစီအတွက် ``controller_interface`` က declare လုပ်ထားပြီး controller configuration တွင် asynchronous အနေဖြင့် လည်ပတ်စေရန် သတ်မှတ်နိုင်သည်။

.. generate_parameter_library_details::
  ../../controller_interface/src/controller_interface_parameters.yaml

အခြား thread parameter များကို ``async_parameters`` namespace အောက်တွင် သတ်မှတ်နိုင်သည်။

* ``thread_priority``: (ရွေးချယ်နိုင်) Controller၏ ``update()`` ကို လည်ပတ်စေသည့် thread၏ priority ဖြစ်သည်။ ၎င်းသည် 0 မှ 99 ကြား integer value ဖြစ်သည်။ သတ်မှတ်မထားပါက controller manager threadနှင့် တူညီသော priority ကို inherit လုပ်သည်။
* ``cpu_affinity``: (ရွေးချယ်နိုင်) Async thread ကို pin လုပ်မည့် CPU core ID စာရင်းဖြစ်သည်။
  Default အနေနှင့် empty list ဖြစ်ပြီး thread ကို မည်သည့် CPU core တွင်မဆို လည်ပတ်စေနိုင်သည်။

.. note::
  Thread priority ကို controller asynchronous အနေဖြင့် လည်ပတ်သောအခါသာ အသုံးပြုသည်။
  Asynchronous controller thread များသည် FIFO scheduling policy ကို အသုံးပြုသည်။

နမူနာများ
---------

အောက်ပါနမူနာသည် ROS 2 YAML parameter ဖိုင်တွင် asynchronous controller ကို မည်သို့ configure လုပ်ရမည်ကို ပြသသည်။ Controller manager ကို 100Hz တွင် လည်ပတ်စေပြီး async controller ကို 20Hz တွင် လည်ပတ်စေရန် configure လုပ်ထားသည်။

.. code-block:: yaml

    controller_manager:
      ros__parameters:
        update_rate: 100  # Hz

    example_async_controller:
      ros__parameters:
        type: example_controller/ExampleController
        is_async: true
        update_rate: 20  # Hz

ဤ configuration အရ controller manager 100Hz တွင် လည်ပတ်နေစဉ် controller ကို 20Hz တွင် trigger လုပ်မည်။

နောက်ထပ် thread parameter များကို ``async_parameters`` namespace ဖြင့် configure လုပ်နိုင်သည်။

.. code-block:: yaml

    example_async_controller:
      ros__parameters:
        type: example_controller/ExampleController
        is_async: true
        update_rate: 20  # Hz
        async_parameters:
          thread_priority: 50
          cpu_affinity: [2, 4]

Parameter အားလုံး၏ ဖော်ပြချက်ကို ``ros2_controllers`` documentation တွင် `Common Controller Parameters
<https://control.ros.org/master/doc/ros2_controllers/doc/controllers_index.html#common-controller-parameters>`_
အပိုင်းတွင် ကြည့်နိုင်သည်။

Scheduling အပြုအမူ
--------------------

ဒီဇိုင်းအမြင်အရ controller managerသည် control loop အတွင်း asynchronous controller များ၏ update ကို trigger လုပ်သော scheduler အဖြစ် လုပ်ဆောင်သည်။

``ControllerInterfaceBase``သည် controller၏ လက်တွေ့ ``update()`` callback ကို စီမံခန့်ခွဲရန် ``AsyncFunctionHandler``ကို ခေါ်သည်။ ``AsyncFunctionHandler``သည် `realtime_tools
<https://control.ros.org/rolling/doc/realtime_tools/doc/index.html>`__ package၏ အစိတ်အပိုင်းဖြစ်သည်။ Resource managerက asynchronous hardware component များ၏ ``read()`` နှင့် ``write()`` operation ကို ပံ့ပိုးရာတွင် အသုံးပြုသော နည်းလမ်းတစ်ခုတည်းဖြစ်သည် (ကြည့်ရန်: :ref:`asynchronous_components`)။ Controller ကို asynchronous အနေဖြင့် configure လုပ်ပါက controller interfaceသည် configuration phase အတွင်း async handler ကိုဖန်တီးပြီး controller၏ ``update()`` method ကိုချိတ်သည်။ Async handler threadကို controller managerနှင့် တူညီသော thread priority ဖြင့် သို့မဟုတ် ``async_parameters.thread_priority`` parameter မှသတ်မှတ်ထားသော priority ဖြင့် ဖန်တီးသည်။

Controller managerမှ trigger လုပ်သည့်အခါ async handlerသည် ယခင် trigger ပြီးစီးပြီလား စစ်ဆေးပြီးနောက် ``update()`` method ကိုခေါ်သည်။ နောက် trigger ရောက်လာချိန်တွင် ယခင် ``update()`` ရှိနေသေးပါက ယခင်ရလဒ်ကို ပြန်လည်အသုံးပြုပြီး controller managerသည် warning ထုတ်သည်။

.. code-block:: console

   [ros2_control_node-1] [WARN] [1741626670.311533972] [example_async_controller]: The controller missed xx update cycles out of yy total triggers.

ဤ warning မကြာခဏပေါ်လာပါက computation လုပ်ဆောင်ချိန်သည် configure လုပ်ထားသော period ထက် ကြာနေလိမ့်မည်။ ထို့ကြောင့် controller၏ ``update_rate`` ကိုလျှော့ထားသင့်သည်။

Async controller၏ ``update()`` methodတွင် unhandled exception ဖြစ်ပေါ်ပါက controller managerသည် synchronous controller နည်းတူ controller ကို deactivate လုပ်၍ အဖြေပြန်မည်။ အောက်ပါပုံစံနှင့်တူသော error message ထုတ်ပေးမည်။

.. code-block:: console

  [ros2_control_node-1] [ERROR] [1741629098.352771957] [AsyncFunctionHandler]: AsyncFunctionHandler: Exception caught in the async callback thread!
  ...
  [ros2_control_node-1] [ERROR] [1741629098.352874151] [controller_manager]: Caught exception of type : St13runtime_error while updating controller
  [ros2_control_node-1] [ERROR] [1741629098.352940701] [controller_manager]: Deactivating controllers : [example_async_controller] as their update resulted in an error!


ဆက်လက်ကြည့်ရှုရန်
-----------------

* :ref:`asynchronous_components` — Hardware component များကို asynchronous အနေဖြင့် လည်ပတ်ခြင်း
* :ref:`different_update_rates_userdoc` — Hardware component များကို မတူညီသော update rate များဖြင့် လည်ပတ်ခြင်း
