# ignition-devcontainer-base images

[![pre-commit.ci status](https://results.pre-commit.ci/badge/github/coatl-dev/ignition-devcontainer-base/coatl.svg)](https://results.pre-commit.ci/latest/github/coatl-dev/ignition-devcontainer-base/coatl)

Base images for our development workspace needs.

## Supported tags

- [jython](https://github.com/coatl-dev/ignition-devcontainer-base/blob/coatl/jython/Dockerfile)
- [python](https://github.com/coatl-dev/ignition-devcontainer-base/blob/coatl/python/Dockerfile)

## How to use this image

On your devcontainer Dockerfile add this line:

```dockerfile
FROM quay.io/coatl-dev/ignition-devcontainer-base:<tag>
```
