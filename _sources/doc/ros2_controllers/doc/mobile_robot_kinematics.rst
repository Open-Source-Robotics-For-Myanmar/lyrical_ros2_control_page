:github_url: https://github.com/ros-controls/ros2_controllers/blob/{REPOS_FILE_BRANCH}/doc/mobile_robot_kinematics.rst

.. _mobile_robot_kinematics:

ဘီးတပ် Mobile Robot Kinematics
--------------------------------------------------------------

.. _siciliano: https://link.springer.com/book/10.1007/978-1-84628-642-1
.. _modern_robotics: http://modernrobotics.org/

ဤစာမျက်နှာတွင် ဘီးတပ် mobile robots မျိုးစုံ၏ kinematics ကို မိတ်ဆက်ထားသည်။ နောက်ထပ်အခြေခံအတွက် `Siciliano et.al - Robotics: Modelling, Planning and Control <siciliano_>`_ နှင့် `Kevin M. Lynch and Frank C. Park - Modern Robotics: Mechanics, Planning, And Control <modern_robotics_>`_ ကို ကြည့်ပါ။

ဘီးတပ် mobile robots များကို အမျိုးအစားနှစ်မျိုးဖြင့် ခွဲခြားနိုင်သည်-

Omnidirectional robots
  မျဉ်းပြင်ပေါ်တွင် မည်သည့် direction သို့မဆို ချက်ချင်းရွေ့နိုင်သော robots

Nonholonomic robots
  မျဉ်းပြင်ပေါ်တွင် မည်သည့် direction သို့မဆို ချက်ချင်းမရွေ့နိုင်သော robots

Wheel actuators の encoders အသုံးပြု၍ kinematic model ကို forward integration လုပ်ခြင်းကို **odometric localization**၊ **passive localization** သို့မဟုတ် **dead reckoning** ဟုခေါ်သည်။ ဤနေရာတွင် **odometry** ဟုသာ ခေါ်မည်။

Omnidirectional ဘီးတပ် Mobile Robots
.....................................

Omnidirectional Drive Robots using Omni Wheels
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

အောက်ပါအရာသည် omni wheels သုံးလုံး သို့မဟုတ် ပိုများအသုံးပြုသော omnidirectional drive robots の kinematics ကို ရှင်းပြသည်။
`ROS REP 103 <https://reps.openrobotics.org/rep-0103/>`__ 内သတ်မှတ်ထားသော coordinate conventions ကို လိုက်နာသည်။

.. image:: images/omni_wheel_omnidirectional_drive.svg
   :width: 550
   :align: center
   :alt: Omnidirectional Drive Robot using Omni Wheels

* :math:`x_b,y_b` သည် မြေပြင်上 wheel の contact point တွင်ရှိသော robot の body-frame coordinate system ဖြစ်သည်။
* :math:`x_w,y_w` သည် world coordinate system ဖြစ်သည်။
* :math:`v_{b,x},` သည် robot の x-axis 上 linear velocity ဖြစ်သည်။
* :math:`v_{b,y}` သည် robot の y-axis 上 linear velocity ဖြစ်သည်။
* :math:`\omega_{b,z}` သည် robot の z-axis 上 angular velocity ဖြစ်သည်။
* :math:`R` သည် robot の radius / robot の အလယ်နှင့် wheels အကြားအကွာအဝေးဖြစ်သည်။
* Wheel :math:`i` 上 အနီရောင် arrow များသည် ၎င်း၏ rotation :math:`\omega_i` の positive direction ကို ဖော်ပြသည်။
* :math:`\gamma` သည် ပထမ wheel の :math:`x_b` နှင့် ကွာဝေးသော angular offset ဖြစ်သည်။
* :math:`\theta` သည် wheel တစ်လုံးစီအကြား angle ဖြစ်ပြီး wheel အရေအတွက် :math:`n` ဖြင့် အောက်ပါ equation မှ တွက်နိုင်သည်။

.. math::

   \theta = \frac{2\pi}{n}

**Inverse Kinematics**

လိုချင်သော body twist ကို ရရှိရန် wheel の necessary angular velocity ကို အောက်ပါ matrix ဖြင့် တွက်နိုင်သည်-

