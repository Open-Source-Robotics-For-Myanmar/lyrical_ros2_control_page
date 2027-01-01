:github_url: https://github.com/ros-controls/ros2_control/blob/{REPOS_FILE_BRANCH}/hardware_interface/doc/joint_limiting.rst

.. _joint_limiting:


ros2_control အတွက် Joint Limiting
---------------------------------------------------------

ros2_control သည် hardware interface မျိုးစုံအတွက် joint limit ကို ကိုင်တွယ်ရန် mechanism အမျိုးမျိုးကို ပေးသည်။

Joint Limit ကို ဖွင့်ခြင်း
#####################

ros2_control တွင် joint limit ကိုင်တွယ်ခြင်းကို ထိန်းချုပ်ရန် နည်းလမ်းများစွာရှိသည်။

* Hardware component အားလုံး၏ interface အားလုံးအတွက် ``ros2_control_node`` parameter ``enforce_command_limits`` ဖြင့် globally ဖွင့်ခြင်း၊ အသေးစိတ်ကို :ref:`ဒီနေရာ <doc/ros2_control/controller_manager/doc/userdoc:parameters>` တွင် ကြည့်ပါ။
* Joint တစ်ခု၏ interface အားလုံးအတွက်

  .. code-block:: xml

      <joint name="joint1">
        ...
        <limits enable="false"/>
        ...
      </joint>
* Joint တစ်ခု၏ interface တစ်ခုတည်းအတွက်

  .. code-block:: xml

      <joint name="joint1">
        ...
        <command_interface name="position">
          <limits enable="false"/>
        </command_interface>
        ...
      </joint>

Interface တစ်ခုအတွက် joint limit ကို ဖွင့်ထားပါက controller_manager သည် startup အချိန်တွင် အောက်ပါအတိုင်း message ကို print လုပ်မည်။

  .. code-block:: text

    [controller_manager]: Using JointLimiter for joint 'joint1' in hardware 'RRBot' : '  has position limits: true [-1, 1]
    [ros2_control_node-1]   has velocity limits: true [1]
    [ros2_control_node-1]   has acceleration limits: false [nan]
    [ros2_control_node-1]   has deceleration limits: false [nan]
    [ros2_control_node-1]   has jerk limits: false [nan]
    [ros2_control_node-1]   has effort limits: true [100]
    [ros2_control_node-1]   angle wraparound: true'

Limit Configuration
########################
tba

Limiter Algorithm များ၏ ဖော်ပြချက်
######################################
tba
