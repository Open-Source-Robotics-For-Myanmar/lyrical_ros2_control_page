:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/chained_filter_controller/doc/userdoc.rst

.. _chained_filter_controller_userdoc:

Chained Filter Controller
--------------------------------
ဤ controller သည် `filters <https://index.ros.org/p/filters/#humble>`__ package မှ ``filter_chain`` library ကို ထုပ်ပိုးထားသည်။ filter တစ်ခု၏ output ကို နောက် filter တစ်ခု၏ input အဖြစ် အသုံးပြု၍ filter များစွာကို တစ်ဆင့်တစ်ဆင့် ချိတ်ဆက်နိုင်သည်။ controller ကို interface တစ်ခုတည်းအတွက် filter စီးရီးတစ်ခု၊ interface များစွာအတွက် filter chain အတူတူ၊ သို့မဟုတ် interface များအတွက် filter chain မတူမတူ အသုံးပြုနိုင်သည်။


Parameters
^^^^^^^^^^^
ဤ controller သည် parameters များကို စီမံရန် `generate_parameter_library <https://github.com/PickNikRobotics/generate_parameter_library>`_ ကို အသုံးပြုသည်။ ``src`` ဖိုင်တွဲရှိ parameter `definition file <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/chained_filter_controller/src/chained_filter_parameters.yaml>`_ တွင် controller အသုံးပြုသော parameters အားလုံး၏ ဖော်ပြချက်များ ပါဝင်သည်။


Parameters အပြည့်အစုံ-

.. generate_parameter_library_details:: ../src/chained_filter_parameters.yaml

interface တစ်ခုအတွက် ဤ controller 的 နမူနာ parameter file ကို `test directory <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/chained_filter_controller/test/config/test_chained_filter.yaml>`_ တွင် ရှာတွေ့နိုင်သည်-

.. literalinclude:: ../test/config/test_chained_filter.yaml
   :language: yaml

`multiple interfaces <https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/chained_filter_controller/test/config/test_multiple_chained_filter.yaml>`_ အတွက်-

.. literalinclude:: ../test/config/test_multiple_chained_filter.yaml
   :language: yaml