.. math::

  A =
  \begin{bmatrix}
    \sin(\gamma) & -\cos(\gamma) & -R  \\
    \sin(\theta + \gamma) & -\cos(\theta + \gamma) & -R\\
    \sin(2\theta + \gamma) & -\cos(2\theta + \gamma) & -R\\
    \sin(3\theta + \gamma) & -\cos(3\theta + \gamma) & -R\\
    \vdots & \vdots & \vdots\\
    \sin((n-1)\theta + \gamma) & -\cos((n-1)\theta + \gamma) & -R\\
  \end{bmatrix}

.. math::

  \begin{bmatrix}
    \omega_1\\
    \omega_2\\
    \omega_3\\
    \omega_4\\
    \vdots\\
    \omega_n
  \end{bmatrix} =
  \frac{1}{r}
  A
  \begin{bmatrix}
    v_{b,x}\\
    v_{b,y}\\
    \omega_{b,z}\\
  \end{bmatrix}

ဒီတွင် :math:`\omega_1,\ldots,\omega_n` သည် wheels の angular velocities၊ :math:`r` သည် wheel radius ဖြစ်သည်။
ဤ equations များကို wheel :math:`i` တစ်ခုအတွက် algebraic ပုံစံဖြင့် အောက်ပါအတိုင်း ရေးနိုင်သည်-

.. math::
  \omega_i = \frac{\sin((i-1)\theta + \gamma) v_{b,x} - \cos((i-1)\theta + \gamma) v_{b,y} - R \omega_{b,z}}{r}

**Forward Kinematics**

Robot の body twist ကို matrix :math:`A` の pseudoinverse အသုံးပြု၍ wheel velocities မှ ရယူနိုင်သည်။

.. math::

  \begin{bmatrix}
    v_{b,x}\\
    v_{b,y}\\
    \omega_{b,z}\\
  \end{bmatrix} =
  rA^\dagger
  \begin{bmatrix}
    \omega_1\\
    \omega_2\\
    \omega_3\\
    \omega_4\\
    \vdots\\
    \omega_n
  \end{bmatrix}



Swerve Drive Robots
,,,,,,,,,,,,,,,,,,,

အောက်ပါအရာသည် steering နှင့် driving motors သီးခြားထိန်းချုပ်နိုင်သော swerve modules လေးလုံးပါ omnidirectional drive robots の kinematics ကို ရှင်းပြသည်။ `REP-103 <https://reps.openrobotics.org/rep-0103/>`__ 内 coordinate conventions ကို လိုက်နာသည်။

.. image:: images/swerve_drive.svg
   :align: center
   :alt: Swerve Drive Robot

* :math:`x_b, y_b` သည် robot の geometric center တွင်ရှိသော body-frame coordinate system ဖြစ်သည်။
* :math:`x_w, y_w` သည် world coordinate system ဖြစ်သည်။
* :math:`v_{b,x}` သည် robot の x-axis 上 linear velocity ဖြစ်သည်။
* :math:`v_{b,y}` သည် robot の y-axis 上 linear velocity ဖြစ်သည်။
* :math:`\omega_{b,z}` သည် robot の z-axis 上 angular velocity ဖြစ်သည်။
* :math:`l` သည် wheelbase (front/rear wheels အကြားအကွာအဝေး) ဖြစ်သည်။
* :math:`w` သည် track width (left/right wheels အကြားအကွာအဝေး) ဖြစ်သည်။
* Wheel :math:`i` 上 အနီရောင် arrow များသည် wheel の velocity :math:`v_i` direction ကို ဖော်ပြသည်။

Swerve module :math:`i` တစ်ခုစီ (ပုံမှန်အားဖြင့် front-left, front-right, back-left, back-right) は အလယ်မှ :math:`(l_{i,x}, l_{i,y})` တွင်ရှိသည်-

* Front-left: :math:`(l/2, w/2)`
* Front-right: :math:`(l/2, -w/2)`
* Back-left: :math:`(-l/2, w/2)`
* Back-right: :math:`(-l/2, -w/2)`

**Inverse Kinematics**

position :math:`(l_{i,x}, l_{i,y})` ရှိ module :math:`i` တစ်ခု၏ velocity vector သည်-

.. math::

   \begin{bmatrix}
   v_{i,x} \\
   v_{i,y}
   \end{bmatrix}
   =
   \begin{bmatrix}
   v_{b,x} - \omega_{b,z} l_{i,y} \\
   v_{b,y} + \omega_{b,z} l_{i,x}
   \end{bmatrix}

Wheel velocity :math:`v_i` နှင့် steering angle :math:`\phi_i` များသည်-

.. math::

   v_i = \sqrt{v_{i,x}^2 + v_{i,y}^2}

