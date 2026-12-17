<div align="center">
<p>English | <a href="README.zh-CN.md">简体中文</a></p>
</div>

# ohos-node

This project builds Node.js for the OpenHarmony platform and releases pre-built packages.

## Get Pre-built Packages

### Dist source

Download the archive into your current directory, unpack it, and add its `bin` directory to `PATH`:

```sh
VERSION=v26.15.0
ARCH=arm64
curl -fLO "https://ohos-node.com/dist/$VERSION/node-$VERSION-openharmony-$ARCH.tar.gz"
tar -zxf "node-$VERSION-openharmony-$ARCH.tar.gz"
export PATH="$PWD/node-$VERSION-openharmony-$ARCH/bin:$PATH"
```

The [Dist source](https://ohos-node.com/dist/) is compatible with [nodejs.org/dist](https://nodejs.org/dist).

### GitHub Releases

Download the archive into your current directory, unpack it, and add its `bin` directory to `PATH`:

```sh
VERSION=v26.15.0
ARCH=arm64
curl -fLO "https://github.com/ohos-node/ohos-node/releases/download/$VERSION/node-$VERSION-openharmony-$ARCH.tar.gz"
tar -zxf "node-$VERSION-openharmony-$ARCH.tar.gz"
export PATH="$PWD/node-$VERSION-openharmony-$ARCH/bin:$PATH"
```

Browse release history and related artifacts on [GitHub Releases](https://github.com/ohos-node/ohos-node/releases).

### nvm

Use the official [nvm](https://github.com/nvm-sh/nvm); no special OpenHarmony port is required. Point the Node.js download mirror to ohos-node, then install:

```sh
export NVM_NODEJS_ORG_MIRROR=https://ohos-node.com/dist
nvm install 26
```

### fnm

On OpenHarmony, install fnm through [Harmonybrew](https://atomgit.com/Harmonybrew) first. Then point the Node.js download mirror to ohos-node and install:

```sh
export FNM_NODE_DIST_MIRROR=https://ohos-node.com/dist
fnm install 26
```

## Build from Source

**1. Manual Build**

You need a Linux x64 host to cross-compile Node.js with the supplied `build.sh`.

Example on Ubuntu 24.04 x64:
```sh
sudo apt-get update && sudo apt-get install -y build-essential unzip jq

# arm64
./build.sh v26.15.0 arm64

# x64
# ./build.sh v26.15.0 x64
```

> Ubuntu 26.04 is not supported.

**2. CI Build**

If you are familiar with GitHub Actions, you can reuse the workflow in this repository to build on GitHub-hosted runners.

In that case, GitHub provides the build machines, so you do not need to prepare a local build environment.

Steps for your own builds:
1. Fork this repo.
2. Enable workflow under the “Actions” tab.
3. Run the workflow manually with a release tag (e.g. `v26.15.0`). It builds both `arm64` and `x64`, smoke-tests each artifact in [DockerHarmony](https://github.com/hqzing/dockerharmony) on the matching GitHub runner, and creates the matching GitHub Release. Manual `main` builds only produce artifacts.
4. The workflow also has a scheduled job that builds `main` every day and keeps the artifacts for a week.

## License

The build scripts in this repository are 0BSD licensed.

Each tarball includes `LICENSE`, the Node.js upstream license with the notices for its bundled third-party components (OpenSSL, ICU, V8, etc.).
