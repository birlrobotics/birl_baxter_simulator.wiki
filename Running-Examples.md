# Running Examples
## Pick and Place(PNP) tasks for Baxter

- Open the simulation environment for baxter Pick and Place task.

````
roslaunch birl_baxter_description pick_n_place_box_gazebo.launch
````
![baxter](https://github.com/birlrobotics/birl_baxter_common/blob/master/media/full.png)


1.Pick and Place task using _move_to_angles_ function in Baxter API

````
rosrun birl_sim_examples pick_nce_srv_server.py 
rosrun birl_sim_examples pick_n_place_srv_client_smach.py
````

