:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/doc/writing_new_controller.rst

.. _writing_new_controllers:

Controller အသစ်ရေးသားခြင်း
========================

ဤ framework 内 controllers များသည် controller manager က `pluginlib <https://docs.ros.org/en/{DISTRO}/Tutorials/Beginner-Client-Libraries/Pluginlib.html>`_ interface ဖြင့် dynamically load လုပ်သော libraries ဖြစ်သည်။
အောက်ပါအရာသည် controller အသစ်အတွက် source files, basic tests နှင့် compile rules ဖန်တီးရန် အဆင့်ဆင့်လမ်းညွှန်ဖြစ်သည်။

1. **Package ပြင်ဆင်ခြင်း**

   Controller အတွက် package မရှိပါက ဦးစွာဖန်တီးပါ။
   Package の build type မှာ ``ament_cmake`` ဖြစ်ရမည်။
   ပုံမှန်အားဖြင့် ``ros2 pkg create <controller_name_package> --build-type ament_cmake`` အသုံးပြုနိုင်သည်။
   command အသေးစိတ်အတွက် ``--help`` flag အသုံးပြုပါ။
   အောက်ပါအဆင့်များအတွက် library source files နှင့် compile rules ဖန်တီးရာတွင် ကူညီသော ရွေးချယ်မှုလည်း ရှိသည်။

2. **Source files ပြင်ဆင်ခြင်း**

   Package ဖန်တီးပြီးနောက် ``CMakeLists.txt`` နှင့် ``package.xml`` အနည်းဆုံးရှိရမည်။
   မရှိပါက ``include/<PACKAGE_NAME>/`` နှင့် ``src`` folders ဖန်တီးပါ။
   ``include/<PACKAGE_NAME>/`` 内 ``<controller_name>.hpp`` ထည့်ပြီး ``src`` folder 内 ``<controller_name>.cpp`` ထည့်ပါ။

3. **Header file (.hpp) 内 declarations ထည့်ခြင်း**

   1. Header guards အသုံးပြုပါ။ ROS 2 ပုံစံသည် ``#ifndef`` နှင့် ``#define`` preprocessor directives ဖြစ်သည်။
   2. ``"controller_interface/controller_interface.hpp"`` ကို include လုပ်ပါ။
   3. controller အတွက် unique namespace သတ်မှတ်ပါ။ ပုံမှန်အားဖြင့် ``snake_case`` package name ဖြစ်သည်။
   4. ``ControllerInterface`` ကို extends လုပ်သော controller class သတ်မှတ်ပါ။ Code အောက်ပါပုံစံနှင့် တူမည်-

      .. code:: c++

         #ifndef <CONTROLLER_NAME>_HPP_
         #define <CONTROLLER_NAME>_HPP_

         #include "controller_interface/controller_interface.hpp"

         namespace <controller_name>
         {

         class ControllerName : public controller_interface::ControllerInterface
         {
           // ...
         };

         }  // namespace <controller_name>

         #endif  // <CONTROLLER_NAME>_HPP_

   5. parameter မပါသော constructor နှင့် ``ControllerInterface`` の methods အောက်ပါ public methods များကို override လုပ်ပါ- ``on_init``၊ ``command_interface_configuration``၊ ``state_interface_configuration``၊ ``on_configure``၊ ``on_activate``၊ ``on_deactivate``၊ ``update``။
      တိကျသော definitions အတွက် ``controller_interface/controller_interface.hpp`` သို့မဟုတ် `ros2_controllers <https://github.com/ros-controls/ros2_controllers>`_ 内 controller တစ်ခုကို ကြည့်ပါ။

   6. (ရွေးချယ်) LifecycleNode の NodeOptions ကို default method ``define_custom_node_options`` override ဖြင့် ပြင်နိုင်သည်။

   7. (ရွေးချယ်) controllers များသည် joint names နှင့် interface names စာရင်းများကို parameters အဖြစ် လက်ခံတတ်သည်။
      ထိုကိစ္စတွင် values များသိမ်းရန် protected string vectors နှစ်ခု ထည့်နိုင်သည်။

