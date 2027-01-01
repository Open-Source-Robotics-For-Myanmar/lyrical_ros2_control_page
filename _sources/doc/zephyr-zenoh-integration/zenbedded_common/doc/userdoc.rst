:github_url: https://github.com/ros-controls/zenbedded/blob/{REPOS_FILE_BRANCH}/zenbedded_common/doc/userdoc.rst

.. _zenbedded_common_userdoc:

zenbedded_common
================

Zenbedded application များအတွက် common network bringup၊ USB CDC ECM device stack
နှင့် multi-transport connectivity utility များဖြစ်သည်။

ပါဝင်ချက်များ
------------

- **Unified Network Initialization**: Standalone USB CDC ECM၊ standalone Wi-Fi STA
  နှင့် resilient dual-transport operation ကို ပံ့ပိုးသော ရိုးရှင်းသည့် ``init_network()`` call။
- **Native USB Device Stack Next (USBD)**: Plug-and-play အတွက် host PC သို့ IP လွှဲပေးသည့်
  built-in DHCPv4 server ပါဝင်သော zero-copy USB CDC ECM Ethernet emulation။
- **Wi-Fi Station Management**: Zephyr credential storage (NVS) မှတစ်ဆင့် အလိုအလျောက် ချိတ်ဆက်ခြင်း၊
  DHCPv4 client ကို အလိုအလျောက် စတင်ခြင်းနှင့် modem power management။
- **Transport Redirection Helper**: USB ချိတ်ထားစဉ် Zenoh traffic ကို USB ပေါ်သို့
  အလိုအလျောက် လမ်းညွှန်ပြီး Wi-Fi သို့ ချောမွေ့စွာ ပြောင်းလဲနိုင်ရန် ``get_usb_peer_locator()`` ဖြင့် dynamic locator adaptation။

Transport Architecture နှင့် ဦးစားပေးမှု
----------------------------------------

Transport နှစ်မျိုးစလုံးကို ဖွင့်ထားချိန် (``CONFIG_ZENBEDDED_COMMON_USB_CDC=y`` နှင့်
``CONFIG_ZENBEDDED_COMMON_WIFI=y``):

1. **USB CDC ECM Priority**: USB device controller ကို အရင် initialize နှင့် enable လုပ်သည်။
   Host cable ချိတ်ထားပါက Ethernet carrier ကို 500 ms အတွင်း စတင်ပြီး static IP /
   DHCPv4 server ကို ချက်ချင်း configure လုပ်သည်။
2. **Fast Carrier Check**: USB cable ဖြုတ်လျှင် driver က 2 seconds အတွင်း carrier မရှိကြောင်း ရှာဖွေပြီး
   စောင့်ဆိုင်းမထားဘဲ Wi-Fi သို့ ချက်ချင်း ပြောင်းသည်။
3. **Wi-Fi Fallback**: Wi-Fi station က NVS တွင် သိမ်းထားသော SSID သို့ ချိတ်ဆက်ပြီး DHCPv4 discovery ကို စတင်ကာ
   IPv4 address ရယူသည်။
4. **Resilience**: Transport တစ်ခုခု အသင့်ဖြစ်ပါက ``init_network()`` အောင်မြင်သည်။

Kconfig ရွေးချယ်စရာများ
------------------------

.. list-table::
   :widths: 35 15 50
   :header-rows: 1

   * - Kconfig Symbol
     - မူလတန်ဖိုး
     - ဖော်ပြချက်
   * - ``CONFIG_ZENBEDDED_COMMON``
     - ``y``
     - Common Zenbedded utility များကို enable လုပ်သည်။
   * - ``CONFIG_ZENBEDDED_COMMON_USB_CDC``
     - ``n``
     - USB CDC ECM Ethernet emulation interface ကို enable လုပ်သည်။
   * - ``CONFIG_ZENBEDDED_COMMON_WIFI``
     - ``n``
     - သိမ်းထားသော credential ဖြင့် 802.11 Wi-Fi station interface ကို enable လုပ်သည်။
   * - ``CONFIG_ZENBEDDED_USB_CDC_STATIC_IP``
     - ``y``
     - Device USB interface သို့ ကိန်းသေအဖြစ် static IP (``192.0.2.2``) ပေးသည်။
   * - ``CONFIG_ZENBEDDED_USB_CDC_DHCPV4_SERVER``
     - ``y``
     - Host PC သို့ ``192.0.2.1`` လွှဲပေးရန် embedded DHCPv4 server ကို လည်ပတ်စေသည်။

အသုံးပြုနည်း
-------------

Header ကို include လုပ်ပါ:

.. code-block:: cpp

   #include <zenbedded_common/network.hpp>

``main()`` တွင် network ချိတ်ဆက်မှုကို စတင်ပါ:

.. code-block:: cpp

   if (int err = zenbedded::common::init_network(); err != 0) {
       LOG_ERR("Network bringup failed: %d", err);
       return err;
   }

အသင့်ဖြစ်မှုကို စစ်ဆေးပြီး locator ကို ရွေးပါ:

.. code-block:: cpp

   char locator[64];
   if (zenbedded::common::is_usbd_ready()) {
       zenbedded::common::get_usb_peer_locator(DEFAULT_LOCATOR, locator, sizeof(locator));
   } else if (zenbedded::common::is_wifi_ready()) {
       strncpy(locator, DEFAULT_LOCATOR, sizeof(locator));
   }
