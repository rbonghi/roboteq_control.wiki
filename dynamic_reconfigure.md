Using the dynamic reconfigure you can setup your Roboteq board in a simple way.

Open a terminal and run the Roboteq driver:
```bash
roslaunch roboteq_control roboteq.launch
```

In a second terminal run
```bash
rosrun dynamic_reconfigure reconfigure_gui
```

The output you will be look like this picture

![roboteq_control](https://github.com/rbonghi/roboteq_control/wiki/images/dynamic_reconfigure.png)