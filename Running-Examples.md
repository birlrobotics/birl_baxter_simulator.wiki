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

  **1. Pick and Place task using _move_to_angles_ function in Baxter API**
```bash
rosrun birl_sim_examples pick_nce_srv_server.py 
rosrun birl_sim_examples pick_n_place_srv_client_smach.py
```

  **2. Random Pose of Pick and Place task using _move_to_angles_ function in Baxter API**
```bash
rosrun birl_sim_examples pick_nce_srv_server.py 
rosrun birl_sim_examples pick_n_place_srv_client_random_smach.py
```
  **3. Pick and Place task using _action lib_ provided by _baxter sdk_**
```bash
rosrun baxter_interface joint_trajectory_action_server.py
rosrun birl_sim_examples pick_n_place_joint_trajectory_smach.py 
```

  **4. Pick and Place for HMM analysis project**
```bash
rosrun baxter_interface joint_trajectory_action_server.py
rosrun birl_sim_examples pick_n_place_with_4_states_using_joint_trajectory_server_and_smach_with_recovery.py 

```

   This is the scripts related to the Pick and Place with HMM anomaly detection, you can find more info: [HMM](https://github.com/birlrobotics/HMM)








