It is a good practice to check whether your network will work on AWS Lambda without resorting immediately to Amazon's service. 

To test `torchlambda` related deployments one might easily use [`lambci/docker-lambda`](https://github.com/lambci/docker-lambda) which replicates AWS Lambda environment locally.

## 1. Neural Network

This time we will use [`MobileNetV2`](https://arxiv.org/abs/1801.04381) architecture. Following script will save `torchscript` compiled network as `model.ptc` in your current working directory:

```python
import torch
import torchvision

model = torchvision.models.resnet18()

torch.jit.script(model).save("model.ptc")
```

## 2. Create and package your code

This step is equivalent to the one provided in [basic tutorial](https://github.com/szymonmaszke/torchlambda/wiki/ResNet18-deployment-on-AWS-Lambda). Follow steps [2](https://github.com/szymonmaszke/torchlambda/wiki/ResNet18-deployment-on-AWS-Lambda#2-create-settings)-[4](https://github.com/szymonmaszke/torchlambda/wiki/ResNet18-deployment-on-AWS-Lambda#4-package-your-source-as-zip) and come back to this tutorial.

## 3. Create `payload`