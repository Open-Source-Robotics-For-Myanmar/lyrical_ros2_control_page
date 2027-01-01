:github_url: https://github.com/ros-controls/topic_based_hardware_interfaces/blob/{REPOS_FILE_BRANCH}/doc/index.rst

topic_based_hardware_interfaces
###############################

.. include:: ../joint_state_topic_hardware_interface/README.md
   :parser: myst_parser.sphinx_

joint_command_topic_hardware_interface
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
.. include:: ../joint_command_topic_hardware_interface/README.md
   :parser: myst_parser.sphinx_

cm_topic_hardware_component
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
controller_manager topic System သည် ``pal_statistics_msgs::msg::StatisticsNames`` နှင့် ``pal_statistics_msgs::msg::StatisticsValues`` အမျိုးအစားရှိ topic များကို subscribe လုပ်ပြီး လက်ခံရရှိသော တန်ဖိုးများ (ရှိပါက) ကို state interface သို့ သတ်မှတ်ပေးသော ros2_control ``hardware_interface::SystemInterface`` ကို implement လုပ်သည်။

မူလသတ်မှတ်ချက်အရ ros2_control controller manager သည် ဤ topic များကို ``/controller_manager/introspection_data/names`` နှင့် ``/controller_manager/introspection_data/values`` သို့ publish လုပ်သည်။

ဤ component သည် ROS bag များကို ပြန်လည်ဖွင့်နိုင်ရန်နှင့် hardware component တစ်ခု၏ state များကို ros2_control stack ထဲသို့ ထည့်ပေးနိုင်ရန် ဖြစ်သည်။
ဥပမာ၊ အောက်ပါနည်းဖြင့် ဤ topic နှစ်ခုကို extract လုပ်ရန် ``ros2bag`` CLI ကို အသုံးပြုပါ-

.. code:: bash

  ros2 bag play <bag_file> \
    --topics /controller_manager/introspection_data/names /controller_manager/introspection_data/values \
    --remap /controller_manager/introspection_data/names:=/<hardware_component_name>/names\
            /controller_manager/introspection_data/values:=/<hardware_component_name>/values

ဤ setup ဖြင့် သင့် OS၏ လက်ရှိအချိန်ကို အသုံးပြုပြီး ROS bag မှ publish မလုပ်ကြောင်း မှတ်သားပါ။
Playback အမြန်နှုန်းကို ထိန်းချုပ်လိုပါက အောက်ပါ command ကို run ပါ-

* ``--ros-args -p --use_sim_time:=true`` ဖြင့် သင့် ros2_control_node ကို run ပါ
* ဥပမာအနေဖြင့် ``--rate`` နှင့် ``--clock`` ရွေးချယ်မှုများကို အသုံးပြုပါ

  .. code:: bash

    ros2 bag play <bag_file> --rate 2.0 --clock 100 \
      --topics /controller_manager/introspection_data/names /controller_manager/introspection_data/values \
      --remap /controller_manager/introspection_data/names:=/<hardware_component_name>/names\
              /controller_manager/introspection_data/values:=/<hardware_component_name>/values

ROS subscriber များ
--------------------
* /<hardware_component_name>/names: ``pal_statistics_msgs::msg::StatisticsNames``
* /<hardware_component_name>/values:  ``pal_statistics_msgs::msg::StatisticsValues``

URDF ရှိ ros2_control အပိုင်း
----------------------------

.. code:: xml

  <ros2_control name="hardware_component_name" type="system">
    <hardware>
      <plugin>cm_topic_hardware_component/CMTopicSystem</plugin>
    </hardware>
    <joint name="joint_1">
      <command_interface name="position"/>
      <state_interface name="position">
        <param name="initial_value">0.2</param>
      </state_interface>
      <state_interface name="velocity"/>
    </joint>
    <joint name="joint_2">
      <command_interface name="position"/>
      <state_interface name="position">
        <param name="initial_value">0.3</param>
      </state_interface>
      <state_interface name="velocity"/>
    </joint>
    <joint name="joint_3">
      <command_interface name="position"/>
      <state_interface name="position">
        <param name="initial_value">0.1</param>
      </state_interface>
      <state_interface name="velocity"/>
    </joint>
  </ros2_control>
