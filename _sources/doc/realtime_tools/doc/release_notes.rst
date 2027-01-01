:github_url: https://github.com/ros-controls/realtime_tools/blob/{REPOS_FILE_BRANCH}/doc/release_notes.rst

ထုတ်ဝေမှုမှတ်စုများ- Kilted Kaiju မှ Lyrical Luth သို့
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

ဤစာရင်းသည် Kilted Kaiju (ယခင်) နှင့် Lyrical Luth (လက်ရှိ) ထုတ်ဝေမှုများကြား အရေးကြီးသော ပြောင်းလဲမှုများကို အကျဉ်းချုပ် ဖော်ပြထားသည်။

AsyncFunctionHandler
*******************************
* ``SELF_PACED`` scheduling policy ကို ထည့်သွင်းထားသည်။ worker thread သည် မအိပ်ပါ။ callback (blocking hardware ``read()``) က cycle time ကို သတ်မှတ်သည်။ callback သည် ``exec_rate`` period၏ 10% အောက်တွင် ပြန်လာလျှင် handler သည် 100 us အိပ်ပြီး warning ပုံနှိပ်သည် (`#473 <https://github.com/ros-controls/realtime_tools/pull/473>`__)။

LockFreeQueue
*******************************
* ကြိုတင် allocate ပြုထားသော pool ဖြင့် ပံ့ပိုးထားသည့် ကြီးမားသော သို့မဟုတ် move-only type များအတွက် ``LockFreePooledSPSCQueue`` ကို ထည့်သွင်းထားသည် (`#606 <https://github.com/ros-controls/realtime_tools/pull/606>`__, `#615 <https://github.com/ros-controls/realtime_tools/pull/615>`__)။

RealtimeTripleBuffer
*******************************
* နောက်ဆုံး value ကို အမြဲ ထိန်းသိမ်းထားသည့် lock-free (atomic exchange သည် instruction တစ်ခုတည်းဖြစ်သောအခါ wait-free) single-producer single-consumer channel ဖြစ်သော ``RealtimeTripleBuffer`` ကို ထည့်သွင်းထားသည်။ ဥပမာ၊ နောက်ဆုံး sensor sample ကို driver thread မှ control loop သို့ ပေးပို့နိုင်သည် (`#616 <https://github.com/ros-controls/realtime_tools/pull/616>`__)။
