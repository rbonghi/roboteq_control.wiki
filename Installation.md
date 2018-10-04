# Install ROS
1) Follow the instruction on ROS wiki
 * [kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu)
 * [melodic](http://wiki.ros.org/melodic/Installation/Ubuntu)
2) Setup ROS workspace
```bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/
catkin_make
```
after that add on the bashrc the new line:
```bash
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
# Install Roboteq package
1) clone the "roboteq_control" package into the catkin source directory and download all required ROS packages
```bash
cd ~/catkin_ws/src
git clone https://github.com/rbonghi/roboteq_control.git
rosdep install -y --from-paths src --ignore-src --rosdistro $ROS_DISTRO
```
2) go back to the catkin root directory and compile the project
```bash
cd ~/catkin_ws
catkin_make
```