.. math::

   \phi_i = \arctan2(v_{i,y}, v_{i,x})


**Odometry**

Robot の body twist ကို wheel velocities :math:`v_i` နှင့် steering angles :math:`\phi_i` မှ တွက်သည်။ module တစ်ခုစီ၏ body frame 内 velocity components များသည်-

.. math::

  v_{i,x} = v_i \cos(\phi_i), \quad v_{i,y} = v_i \sin(\phi_i)

Chassis velocities များကို အောက်ပါအတိုင်း တွက်သည်-

.. math::

  v_{b,x} = \frac{1}{4} \sum_{i=0}^{3} v_{i,x}, \quad v_{b,y} = \frac{1}{4} \sum_{i=0}^{3} v_{i,y}

.. math::

  \omega_{b,z} = \frac{\sum_{i=0}^{3} (v_{i,y} l_{i,x} - v_{i,x} l_{i,y})}{\sum_{i=0}^{3} (l_{i,x}^2 + l_{i,y}^2)}



Odometry သည် တွက်ထားသော chassis velocities အသုံးပြု၍ global frame 内 robot の pose (:math:`x`, :math:`y`, :math:`\theta`) ကို update လုပ်သည်။ Global velocities များသည်-

.. math::

   v_{x,\text{global}} = v_{b,x} \cos(\theta) - v_{b,y} \sin(\theta)

.. math::

   v_{y,\text{global}} = v_{b,x} \sin(\theta) + v_{b,y} \cos(\theta)


Nonholonomic ဘီးတပ် Mobile Robots
.....................................

Unicycle model
,,,,,,,,,,,,,,,,

Coordinate systems ကို သတ်မှတ်ရန် (`ROS coordinate frame conventions <https://reps.openrobotics.org/rep-0103/#coordinate-frame-conventions>`__၊ coordinate systems များသည် right-hand rule လိုက်သည်) အောက်ပါ ရိုးရှင်းသော unicycle model ကို စဉ်းစားပါ-

.. image:: images/unicycle.svg
   :width: 550
   :align: center
   :alt: Unicycle

* :math:`x_b,y_b` သည် မြေပြင်上 wheel の contact point တွင်ရှိသော robot の body-frame coordinate system ဖြစ်သည်။
* :math:`x_w,y_w` သည် world coordinate system ဖြစ်သည်။
* :math:`x,y` သည် world coordinate system 内 robot の Cartesian coordinates ဖြစ်သည်။
* :math:`\theta` သည် robot の heading angle၊ ဆိုလိုသည်မှာ world の :math:`x_w`-axis နှင့်နှိုင်းစဉ် robot の :math:`x_b`-axis の orientation ဖြစ်သည်။

အောက်တွင် robot ကို desired body twist ဖြင့် command လုပ်လိုသည်-

.. math::

  \vec{\nu}_b = \begin{bmatrix}
                  \vec{\omega}_{b} \\
                  \vec{v}_{b}
                \end{bmatrix},

ဒီတွင် :math:`\vec{v}_{b}` သည် body-frame 内 robot の linear velocity၊ :math:`\vec\omega_{b}` သည် body-frame 内 robot の angular velocity ဖြစ်သည်။ မြေပြင်အပြား上 steering robots ကို စဉ်းစားသောကြောင့် အောက်ပါ input နှစ်ခုကို ပေးရန် လုံလောက်သည်-

* :math:`v_{b,x}`၊ ဆိုလိုသည်မှာ :math:`x_b` axis direction 内 robot の linear velocity
* :math:`\omega_{b,z}`၊ ဆိုလိုသည်မှာ :math:`x_z` axis 周囲 robot の angular velocity

desired system inputs အဖြစ်။ Unicycle の forward kinematics ကို အောက်ပါအတိုင်း တွက်နိုင်သည်-

.. math::
  \dot{x} &= v_{b,x} \cos(\theta) \\
  \dot{y} &= v_{b,x} \sin(\theta) \\
  \dot{\theta} &= \omega_{b,z}

ပေးထားသော body twist မှ robot の desired commands (wheel speed သို့မဟုတ် steering) တွက်ရန် inverse kinematics ကို ဖွဲ့စည်းမည်။

Differential Drive Robot
,,,,,,,,,,,,,,,,,,,,,,,,

`Siciliano et.al - Robotics: Modelling, Planning and Control <siciliano_>`_ မှ ကိုးကား:

