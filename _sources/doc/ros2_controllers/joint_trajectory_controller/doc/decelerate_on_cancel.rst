:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/joint_trajectory_controller/doc/decelerate_on_cancel.rst

.. _joint_trajectory_controller_decelerate_on_cancel:

Cancel 時 decelerate လုပ်ခြင်း
====================

default အားဖြင့် trajectory ကို cancel သို့မဟုတ် preempt လုပ်သည့်အခါ controller သည် လက်ရှိ position ကို ချက်ချင်း hold လုပ်သည်။
high velocity ဖြင့် ရွေ့နေသော hardware အတွက် abrupt stop သည် faults ဖြစ်ပေါ်စေနိုင်ပြီး ဝတ်ဆိုးစွာ wear ဖြစ်နိုင်သည်။

``decelerate_on_cancel`` feature enable ဖြစ်ပါက controller သည် constant deceleration profile အသုံးပြု၍ joint တစ်ခုစီကို zero velocity သို့ decelerate လုပ်ပြီး position hold မတိုင်မီ smooth stop trajectory ထုတ်ပေးသည်။

.. image:: decelerate_hold_position.png
   :alt: Default behavior: cancel 時 position ကို ချက်ချင်း hold

*Default behavior: trajectory ကို cancel လုပ်သည့်အခါ controller က command position ကို လက်ရှိ position သို့ ချက်ချင်းသတ်မှတ်ပြီး abrupt stop ဖြစ်စေသည်။*

.. image:: decelerate_to_stop.png
   :alt: Cancel 時 decelerate လုပ်၍ stop

*decelerate on cancel enable ဖြစ်ပါက controller က joint တစ်ခုစီကို smoothly decelerate ပြီး position hold မတိုင်မီ ramped stop trajectory ထုတ်ပေးသည်။*

အလုပ်လုပ်ပုံ
------------

trajectory ကို cancel သို့မဟုတ် preempt လုပ်ပြီး ``decelerate_on_cancel`` enable ဖြစ်ပါက controller က-

1. controller တွင် position command interface ရှိပါက joint တစ်ခုစီ၏ starting position နှင့် velocity ကို နောက်ဆုံး command မှယူပြီး မဟုတ်ပါက fault stop ကဲ့သို့ measured state မှယူသည်။
2. configure လုပ်ထားသော ``max_deceleration_on_cancel`` အသုံးပြု၍ joint တစ်ခုစီ၏ stopping distance နှင့် time ကို တွက်သည်-

   .. math::

      t_{stop} = \frac{|v|}{a_{max}}

   .. math::

      d_{stop} = \frac{v \cdot t_{stop}}{2}

   ဒီတွင် :math:`v` သည် လက်ရှိ velocity၊ :math:`a_{max}` သည် configure လုပ်ထားသော maximum deceleration ဖြစ်သည်။

3. တွက်ထားသော stopping time 内 velocity ကို သုညသို့ linear ramp လုပ်သော intermediate waypoints ပါ trajectory ကို ထုတ်သည်။
4. တွက်ထားသော stop position တွင် final hold-position point ကို ပေါင်းထည့်သည်။

joint တစ်ခုစီသည် မိမိ၏ ``max_deceleration_on_cancel`` အပေါ်မူတည်၍ သီးခြား decelerate သော်လည်း trajectory ကို synchronize လုပ်ထားသောကြောင့် joints အားလုံးတစ်ပြိုင်နက် ပြီးဆုံးသည် (အနှေးဆုံး joint の stop time)။

ramp သည် speed scaling ကို လျစ်လျူရှုသည်- joints の လက်ရှိ velocity မှစပြီး wall-clock time 内 ``max_deceleration_on_cancel`` ဖြင့် decelerate လုပ်သည်။

လိုအပ်ချက်များ
------------

* hardware သည် controller 内 joints အားလုံးအတွက် ``velocity`` state interface ပေးရမည်။ velocity state feedback မရပါက controller သည် default hold-position behavior သို့ ပြန်သွားသည်။
* joint တစ်ခုစီတွင် သုညထက်ကြီးသော valid ``max_deceleration_on_cancel`` value ရှိရမည်။ value ``0.0`` ဖြစ်သော joints တွင် controller သည် hold-position သို့ ပြန်သွားသည်။

Configuration
-------------

feature ကို enable လုပ်ရန် ``constraints.decelerate_on_cancel=true`` သတ်မှတ်ပြီး joint တစ်ခုစီအတွက် ``constraints.<joint_name>`` အောက်တွင် ``max_deceleration_on_cancel`` value (rad/s^2 သို့မဟုတ် m/s^2) ပေးပါ-

.. code-block:: yaml

   controller_name:
     ros__parameters:
       joints:
         - joint_1
         - joint_2
         - joint_3

       constraints:
         decelerate_on_cancel: true
         stopped_velocity_tolerance: 0.01
         goal_time: 10.0
         joint_1:
           max_deceleration_on_cancel: 10.0
         joint_2:
           max_deceleration_on_cancel: 3.0
         joint_3:
           max_deceleration_on_cancel: 6.0

.. note::

   ``decelerate_on_cancel`` နှင့် ``max_deceleration_on_cancel`` နှစ်ခုလုံး read-only parameters ဖြစ်သည်။ controller configure လုပ်သည့်အချိန်တွင်သာ သတ်မှတ်နိုင်ပြီး runtime 内ပြောင်း၍မရပါ။

.. note::

   hardware の physical limits 内ရှိ ``max_deceleration_on_cancel`` values များကို ရွေးပါ။ များလွန်းပါက faults ဖြစ်နိုင်ပြီး နည်းလွန်းပါက stopping distance ပိုရှည်နိုင်သည်။
