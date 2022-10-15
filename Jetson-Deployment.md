## Introduction

I started by reading the following resources.

- [https://www.forecr.io/blogs/ai-algorithms/how-to-run-yolov5-real-time-object-detection-on-pytorch-with-docker-on-nvidia-jetson-modules](https://www.forecr.io/blogs/ai-algorithms/how-to-run-yolov5-real-time-object-detection-on-pytorch-with-docker-on-nvidia-jetson-modules)
- [https://www.seeedstudio.com/blog/2022/08/23/faster-inference-with-tensorrt-on-nvidia-jetson-run-yolov5-at-27-fps-on-jetson-nano/](https://www.seeedstudio.com/blog/2022/08/23/faster-inference-with-tensorrt-on-nvidia-jetson-run-yolov5-at-27-fps-on-jetson-nano/)
- [https://towardsdatascience.com/yolov5-object-detection-on-nvidia-jetson-nano-148cfa21a024](https://towardsdatascience.com/yolov5-object-detection-on-nvidia-jetson-nano-148cfa21a024)
- [https://github.com/otamajakusi/dockerfile-yolov5-jetson](https://github.com/otamajakusi/dockerfile-yolov5-jetson)

After going through all the resources, I started following this git repo [dockerfile-yolov5-jetson](https://github.com/otamajakusi/dockerfile-yolov5-jetson) as it was closest to what we are trying to do.

## Setup

1. Git clone the `jetson` branch from [myyolov5](https://github.com/Ankur-singh/myyolov7) repo. It has all the files that you will need to build, test and deploy your yolov7 model on NVIDIA Jetson.
    
```bash
git clone -b jetson https://github.com/Ankur-singh/myyolov7.git
cd myyolov7
```

**Note:** Please refer the [README.md from `jetson` branch](https://github.com/Ankur-singh/myyolov7/blob/jetson/README.md) to learn about all the changes that I have made to the `main` branch, to prepare it for Jetson deployment.
    
2. Make 'nvidia' the default docker runtime by running the `setup.sh` script

```bash
sudo ./setup.sh
```
    
3. Next we will build our docker image.

```bash
sudo docker build -t yolov7 .
```
**Note:** The above build command will take a few hours to complete.

    
4. Next, we will check if we are able to access the camera and display the camera feed, all inside the container that we have built. Run the following commands to go inside the container.
    
```bash
xhost +local:
sudo docker run -it --rm \
                --runtime nvidia \
                --network host \
                -e DISPLAY=$DISPLAY \
                -e LD_PRELOAD=/usr/lib/aarch64-linux-gnu/libgomp.so.1 \
                -v /tmp/.X11-unix/:/tmp/.X11-unix \
                -v /tmp/argus_socket:/tmp/argus_socket \
                -v $(pwd):/yolov7 \
                yolov7 /bin/bash
```
    
**Note:**
- We are not passing *device* but you can check your device path using `ls -ltrh /dev/video*` command. Just in case.
- If you don’t include `-v /tmp/argus_socket:/tmp/argus_socket` then you will get Argus daemon error. This is important to display the GUI. So, make sure you include it.
    

5. One you are inside the container, run these commands
    
```bash
python3.8 simple_camera.py
```
    
You should be able to see your camera feed. The most important thing is that it’s all running inside the container. If you see any error than refer this repo : [https://github.com/JetsonHacksNano/CSI-Camera](https://github.com/JetsonHacksNano/CSI-Camera). It has many sample scripts to test if your container is able to access the Jetson camera or not. 
    
6. Now that we have a working docker container, let’s try to run yolov7 model inside it. Run the following code from inside the container
    
```bash
wget https://github.com/Ankur-singh/myyolov7/releases/download/v0.1/yolov7-tiny.pt
python3.8 detectMulti.py --source 0 --weights yolov7-tiny.pt --no-trace
```
    
If you get `AttributeError: 'NoneType' object has no attribute 'shape'` error then it's because CV2 is not able to capture the image from the camera. There can be many possible reasons for it, often times a good starting point is to check the following:
- Make sure you are using GStreamer to access the MIPI-CSI(2) Camera on the NVIDIA Jetson Developer Kits with CSI camera ports. `cv2.VideoCapture(0)` won't work, for details refer [this](https://github.com/otamajakusi/dockerfile-yolov5-jetson/issues/3#issuecomment-832458202). 
- Make sure you ran `xhost +local:` before running your docker.
- Make sure you have passed `-v /tmp/argus_socket:/tmp/argus_socket` argument when running your docker container.
- Make sure you don't kill you script abruptly. Because if `VideoCapture` object is not released then you won't be able to access the camera again, until you restart your jetson. **Note:** I was not able to find any command to release the camera once VideoCapture object is lost. Please create a PR or drop me an email if you find something.

## What Next?
- There is another resource that I saw in a lot of places is [https://github.com/wang-xinyu/tensorrtx](https://github.com/wang-xinyu/tensorrtx). I didn’t get the time to go through it completely. I plan to do study it in detail in future or when required.
- Try NVIDIA Jetson Nvidia Jetson Nano, Xavier NX, Orin Deployment tutorial [#9627](https://github.com/ultralytics/yolov5/issues/9627). Here, they are using DeepStream to deploy yolov5. I plan to update it to use our yolov7 model, and then compare the performance. 