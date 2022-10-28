### Resources
- [https://github.com/triton-inference-server/server/tree/main/docs](https://github.com/triton-inference-server/server/tree/main/docs)
- Triton Edge Deployment - [https://github.com/triton-inference-server/server/tree/main/docs#jetson-and-jetpack](https://github.com/triton-inference-server/server/tree/main/docs#jetson-and-jetpack)

## Introduction

For using Triton Inference server, the very first step is to create a Model Repository. 

**Features:**

- It supports various locations for model repository like Local file Storage, Cloud Storage (GCS, S3 & Azure Storage).
- It has many other features like model versions, and support for various model formats.
- Scheduling & batching, Model Pipeline, Metrics tracking and monitoring, and so much more.

**Notes:**

- Make sure you are at the latest version of NVIDIA driver and CUDA. Refer [this](https://github.com/triton-inference-server/server/issues/3877).
- The docker image can take up a lot of space during converting model and performance analysis. So, make sure you have enough RAM. If you are using WSL, then I would highly recommend you to increase the RAM access.

### Creating Model Repository

**Note:** You can read all about creating Model Repository [here](https://github.com/triton-inference-server/server/blob/main/docs/user_guide/model_repository.md).

Model Repository is at the center of Triton Inference Server. All model weights, configurations, and complementary resources that are required to serve the models are stored in the model repository.

Triton Inference Server has an [example model repository](https://github.com/triton-inference-server/server/tree/main/docs/examples/model_repository). So, we won’t be building it ourselves, instead we will use the one provided by NVIDIA.

 We will start by cloning the [triton-inference-server](https://github.com/triton-inference-server/server) git repo using the following command:

```bash
git clone https://github.com/triton-inference-server/server
cd server
```

Next, we will delete both the `densenet_onnx` and `inception_graphdef` folders. As we will have to download the weights separately. Plus, I got some issue while running the triton-server. Maybe those models are outdated.

Run the following command from inside the `server` folder

```bash
rm -r docs/examples/densenet_onnx docs/examples/inception_graphdef
```

Once last thing, we will have to add yolov7 model to our model repository. All details regarding deploying YOLOv7 on Triton Inference Server can be found [here](https://github.com/WongKinYiu/yolov7/tree/main/deploy/triton-inference-server).

Here are the steps that we need to follow:

1. Git clone yolov7 repository and install all dependencies. You can also try to create a new virtual environment, but it’s completely optional.

    ```bash
    git clone https://github.com/WongKinYiu/yolov7
    cd yolov7
    python3 -m pip install -r requirements.txt
    python3 -m pip install onnx-simplifier
    ```

2. Next, we will download `yolov7-tiny.pt` weights 

    ```bash
    wget https://github.com/WongKinYiu/yolov7/releases/download/v0.1/yolov7-tiny.pt
    ```

    **Note:** Other model weights can be found [here](https://github.com/WongKinYiu/yolov7).

3. Convert Pytorch model to ONNX with grid, EfficientNMS and dynamic batch

    ```bash
    python3 export.py --weights ./yolov7-tiny.pt --grid --end2end --dynamic-batch --simplify --topk-all 100 --iou-thres 0.65 --conf-thres 0.35 --img-size 640 640
    ```

4. Now, we will have to convert our ONNX model to TensorRT format. There are two methods for it.

    a. Using Docker (Recommended) [source](https://github.com/WongKinYiu/yolov7#export)
    
    ```bash
    docker run -it --rm --gpus=all nvcr.io/nvidia/tensorrt:22.09-py3
    
    # Copy onnx -> container: (to be run from outside container)
    docker cp yolov7-tiny.onnx <container-id>:/workspace/
    
    # Export with FP16 precision, min batch 1, opt batch 8 and max batch 8
    ./tensorrt/bin/trtexec --onnx=yolov7-tiny.onnx --minShapes=images:1x3x640x640 --optShapes=images:8x3x640x640 --maxShapes=images:8x3x640x640 --fp16 --workspace=4096 --saveEngine=yolov7-tiny-fp16-1x8x8.engine --timingCacheFile=timing.cache
    # Test engine
    ./tensorrt/bin/trtexec --loadEngine=yolov7-tiny-fp16-1x8x8.engine
    
    # [optional] Copy engine -> host: (to be run from outside container)
    docker cp <container-id>:/workspace/yolov7-tiny-fp16-1x8x8.engine .
    ```
    
    b. Without Docker (not tested) [source](https://github.com/WongKinYiu/yolov7#export)
    
    ```bash
    git clone https://github.com/Linaom1214/tensorrt-python.git
    python ./tensorrt-python/export.py -o yolov7-tiny.onnx -e yolov7-tiny-nms.trt -p fp16
    ```
    
5. Now that we have the model weights in TensorRT format, we are all set to add our model to triton model repository. Triton model repository expects your model to be in a certain format. All details regarding the repository layout can be found [here](https://github.com/triton-inference-server/server/blob/main/docs/user_guide/model_repository.md#repository-layout). See [Triton Model Repository Document](https://github.com/triton-inference-server/server/blob/main/docs/user_guide/model_repository.md).
    
    ```bash
    # Create folder structure (inside `server` folder)
    mkdir -p docs/examples/model_repository/yolov7/1/
    touch docs/examples/model_repository/yolov7/config.pbtxt
    # Place model
    mv yolov7-tiny-fp16-1x8x8.engine docs/examples/model_repository/yolov7/1/model.plan
    ```
    
    paste the following inside `docs/examples/model_repository/yolov7/config.pbtxt`
    
    ```
    name: "yolov7"
    platform: "tensorrt_plan"
    max_batch_size: 8
    dynamic_batching { }
    ```
    
    **Note:** You can read all about model configuration [here](https://github.com/triton-inference-server/server/blob/main/docs/user_guide/model_configuration.md). It has all the details like input and output types and their shapes, batch size, backend, etc. I would highly recommend you to also though example config files to get a better sense. 
    
    Finally, your repository should like this:
    
    ```bash
    server
      └── docs
    	    └── examples
    		  └── model_repository
    		        └── yolov7
    			       ├── 1
    			       │   └── model.plan
    			       └── config.pbtxt
    ```
    
That is all. Time to launch our Triton Inference Server
    
### Launch Triton Inference Server
    
It’s just a single docker command. You can find other docker containers provided by NVIDIA [here](https://catalog.ngc.nvidia.com/orgs/nvidia/containers/tritonserver/tags). If you are interested in building it from scratch, then refer [this](https://github.com/triton-inference-server/server/blob/main/docs/customization_guide/build.md).
    
```bash
docker run --gpus all --rm --ipc=host --shm-size=1g --ulimit memlock=-1 --ulimit stack=67108864 -p8000:8000 -p8001:8001 -p8002:8002 -v$(pwd)/docs/examples/model_repository:/models nvcr.io/nvidia/tritonserver:22.09-py3 tritonserver --model-repository=/models --strict-model-config=false --log-verbose 1
```
    
**Note:** To get more control your models while triton server is running, refer this [Model Management Document](https://github.com/triton-inference-server/server/blob/main/docs/user_guide/model_management.md). For best practices, refer [this Github issue](https://github.com/triton-inference-server/server/issues/3471).
    
For CPU-only system, run the following docker command
    
```bash
docker run --rm -p8000:8000 -p8001:8001 -p8002:8002 -v$(pwd)/docs/examples/model_repository:/models nvcr.io/nvidia/tritonserver:22.09-py3 tritonserver --model-repository=/models
```
    
**Note:** We are using the same docker container that we used to convert our ONNX model to TensorRT format. So, maybe we can log into the docker only once to do both (converting the model to TensorRT and running the Triton Inference Server).
    
You should be able to see something similar to this in the logs:
    
```
I1028 08:29:19.298706 1 grpc_server.cc:4820] Started GRPCInferenceService at 0.0.0.0:8001
I1028 08:29:19.299730 1 http_server.cc:3474] Started HTTPService at 0.0.0.0:8000
I1028 08:29:19.343645 1 http_server.cc:181] Started Metrics Service at 0.0.0.0:8002
```
    
**Note:** the performance of the model can be analyzed using Model Analyzer. Refer [this](https://github.com/WongKinYiu/yolov7/tree/main/deploy/triton-inference-server#performance-with-model-analyzer).
    
To verify if our Triton Server is running correctly or not, from the host system, use following `curl` command to access the HTTP endpoint that indicates server status.
    
```bash
curl -v localhost:8000/v2/health/ready
```
    
You should get something that looks like this 
    
```bash
* Connected to localhost (127.0.0.1) port 8000 (#0)
> GET /v2/health/ready HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/7.81.0
> Accept: */*
>
* Mark bundle as not supporting multiuse
< HTTP/1.1 200 OK
< Content-Length: 0
< Content-Type: text/plain
<
* Connection #0 to host localhost left intact
```
    
The HTTP request returns status 200 if Triton is ready and non-200 if it is not ready.
    
## Inference Request
    
Once your Triton Inference Server is up and running, you can make HTTP or gRPC requests to the server to get predictions. Triton Inference Server follow the same API inference protocol as KServe. 
    
- [https://github.com/triton-inference-server/server/tree/main/docs/protocol](https://github.com/triton-inference-server/server/tree/main/docs/protocol) - all the endpoint details with request and response objects.
- [https://github.com/kserve/kserve/tree/master/docs/predict-api/v2](https://github.com/kserve/kserve/tree/master/docs/predict-api/v2)
- [https://github.com/kserve/kserve/blob/master/docs/predict-api/v2/required_api.md](https://github.com/kserve/kserve/blob/master/docs/predict-api/v2/required_api.md)
    
    
To make life easy, NVIDIA folks have created wrapper client libraries in python, Java, & C++ to make HTTP and gRPC calls to the Triton Inference server. The details for python client can be found [here](https://github.com/triton-inference-server/client/blob/main/src/python/library/tritonclient/http/__init__.py). Also, there are many [demo examples](https://github.com/triton-inference-server/client/tree/main/src/python/examples)demonstrating how to use the various features of the client library.
    
The `client.py` file for making request to our yolov7 model can be found [here](https://github.com/WongKinYiu/yolov7/blob/main/deploy/triton-inference-server/client.py). To learn how to run it, just run `python3 client.py --help` or visit [this](https://github.com/WongKinYiu/yolov7/tree/main/deploy/triton-inference-server#how-to-run-model-in-your-code).