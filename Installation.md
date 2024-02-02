# From releases

You can find pre-built releases for `Debian`, `RedHat`, and `Arch Linux` based distributions [here](https://github.com/martin-olivier/airgorah/releases/latest).

Support for `x86_64` and `aarch64` architectures is available.

To know the architecture of your system, enter the following command:
```
uname -i
```

You will just need to download the package for your distribution / architecture and install it using your distro's package manager:

### Debian

```sh
sudo apt update && sudo apt install ~/Downloads/airgorah_X.X.X_arch.deb
```

### Fedora

```sh
sudo dnf update && sudo dnf install ~/Downloads/airgorah_X.X.X_arch.rpm
```

### Arch Linux

```sh
sudo pacman -Syu && sudo pacman -U ~/Downloads/airgorah_X.X.X_arch.pkg.tar.zst
```

# From source

## 1. Install Cargo

To build the project, you will need to install [cargo](https://www.rust-lang.org/tools/install), the rust compiler:

```sh
curl https://sh.rustup.rs -sSf | sh
```

## 2. Install Build Dependencies

Then, you will need to install the following build dependencies:

### Debian

```sh
sudo apt install build-essential libgtk-4-dev libglib2.0-dev ruby ruby-dev rubygems rpm libarchive-tools
```

### Fedora

```sh
sudo dnf install git gcc gtk4-devel glib2-devel ruby-devel rpm-build
```

### Arch Linux

```sh
sudo pacman -S git base-devel gtk4 glib2 ruby rpm-tools
```

## 3. Build Airgorah

First, you will need to install `fpm` to generate packages:

```sh
sudo gem install fpm
```

Then, you will need to clone the project and jump to its directory using the following command:

```sh
git clone https://github.com/martin-olivier/airgorah.git
cd airgorah
```

Then, you will be able to build the project with the following commands:

```sh
cargo build --release
```

## 4. Package Airgorah

Then, you will be able to create a package for a specific distribution by running the following commands:

### Debian

```sh
fpm -t deb -p airgorah.deb --architecture native \
          --depends policykit-1 \
          --depends "libgtk-4-1 (>= 4.6.0)" \
          --depends dbus-x11 \
          --depends wireshark-common \
          --depends iproute2 \
          --depends mdk4 \
          --depends crunch
```

### Fedora

```sh
fpm -t rpm -p airgorah.rpm --architecture native \
          --depends polkit \
          --depends "gtk4-devel >= 4.6.0" \
          --depends dbus-x11 \
          --depends wireshark-cli \
          --depends iproute
```

### Arch Linux

```sh
fpm -t pacman -p airgorah.pkg.tar.zst --architecture native \
          --depends polkit \
          --depends "gtk4 (>= 4.6.0)" \
          --depends dbus \
          --depends wireshark-cli \
          --depends iproute2 \
          --depends mdk4
```

## 5. Install Airgorah

After those commands, a package will be created in you current folder. You can install it using your distro's package manager.