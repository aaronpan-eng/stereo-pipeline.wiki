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


## Configuring Cameras
 
### 1. Set the device tree
 
Edit the extlinux config to point to the correct device tree for your camera setup:
 
```bash
sudo nano /boot/extlinux/extlinux.conf
```
 
Add the following line:
 
```
FDT /boot/tegra234-orin-nano-cti-NGX021-AVT-CSI2-2CAM.dtb
```
 
Then reboot:
 
```bash
sudo reboot
```
 
### 2. Verify the cameras are detected
 
Check the kernel log for any CSI/MIPI errors after reboot:
 
```bash
sudo dmesg | grep -iE "csi|mipi|error|timeout"
```
 
Test the camera stream with GStreamer:
 
```bash
gst-launch-1.0 v4l2src device=/dev/video0 ! \
"video/x-raw, format=UYVY, width=2464, height=2056" ! \
videocrop top=200 left=200 right=200 bottom=200 ! \
nvvidconv flip-method=2 ! \
"video/x-raw(memory:NVMM), width=1232, height=1024" ! \
nveglglessink
```
 
### 3. List available camera controls
 
Install `v4l-utils` so `v4l2-ctl` is available:
 
```bash
sudo apt install v4l-utils
```
 
List all controls for the camera device:
 
```bash
v4l2-ctl -d /dev/video0 --list-ctrls
```




## Installing Browser to avoid SELinux Error
 
The default Snap-based Firefox install causes SELinux errors on the Jetson. Install the binary directly from Mozilla instead.
 
> For additional troubleshooting see this NVIDIA forum thread:
> https://forums.developer.nvidia.com/t/neither-chromium-nor-firefox-work-with-my-jetson-orin-nano/338669/18
 
### 1. Download and run Firefox
 
```bash
wget "https://ftp.mozilla.org/pub/firefox/releases/147.0.2/linux-aarch64/en-US/firefox-147.0.2.tar.xz" -O firefox.tar.xz
tar -xJf firefox.tar.xz
cd firefox
./firefox
```
 
### 2. Create a desktop entry
 
```bash
nano ~/.local/share/applications/firefox-manual.desktop
```
 
Paste the following into the file:
 
```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=Firefox
Comment=Web Browser
Exec=/home/frl/firefox/firefox %u
Icon=/home/frl/firefox/browser/chrome/icons/default/default128.png
Terminal=false
Categories=Network;WebBrowser;
StartupWMClass=firefox
```
 
Then make it executable and register it:
 
```bash
chmod +x ~/.local/share/applications/firefox-manual.desktop
update-desktop-database ~/.local/share/applications
```
 
### 3. Pin to the taskbar
 
```bash
python3 - <<'PY'
import ast, subprocess
schema = "org.gnome.shell"
key = "favorite-apps"
cur = subprocess.check_output(["gsettings","get",schema,key], text=True).strip()
lst = ast.literal_eval(cur)
app = "firefox-manual.desktop"
if app not in lst:
    lst.append(app)
subprocess.check_call(["gsettings","set",schema,key,str(lst).replace("'", '"')])
print("Pinned:", app)
PY
```


## Configuring Radio
 
### Doodle Labs Radio — MAVLink Mesh Setup
 
### 1. Set up the physical connection
 
Connect the Doodle Labs radio via Ethernet, then assign an IP on the same subnet and bring the interface up:
 
```bash
sudo ip addr add 10.223.x.x/16 dev en...
sudo ip link set en... up
```
 
> Replace `10.223.x.x` with your chosen IP and `en...` with your actual interface name (check with `ip link`).
 
### 2. Configure via the web UI
 
Navigate to the Doodle Labs web UI using the radio's IP address in a browser, then:
 
1. Go to **Advanced**
2. Navigate to **Services → GCS Finder Configuration**
   - Enable GCS Finder
   - Set the port to **14550**
   - Set the baud to **115200**
### 3. Configure the firewall
 
1. Navigate to **Network Configuration → Firewall → Traffic Rules**
2. Find **Allow Mavlink Router** and enable it
3. Edit the rule to use the same port (**14550**)
