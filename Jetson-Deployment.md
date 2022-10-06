## Introduction

I started by reading the following resources. These resource were shared by professor

- [https://www.forecr.io/blogs/ai-algorithms/how-to-run-yolov5-real-time-object-detection-on-pytorch-with-docker-on-nvidia-jetson-modules](https://www.forecr.io/blogs/ai-algorithms/how-to-run-yolov5-real-time-object-detection-on-pytorch-with-docker-on-nvidia-jetson-modules)
- [https://www.seeedstudio.com/blog/2022/08/23/faster-inference-with-tensorrt-on-nvidia-jetson-run-yolov5-at-27-fps-on-jetson-nano/](https://www.seeedstudio.com/blog/2022/08/23/faster-inference-with-tensorrt-on-nvidia-jetson-run-yolov5-at-27-fps-on-jetson-nano/)
- [https://towardsdatascience.com/yolov5-object-detection-on-nvidia-jetson-nano-148cfa21a024](https://towardsdatascience.com/yolov5-object-detection-on-nvidia-jetson-nano-148cfa21a024)
- [https://github.com/otamajakusi/dockerfile-yolov5-jetson](https://github.com/otamajakusi/dockerfile-yolov5-jetson)

After going through all the resources, I started following this git repo [dockerfile-yolov5-jetson](https://github.com/otamajakusi/dockerfile-yolov5-jetson) as it was closest to what we are trying to do. 

There is another resource that I saw in a lot of places is [https://github.com/wang-xinyu/tensorrtx](https://github.com/wang-xinyu/tensorrtx). I didn’t get the time to go through it completely. I plan to do study it in detail in future or when required. 

**Disclaimer :** I plan to created a git repo, with all the modification and some extra information. You can refer this if you don’t want to waste anytime in setting things up.

## Setup

1. Git clone the following repo
    
    ```bash
    > git clone https://github.com/otamajakusi/dockerfile-yolov5-jetson
    ```
    
    We will be building our solution on top of this repo. There are a few changes that we will have to make before we can run it.
    
    - Add this line to the `Dockerfile` (after line 6)
        
        ```bash
        RUN apt install -y libcanberra-gtk-module
        ```
        
    - Follow all the instruction in [README.md](http://readme.md/) file to setup *nvidia* as default docker runtime, and to build a docker container.
2. Next, we will check if we are able to access the camera and display the camera feed, all inside the container that we have built. Run the following commands to go inside the container.
    
    ```bash
    > xhost +local:
    > docker run -it --rm \
               --runtime nvidia \
               --network host \
               --device /dev/video0:/dev/video0:mrw \
               -e DISPLAY=$DISPLAY \
               -e LD_PRELOAD=/usr/lib/aarch64-linux-gnu/libgomp.so.1 \
               -v /tmp/.X11-unix/:/tmp/.X11-unix \
    					 -v /tmp/argus_socket:/tmp/argus_socket \
               yolov5 /bin/bash
    ```
    
    **Note:**
    
    - Make sure that you use the correct device path. To check your device path use `ls -ltrh /dev/video*` command.
    - If you don’t include `-v /tmp/argus_socket:/tmp/argus_socket` then you will get Argus daemon error. So, make sure you include it.
    
    One you are inside the container, run these commands
    
    ```bash
    > wget https://raw.githubusercontent.com/JetsonHacksNano/CSI-Camera/master/simple_camera.py
    > python3.8 simple_camera.py
    ```
    
    You should be able to see your camera feed. The most important thing is that it’s all running inside the container. If you see any error than refer this repo : [https://github.com/JetsonHacksNano/CSI-Camera](https://github.com/JetsonHacksNano/CSI-Camera) . It has many sample scripts to test if your container is able to access the Jetson camera or not. 
    
3. Now that we have a working docker container, let’s try to run yolov5 model inside it. Run the following code from inside the container
    
    ```bash
    python3.8 detect.py --source 0
    ```
    
    You will get the following error : `AttributeError: 'NoneType' object has no attribute 'shape'` . After some debugging, I found that its because CV2 is not able to capture the image from the camera. One may ask, but it was working in case of `simple_camera.py` script that we ran above, right? Yes, it was working but only because it used a *GStreamer.* So, we will have to update our `[dataset.py](http://dataset.py)` file accordingly. For more details, you can refer this [https://github.com/otamajakusi/dockerfile-yolov5-jetson/issues/3#issuecomment-832458202](https://github.com/otamajakusi/dockerfile-yolov5-jetson/issues/3#issuecomment-832458202) 
    
    After this, try running the above command again.
    
4. Next obvious step would be run yolov7 model. Its should be pretty straight forward from here. Just clone the repo [https://github.com/Ankur-singh/myyolov7](https://github.com/Ankur-singh/myyolov7) , update the *dataset.py* file and you should be good to go. 

**Note:** The good thing is that the author of the [dockerfile-yolov5-jetson](https://github.com/otamajakusi/dockerfile-yolov5-jetson) maintains a separate branch called `feature/yolov7` in which, the dockerfile is updated for yolov7 model and some other version bumps. 