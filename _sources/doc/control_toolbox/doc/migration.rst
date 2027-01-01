:github_url: https://github.com/ros-controls/control_toolbox/blob/{REPOS_FILE_BRANCH}/doc/migration.rst

ရွှေ့ပြောင်းလမ်းညွှန်များ- Jazzy မှ Lyrical သို့
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ဤစာရင်းသည် Jazzy (ယခင်) နှင့် Lyrical (လက်ရှိ) ထုတ်ဝေမှုများကြားတွင် အသုံးပြုသူ၏ ကုဒ်တွင် ပြောင်းလဲမှုများ လိုအပ်နိုင်သည့် အရေးကြီးသည့် ပြောင်းလဲမှုများကို အကျဉ်းချုပ် ဖော်ပြထားသည်။

Pid/PidROS
***********************************************************
* ``antiwindup``၊ ``i_clamp_max`` နှင့် ``i_clamp_min`` parameter များကို ဖယ်ရှားထားသည်။ anti-windup အပြုအမူကို ယခုအခါ ``AntiWindupStrategy`` enum မှတစ်ဆင့် configure ပြုလုပ်သည်။ (`#298 <https://github.com/ros-controls/control_toolbox/pull/298>`_)။
* ``PidROS`` constructor များ ပြောင်းလဲထားပြီး ``prefix_is_for_params`` argument ကို အသုံးမရှိဟု သတ်မှတ်ထားသည်။ ၎င်းအစား explicit parameter နှင့် topic prefix ကို အသုံးပြုပါ (`#431 <https://github.com/ros-controls/control_toolbox/pull/431>`_)။