.. code-block:: text

  အတိအကျ unicycle (တစ်လုံးတည်း wheel ပါသော ယာဉ်) သည် static အခြေအနေတွင်
  မျှတမှုပြဿနာကြီးရှိသော robot ဖြစ်သည်။ သို့သော် kinematically unicycle နှင့်
  တူညီပြီး mechanical အရ ပိုတည်ငြိမ်သော ယာဉ်များလည်း ရှိသည်။

ယင်းယာဉ်အမျိုးအစားတစ်ခုမှာ wheel နှစ်လုံးကို တစ်ခုစီ သီးခြား drive လုပ်သော differential drive robot ဖြစ်သည်။

.. image:: images/diff_drive.svg
   :width: 550
   :align: center
   :alt: Differential drive robot

* :math:`w` သည် wheel track (wheel နှစ်လုံးအကြားအကွာအဝေး) ဖြစ်သည်။

**Forward Kinematics**

Differential drive model の forward kinematics ကို အထက်ရှိ unicycle model မှ အောက်ပါအတိုင်း တွက်နိုင်သည်-

.. math::
  v_{b,x} &= \frac{v_{right} + v_{left}}{2} \\
  \omega_{b,z} &= \frac{v_{right} - v_{left}}{w}

**Inverse Kinematics**

လိုချင်သော body twist ကို ရရှိရန် necessary wheel speeds ကို အောက်ပါအတိုင်း တွက်နိုင်သည်-

.. math::

  v_{left} &= v_{b,x} - \omega_{b,z} w / 2 \\
  v_{right} &= v_{b,x} + \omega_{b,z} w / 2


**Odometry**

အထက်ရှိ forward kinematics equations များဖြင့် encoder readings မှ robot の odometry ကို တိုက်ရိုက် တွက်နိုင်သည်။

Car-Like (Bicycle) Model
,,,,,,,,,,,,,,,,,,,,,,,,

အောက်ပါပုံသည် front wheel ကို steering လုပ်နိုင်သော wheel နှစ်လုံးပါ car-like robot ကို ပြသည်။ ဤ model ကို bicycle model ဟုလည်း ခေါ်သည်။

.. image:: images/car_like_robot.svg
   :width: 550
   :align: center
   :alt: Car-like robot

* :math:`\phi` သည် front wheel の steering angle ဖြစ်ပြီး :math:`x_z`-axis 周囲 rotation direction 内 positive ဖြစ်သည်။
* :math:`v_{rear}, v_{front}` သည် rear နှင့် front wheel の velocity ဖြစ်သည်။
* :math:`l` သည် wheelbase ဖြစ်သည်။

wheel များသည် မလျှောဘဲ တိတိ ရွေ့သည်ဟု ယူဆသည်။ ဆိုလိုသည်မှာ wheel の မြေပြင်နှင့်ထိသော point の velocity သုညဖြစ်ပြီး wheel の velocity は wheel axis に perpendicular direction ကို ညွှန်သည်။ **Instantaneous Center of Rotation** (ICR)၊ ဆိုလိုသည်မှာ robot လှည့်သော circle の အလယ်သည် wheel axes に perpendicular ဖြစ်ပြီး wheel の မြေပြင်ဆက်သွယ် point များဖြတ်သော lines の intersection တွင် ရှိသည်။

No-slip condition のအရ wheel နှစ်လုံး၏ velocity は အောက်ပါ constraint ကို လိုက်နာရမည်-

.. math::
  v_{rear} = v_{front} \cos(\phi)

**Forward Kinematics**

Car-like model の forward kinematics ကို အောက်ပါအတိုင်း တွက်နိုင်သည်-

.. math::
  \dot{x} &= v_{b,x} \cos(\theta) \\
  \dot{y} &= v_{b,x} \sin(\theta) \\
  \dot{\theta} &= \frac{v_{b,x}}{l} \tan(\phi)


**Inverse Kinematics**

Steering angle သည် robot の command input တစ်ခုဖြစ်သည်-

.. math::
  \phi = \arctan\left(\frac{l w_{b,z}}{v_{b,x}} \right)


Rear-wheel drive အတွက် rear wheel の velocity သည် robot の ဒုတိယ input ဖြစ်သည်-

.. math::
  v_{rear} = v_{b,x}


Front-wheel drive အတွက် front wheel の velocity သည် robot の ဒုတိယ input ဖြစ်သည်-

