#Husqvarna AC 220 Base

The Husqvarna AC 220 Automower is an autonomous lawnmower.
It is designed to traverse outdoor terrain and has 10 inch diameter wheels.
It is a differential drive system with two large casters.
Below is a picture of the robot without the exterior shell.
It has a round port that could be used as an access panel, and a place for a control panel.
When assembled, I believe the system to be somewhat waterproof.

![Husqvarna 220 AC without cover](https://github.com/victoriarobotics/victoria_docs/blob/master/images/husq_ac_220/20161115_174148.jpg)

The LCD control panel can be removed.

![Husqvarna 220 AC without lcd](https://github.com/victoriarobotics/victoria_docs/blob/master/images/husq_ac_220/20161115_174012.jpg)

Inside I've removed all of the electronics except for one motor at the moment.
There is plenty of space to add batteries and electronics.
I've removed everything we can't use and the result weighs 7.5 lbs.

![Husqvarna 220 AC without top]
(https://github.com/victoriarobotics/victoria_docs/blob/master/images/husq_ac_220/20161115_173433.jpg)

![Husqvarna 220 AC without top]
(https://github.com/victoriarobotics/victoria_docs/blob/master/images/husq_ac_220/20161115_173442.jpg)

Unfortunately we can't use the motors that come with the robot because they are BLDC and someone would have to
engineer a controller that could read the hall effect sensors.
It's not impossible, but I doubt it's the shortest path.

![Wheel Assembly, assembled]
(https://github.com/victoriarobotics/victoria_docs/blob/master/images/husq_ac_220/20161115_173827.jpg)

Fortunately, the wheel assembly comes apart easily enough and a different motor can be installed.
With the proposed [ServoCity Motor](https://www.servocity.com/45-rpm-hd-premium-planetary-gear-motor-w-encoder) the 6 mm motor shaft can easily be adapted to the required 8 mm wheel hub. The mounting holes for the ServoCity motor matches the existing hole pattern on the Husqvarva chassis.

![Wheel Assembly, exploded]
(https://github.com/victoriarobotics/victoria_docs/blob/master/images/husq_ac_220/20161115_173815_001.jpg)

Interestingly, the platform comes with several hall effect based bump sensors, which maybe we could utilize.
Below the switch is not actuated.
![Bumper switch, normal]
(https://github.com/victoriarobotics/victoria_docs/blob/master/images/husq_ac_220/20161115_174258_s.jpg)

And here the switch is actuated.
![Bumper switch, active]
(https://github.com/victoriarobotics/victoria_docs/blob/master/images/husq_ac_220/20161115_174302_s.jpg)