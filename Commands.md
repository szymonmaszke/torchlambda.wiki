This section describes in detail subcommands provided by CLI tool `torchlambda`.

Using them users can deploy PyTorch models to [`AWS Lambda`](https://aws.amazon.com/lambda/) with minimal dependencies as all libraries ([libtorch](https://pytorch.org/cppdocs/), [AWS C++ SDK](https://aws.amazon.com/sdk-for-cpp/) and [AWS C++ Runtime](https://github.com/awslabs/aws-lambda-cpp)) are statically linked into single binary weighing in total of `30` megabytes.

Each command and subcommand has built-in `--help` command, just issue from your command line:

```
$ torchlambda --help
```

Each subcommand has separate sections called __Required arguments__ and __Optional arguments__ where each argument and flag is described in detail.

_Exact description and how all the parts work described below:_

# torchlambda settings

This command generates `yaml` file containing settings for deployment which can be seen below:

```yaml
---
grad: true
validate_json: true
data: data
validate_data: true
model: /opt/model.ptc
inputs: [1, 3, width, height]
validate_inputs: true
cast: float
divide: 255
normalize:
  means: [0.485, 0.456, 0.406]
  stddevs: [0.229, 0.224, 0.225]
return:
  output:
    type: double
    name: output
    item: false
  result:
    operation: argmax
    arguments: 1
    type: long
    name: labels
    item: true
```

Extensive description of each field and option is located in [YAML settings reference file](https://github.com/szymonmaszke/torchlambda/wiki/YAML-settings-file-reference). By default the file will be named `torchlambda.yaml` and created in your current working directory. It can be passed to `torchlambda scheme --yaml /path/to/settings.yaml` to create `C++` code automatically.

> :warning: **A lot of fields above already have sane default values so there is no need to specify everything, see reference!**

## Required arguments

None

## Optional arguments

- `--destination` - path specifying location of generated file e.g. `torchlambda settings --destination /path/to/file/to/generate/settings.yaml`

# torchlambda template

Creates C++ code scheme for user to modify or creates it based on specified `yaml` settings (see previous step).

In the first case, human friendly `main.cpp` C++ example code is generated, by default in `torchlambda` folder in your current working directory.

<details>

  __<summary> Click here to check generated code</summary>__

</details>

If `--yaml` specified `main.cpp` will be created in the same default location as well, but this time it will be much less human-friendly and imputed based on settings. __It's not advised to base your custom code off of this__ as it uses C++ `macros` heavily and may lack appropriate formatting.

## Required arguments

None

## Optional arguments

- `--destination` - path specifying __folder__ where generated C++ file named `main.cpp` will be located e.g. `torchlambda template --destination /path/to/folder/where/main/will/be/located`
- `--yaml` - path specifying file containing settings from previous step e.g. `torchlambda template --yaml /path/to/settings.yaml`

# torchlambda build

This command allows users to change the most in their deployment (besides created/generated source code).

It builds `.zip` package deployable directly to AWS Lambda using one of specified images.
For easiest build just run:

```shell
$ torchlambda build /path/to/folder/with/source
```

__(please not you should provide path to folder, not your source! Using this way all `.cpp`, `.c`, `.h`, `.hpp` files will be compiled and packed automatically)__

## Docker images

`torchlambda` provides pre-built, relatively small (`~600Mb`), [Docker images](https://hub.docker.com/r/szymonmaszke/torchlambda) which will be run to produce deployment package (`~20Mb` after packing).

 [`szymonmaszke/torchlambda:latest`](https://hub.docker.com/r/szymonmaszke/torchlambda/tags) Docker image with `latest` PyTorch version on master or other specified version, which currently are displayed as following image tags:

- `szymonmaszke/torchlambda:1.4.0`
- `szymonmaszke/torchlambda:1.3.1`
- `szymonmaszke/torchlambda:1.3.0`





