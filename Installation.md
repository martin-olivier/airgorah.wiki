# From releases

Pre-built releases for `Debian`, `RedHat`, and `ArchLinux` based distributions are available [here](https://github.com/martin-olivier/airgorah/releases/latest).

Support for `x86_64` and `aarch64` architectures is available.

To download and install `airgorah` from pre-built releases, you will just need to use the following command:

### Debian

```sh
wget https://github.com/martin-olivier/airgorah/releases/download/v0.7.0/airgorah_0.7.0_`arch`.deb && \
sudo apt update && \
sudo apt install ./airgorah_0.7.0_`arch`.deb
```

### RedHat

```sh
wget https://github.com/martin-olivier/airgorah/releases/download/v0.7.0/airgorah_0.7.0_`arch`.rpm && \
sudo dnf update && \
sudo dnf install ./airgorah_0.7.0_`arch`.rpm
```

### ArchLinux

```sh
wget https://github.com/martin-olivier/airgorah/releases/download/v0.7.0/airgorah_0.7.0_`arch`.pkg.tar.zst && \
sudo pacman -Syu && \
sudo pacman -U ./airgorah_0.7.0_`arch`.pkg.tar.zst
```

# From source

To build the project, you will just need to have [docker](https://docs.docker.com/engine/install/ubuntu/#installation-methods) installed.

## 1. Clone the repository

```sh
git clone https://github.com/martin-olivier/airgorah.git && cd airgorah
```

## 2. Build docker image

```sh
docker
```

## 3. Run docker image

```sh
docker
```

After this step, you will be able to see the packages inside `airgorah` directory:
```
...
```

## 4. Install Airgorah

### Debian

```sh
sudo apt update && sudo apt install ./airgorah_`arch`.deb
```

### RedHat

```sh
sudo dnf update && sudo dnf install ./airgorah_`arch`.rpm
```

### ArchLinux

```sh
sudo pacman -Syu && sudo pacman -U ./airgorah_`arch`.pkg.tar.zst
```