4. **Source file (.cpp) 内 definitions ထည့်ခြင်း**

   1. Controller の header file ကို include လုပ်ပြီး နောက်ထပ် development ပိုလွယ်အောင် namespace definition ထည့်ပါ။

   2. (ရွေးချယ်) လိုအပ်ပါက constructor implement လုပ်ပါ။ ထိုတွင် member variables initialize လုပ်နိုင်သည်။
      ``on_init`` method 内တွင်လည်း လုပ်နိုင်သည်။

   3. ``on_init`` method ကို implement လုပ်ပါ။ ပထမစာကြောင်းတွင် ပုံမှန်အားဖြင့် parent ``on_init`` ကို ခေါ်သည်။
      variables initialize၊ memory reserve၊ အရေးကြီးဆုံး controller အသုံးပြုမည့် node parameters declare လုပ်ရန် အကောင်းဆုံးနေရာဖြစ်သည်။ အဆင်ပြေပါက ``controller_interface::CallbackReturn::SUCCESS``၊ မအောင်ပါက ``controller_interface::CallbackReturn::ERROR`` ပြန်ပေးပါ။

   4. ``on_configure`` method ရေးပါ။ ပုံမှန်အားဖြင့် parameters ကို ဒီတွင်ဖတ်ပြီး controller စတင်နိုင်ရန် အားလုံး ပြင်ဆင်သည်။

   5. လိုအပ်သော interfaces များ သတ်မှတ်သော ``command_interface_configuration`` နှင့် ``state_interface_configuration`` implement လုပ်ပါ။
      ``controller_interface/controller_interface.hpp"`` 内သတ်ထားသည့် interface configuration ရွေးချယ်မှု သုံးမျိုးရှိသည်- ``ALL``၊ ``INDIVIDUAL`` နှင့် ``NONE``။
      ``ALL`` က ရရှိနိုင် interfaces အားလုံး access တောင်းပြီး ``NONE`` က ဘာမှမတောင်းပါ။ ``INDIVIDUAL`` က လိုအပ် interface names の အသေးစိတ်စာရင်းလိုပြီး ၎င်းတို့ကို ပုံမှန်အားဖြင့် parameters မှပေးသည်။
      Interface full names の ပုံစံမှာ ``<joint_name>/<interface_type>`` ဖြစ်သည်။

   6. Interfaces များကို စစ်/ sorting လုပ်ပြီး members の initial values သတ်မှတ်သော ``on_activate`` method implement လုပ်ပါ။
      ဤ method は real-time loop の အစိတ်အပိုင်းဖြစ်သောကြောင့် memory reserve မလုပ်နှင့် အတိုဆုံးထားပါ။

   7. ``on_activate`` の တစ်ဆင့်ပြန်လုပ်သော ``on_deactivate`` method ကို implement လုပ်ပါ။
      များစွာသောကိစ္စတွင် ဤ method ကို အလွတ်ထားနိုင်သည်။
      ဤ method ကိုလည်း real-time-safe ဖြစ်အောင် ပြုလုပ်ပါ။

   8. အဓိက entry point အဖြစ် ``update`` method ကို implement လုပ်ပါ။ `real-time <https://en.wikipedia.org/wiki/Real-time_computing>`_ ကန့်သတ်ချက်များကို စဉ်းစားရမည်။
      ဤ method ကို call သည့်အခါ state interfaces 内 hardware の နောက်ဆုံး values ရှိပြီး hardware အတွက် command အသစ်များကို command interfaces 内ရေးရမည်။

   9. IMPORTANT: Namespace ပိတ်ပြီးနောက် file の အဆုံးတွင် ``PLUGINLIB_EXPORT_CLASS`` macro ထည့်ပါ။
      ၎င်းအတွက် ``"pluginlib/class_list_macros.hpp"`` header include လုပ်ရမည်။
      ပထမ parameter အဖြစ် exact controller class (ဥပမာ ``<controller_name_namespace>::<ControllerName>``)၊ ဒုတိယအဖြစ် base class (``controller_interface::ControllerInterface``) ပေးပါ။

5. **pluginlib အတွက် export definition ရေးခြင်း**

   1. Package 内 ``<controller_name>.xml`` ဖန်တီးပြီး pluginlib မျက်နှာပြုနိုင်သော library နှင့် controller class の definition ထည့်ပါ။
      အလွယ်ကူဆုံးနည်းမှာ `ros2_controllers <https://github.com/ros-controls/ros2_controllers>`_ package 内အခြား controllers များကို ကြည့်ခြင်းဖြစ်သည်။

   2. ပုံမှန်အားဖြင့် plugin name ကို package (namespace) နှင့် class name ဖြင့် သတ်မှတ်သည်၊ ဥပမာ-
      ``<controller_name_package>/<ControllerName>``.
      controller manager ရှာသည့်အခါ ဤ name は controller type ကို သတ်မှတ်သည်။
      ကျန် parameter နှစ်ခုသည် ``<controller_name>.cpp`` の အောက်ဆုံး macro definition နှင့် တူညီရမည်။

