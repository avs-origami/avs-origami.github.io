**[DukeAero Guided Recovery Flight Computer                       09/2026 - present]**

As a new member of [DukeAero](https://dukerocketry.com/), the rocketry team at Duke University, I have been
responsible for designing the guided recovery computer, one of three flight
computers in the rocket, which controls the descent of the rocket by steering
a set of parachutes in response to real-time sensor data.

#[
!![PCB](/img/guided-fc/top.png)[39]  !![PCB](/img/guided-fc/bot.png)[39]
]#
*[3D rendering of the PCB I designed. Silkscreen art inspired by Deltarune.
--------------------------------------------------------------------------------]*

This latest version of the guided recovery computer improves over last year's,
reducing the total board area while providing greater computational
capabilities. It also packs a redundant set of sensors to help correct for
measurement error and to minimize the impact of a sensor failure. Further,
the power delivery circuits are separated onto their own PCB which stacks on top
of the flight computer via the 2x20 connector in the middle, protecting the
main computer from interference and/or damage in the event of a failure in the
power delivery circuits.

Assembly and testing of this first revision of boards is currently underway.

[<<< Go back](/projects)