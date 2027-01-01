:github_url: https://github.com/ros-controls/zenbedded/blob/{REPOS_FILE_BRANCH}/doc/benchmarking.rst

.. _benchmarking:

Benchmark တိုင်းတာခြင်း
======================

Zenbedded transport အတွက် benchmark များ — Zenoh နှင့် DDS (micro-ROS)၊
Tier 1 နှင့် Tier 2 နှင့် data အရွယ်အစားအလိုက် အမြင့်ဆုံး control frequency။

မူလ စမ်းသပ်ပုံစံ: ESP32-S3, WiFi, Zenoh client mode, Best Effort QoS,
ROS 2 Lyrical။ တိုင်းတာချက် မရရှိမချင်း အားလုံး TBD ဖြစ်သည်။

Data အရွယ်အစားကို float64 value အဖြစ် ဖော်ပြပြီး state နှင့် command ၏ အချိုး ၂:၁ ဖြစ်သည်။
Tier 2 schema များတွင် သတ်မှတ်ထားသော field များသာ အတိအကျ ပါဝင်သည်။


Tier 1 နှင့် micro-ROS (Zenoh နှင့် DDS)
----------------------------------------

တူညီသော CDR message (``JointState``, ``JointCommand``)၊ မတူညီသော wire protocol။

.. list-table::
   :header-rows: 1
   :widths: 40 30 30

   * - တိုင်းတာချက်
     - micro-ROS (DDS)
     - zenbedded Tier 1 (Zenoh)
   * - MCU မှ ROS 2 latency (ms)
     - TBD
     - TBD
   * - ROS 2 မှ MCU latency (ms)
     - TBD
     - TBD
   * - Round-trip latency (ms)
     - TBD
     - TBD
   * - Jitter p99-p50 (us)
     - TBD
     - TBD
   * - အမြင့်ဆုံး control frequency (Hz)
     - TBD
     - TBD


Tier 1 နှင့် Tier 2 (serialization)
-----------------------------------

တူညီသော user data၊ မတူညီသော wire ကုန်ကျစရိတ်။ Tier 1 သည် စံ CDR message ပို့သည်။
Tier 2 သည် တူညီသော value များအတွက် ``#pragma pack(push, 1)`` flat struct ပို့သည်။
အောက်ပါ grid သည် အမြင့်ဆုံး frequency table နှင့် တူညီသည်။

.. list-table::
   :header-rows: 1
   :widths: 15 20 20 20 20

   * - State double
     - Tier 1 payload (bytes)
     - Tier 2 payload (bytes)
     - Tier 1 serialize (ns/op)
     - Tier 2 serialize (ns/op)
   * - 4
     - TBD
     - 32
     - TBD
     - TBD
   * - 8
     - TBD
     - 64
     - TBD
     - TBD
   * - 16
     - TBD
     - 128
     - TBD
     - TBD
   * - 32
     - TBD
     - 256
     - TBD
     - TBD
   * - 64
     - TBD
     - 512
     - TBD
     - TBD

Tier နှစ်ခုစလုံးသည် payload ပေါ်တွင် တူညီသော Zenoh transport framing ကို သယ်ဆောင်သည်။
ထို့ကြောင့် framing က ဤနှိုင်းယှဉ်ချက်တွင် ပယ်ဖျက်လေ့ကျန်သည်။


အမြင့်ဆုံး frequency နှင့် data အရွယ်အစား
-------------------------------------------

50, 100, 200, 500, 1000 Hz ဖြင့် တစ်လျှောက်စီ 10 စက္ကန့် publish လုပ်သည်။
အမြင့်ဆုံး freq = delivery ≥ 99.9 % ရှိသည့် အမြင့်ဆုံး rate ဖြစ်သည်။
တိုင်းတာမှုတစ်ခုစီအတွက် နမူနာ 1000+ နှင့် warmup 100 ရှိသည်။

.. list-table::
   :header-rows: 1
   :widths: 15 20 30 30

   * - State double
     - Command double
     - Tier 1 max freq (Hz)
     - Tier 2 max freq (Hz)
   * - 4
     - 2
     - TBD
     - TBD
   * - 8
     - 4
     - TBD
     - TBD
   * - 16
     - 8
     - TBD
     - TBD
   * - 32
     - 16
     - TBD
     - TBD
   * - 64
     - 32
     - TBD
     - TBD


မှတ်ချက်များ
-----------

Timestamp: Firmware တွင် ``k_uptime_get_32()`` (ms), Host တွင် ``rclpy.now()``။
One-way latency တွင် clock sync (NTP/PTP) လုပ်ထားသည်ဟု ယူဆပြီး round-trip တွင် sync မလိုအပ်ပါ။
ESP32-S3 သည် အဓိကပစ်မှတ်ဖြစ်ပြီး native_sim ရလဒ်များသည် ဖြည့်စွက်အချက်ဖြစ်သည်။