.. math::
  v_{front} = \frac{v_{b,x}}{\cos(\phi)}

**Odometry**

အခြေအနေနှစ်မျိုး ခွဲခြားရမည်- rear wheel 上 encoder သို့မဟုတ် front wheel 上 encoder။

Rear wheel အခြေအနေအတွက်-

.. math::
  \dot{x} &= v_{rear} \cos(\theta) \\
  \dot{y} &= v_{rear} \sin(\theta) \\
  \dot{\theta} &= \frac{v_{rear}}{l} \tan(\phi)


Front wheel အခြေအနေအတွက်-

.. math::
  \dot{x} &= v_{front} \cos(\theta) \cos(\phi)\\
  \dot{y} &= v_{front} \sin(\theta) \cos(\phi)\\
  \dot{\theta} &= \frac{v_{front}}{l} \sin(\phi)


Double-Traction Axle
,,,,,,,,,,,,,,,,,,,,,

အောက်ပါပုံသည် rear တွင် သီးခြား traction wheels နှစ်လုံးပါသော wheel သုံးလုံး car-like robot ကို ပြသည်။

.. image:: images/double_traction.svg
   :width: 550
   :align: center
   :alt: Rear တွင် traction wheels နှစ်လုံးပါသော car-like robot

* :math:`w_r` သည် rear axle の wheel track ဖြစ်သည်။

**Forward Kinematics**

Forward kinematics သည် အထက်ရှိ car-like model နှင့် အတူတူဖြစ်သည်။

**Inverse Kinematics**

Robot の turning radius သည်-

.. math::
  R_b = \frac{l}{\tan(\phi)}

Skidding မဖြစ်စေရန် rear wheels の velocity များသည် အောက်ပါအခြေအနေများကို လိုက်နာရမည်-

.. math::
  v_{rear,left} &= v_{b,x}\frac{R_b - w_r/2}{R_b}\\
  v_{rear,right} &= v_{b,x}\frac{R_b + w_r/2}{R_b}

**Odometry**

Traction axle の encoder measurements နှစ်ခုမှ :math:`v_{b,x}` တွက်ချက်ခြင်းသည် overdetermined ဖြစ်သည်။
Slip မရှိဘဲ encoders သည် ideal ဖြစ်ပါက-

.. math::
   v_{b,x} = v_{rear,left} \frac{R_b}{R_b - w_r/2} =  v_{rear,right} \frac{R_b}{R_b + w_r/2}

ဖြစ်သည်။ သို့သော် ပိုခိုင်မာသော solution ရရန် နှစ်ခုလုံး၏ ပျမ်းမျှကိုယူသည်-

.. math::
   v_{b,x} = 0.5 \left(v_{rear,left} \frac{R_b}{R_b - w_r/2} + v_{rear,right} \frac{R_b}{R_b + w_r/2}\right).


Ackermann Steering
,,,,,,,,,,,,,,,,,,,,,

အောက်ပါပုံသည် front 内 steering wheels နှစ်လုံး သီးခြားပါသော wheel လေးလုံး robot ကို ပြသည်။

.. image:: images/ackermann_steering.svg
   :width: 550
   :align: center
   :alt: Front တွင် steering wheels နှစ်လုံးပါသော car-like robot

* :math:`w_f` သည် kingpins နှစ်ခုအကြား တိုင်းတာသော front axle の wheel track ဖြစ်သည်။

Front wheels လျှောမသွားစေရန် steering angles များ တူညီ၍မရပါ။
ဒါကို **Ackermann steering** ဟုခေါ်သည်။

.. note::
  Ackermann steering ကို `front wheels နှစ်လုံးအကြား mechanical linkage <https://en.wikipedia.org/wiki/Ackermann_steering_geometry>`__ ဖြင့်လည်း ရရှိနိုင်သည်။ ဤကိစ္စတွင် robot に steering input တစ်ခုသာရှိပြီး front wheels の steering angles ကို mechanically coupled လုပ်သည်။ inverse kinematics သည် အထက်ရှိ car-like model နှင့် အတူတူဖြစ်သည်။

**Forward Kinematics**

Forward kinematics သည် အထက်ရှိ car-like model နှင့် အတူတူဖြစ်သည်။

**Inverse Kinematics**

Robot の turning radius သည်-

.. math::
  R_b = \frac{l}{\tan(\phi)}

Skidding မဖြစ်စေရန် front wheels の steering angles များသည် အောက်ပါအခြေအနေကို လိုက်နာရမည်-

