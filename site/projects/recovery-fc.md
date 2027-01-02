**[DukeAero Guided Recovery Flight Computer                       09/2026 - present]**

As a new member of [DukeAero](https://dukerocketry.com/), the rocketry team at Duke University, I have been
responsible for re-designing the guided recovery computer, one of three flight
computers in the rocket. Its purpose is twofold: first, it controls the descent
of the rocket to a roughly helical path by steering a set of parachutes in
response to real-time sensor data; and secondly, the same sensors are used to
estimate the path of descent to track the location where the rocket lands and
enable the team to efficiently recover it.

#[
!![PCB](/img/guided-fc/top.png)[39]  !![PCB](/img/guided-fc/bot.png)[39]
]#
*[3D rendering of the PCB I designed. Silkscreen art inspired by Deltarune.
--------------------------------------------------------------------------------]*

The new board features an STM32H723 processor; a new set of sensors for
positional calculations, including an IMU (ISM6HG256XTR) with integrated low-g
and high-g accelerometers, a magnetometer (MMC5983MA), and a barometer (BMP585);
a U-Blox NEO-M9N GPS for use in test flights (the +[https://www.esrarocket.org]International Rocket
Engineering Competition, or IREC, where the team competes each summer+[endurl], disallows
the use of GPS as the primary method of recovery during competition); as well as
connectors for the power delivery board, a small camera (Runcam Thumb 2), and
the servos that control the drogue parachute.

This latest version of the guided recovery computer improves over last year's,
reducing the total board area while providing greater computational
capabilities by upgrading from the Teensy 4.1 to the new STM32 chip. It also
packs a redundant set of each of the sensors to help correct for measurement
error and to minimize the impact of a sensor failure. The specific sensors used
are also new, chosen to be more accurate and resistant to the harsh conditions
sustained during flight. Further, by separating the power delivery circuits onto
their own PCB which stacks on top of the flight computer via the 2x20 connector
in the middle, we protect the main computer from interference and/or damage in
the event the power delivery circuits fail.

#[
!![PCB](/img/guided-fc/f-cu.png)[26] !![PCB](/img/guided-fc/in-cu.png)[26] !![PCB](/img/guided-fc/b-cu.png)[26]
]#
*[The three signal-carrying layers of the PCB. The third layer (center) serves
primarily as the power plane, carrying high-current 7.4V signals to each of the
servos and providing 3.3V for the recovery computer's main logical components
elsewhere. The second layer (not pictured) is designated as the ground plane.
Most logical signals are restricted to the top (left) and bottom (right). The
entire board was hand-routed by myself.
--------------------------------------------------------------------------------]*

These changes are designed to improve the responsiveness of the recovery system,
which will help to improve the overall accuracy of the estimated position of the
rocket throughout its descent as well as enabling more precise control of the
drogue parachute. Enabled by these improvements, we are hoping to further
control the descent of the rocket so that it lands back on the launch pad -- a
difficult challenge, considering that a rocket descending from 30,000 feet in
the air can travel quite far even with a guided recovery system.

I am currently working on assembling and testing this first revision of the PCB,
including electrical testing of both the flight computer and power delivery
board, and integration with hardware-in-the-loop simulations.

[<<< Go back](/projects)