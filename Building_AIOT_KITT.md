Welcome to the **AIOT_KITT** Wiki!  
  
Here to share with you my personal hands-on experiences, problem-solving and findings that I learned from [NVIDIA Jetson Nano's](https://developer.nvidia.com/embedded/jetson-nano-developer-kit) major repositories created by [NVIDIA AI IOT](https://github.com/NVIDIA-AI-IOT) and [dusty_nv](https://github.com/dusty-nv)!  
  
Here they are:  
[JetBot](https://github.com/NVIDIA-AI-IOT/jetbot)  
[Jetson Inference](https://github.com/dusty-nv/jetson-inference)  
[JetBot ROS](https://github.com/dusty-nv/jetbot_ros)  
  
If you also run into any issues, [feel free to share your thoughts or solutions here](https://github.com/tsuixc/AIOT_KNIGHT_RIDER/issues)!    
  

> _PS. Please note that I follow official instructions (dusty_nv's repos) step by step, the information below only highlight the issues that I had as reminders._
### Phase I: Building JetBot  
1. [Bill of Materials](https://github.com/NVIDIA-AI-IOT/jetbot/wiki/bill-of-materials):Buy everything you need to build JetBot!  
    * Camera module: Jetson Nano doesn't support Raspberry pi V1.
2. Follow the [hardware setup](https://github.com/NVIDIA-AI-IOT/jetbot/wiki/hardware-setup)
    * Step 10-2, pretty tough! Make sure you solder every pins without burning the PiOLED screen. 
    * Step 5, remember to flip the red and black wires (just different from the reference photo), or you'll get a backward car.
3. Follow the [software setup](https://github.com/NVIDIA-AI-IOT/jetbot/wiki/software-setup)
    * Step 1, 64GB(or above) microSD card is recommended. 16GB or 32GB are too small to install ONNX.
    * Step 5-5, the official rsync command line doesn't work for me. I use below instead and works fine:  
       `$ rsync -rv   jetbot/notebooks/* /home/jetbot/Notebooks/`
4. Run through the examples  
  
### Phase II: Installing [JetBot_ROS](https://github.com/dusty-nv/jetbot_ros)
1. Install ROS Melodic
    * ROS org provide 4 options to install, and I try every of them. It turns out only option 2: "[ros-melodic-desktop](http://wiki.ros.org/melodic/Installation/Ubuntu)" works fine for me.
2. Build Jetson Inference
    * Very time consuming, especially when you want to install all the networks (ONNX) into your JetBot. And that's why 64GB/128GB or above are recommended.
3. Build ros_deep_learning
4. Build jetbot_ros
    * The repo had been updated weeks ago, it works fine now. You won't suffer like me. (Previously, I suffered a lot at this repo. The catkin_make doesn't work, generated tons of errors which cannot find any right solutions from google. I keep debugging days and nights, re-flashing image again and again. Feel sooooo frustrated, and almost quit. Before that, I wanted to try my last hope, I write to NVIDIA, and the next day, I received NVIDIA's message with updated repo. Bingo! I finally received a successfully installed line from cmd window. Yes, I made it.)
  
_([Testing_AIOT_KITT](https://github.com/tsuixc/AIOT_KITT/wiki/Testing_AIOT_KITT)...)_