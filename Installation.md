# From releases

You can find pre-built releases for `Debian`, `Fedora`, and `Arch Linux` based distributions [here](https://github.com/martin-olivier/airgorah/releases/latest). You will just need to download the package for your distribution and install it with the following command:

### Debian

```sh
sudo apt install ~/Downloads/airgorah_0.4.0_amd64.deb
```

### Fedora

```sh
sudo dnf install ~/Downloads/airgorah_0.4.0_amd64.rpm
```

### Arch Linux

```sh
sudo pacman -U ~/Downloads/airgorah_0.4.0_amd64.pkg.tar.zst
```

# From source

## 1. Install Cargo

To build the project, you will need to install [cargo](https://www.rust-lang.org/tools/install), the rust compiler:

```sh
curl https://sh.rustup.rs -sSf | sh
```

## 2. Install Dependencies

Then, you will need to install `airgorah` dependencies:

### Debian

```sh
sudo apt install policykit-1 build-essential bash systemd dbus-x11 libgtk-4-dev libglib2.0-dev aircrack-ng mdk4 iproute2 iw gnome-terminal wireshark-common macchanger crunch
```

### Fedora

```sh
sudo dnf install polkit gcc bash systemd dbus-x11 gtk4-devel glib2-devel aircrack-ng iproute iw gnome-terminal wireshark-cli macchanger
```

### Arch Linux

```sh
yay -S polkit base-devel bash systemd dbus gtk4 glib2 aircrack-ng mdk4 iproute2 iw gnome-terminal wireshark-cli macchanger crunch
```

## 3. Install Airgorah

After those steps, you will be able to:

- [Create a debian package and install it](#Debian-package) (recommended)
- [Build and install from crates.io](#Crates-IO)

### Debian package

First, you will need to clone the project using the following command:

```sh
git clone https://github.com/martin-olivier/airgorah.git
cd airgorah
```

Then, you will be able to create a `debian` package by running the following commands:

```sh
cargo install cargo-deb
cargo deb
```

After those commands, a `.deb` package will be created in the `target/debian` folder. You can install it with the following command:

```sh
sudo apt install <path_to_deb_package>
```

If you want to uninstall `airgorah` from your computer, enter the following command:

```sh
sudo apt remove airgorah
```

### Crates IO

To build and install `airgorah` from crates.io, you can use the following command:

```sh
cargo install airgorah
```

If you want to uninstall `airgorah` from your computer, enter the following command:

```sh
cargo uninstall airgorah
```
