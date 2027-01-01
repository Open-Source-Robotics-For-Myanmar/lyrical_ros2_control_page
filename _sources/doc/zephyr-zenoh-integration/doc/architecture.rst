:github_url: https://github.com/ros-controls/zenbedded/blob/{REPOS_FILE_BRANCH}/doc/architecture.rst

.. _architecture:

ဖွဲ့စည်းပုံ
==========

ပေါင်းစည်းမှုတွင် architecture ပုံစံ နှစ်မျိုး ရှိသည်။

No-CDR ဖွဲ့စည်းပုံ
------------------

.. image:: images/nocdr_architecture.png
   :width: 500
   :align: center
   :alt: No-CDR architecture — Zenoh ပေါ်တွင် zero-copy packed binary အသုံးပြု၍ zenbedded_transport၊ zenbedded_hardware_interface နှင့် zenbedded_rcl ကို အသုံးပြုသည်

အလယ်အလတ် serialization မရှိပါ။ ``zenbedded_transport`` သည် wire format ကို သတ်မှတ်သည်။
``zenbedded_hardware_interface`` ကို host တွင် လည်ပတ်စေပြီး
``zenbedded_rcl`` ကို MCU တွင် လည်ပတ်စေသည် — တို့အားလုံးသည် packed struct layout တူညီစွာ မျှဝေသုံးစွဲသည်။

CDR ဖွဲ့စည်းပုံ
---------------

.. image:: images/cdr_architecture.png
   :width: 200
   :align: center
   :alt: CDR architecture — Zenoh ပေါ်တွင် CDR serialization ဖြင့် topic_based_hardware_interface နှင့် zenbedded_transport ကို အသုံးပြုသည်

စံ CDR serialization ကို အသုံးပြုသည်။ Host ရှိ ``topic_based_hardware_interface`` သည်
Zenoh topic များမှတစ်ဆင့် MCU ရှိ ``zenbedded_transport`` နှင့် ဆက်သွယ်သည်။

Package တာဝန်များ
----------------

zenbedded_hardware_interface **[stable]**
    Zenoh မှတစ်ဆင့် remote MCU များသို့ ချိတ်ဆက်သော ``ros2_control`` ``SystemInterface`` ဖြစ်သည်။
    Zenoh subscriber မှ sensor state ကို ဖတ်ပြီး joint command ကို Zenoh publisher သို့ ရေးသည်။
    Configuration (endpoint, topic, interface schema) ကို ROS 2 parameter များဖြင့် လုပ်ဆောင်သည်။
    Lock-free state access အတွက် ``realtime_tools::RealtimeBuffer`` ကို အသုံးပြုသည်။

zenbedded_transport
    MCU နှင့် ROS 2 host အကြား မျှဝေသုံးစွဲသော wire format ကို ပေးသော Zephyr module ဖြစ်သည်။
    Tier 1 အတွက် MicroCDR ပုံစံ ``JointState`` နှင့် ``JointCommand`` serialization ကို ထည့်သွင်းထားပြီး
    Tier 2 အတွက် schema-နှင့် ချိတ်ထားသော payload generator ပါဝင်သည်။

zenbedded_rcl **[WIP]**
    MCU တွင် လည်ပတ်သော hardware component များအတွက် အဆင့်မြင့် ROS-like API ပေးသော
    Zephyr RTOS embedded client library ဖြစ်သည်။ ABA-prevention versioning ပါသော
    double-buffered state/command buffer၊ Zenoh publish/subscribe နှင့် ရွေးချယ်နိုင်သော
    control thread ပါရှိသော ``ZenbeddedClient`` ကို အသုံးပြုနိုင်အောင် ထည့်သွင်းထားပြီး ဖြစ်သည်။
    Lifecycle အရ စီမံသော sensor/actuator နှင့် ``HardwareComponent`` base class
    နှင့် ``ComponentManager`` ကို စီစဉ်ထားသော်လည်း မပြီးသေးပါ။
    အလယ်အလတ် agent မလိုဘဲ Zenoh မှတဆင့် host နှင့် တိုက်ရိုက်ဆက်သွယ်သည်။
