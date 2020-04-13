# Quickstart

`torchlambda` allows you to take your PyTorch neural networks to production on AWS Lambda using a few (`4` at most) commands.

To jump straight into some model deployment please see the following tutorial: [ResNet18 deployment on AWS Lambda](https://github.com/szymonmaszke/torchlambda/wiki/ResNet18-deployment-on-AWS-Lambda). This is the first recommended step for newcomers.

Secondly you may want to check whether your model will work on AWS Lambda. It is a good idea to verify it locally, for that check [Testing your deployment locally](). 

_For reference about specific functionalities and use cases see below._

# Table Of Contents

- [Installation](https://github.com/szymonmaszke/torchlambda/wiki/Installation)
- [Tutorials](https://github.com/szymonmaszke/torchlambda/wiki/Tutorials)
	- [ResNet18 deployment on AWS Lambda](https://github.com/szymonmaszke/torchlambda/wiki/ResNet18-deployment-on-AWS-Lambda)
	- [Test Lambda deployment locally](https://github.com/szymonmaszke/torchlambda/wiki/Test-Lambda-deployment-locally)
	- [`base64` image encoding](https://github.com/szymonmaszke/torchlambda/wiki/base64-image-encoding)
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