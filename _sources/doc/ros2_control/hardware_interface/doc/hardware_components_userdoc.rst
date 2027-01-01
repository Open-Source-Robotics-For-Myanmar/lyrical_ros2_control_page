:github_url: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/hardware_interface/doc/hardware_components_userdoc.rst

.. _hardware_components_userdoc:

Hardware Components
-------------------
Hardware components များသည် ros2_control framework တွင် physical hardware တို့၏ abstraction ကို ဖော်ပြသည်။
Hardware အမျိုးအစား သုံးမျိုးမှာ Actuator, Sensor နှင့် System ဖြစ်သည်။
အမျိုးအစားတစ်ခုစီ၏ အသေးစိတ်ကို :ref:`overview_hardware_components` ဖော်ပြချက်တွင် ကြည့်ပါ။

.. toctree::
   :titlesonly:

   Hardware Interface အမျိုးအစားများ <hardware_interface_types_userdoc>
   Hardware Component ရေးသားခြင်း <writing_new_hardware_component>
   Update Rate များကွာခြားခြင်း <different_update_rates_userdoc>
   Asynchronous Execution <asynchronous_components>
   Semantic Components <semantic_components>
   Mock Components <mock_components_userdoc>
   Hardware Component တစ်ခု၏ Lifecycle <lifecycle_of_a_hardware_component>
   read() နှင့် write() Call များအတွင်း Error ကို ကိုင်တွယ်ခြင်း <handling_errors_during_read_write>
