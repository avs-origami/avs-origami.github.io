**[Sparsification of Dynamic Graphs in Robotic Exploration        04/2024 - present]**

This project presents a transformer-based framework trained with Proximal Policy
Optimization (PPO) to prune dynamic graphs used in autonomous robotic
exploration algorithms. Our approach improves exploration efficiency by up to
2.1 percentage points and halves runtimes, and generalizes to highly varied and
complex environments and long-horizon exploration tasks, while reducing the size
of the exploration graph by 96% compared to baselines.

![system diagram](/img/expbot/system_diagram.png)
*[System diagram of our proposed framework for pruning exploration graphs.
--------------------------------------------------------------------------------]*

The work builds off [my previous project](/projects/robot-exploration-rrt.html), in which I designed an RRT-based
robotic exploration algorithm that enables a simulated robot to explore an
unknown environment through a frontier-based method. The experiments I
conducted in this project were based on the algorithm and simulation
environment developed for this project.

![#noclick](/img/expbot/combined.gif)
*[Demonstration of of exploration using our framework (right) contrasted with
the original exploration algorithm developed in [my previous project](/projects/robot-exploration-rrt.html) (left) and
exploration under random pruning of the RRT (center). Observe that only our
approach maintains the sensible geometric structure of the original RRT while
containing far fewer nodes in total.
--------------------------------------------------------------------------------]*

I am currently aiming to publish this research at a top robotics conference
through the workshops. A [preprint of the paper is available on arXiv](https://arxiv.org/abs/2604.16509), and the
[code repository and demos can also be found on GitHub](https://github.com/avs-origami/graphsparse).

[<<< Go back](/projects)