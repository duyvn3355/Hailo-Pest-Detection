# Hailo-Pest-Detection
A companion Github repo to show you how to work with Hailo

# Hardware Requirements

| Component | Notes |
|------------|-------|
| Raspberry Pi 5 | Latest Raspberry Pi OS |
| Hailo-8 or Hailo-8L module | Must be installed before loading OS |
| Raspberry Pi Camera | Used for live inference |
| microSD card | At least 32GB |
| A PC with a Nvidia GPU | At least 16GB of RAM and 4GB of VRAM is required (8GB of VRAM and up is rcomended) |

# Software Requirements

**Windows 10/11**
  - The environment setup step can get complicated very quickly, so I have made a little list to follow and install the needed softwares
  - Firstly, Python, any version from 3.9 upwards
  - Secondly Pytorch, go to https://pytorch.org/ and chose stable PyTorch build and CUDA 12.9 Compute Platform
  - Thirdly, go to https://developer.nvidia.com/cuda-toolkit-archive to download cuda 12.9, also, check if you have install any Nvidia GPU driver, if not, please install the latest driver
  - Fourthly, go to https://developer.nvidia.com/cudnn-archive to download cuDNN 9.11.1
  - Finally, pip install ultralytics to begin using YOLO

# Dataset
  - For this project, I have used Roboflow to prepare the dataset, it can be found here https://universe.roboflow.com/rice-pest-jlloq/rice-pest-bb-fbkyn-vstnm
  - Roboflow offer an easy to approach user interface that include most of the funtion needed to prepare a dataset

# Training
 - Refer to the train.ipynb file

# Model Conversion
  - To use the hailo device, the onnx needs to be converted to the .hef format
  - To convert, the easiest way is to use the docker image
  - Visit hailo.ai and create an account, then navigate to https://hailo.ai/developer-zone/software-downloads/ to download the Hailo AI Software Suite – Docker, please remember     to chose the same version of python that is currently install on your computer
  - Instalation of Docker and subsequently the AI suite on Linux is recommended. Windows Subsytem for Linux can be used, however the AI suite does not support GPU when in WSL, which will cause an acuracy penalty when converting.
  -   https://www.youtube.com/watch?v=Dm37x7sObIc&t=748s this video by Luke Ditria is a great help to convert the model.

# Running on Raspberry Pi
  - https://github.com/hailo-ai/hailo-rpi5-examples visit here and follow the instruction to clone and install the script
  - https://github.com/hailo-ai/hailo-apps-infra/blob/main/doc/developer_guide/retraining_example.md read through this to see how to load your custom model
  - Run your model and test the results
  - If any modification must be made, like adding a fps counter, please make a copy and modify the detection.py file
