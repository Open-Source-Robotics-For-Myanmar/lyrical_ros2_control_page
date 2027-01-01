.. _custom_mujoco_extensions:

စိတ်ကြိုက် MuJoCo Extension များ
========================

MuJoCo တွင် runtime တွင် application ထဲသို့ တိုက်ရိုက် load လုပ်နိုင်သော `စိတ်ကြိုက် extension <https://mujoco.readthedocs.io/en/stable/programming/extension.html>`_ အထောက်အပံ့ ပါဝင်သည်။
၎င်းက တီထွင်သူများအား simulation ကို အလွန်နိမ့်သော level တွင် အပြန်အလှန်တုံ့ပြန်နိုင်စေပြီး ``Simulate`` application နှင့် တိုက်ရိုက်လုပ်ဆောင်သော စိတ်ကြိုက် application များကို ချိတ်ဆက်နိုင်စေသည်။
စိတ်ကြိုက် extension များ တည်ဆောက်ရန် upstream documentation ရှိ လမ်းညွှန်ကို လိုက်နာပါ။

Extension များ ထည့်ခြင်း
-----------------

``mujoco_ros2_control`` က runtime တွင် အောက်ပါ နည်းလမ်းများအတိုင်း MuJoCo plugin library များကို အလိုအလျောက် ရှာဖွေပြီး load လုပ်သည်:

1. **MUJOCO_PLUGIN_PATH**: colon ဖြင့် ခွဲထားသော ``MUJOCO_PLUGIN_PATH`` environment variable ရှိ directory မည်သည့်မဆို။
2. **Ament resource index**: ကိုယ်ကို ``mujoco_plugins`` resource provider အဖြစ် မှတ်ပုံတင်ထားသော ROS 2 package မည်သည့်မဆို။
3. **Stock MuJoCo plugins**: ``libmujoco.so`` အနားရှိ ``mujoco_plugin/`` သို့မဟုတ် ၎င်းနှင့် ဆက်စပ်၍ ``../bin/mujoco_plugin/`` ထဲရှိ ``.so`` ဖိုင်မည်သည့်မဆို။

library တစ်ခုကို တစ်ကြိမ်သာ load လုပ်သည်။ ထို့ကြောင့် ယခင်နည်းလမ်းဖြင့် တွေ့သော ဖိုင်နာမည်တူ plugin က ဦးစားပေးရရှိသည်။
အမည်တူ library ကို အခြား directory မှ load လုပ်ထားသဖြင့် နောက်ပိုင်း library ကို ကျော်သွားပါက လမ်းကြောင်းနှစ်ခုလုံးကို ဖော်ပြသော သတိပေးချက်ကို log ထဲတွင် မှတ်တမ်းတင်မည်။
plugin ရှာဖွေရေးပြဿနာရှိပါက စတင်သည့်အခါ launch log ကို စစ်ဆေးသင့်သည်။

စနစ်ထဲသို့ MuJoCo plugin အသစ်ထည့်ရန် shared library တည်ဆောက်သော စံ ament package ဖန်တီးပြီး ament resource index တွင် မှတ်ပုံတင်ပါ။
စတင်စဉ် ``mujoco_ros2_control`` node က ၎င်းကို အလိုအလျောက် ရှာဖွေပြီး load လုပ်မည်။

CMakeLists.txt
~~~~~~~~~~~~~~

MuJoCo plugin package အတွက် အနည်းဆုံး ``CMakeLists.txt``:

.. code-block:: cmake

    cmake_minimum_required(VERSION 3.22)
    project(my_mujoco_plugin)

    find_package(ament_cmake REQUIRED)
    find_package(mujoco_vendor REQUIRED)

    add_library(my_plugin SHARED src/my_plugin.cpp src/register.cpp)
    target_link_libraries(my_plugin PRIVATE mujoco::mujoco)

    # plugin .so ကို သိသာသော တည်နေရာတွင် ထည့်သွင်းရန်
    install(TARGETS my_plugin
      LIBRARY DESTINATION lib/${PROJECT_NAME}/mujoco_plugin
    )

    # mujoco_ros2_control က ရှာဖွေနိုင်ရန် ament resource index တွင် မှတ်ပုံတင်ခြင်း
    ament_index_register_resource(mujoco_plugins
      CONTENT "lib/${PROJECT_NAME}/mujoco_plugin")

    ament_export_dependencies(mujoco_vendor)
    ament_package()


``simulate`` နှင့် အသုံးပြုခြင်း
~~~~~~~~~~~~~~~~~~~~~~~

standalone ``simulate`` application က မိမိ binary အနီးရှိ ``mujoco_plugin/`` directory မှ plugin များကိုသာ load လုပ်သည်။
အသုံးပြုသူများက အကောင်းဆုံးကြိုးပမ်း copy လုပ်ကိုင်ခြင်းကို ``CMakeLists.txt`` ထဲတွင် ထည့်ပြီး plugin ကို ထို directory သို့ ထည့်သွင်းနိုင်သည်:

.. code-block:: cmake

    find_program(mujoco_SIMULATE NAMES simulate mujoco-simulate)
    if(mujoco_SIMULATE)
      cmake_path(SET mujoco_BIN_PATH NORMALIZE ${mujoco_SIMULATE}/..)
      install(CODE "
        execute_process(
          COMMAND cp -f \"\${CMAKE_INSTALL_PREFIX}/lib/${PROJECT_NAME}/mujoco_plugin/libmy_plugin.so\"
                        \"${mujoco_BIN_PATH}/mujoco_plugin/\"
          RESULT_VARIABLE _err)
        if(_err)
          message(WARNING \"Could not install plugin next to simulate! Manually copy it to ${mujoco_BIN_PATH}/mujoco_plugin/\")
        endif()
      ")
    endif()

permission အကြောင့် copy မအောင်မြင်ပါက သတိပေးစာတွင် manual အဖြစ် လုပ်ဆောင်ရမည့် တိကျသော ``cp`` command ကို ထည့်ပေးမည် (ဥပမာ ``sudo`` ဖြင့်)။

အထောက်အပံ့ပြု Extension များ
--------------------

3D Lidar (``mujoco.plugin.lidar``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

ဤ sensor က lidar simulation အတွက် ray casting အသုံးပြုသည်။

``lidar`` sensor တစ်ခုသည် site တစ်ခုနှင့် ဆက်စပ်ပြီး vector အစုတစ်လျှောက် site မှ အနီးဆုံး collision အမှတ်များကို ရှာဖွေသည်။
vector များကို အရွယ်အစားနှင့် field of view parameter များက ဆုံးဖြတ်သည်။

- ``resolution``: အလျားလိုက်နှင့် ဒေါင်လိုက် ray အရေအတွက် (ဥပမာ 2D scanner အတွက် ``"360 1"``, 3D အတွက် ``"24 10"``)။
- ``azimuth_range``: အလျားလိုက် ထောင့်နိမ့်/မြင့်ကို radians ဖြင့် (ဥပမာ ``"-3.14159 3.14159"``)။
- ``elevation_range``: ဒေါင်လိုက် ထောင့်နိမ့်/မြင့်ကို radians ဖြင့်။ 2D sensor များအတွက် တန်ဖိုးတစ်ခုဖြင့် လုံလောက်သည် (ဥပမာ ``"0.0"``)။
- ``max_range``: မက်တာဖြင့် အမြင့်ဆုံး စူးစမ်းတွေ့ရှိအကွာဝေး။
- ``min_range``: မက်တာဖြင့် အနည်းဆုံး စူးစမ်းတွေ့ရှိအကွာဝေး (လိုချင်ပါက၊ မူလ 0)။
- ``update_rate``: sensor update ကြိမ်နှုန်းကို Hz ဖြင့် (လိုချင်ပါက၊ မူလ 1 Hz၊ timestep တစ်ခုစီတွင် ``0`` update)။

    * ``update_rate`` သတ်မှတ်ခြင်းက ``mj_step`` ခေါ်ရာတွင် အချိန်အများကြီး ချွေတာနိုင်သည်။
    * sensor များအတွက် `interval attribute <https://mujoco.readthedocs.io/en/stable/modeling.html#sensors>`_ ရရှိသောအခါ အနာဂတ်ဗားရှင်းတွင် ၎င်းကို ဖယ်ရှားနိုင်သည်။

- ``async``: raycasting ကို synchronous သို့မဟုတ် background thread ဖြင့် လုပ်ဆောင်မည်လား။

    * density မြင့်သော sensor များအတွက် background processing က ``mj_step`` ကို ကြာရှည်ကန့်သတ်ခြင်းမှ ကာကွယ်နိုင်သည်။
    * async processing က ``mjData`` တစ်ခုလုံး၏ မိတ္တူလိုအပ်သဖြင့် အသုံးပြုသူများက tradeoff ကို ဆင်ခြင်သင့်သည်။
    * timing ကွာခြားမှုများကို စိစစ်ရန် simulate application ရှိ profiler ကို အသုံးပြုရန် အကြံပြုပါသည်။

ray မထိခြင်း သို့မဟုတ် min/max အကွာအဝေးပြင်ပတွင် ရှိခြင်းတွင် ``-1`` ပြန်ပေးသည်။

2D lidar sensor အတွက် နမူနာ MJCF:

.. code-block:: xml

   <extension>
     <plugin plugin="mujoco.plugin.lidar">
       <instance name="2d_lidar">
         <config key="resolution" value="24 1"/>
         <config key="azimuth_range" value="-0.3 0.3"/>
         <config key="elevation_range" value="0.0"/>
         <config key="max_range" value="10.0"/>
         <config key="min_range" value="0.0"/>
         <config key="update_rate" value="10.0"/>
         <config key="async" value="0"/>
       </instance>
     </plugin>
   </extension>

   <sensor>
     <plugin name="2d_lidar" instance="2d_lidar" objtype="site" objname="lidar_sensor_frame"/>
   </sensor>

3D lidar အတွက် vertical resolution ကို တိုးပြီး elevation range ကို သတ်မှတ်ပါ။

.. code-block:: xml

   <extension>
     <plugin plugin="mujoco.plugin.lidar">
       <instance name="3d_lidar">
         <config key="resolution" value="24 50"/>
         <config key="azimuth_range" value="-0.3 0.3"/>
         <config key="elevation_range" value="-1.0 1.0"/>
         <config key="max_range" value="10.0"/>
         <config key="min_range" value="0.0"/>
         <config key="update_rate" value="1.0"/>
         <config key="async" value="0"/>
       </instance>
     </plugin>
   </extension>

   <sensor>
     <plugin name="3d_lidar" instance="3d_lidar" objtype="site" objname="3d_lidar_sensor_frame"/>
   </sensor>