6. **Controller ရှာတွေ့/ load လုပ်နိုင်ခြင်းစစ်ရန် ရိုးရှင်းသော test ရေးခြင်း**

   1. မရှိသေးပါက package 内 ``test`` folder ဖန်တီးပြီး ``test_load_<controller_name>.cpp`` ဖိုင်ထည့်ပါ။

   2. `ros2_controllers <https://github.com/ros-controls/ros2_controllers>`_ package 内 controller တစ်ခု၏ file content ကို ကူးနိုင်သည်။

   3. ကူးထားသော test name ကိုပြောင်းပြီး controller type သတ်ထားသော နောက်ဆုံးစာကြောင်းတွင် ``<controller_name>.xml`` 内 name (ဥပမာ ``<controller_name_package>/<ControllerName>``) ထည့်ပါ။

7. **``CMakeLists.txt`` 内 compile directives ထည့်ခြင်း**

   1. ``find_package(ament_cmake REQUIRED)`` စာကြောင်းအောက်တွင် dependencies နောက်ထပ် ထည့်ပါ။
      Those are at least: ``controller_interface``, ``hardware_interface``, ``pluginlib``, ``rclcpp`` and ``rclcpp_lifecycle``.

   2. ``<controller_name>.cpp`` ကို source အဖြစ် shared library compile directive ထည့်ပါ။

   3. Library အတွက် targeted include directories ထည့်ပါ။ ပုံမှန်အားဖြင့် ``include`` သာဖြစ်သည်။

   4. Library လိုအပ်သော ament dependencies ထည့်ပါ။ အနည်းဆုံး 1 内စာရင်းသွင်းထားသည်များ ပါရမည်။

   5. အောက်ပါ command ဖြင့် pluginlib description file export လုပ်ပါ-

      .. code:: cmake

         pluginlib_export_plugin_description_file(controller_interface <controller_name>.xml)

   6. Targets နှင့် include directory အတွက် install directives ထည့်ပါ။

   7. Test section 内 dependencies အောက်ပါတို့ထည့်ပါ- ``ament_cmake_gmock``၊ ``controller_manager``၊ ``hardware_interface``၊ ``ros2_control_test_assets``။

   8. ``ament_add_gmock`` directive ဖြင့် tests の compile definitions ထည့်ပါ。
      အသေးစိတ်အတွက် `ros2_controllers <https://github.com/ros-controls/ros2_controllers>`_ package 内 controllers များ၏လုပ်ပုံကို ကြည့်ပါ။

   9. (ရွေးချယ်) ``ament_package()`` မတိုင်မီ controller library ကို ``ament_export_libraries`` 内ထည့်ပါ။

8. **``package.xml`` 内 dependencies ထည့်ခြင်း**

   1. ``<depend>`` tag 内အနည်းဆုံး package များထည့်ပါ- ``controller_interface``၊ ``hardware_interface``၊ ``pluginlib``၊ ``rclcpp`` နှင့် ``rclcpp_lifecycle``။

   2. ``<test_depend>`` tag 内အနည်းဆုံး အောက်ပါ packages ထည့်ပါ- ``ament_add_gmock``၊ ``controller_manager``၊ ``hardware_interface`` နှင့် ``ros2_control_test_assets``။

9. **Controller compile နှင့် test လုပ်ခြင်း**

   1. အခု controller ကို ``colcon build --packages-select <controller_name_package>`` command ဖြင့် compile လုပ်ရန် အဆင်သင့်ဖြစ်ပြီ။
      Command မလုပ်မီ workspace root သို့သွားရမည်။

   2. Compilation အောင်မြင်ပါက install folder 内ရှိ ``setup.bash`` ကို source လုပ်ပြီး ``colcon test --packages-select <controller_name_package>`` execute ပါ။ controller အသစ်ကို ``pluginlib`` ဖြင့် ရှာတွေ့ပြီး controller manager က load လုပ်နိုင်မလား စစ်သည်။


ပြီးပါပြီ! Controller ကောင်းများ ရေးသားပျော်ရွှင်ပါစေ!


အသုံးဝင်သော ပြင်ပ References
---------------------------

- `Templates and scripts for generating controllers shell <https://rtw.b-robotized.com/master/use-cases/ros2_control/setup_controller.html>`_


  .. NOTE:: Script ကို လက်ရှိ Humble အတွက်သာ အကြံပြုသည်။ Jazzy နှင့် အထက် API များနှင့် compatible မဟုတ်ပါ။
