Welcome to the **AIOT_Knight_Rider** Wiki! Here to share with you my personal hands-on experiences, problems encounted and findings that I learned from [NVIDIA Jetson Nano's](https://developer.nvidia.com/embedded/jetson-nano-developer-kit) major repositories created by [NVIDIA AI IOT](https://github.com/NVIDIA-AI-IOT) and [dusty_nv](https://github.com/dusty-nv)!  
  
Here they are:  
[JetBot](https://github.com/NVIDIA-AI-IOT/jetbot)  
[Jetson Inference](https://github.com/dusty-nv/jetson-inference)  
[JetBot ROS](https://github.com/dusty-nv/jetbot_ros)  
  
If you also run into any issues, or any problems you solved, [please feel free to share here](https://github.com/tsuixc/AIOT_KNIGHT_RIDER/issues)!    
  

_(PS. Please follow official's instructions, following information will only highlight the problems or tips that I had as reminders.)_
### Phase I: Building JetBot  
1. Buy materials: Everything you need to build JetBot, visit ["Bill of Materials"](https://github.com/NVIDIA-AI-IOT/jetbot/wiki/bill-of-materials)!  
    * Camera module: Jetson Nano doesn't support Raspberry pi V1.
2. Follow the [hardware setup](https://github.com/NVIDIA-AI-IOT/jetbot/wiki/hardware-setup)
    * Step 10-2, pretty tough! Make sure you solder every pins and watch out the PiOLED screen. 
    * Step 5, remember to flip the red and black wires (just different from the reference photo), or you'll get a backward car.
3. Follow the software setup
    * Step 5
4. Run through the examples  