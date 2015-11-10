REMODE assumes the pose of the camera to be known.

The Semi-Direct Monocular Visual Odometry (SVO) can be used to estimate the pose of a calibrated camera from a live image stream. The approach is described in the paper: 

http://rpg.ifi.uzh.ch/docs/ICRA14_Forster.pdf

An open source implementation is available here:

https://github.com/uzh-rpg/rpg_svo

Please refer to the documentation for instructions on how to build and run the code.

> __NOTE__: please make sure you read the license conditions accompanying the source code.

The ROS node running the REMODE pipeline subscribes to the topic

    /svo/dense_input
