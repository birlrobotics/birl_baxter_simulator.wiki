# Running Examples
## Pick and Place(PNP) tasks for Baxter

- Open the simulation environment for baxter Pick and Place task.

   ```bash
   roslaunch birl_baxter_description pick_n_place_box_gazebo.launch
   ```
![baxter](https://github.com/birlrobotics/birl_baxter_common/blob/master/media/full.png)

   It is using smach framework,so you can visualize the graph of smach by type:
   
```bash
rosrun smach_viewer smach_viewer 
```
![smach](https://github.com/birlrobotics/birl_baxter_common/blob/master/media/smach_viewer.png)

   if u haven't install smach yet, you can get it by:

```
sudo apt-get install ros-indigo-smach*
```


1. Pick and Place task using _move_to_angles_ function in Baxter API 
```bash
rosrun birl_sim_examples pick_nce_srv_server.py 
rosrun birl_sim_examples pick_n_place_srv_client_smach.py
```

..1. Random Pose of Pick and Place task using _move_to_angles_ function in Baxter API
```bash
rosrun birl_sim_examples pick_nce_srv_server.py 
rosrun birl_sim_examples pick_n_place_srv_client_random_smach.py
```
..1. Pick and Place task using _action lib_ provided by _baxter sdk_
```bash
rosrun baxter_interface joint_trajectory_action_server.py
 rosrun birl_sim_examples pick_n_place_joint_trajectory_smach.py 
```

1. First ordered list item
2. Another item

⋅⋅* Unordered sub-list. 
1. Actual numbers don't matter, just that it's a number
⋅⋅1. Ordered sub-list
4. And another item.

⋅⋅⋅You can have properly indented paragraphs within list items. Notice the blank line above, and the leading spaces (at least one, but we'll use three here to also align the raw Markdown).

⋅⋅⋅To have a line break without a paragraph, you will need to use two trailing spaces.⋅⋅
⋅⋅⋅Note that this line is separate, but within the same paragraph.⋅⋅
⋅⋅⋅(This is contrary to the typical GFM line break behaviour, where trailing spaces are not required.)






