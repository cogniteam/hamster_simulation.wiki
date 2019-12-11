# 1. Create a Simulation Job
1. Click on **Simulation Job** and then press on **Create simulation job**
2. Choose how many **time** your simulation needs (e.g. _15minutes_)
3. Choose ROS disto - _ROS kinetic_
4. Create an IAM role - **Create new role**. Write role name (e.g. _hamsterIAM_).
5. Press on **Next**
6. Select **None** for robot application and confirm by pressing **Next**
7. Choose **hamster-sim** simulation application
8. In **launch package name**, type:
`hamster_vehicle_gazebo`<br>
and in **launch file**:
`hamster_multi_vehicle.launch`<br>
9. Press **Next**
10. **Review** your simulation job, then press **Create**
11. Wait for green **running** label
