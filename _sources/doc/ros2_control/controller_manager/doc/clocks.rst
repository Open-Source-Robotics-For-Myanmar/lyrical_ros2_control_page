:github_url: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/controller_manager/doc/clocks.rst

.. _clocks:

Controller Manager အသုံးပြုသော Clock များကွာခြားမှု
===========================================

simulation မဟုတ်သော setup အတွက် controller manager သည် အောက်ပါ clock နှစ်မျိုးကို internally အသုံးပြုသည်။

- ``RCL_ROS_TIME``: ဤ clock ကို non-realtime loop များတွင် အများအားဖြင့် အသုံးပြုသည်။
- ``RCL_STEADY_TIME``: ဤ clock ကို ``read``, ``update`` နှင့် ``write`` loop တို့၏ realtime loop များတွင် အများအားဖြင့် အသုံးပြုသည်။ သို့သော် controller manager ကို simulation environment တွင် အသုံးပြုသည့်အခါ ``read``, ``update`` နှင့် ``write`` loop တို့ကို trigger လုပ်ရန် ``RCL_ROS_TIME`` clock ကို အသုံးပြုသည်။

hardware component များ၏ ``read`` နှင့် ``write`` method များရှိ ``time`` argument အမျိုးအစားသည် ``RCL_STEADY_TIME`` ဖြစ်သည်။ Hardware အများစုသည် အချိန်ကို monotonic ဖြစ်ပြီး system time ပြောင်းလဲမှုများကြောင့် မပြောင်းလဲစေလိုသောကြောင့်ဖြစ်သည်။ သို့သော် controller ရှိ ``update`` method ၏ ``time`` argument အမျိုးအစားသည် ``RCL_ROS_TIME`` ဖြစ်သည်။ Controller ကပင် command များကိုလက်ခံရန် သို့မဟုတ် state ကို publish လုပ်ရန် node သို့မဟုတ် topic များနှင့် ဆက်သွယ်သောကြောင့်ဖြစ်သည်။ Controller များသည် လက်ခံရရှိသော command များကို အတည်ပြုရန် သို့မဟုတ် state ကို မှန်ကန်သော timestamp ဖြင့် publish လုပ်ရန် ဤ ``time`` argument ကို အသုံးပြုနိုင်သည်။
``read``, ``update`` နှင့် ``write`` method များရှိ ``period`` argument ကို trigger clock အမျိုးအစား ``RCL_STEADY_TIME`` ဖြင့် တွက်ချက်သောကြောင့် အမြဲ monotonic ဖြစ်သည်။

clock မတူညီစွာအသုံးပြုခြင်း၏ အကြောင်းမှာ realtime loop များတွင် system time ပြောင်းလဲမှု၏ အကျိုးသက်ရောက်မှုဆိုင်ရာ ပြဿနာများကို ရှောင်ရှားရန်ဖြစ်သည်။ ``ros2_control_node`` သည် system time ပြောင်းလဲမှုများနှင့် controller/hardware component တို့၏ execution time ပိုရှည်ခြင်းကြောင့် ဖြစ်ပေါ်သော overrun များကိုလည်း ယခုတွင် သိရှိပေးသည်။ System time ပြောင်းလဲမှု သို့မဟုတ် execution time ပိုရှည်ခြင်းကြောင့် controller သို့မဟုတ် hardware component က update cycle ကို မမှီလိုက်ပါက controller manager သည် warning message ကို print လုပ်မည်။
