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

- `szymonmaszke/torchlambda:latest` (head of current PyTorch master branch)
- `szymonmaszke/torchlambda:1.5.0`
- `szymonmaszke/torchlambda:1.4.0` (discouraged due to unstable PyTorch C++ frontend)

You can find the tags on [DockerHub](https://hub.docker.com/r/szymonmaszke/torchlambda/tags).

__If you want to use specific version pull them before using `torchlambda build`__, for example:

```shell
docker pull szymonmaszke/torchlambda:v1.5.0
```
__You don't have to pull `latest` beforehand, it will be automatically used if custom image build wasn't run__.

For more information refer to [`torchlambda build` documentation](https://github.com/szymonmaszke/torchlambda/wiki/Commands#torchlambda-build)
(and to see how to build your own image from scratch).