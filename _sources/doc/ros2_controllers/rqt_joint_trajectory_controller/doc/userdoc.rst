:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/rqt_joint_trajectory_controller/doc/userdoc.rst

.. _rqt_joint_trajectory_controller_userdoc:

rqt_joint_trajectory_controller
===============================

rqt_joint_trajectory_controller သည် စာသားဖြင့် ရှုပ်ထွေးသော trajectory messages များကို ကိုယ်တိုင်တည်ဆောက်ရန် သို့မဟုတ် command line interfaces အသုံးပြုရန် မလိုဘဲ joint positions နှင့် trajectories များကို စမ်းသပ်နိုင်သော အလွယ်တကူ graphical နည်းလမ်းကို ပေးသည်။

.. image:: rqt_joint_trajectory_controller.png
  :width: 400
  :alt: rqt_joint_trajectory_controller

interface က အောက်ပါအရာများကို လုပ်ဆောင်ခွင့်ပေးသည်-

* dropdown menus မှ controller manager namespace နှင့် controller ကို ရွေးချယ်ပါ။
* interactive sliders အသုံးပြု၍ joints (joint1 နှင့် joint2) 的 target positions ကို ချိန်ညှိပါ။
* precise numerical inputs ဖြင့် joint positions ကို တိတိကျကျ ချိန်ညှိပါ။
* speed scaling slider ဖြင့် motion speed ကို ထိန်းချုပ်ပါ။
* အလယ်ရှိ power button ဖြင့် trajectory execution ကို activate လုပ်ပါ။
* လက်ရှိ joint configurations ကို real-time 内 မြင်ယောင်ပြပါ။
