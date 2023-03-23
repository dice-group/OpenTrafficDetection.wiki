Installing the environment on Jetson TX2 automatically.

To install all the Jetson dependencies, you gonna need a Host PC with Ubuntu 20.04 or lower installed (preferably 18.04). Ubuntu 22.04 is not supported.
All the setup (CUDA, cuDNN and drivers) will be done automatically by the SDK manager.

1 - Download the SDK Manager on the Host PC. A Nvidia account is required. https://developer.nvidia.com/nvidia-sdk-manager

2 - Start the Jetson board on recovery mode. The board will light it up, but should not display video.
Press and hold the two bottons as displayed on the image below:

<img src="https://github.com/dice-group/VEP/raw/master/readme_files/start_board.jpg" />

3 - Plug the microusb cable on the board and connect into the Host PC. Start the SDK Manager. If everything was done right, it should
detect the board as described by the image below. You can deselect 'Host Machine' in 'Hardware Configuration'. Make sure that the 'Target Operating System' is no higher than 4.6.1 as the camera driver does not support higher versions. Now you can contniue to Step 02 in the SDK Manager.

<img src="https://github.com/dice-group/VEP/raw/master/readme_files/step01.png" />

4 - On Step 02, select all the components:

<img src="https://github.com/dice-group/VEP/raw/master/readme_files/step02.png" />

5 - Proceed and wait for the installation to be finished.
The board will boot up after the OS installation to configure the user.
DO NOT CLOSE THE SDK MANAGER.

After 15 minutes you have to use the GUI of the Jetson board. For this, display, keyboard and mouse are required.
You will be asked to create a linux user. It is recommended to use the username `jetson`.
The SDK manager will require a valid user and password from the OS installed on the board in order to install Cuda, cuDNN and additional drivers.

6 - After everything is finished, execute the [install_opencv_jetson_tx2.sh](https://github.com/dice-group/VEP/blob/master/install_opencv_jetson_tx2.sh) to build opencv with Cuda and Cudnn for the TX2 board.

7 - Next you will have to install the camera drivers and fine-tune the camera properties following the steps on [Installation of Camera Drivers on the Jetson Board and fine tuning of camera](https://github.com/dice-group/OpenTrafficDetection/wiki/Installation-of-Camera-Drivers-on-the-Jetson-Board-and-fine-tuning-of-camera).