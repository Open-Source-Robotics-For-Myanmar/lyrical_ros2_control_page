:github_url: https://github.com/ros-controls/realtime_tools/blob/{REPOS_FILE_BRANCH}/doc/migration.rst

ရွှေ့ပြောင်းလမ်းညွှန်များ- Kilted Kaiju မှ Lyrical Luth သို့
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

ဤစာရင်းသည် Kilted Kaiju (ယခင်) နှင့် Lyrical Luth (လက်ရှိ) ထုတ်ဝေမှုများကြားတွင် အသုံးပြုသူ၏ ကုဒ်တွင် ပြောင်းလဲမှုများ လိုအပ်နိုင်သည့် အရေးကြီးသည့် ပြောင်းလဲမှုများကို အကျဉ်းချုပ် ဖော်ပြထားသည်။

RealtimePublisher
*******************************
* ``RealtimePublisher`` ကို ``try_publish`` API အသစ်ဖြင့် ပြောင်းလဲထားသည်။

  * local message variable တစ်ခုဖြင့် သင်၏ကုဒ်ကို ပြင်ပြီး ထို variable ဖြင့် ``try_publish`` ကို ခေါ်ပါ။ (`#323 <https://github.com/ros-controls/realtime_tools/pull/323>`__)။
  * ``msg_`` variable ကို ယခုအခါ အသုံးပြု၍မရတော့ပါ (`#421 <https://github.com/ros-controls/realtime_tools/pull/421>`__)။

* ``RealtimePublisher`` ကို publisher ကို internally ဖန်တီးသည့် template constructor အသစ်ဖြင့် ပြောင်းလဲထားပြီး ကြိုတင်ဖန်တီးထားသော publisher ကို လက်ခံသည့် legacy constructor ကို အသုံးမရှိဟု သတ်မှတ်ထားသည်။

  * publisher ကို အရင်ဖန်တီးပြီး constructor သို့ ပေးမည့်အစား node (သို့မဟုတ် node interface/pointer)、topic name၊ QoS နှင့် publisher options များကို တိုက်ရိုက် ``RealtimePublisher`` သို့ ပေးနိုင်ပြီ။ (`#573 <https://github.com/ros-controls/realtime_tools/pull/573>`__)။
