:github_url: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/hardware_interface/doc/handling_errors_during_read_write.rst

read() နှင့် write() Call များအတွင်း Error ကို ကိုင်တွယ်ခြင်း
--------------------------------------------------
hardware_interface class ရှိ ``read()`` သို့မဟုတ် ``write()`` method မှ ``hardware_interface::return_type::ERROR`` ကို ပြန်ပေးပါက ဖြစ်ပေါ်သည့် error မည်မျှကို ကိုင်တွယ်ရန် ``on_error(previous_state)`` method ကို ခေါ်ဆိုမည်။

Error ကိုင်တွယ်ခြင်းသည် `node lifecycle <https://design.ros2.org/articles/node_lifecycle.html>`_ ကို လိုက်နာသည်။
``CallbackReturn::SUCCESS`` ကို အောင်မြင်စွာ ပြန်ပေးပြီး hardware ကို ပြန်လည်၍ ``UNCONFIGURED`` state ပြောင်းလဲပါက၊ မည်သည့် ``ERROR`` သို့မဟုတ် ``FAILURE`` ဖြစ်ပေါ်ပါက hardware သည် ``FINALIZED`` state သို့ ရောက်သွားပြီး ပြန်လည် recovery မလုပ်နိုင်တော့ပါ။
Plugin အားလုံးကို ပြန်လည် load လုပ်ခြင်းသာ တစ်ခုတည်းသော နည်းလမ်းဖြစ်သော်လည်း လက်ရှိတွင် Controller Manager တွင် ယင်းအတွက် service မရှိသေးပါ။
