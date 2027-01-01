:github_url: https://github.com/ros-controls/control_toolbox/blob/{REPOS_FILE_BRANCH}/doc/release_notes.rst

ထုတ်ဝေမှုမှတ်စုများ- Jazzy မှ Lyrical သို့
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ဤစာရင်းသည် Jazzy (ယခင်) နှင့် Lyrical (လက်ရှိ) ထုတ်ဝေမှုများကြား ပြောင်းလဲမှုများကို အကျဉ်းချုပ် ဖော်ပြထားသည်။

Pid/PidROS
***********************************************************
* PID output တွင် saturation လုပ်ဆောင်ချက်နှင့် anti-windup နည်းလမ်းနှစ်ခု (back calculation နှင့် conditional integration) ထည့်သွင်းထားသည် (`#298 <https://github.com/ros-controls/control_toolbox/pull/298>`_)။
* PID state publisher ကို အစတွင် active ဖြစ်မဖြစ် ထိန်းချုပ်နိုင်ရန် ``PidROS`` constructor argument ထည့်သွင်းထားသည်။ runtime အတွင်း ``activate_state_publisher`` parameter ဖြင့် ပြောင်းလဲနိုင်သည်။ (`#431 <https://github.com/ros-controls/control_toolbox/pull/431>`_)။
* ``back_calculation`` anti-windup strategy နှင့် default ``tracking_time_constant`` အသုံးပြုသော integral-only ``Pid`` သည် NaN ပြန်မပေးတော့ပါ။

Filters
***********************************************************
* ယခုအခါ ``control_filters::ExponentialFilter`` က အသုံးပြုသော templated ``control_toolbox::ExponentialFilter`` class ကို ထည့်သွင်းထားသည်။ ``filters::exponentialSmoothing()`` လည်း template ဖြစ်သွားပြီ။ (`#493 <https://github.com/ros-controls/control_toolbox/pull/493>`_)။
* ပထမဆုံး input မှ မစဘဲ ပေးထားသည့် state မှ filter ကို စတင်နိုင်ရန် ``LowPassFilter::configure(initial_state)`` overload ကို ထည့်သွင်းထားသည်။ (`#657 <https://github.com/ros-controls/control_toolbox/pull/657>`_)။

SineSweep
***********************************************************
* finite မဟုတ်သော parameter၊ အနုတ် သို့မဟုတ် သုည start frequency၊ end frequency အောက်မနိမ့်သော start frequency၊ နှင့် အနုတ် သို့မဟုတ် သုည duration များအတွက် ``SineSweep::init()`` သည် NaN command ကို တိတ်တဆိတ် ထုတ်မည့်အစား ``false`` ပြန်ပေးသည်။