.. math::
  \phi_{left} &= \arctan\left(\frac{l}{R_b - w_f/2}\right) = \arctan\left(\frac{2l\sin(\phi)}{2l\cos(\phi) - w_f\sin(\phi)}\right)\\
  \phi_{right} &= \arctan\left(\frac{l}{R_b + w_f/2}\right) = \arctan\left(\frac{2l\sin(\phi)}{2l\cos(\phi) + w_f\sin(\phi)}\right)

**Odometry**

Steering axle の angle measurements နှစ်ခုမှ :math:`\phi` တွက်ခြင်းသည် overdetermined ဖြစ်သည်။
Slip မရှိဘဲ measurements ideal ဖြစ်ပါက-

.. math::
    \phi = \arctan\left(\frac{l\tan(\phi_{left})}{l + w_f/2 \tan(\phi_{left})}\right) = \arctan\left(\frac{l\tan(\phi_{right})}{l - w_f/2 \tan(\phi_{right})}\right)

ဖြစ်သည်။ ပိုခိုင်မာသော solution ရရန် နှစ်ခုလုံး၏ ပျမ်းမျှကိုယူသည်-

.. math::
    \phi = 0.5 \left(\arctan\left(\frac{l\tan(\phi_{left})}{l + w_f/2 \tan(\phi_{left})}\right) + \arctan\left(\frac{l\tan(\phi_{right})}{l - w_f/2 \tan(\phi_{right})}\right)\right).

Traction ပါသော Ackermann Steering
,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

အောက်ပါပုံသည် front တွင် steering wheels နှစ်လုံး သီးခြား steering/l drive လုပ်နိုင်သော wheel လေးလုံး car-like robot ကို ပြသည်။

.. image:: images/ackermann_steering_traction.svg
   :width: 550
   :align: center
   :alt: Front တွင် သီးခြား steering နှင့် drive လုပ်နိုင်သော wheels နှစ်လုံးပါသော car-like robot

* :math:`d_{kp}` သည် kingpin မှ front wheel の မြေပြင်အဆက် point အထိအကွာအဝေးဖြစ်သည်။

**Forward Kinematics**

The forward kinematics is the same as the car-like model above.

**Inverse Kinematics**

Front wheels မလျှောစေရန် front wheels の velocity များ တူညီ၍မရပါ၊

.. math::
  \frac{v_{front,left}}{R_{left}} = \frac{v_{front,right}}{R_{right}} = \frac{v_{b,x}}{R_b}

robot の turning radius နှင့် left/right front wheel များအတွက်-

.. math::
  R_b       &= \frac{l}{\tan(\phi)} \\
  R_{left}  &= \frac{l-d_{kp}\sin(\phi_{left})}{\sin(\phi_{left})}\\
  R_{right} &= \frac{l+d_{kp}\sin(\phi_{right})}{\sin(\phi_{right})}.

၎င်းသည် အောက်ပါ inverse kinematics equations ဖြစ်စေသည်-

.. math::
  v_{front,left} &= \frac{v_{b,x}(l-d_{kp}\sin(\phi_{left}))}{R_b\sin(\phi_{left})}\\
  v_{front,right} &= \frac{v_{b,x}(l+d_{kp}\sin(\phi_{right}))}{R_b\sin(\phi_{right})}

front wheels の steering angles များကို အထက်ရှိ Ackermann steering equations မှယူသည်။

**Odometry**

Traction axle の encoder measurements နှစ်ခုမှ :math:`v_{b,x}` တွက်ချက်ခြင်းသည် ထပ်မံ overdetermined ဖြစ်သည်။
Slip မရှိဘဲ encoders ideal ဖြစ်ပါက-

.. math::
   v_{b,x} = v_{front,left} \frac{R_b\sin(\phi_{left})}{l-d_{kp}\sin(\phi_{left})} =  v_{front,right} \frac{R_b\sin(\phi_{right})}{l+d_{kp}\sin(\phi_{right})}

ဖြစ်သည်။ ပိုခိုင်မာသော solution ရရန် နှစ်ခုလုံး၏ ပျမ်းမျှကိုယူသည်-

.. math::
   v_{b,x} = 0.5 \left( v_{front,left} \frac{R_b\sin(\phi_{left})}{l-d_{kp}\sin(\phi_{left})} +  v_{front,right} \frac{R_b\sin(\phi_{right})}{l+d_{kp}\sin(\phi_{right})}\right).
