# Jetson Setup

## Flashing Jetson Boson22

### Prerequisites

> **Host machine:** This flashing process requires a host machine running **Ubuntu 20.04 or 22.04** (x86_64). Other distros and versions are not supported by SDK Manager.

### 1. Install SDK Manager

Download the SDK Manager `.deb` from the NVIDIA developer page:
https://developer.nvidia.com/sdk-manager

Then install it:

```bash
cd ~/Downloads
sudo dpkg -i sdkmanager_2.4.0-13235_amd64.deb
sudo apt -f install
sdkmanager
```

> When prompted, select **Accept** and then **Download Later**.

In SDK Manager, do a standard **Jetson Orin Nano** install for **JetPack 6.2** and **L4T 36.4.3**.

> **Note:** During the SDK Manager setup, skip the installation of **Jetson Runtime Components**, **Jetson SDK Components**, and **Jetson Platform Services**. These were skipped out of caution to avoid interfering with the ConnectTech BSP injection. They can be installed afterwards, but feel free to attempt them during the flash if you want to test it.

### 2. Download the CTI BSP

Download the **LT4 36.4.3 BSP** from the ConnectTech product page:
https://connecttech.com/product/boson-22-carrier-board-for-nvidia-jetson-orin-nano/

### 3. Inject the CTI BSP

Copy the downloaded CTI tarball into the `Linux_for_Tegra` directory and extract it:

```bash
cp ~/Downloads/CTI-L4T-ORIN-NX-NANO-36.4.3-V010.tgz ~/nvidia/jetson_36.4.3/Linux_for_Tegra/
cd ~/nvidia/jetson_36.4.3/Linux_for_Tegra/
tar -xzvf CTI-L4T-ORIN-NX-NANO-36.4.3-V010.tgz
```

Run the CTI install script to inject ConnectTech board support files (device trees, drivers) into the NVIDIA rootfs and kernel folders:

```bash
cd ~/nvidia/jetson_36.4.3/Linux_for_Tegra/cti
sudo ./install.sh
```

Apply the NVIDIA hardware-accelerated binaries to the root filesystem:

```bash
cd ~/nvidia/jetson_36.4.3/Linux_for_Tegra/
sudo ./apply_binaries.sh
```

### 4. Flash the Jetson

boot the Jetson into recovery mode by shorting pins/button (see carrier board documentation).

Confirm the Jetson is showing as `NVIDIA Corp. APX` before flashing:

```bash
lsusb
# Expected: 0955:7523 NVIDIA Corp. APX
```

Once confirmed, run the flash command:

```bash
sudo ./cti-nvme-flash.sh cti/orin-nano/boson22-orin/base
```


## Enabling MAXN & 25W Mode
 
The Orin Nano ships with a restricted power config that limits available power modes. Replacing it with the Super Config unlocks MAXN and 25W modes.
 
> **Warning:** This overwrites the active `nvpmodel.conf`. A backup is created first — restore it with `sudo cp /etc/nvpmodel.conf.bak /etc/nvpmodel.conf` if needed.
 
Run the following on the **Jetson**:
 
```bash
# Back up your current restricted config
sudo cp /etc/nvpmodel.conf /etc/nvpmodel.conf.bak
 
# Copy the Super Config to the active slot
sudo cp /etc/nvpmodel/nvpmodel_p3767_0003_super.conf /etc/nvpmodel.conf
 
# Force the system to reload the new power definitions
sudo nvpmodel -f /etc/nvpmodel.conf
 
sudo reboot
```
 
After rebooting, verify the new power modes are available:
 
```bash
sudo nvpmodel -q
```

