- [Docker](https://docs.docker.com/) at least of version `17.05` is required.
See [Official Docker's documentation](https://docs.docker.com/) for installation
instruction for your operating system

- Install `torchlambda` through [pip](https://pypi.org/project/pip/), [Python](https://www.python.org/)
version `3.6` or higher is needed. You could also install this software within [conda](https://docs.conda.io/en/latest/)
or other virutal environment of your choice. Following command should be sufficient:

  ```shell
  $ pip install --user torchlambda
  ```

__torchlambda provides pre-built deployment images tagged after PyTorch versions and rebuilt daily.__ Following images are currently available:

- [`szymonmaszke/torchlambda:latest`](https://hub.docker.com/layers/szymonmaszke/torchlambda/latest/images/sha256-7d493f3b61d37446466e3140ba516bd18179781a05cfe0331bf833f551a37f0e?context=explore) (head of current PyTorch master branch)
- [`szymonmaszke/torchlambda:1.4.0`](https://hub.docker.com/layers/szymonmaszke/torchlambda/v1.4.0/images/sha256-e92361e5fc1ecc91200d63a1d4d0c88c3f91cd7aff3859689f1542cec4956a43?context=explore)

For more info refer to [`torchlambda build` documentation](https://github.com/szymonmaszke/torchlambda/wiki/Commands#torchlambda-build)
and how to build your own custom images to use for deployment.



Additionally, project uses [Cerberus](https://docs.python-cerberus.org/en/stable/) for settings validation and [PyYAML](https://pyyaml.org/) for YAML files processing,