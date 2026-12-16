<div align="center">

# ROS 2 Jazzy on Ubuntu 24.04 MATE

### A practical, beginner-friendly installation guide for robotics developers

[![ROS 2](https://img.shields.io/badge/ROS%202-Jazzy-22314E?logo=ros)](https://docs.ros.org/en/jazzy/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420?logo=ubuntu&logoColor=white)](https://releases.ubuntu.com/noble/)
[![Desktop](https://img.shields.io/badge/Desktop-MATE-4A6B3A)](https://mate-desktop.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Install · Configure · Test · Build · Extend to ESP32/micro-ROS**

[Open live guide](https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY/) · [Interactive guide source](docs/index.html) · [GitHub Pages setup](#publish-the-interactive-website-with-github-pages) ·
[Official ROS 2 docs](https://docs.ros.org/en/jazzy/)

</div>

---

## About this project

This repository documents how to install **ROS 2 Jazzy Jalisco** from Ubuntu APT packages on **Ubuntu 24.04 LTS (Noble Numbat)** using the MATE desktop environment.

It is written for students, beginners and robotics developers. It includes terminal commands, explanations, verification checks, a talker/listener test, Turtlesim, a workspace setup and troubleshooting notes.

> **Compatibility:** ROS 2 Jazzy binary packages are provided for Ubuntu 24.04 on supported 64-bit `amd64` and `arm64` systems. MATE is a desktop environment; the ROS installation commands are the same as for Ubuntu's other desktop environments.

## Contents

- [What you will install](#what-you-will-install)
- [Requirements](#requirements)
- [Before you begin](#before-you-begin)
- [Installation overview](#installation-overview)
- [Quick installation](#quick-installation)
- [Verify ROS 2](#verify-ros-2)
- [Test Turtlesim](#test-turtlesim)
- [Create a workspace](#create-a-workspace)
- [Troubleshooting](#troubleshooting)
- [Useful commands](#useful-commands)
- [Next steps: ESP32 and micro-ROS](#next-steps-esp32-and-micro-ros)
- [Official references](#official-references)


## Publish the interactive website with GitHub Pages

1. Create a new repository on GitHub.
2. Upload the contents of this project, keeping the `docs/` folder in the repository root.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select your main branch and the `/docs` folder, then save.
6. Wait for GitHub Pages to publish the site. The website URL will look like `https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY/`.
7. Replace the placeholder Pages URL near the top of this README with your actual URL.

The interactive page uses plain HTML, CSS and JavaScript. It does not require Node.js, a build step, a database or external JavaScript libraries.

### Repository structure

```text
.
├── README.md
├── LICENSE
├── .nojekyll
└── docs/
    └── index.html
```

## What you will install

| Component | Purpose |
|---|---|
| ROS 2 Jazzy Desktop | ROS 2 libraries, command-line tools, demos and GUI tools |
| RViz | 3D visualization for robot data |
| Turtlesim | Beginner-friendly ROS 2 simulator |
| Colcon | Build tool for ROS 2 workspaces |
| Rosdep | Dependency installation helper |
| ROS development tools | Common tools for ROS package development |

## Requirements

- Ubuntu **24.04 LTS (Noble Numbat)**.
- A supported 64-bit `amd64` or `arm64` system.
- Internet connection.
- An account with `sudo` privileges.
- Recommended: 8 GB RAM and at least 20 GB free storage. Smaller systems may work, but desktop visualization can be slow.

Check your operating system:

```bash
lsb_release -a
uname -m
```

The Ubuntu codename should be `noble`. A typical Intel/AMD laptop reports `x86_64` from `uname -m`.

## Before you begin

Update Ubuntu:

```bash
sudo apt update
sudo apt upgrade -y
```

Install basic utilities:

```bash
sudo apt install -y curl wget git software-properties-common locales
```

### Configure UTF-8 locale

```bash
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
locale
```

The output should show UTF-8 locale settings.

## Installation overview

1. Confirm Ubuntu 24.04 and system architecture.
2. Configure UTF-8 locale.
3. Enable Ubuntu Universe.
4. Install the official ROS APT source package.
5. Install ROS 2 Jazzy Desktop.
6. Configure the ROS environment.
7. Install development tools.
8. Test talker/listener communication.
9. Install and run Turtlesim.
10. Create and build a workspace.

## Quick installation

The commands below follow the official ROS 2 Jazzy APT installation approach. Run them in order. If a command reports an error, stop and resolve it before continuing.

### 1. Enable Universe and install curl

```bash
sudo apt install -y software-properties-common curl
sudo add-apt-repository universe
sudo apt update
```

### 2. Add the official ROS 2 APT source

```bash
export ROS_APT_SOURCE_VERSION=$(curl -fsSL -o /dev/null -w '%{url_effective}' \
  https://github.com/ros-infrastructure/ros-apt-source/releases/latest | awk -F/ '{print $NF}')

curl -L -o /tmp/ros2-apt-source.deb \
  "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"

sudo dpkg -i /tmp/ros2-apt-source.deb
sudo apt update
```

### 3. Install ROS 2 Jazzy Desktop

```bash
sudo apt upgrade -y
sudo apt install -y ros-jazzy-desktop
```

`ros-jazzy-desktop` is the recommended desktop installation. It includes ROS 2 plus visualization tools, demos and tutorials. For a smaller, non-GUI installation, the alternative is `ros-jazzy-ros-base`.

### 4. Activate ROS 2

```bash
source /opt/ros/jazzy/setup.bash
echo "$ROS_DISTRO"
```

Expected output:

```text
jazzy
```

### 5. Automatically activate ROS 2 in Bash

Append the setup command only once:

```bash
grep -qxF 'source /opt/ros/jazzy/setup.bash' ~/.bashrc || \
  echo 'source /opt/ros/jazzy/setup.bash' >> ~/.bashrc
source ~/.bashrc
```

### 6. Install development tools

```bash
sudo apt update
sudo apt install -y ros-dev-tools python3-colcon-common-extensions python3-rosdep
```

If `ros-dev-tools` reports dependency conflicts on a minimal Ubuntu installation, check that the Ubuntu APT `Suites:` line includes `noble`, `noble-updates` and `noble-backports` in `/etc/apt/sources.list.d/ubuntu.sources`. Do not replace the file blindly; inspect it first.

Initialize rosdep:

```bash
sudo rosdep init
rosdep update
```

If `sudo rosdep init` says it has already been initialized, skip that command and run `rosdep update`.

## Verify ROS 2

### Check the installed distribution

```bash
printenv ROS_DISTRO
```

Expected: `jazzy`.

### Check the ROS 2 command

```bash
ros2 --help
```

### Check installed packages

```bash
ros2 pkg list | head
```

### Test publisher/subscriber communication

Open **Terminal 1**:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run demo_nodes_cpp talker
```

Open **Terminal 2**:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run demo_nodes_py listener
```

The talker should publish `Hello World` messages, and the listener should print messages it receives. Stop each process with `Ctrl+C`.

## Test Turtlesim

Install Turtlesim:

```bash
sudo apt install -y ros-jazzy-turtlesim
```

Open **Terminal 1**:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run turtlesim turtlesim_node
```

A window containing a turtle should open.

Open **Terminal 2**:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run turtlesim turtle_teleop_key
```

Focus the teleoperation terminal and use the arrow keys to move the turtle. Stop both processes with `Ctrl+C`.

## Create a workspace

Create the workspace:

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
```

Build it:

```bash
source /opt/ros/jazzy/setup.bash
colcon build
```

A successful empty workspace build creates `build/`, `install/` and `log/` directories.

Source the workspace:

```bash
source ~/ros2_ws/install/setup.bash
```

Optionally, add workspace activation to Bash **after the first successful build**:

```bash
grep -qxF 'source ~/ros2_ws/install/setup.bash' ~/.bashrc || \
  echo 'source ~/ros2_ws/install/setup.bash' >> ~/.bashrc
```

If you later remove the workspace's `install/` directory, remove or comment out that `.bashrc` line until the workspace is built again.

## Troubleshooting

<details>
<summary><strong>1. APT reports NO_PUBKEY for the Espressif EIM repository</strong></summary>

This warning concerns the Espressif EIM APT repository, not the ROS 2 repository. It does not by itself mean ROS 2 is broken.

Use Espressif's current documented APT key and deb822 source configuration:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://dl.espressif.com/dl/eim/eim.gpg \
  -o /etc/apt/keyrings/eim.gpg
sudo chmod 0644 /etc/apt/keyrings/eim.gpg

sudo curl -fsSL https://dl.espressif.com/dl/eim/eim.sources \
  -o /etc/apt/sources.list.d/espressif.sources
```

Inspect existing Espressif source entries:

```bash
grep -Rni "dl.espressif.com/dl/eim" \
  /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null
```

If an old `/etc/apt/sources.list.d/espressif.list` entry points to the same EIM repository, back it up and disable that duplicate entry (do not remove unrelated sources):

```bash
sudo mv /etc/apt/sources.list.d/espressif.list \
  /etc/apt/sources.list.d/espressif.list.disabled
```

Run the `mv` command only if that exact file exists and contains the old EIM entry. Then:

```bash
sudo apt update
```

Do not disable signature verification or add `trusted=yes` as a workaround. See the [official EIM documentation](https://docs.espressif.com/projects/idf-im-ui/en/latest/).

</details>

<details>
<summary><strong>2. ros2: command not found</strong></summary>

Activate the environment:

```bash
source /opt/ros/jazzy/setup.bash
```

If the file does not exist, check whether ROS 2 Desktop was installed:

```bash
ls /opt/ros/
```

</details>

<details>
<summary><strong>3. ROS_DISTRO is empty</strong></summary>

Run:

```bash
source /opt/ros/jazzy/setup.bash
echo "$ROS_DISTRO"
```

Expected output: `jazzy`.

</details>

<details>
<summary><strong>4. Talker and listener do not communicate</strong></summary>

- Confirm both terminals have sourced `/opt/ros/jazzy/setup.bash`.
- Confirm both nodes are on the same network and ROS domain.
- Check that a firewall or network isolation is not blocking DDS discovery.
- Try both nodes on the same laptop first.

</details>

<details>
<summary><strong>5. rosdep init says it is already initialized</strong></summary>

This is usually harmless. Do not repeat initialization. Run:

```bash
rosdep update
```

</details>

<details>
<summary><strong>6. Colcon is not found</strong></summary>

Install the extension package:

```bash
sudo apt install -y python3-colcon-common-extensions
```

</details>

## Useful commands

| Command | Purpose |
|---|---|
| `printenv ROS_DISTRO` | Show active ROS distribution |
| `ros2 --help` | Show ROS 2 CLI help |
| `ros2 node list` | List active nodes |
| `ros2 topic list` | List active topics |
| `ros2 topic echo /chatter` | Print messages on `/chatter` |
| `ros2 pkg list` | List installed ROS packages |
| `ros2 doctor` | Inspect the ROS environment |
| `colcon build` | Build the current workspace |
| `rosdep update` | Refresh dependency rules |

## Next steps: ESP32 and micro-ROS

Once ROS 2 Jazzy works, you can continue with:

1. Install and configure ESP-IDF.
2. Build the micro-ROS Agent in a ROS 2 workspace.
3. Build the micro-ROS ESP-IDF component for ESP32.
4. Connect the ESP32 to the host using the selected transport (for example, serial or Wi-Fi).
5. Exchange sensor and motor-control messages between the ESP32 and ROS 2.

**Important:** Installing ROS 2 does not automatically install micro-ROS or configure ESP32 firmware. Those are separate steps and should be documented and tested separately.

## Official references

- [ROS 2 Jazzy documentation](https://docs.ros.org/en/jazzy/)
- [Official ROS 2 Jazzy Ubuntu APT installation](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)
- [ROS 2 Jazzy tutorials](https://docs.ros.org/en/jazzy/Tutorials.html)
- [ROS 2 environment configuration](https://docs.ros.org/en/jazzy/How-To-Guides/Configuring-ROS2-Environment.html)
- [Espressif EIM documentation](https://docs.espressif.com/projects/idf-im-ui/en/latest/)
- [micro-ROS documentation](https://micro.vulcanexus.org/)

## Contributing

Suggestions and corrections are welcome. Please open an issue describing the Ubuntu version, command used and complete error output. Do not include passwords, access tokens or other secrets.

## License

This documentation is provided under the MIT License. Add a `LICENSE` file to the repository if you intend to publish it under that license.

---

<div align="center">

**Built to help more people get started with ROS 2 robotics.**

</div>
