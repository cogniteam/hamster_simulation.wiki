# 1. Create a simulation application
1. Go back to [RoboMaker dashboard](console.aws.amazon.com/robomaker)
2. Click on **Simulation application** and press on **Create simulation application**
3. Give a name (e.g. _hamster-sim_)
4. Choose ROS distibution - _ROS Kinetic_
5. Choose Simulation software suite - _Gazebo 7_
6. Go to **sources** and add your source path, it should be something like:<br>
`s3://bucket-source/output.tar`<br>
***NOTE***: edit bucket-source with your bucket name
5. Press on **Create**
