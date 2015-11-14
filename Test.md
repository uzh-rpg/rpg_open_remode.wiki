Download the test dataset

    cd $MY_WORKSPACE/rpg_open_remode
    wget http://rpg.ifi.uzh.ch/datasets/remode_test_data.zip
    unzip remode_test_data.zip

Specify the path to the test data by setting the environment variable

    export RMD_TEST_DATA_PATH=$MY_WORKSPACE/rpg_open_remode/test_data

If you built without ROS, just execute

    cd $MY_WORKSPACE/rpg_open_remode/build
    ./all_tests
    
Otherwise

    cd $MY_CATKIN_WORKSPACE/devel/lib/open_remode
    ./all_tests

You can now run REMODE on the test data. Specify the path to the test data:

    export RMD_TEST_DATA_PATH=$MY_WORKSPACE/rpg_open_remode/test_data

In case you did not build the ROS node, just execute the following:

    cd $MY_WORKSPACE/rpg_open_remode/build
    ./dataset_main
    
For the ROS build, a launch file is provided to start the REMODE ROS node. Update your ROS package path and launch the REMODE node:

    source cd $MY_CATKIN_WORKSPACE/devel/setup.sh
    roslaunch open_remode dataset.launch

The REMODE node publishes the resulting depthmap as a 32FC1 image. You can visualize it by running `image_view` and subscribing to the `remode/depth` topic:

    rosrun image_view image_view image:=/remode/depth

A point cloud is also published for every reference frame. You can visualize it in RVIZ, by subscribing to the topic `remode/pointcloud`. The file `open_remode.rviz` is a simple RVIZ configuration. Run RVIZ as follows:

    rosrun rviz rviz -d $MY_CATKIN_WORKSPACE/src/rpg_open_remode/open_remode.rviz
    
A node is provided to publish the test dataset. Run it by executing

    rosrun open_remode dataset_publisher