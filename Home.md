# Quickstart

`torchlambda` allows you to take your PyTorch neural networks to production on AWS Lambda using a few (`4` at most) commands.

To jump straight into some model deployment please see the following tutorial: [ResNet18 deployment on AWS Lambda](https://github.com/szymonmaszke/torchlambda/wiki/ResNet18-deployment-on-AWS-Lambda).
If you don't have AWS Lambda account setup yet, check [Testing your deployment locally]() (which I advise to do before going straight into the cloud).

For reference about specific functionalities see below.

# Table Of Contents

- [Installation](https://github.com/szymonmaszke/torchlambda/wiki/Installation)
- [Tutorials](https://github.com/szymonmaszke/torchlambda/wiki/Tutorials)
	- [ResNet18 deployment on AWS Lambda](https://github.com/szymonmaszke/torchlambda/wiki/ResNet18-deployment-on-AWS-Lambda)
	- [`base64` image encoding]()
	- [Testing your deployment locally]()
- [Commands](https://github.com/szymonmaszke/torchlambda/wiki/Commands)
	- [settings](https://github.com/szymonmaszke/torchlambda/wiki/Commands#torchlambda-settings)
	- [template](https://github.com/szymonmaszke/torchlambda/wiki/Commands#torchlambda-template)
	- [build](https://github.com/szymonmaszke/torchlambda/wiki/Commands#torchlambda-build)
	- [layer](https://github.com/szymonmaszke/torchlambda/wiki/Commands#torchlambda-layer)

- [YAML settings file reference](https://github.com/szymonmaszke/torchlambda/wiki/YAML-settings-file-reference)
- [C++ code](https://github.com/szymonmaszke/torchlambda/wiki/CPP---code)

# Related projects

Other projects from the same author supporting/extending PyTorch capabilities:
- [torchlayers](https://github.com/szymonmaszke/torchlayers) - Shape inference (like in Keras) for PyTorch + new SoTA layers!
- [torchdata](https://github.com/szymonmaszke/torchdata) - Extend PyTorch's Dataset with map, cache, filter etc. (like tensorfow.data)
- [torchfunc](https://github.com/szymonmaszke/torchfunc) - PyTorch functions & utilities to make your deep learning life easier