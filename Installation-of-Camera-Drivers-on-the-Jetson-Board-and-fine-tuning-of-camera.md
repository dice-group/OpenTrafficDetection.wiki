To install the camera drivers, please use the precompiled binaries.


1- Extract [AlliedVision_NVidia_L4T_32.7.1_4.0.0~g.tar.gz](https://hobbitdata.informatik.uni-leipzig.de/VEP/camera%20drivers/AlliedVision_NVidia_L4T_32.7.1_4.0.0~g.tar.gz) on the Jetson board.

2- Run the installation script.

3- Upon being prompted, select the `2 cameras` option.

4 - After the installation is finished, reboot the board.



If the precompiled binaries do not work, you can recompile the binaries following the Method B of https://github.com/alliedvision/linux_nvidia_jetson 
This method needs a host device with Ubuntu.


After installing the camera drivers, the camera can now be used. But it may need some fine-tuning to make it properly functional. Following steps may be followed to install the V4L2 Viewer by Nvidia to optimize the camera output.


1 - Extract [V4L2Viewer.tar.xz](https://github.com/dice-group/OpenTrafficDetection/blob/master/V4L2Viewer.tar.xz) on the Jetson board. 

2 - If the precompiled binaries do not work, you can recompile the binaries following the Method B of https://github.com/alliedvision/V4L2Viewer

3 - Upon successful installation, open the software and click on the mounted camera in the camera list.

4 - In case of the camera not showing up on the list, check the camera connections and reboot the board. This software is still in its early stages and has a few issues that are still being worked on. Using any other software that access the camera before using V4L2 will result in this software not detecting the camera, but a reboot will fix this issue.

5 - When the camera is clicked on, many camera and driver features are shown in the software. You can read up more about them from https://www.alliedvision.com/en/support/technical-documentation/alvium-csi-2-documentation

6 - One set of parameters that worked perfectly has been shown in the image below:

<img src="https://github.com/dice-group/OpenTrafficDetection/blob/master/readme_files/V4L2_screenshot.png" /> 


 

