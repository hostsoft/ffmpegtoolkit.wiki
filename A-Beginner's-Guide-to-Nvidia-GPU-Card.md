# About Guide

> This guide will help you get your Nvidia GPU Instance up and running on a number of popular distributions. To prepare your FFmpegToolkit, you will need to install NVIDIA’s proprietary drivers using NVIDIA’s CUDA Toolkit.

## Fix Problem

> disable Nouveau nvidia driver

#### Mode #1

```shell
cat > /etc/modprobe.d/blacklist-nouveau.conf <<EOF
blacklist nouveau
blacklist nvidiafb
options nouveau modeset=0
EOF
sudo dracut --force
reboot  # upgrade must reboot
```

#### Mode #2

```shell
grub2-editenv - set "$(grub2-editenv - list | grep kernelopts) nouveau.modeset=0"
reboot  # upgrade must reboot
```

## Deploy

** install nv-codec-header **

```shell
cd /opt
[[ -d "nv-codec-headers" ]] && rm -rf nv-codec-headers
git clone https://git.videolan.org/git/ffmpeg/nv-codec-headers.git
cd nv-codec-headers
make && make install
```

** Check hardware vendor to find driver **

```shell
## check vendor
yum install -y pciutils && lspci -v | egrep -i --color 'vga|3d|2d'

## print return
00:03.0 VGA compatible controller [0300]: NVIDIA Corporation TU102GL [Quadro RTX 6000/8000] [10de:1e30] (rev a1) (prog-if 00 [VGA controller])
    Subsystem: NVIDIA Corporation Quadro RTX 6000 [10de:12ba]
## So you use RTX 6000
## Step1 -> open https://www.nvidia.com/download/index.aspx?lang=en-us
## Step2 -> find latest versions
```

** Install Drivers **
```shell
cd /opt
nv_ver=440.82 #Change this to latest versions number
wget http://us.download.nvidia.com/XFree86/Linux-x86_64/${nv_ver}/NVIDIA-Linux-x86_64-${nv_ver}.run
cd /opt
nv_ver=440.82
bash NVIDIA-Linux-x86_64-${nv_ver}.run
# install it
```

** Must to Test it **
```shell
#nvidia-smi --query-gpu=gpu_name,gpu_bus_id,vbios_version --format=csv

nvidia-smi

# You should see a similar output:

+-----------------------------------------------------------------------------+
| NVIDIA-SMI 418.67       Driver Version: 418.67       CUDA Version: 10.1     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  Quadro RTX 6000     Off  | 00000000:00:03.0 Off |                  Off |
| 34%   57C    P0    72W / 260W |      0MiB / 24190MiB |      0%      Default |
+-------------------------------+----------------------+----------------------+

+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID   Type   Process name                             Usage      |
|=============================================================================|
|  No running processes found                                                 |
+-----------------------------------------------------------------------------+

# if you got "No devices were found" , Don't try next step
# maybe has some error, please reinstall system to try

# Some Command For Debug and Check

## Check GPU status
nvidia-smi -i 0 -q
## Check Nvidia Card
cat /proc/driver/nvidia/gpus/0000\:0[1-2]\:00.0/information
## Check and list
sudo yum list nvidia-*
ls -l /dev/nvidia*
lspci | grep -i nvidia
lsmod | grep nvidia
lsmod | grep nouveau
modinfo nvidia
## Check Dmesg error logs
dmesg | grep fail
dmesg | grep NVRM
# Nvidia card check tools and DKMS status
nvidia-bug-report.sh
dkms status

# Rescan device
# 删除设备 Remove PCIe device
echo -n 1 > /sys/bus/pci/devices/0000\:01\:00.0/remove
sleep 1
# 更改PCIe电源控制 , change PCIe power control
echo -n on > /sys/bus/pci/devices/0000\:00\:01.0/power/control
sleep 1
# 重新扫描显卡设备, rescan for NVIDIA card (defaults to power/control = on)
echo -n 1 > /sys/bus/pci/rescan
# 一些时候需要重新载入内核模块
# modprobe nvidia


```


** Install CUDA **

```shell
# open => https://developer.nvidia.com/cuda-downloads
# Choose distro to download

# if you wait use localfile
cd /opt
wget http://developer.download.nvidia.com/compute/cuda/11.0.1/local_installers/cuda_11.0.1_450.36.06_linux.run
bash cuda_*_linux.run

# if you want use the RPM
cd /opt
sudo dnf config-manager --add-repo http://developer.download.nvidia.com/compute/cuda/repos/rhel8/x86_64/cuda-rhel8.repo
sudo dnf clean all
sudo dnf -y module install nvidia-driver:latest-dkms
sudo dnf -y install cuda

```




## Some Resource

how-to-load-balance-nvidia-cuda-accelerated-transcoding-across-gpus
https://www.wowza.com/docs/how-to-load-balance-nvidia-cuda-accelerated-transcoding-across-gpus

The article below shows the list of Nvidia cards that support video encoding and decoding. Nvidia restricts two outgoing video streams at the driver level for their GTX and RTX consumer grade video cards. We do not provide support for consumer grade GPUs.
https://developer.nvidia.com/video-encode-decode-gpu-support-matrix

Our Transcoder benchmarks use older Quadro cards in the Maxwell family. This should give you an idea of what to expect.
https://www.wowza.com/docs/wowza-transcoder-performance-benchmark

https://superuser.com/questions/1236275/how-can-i-use-crf-encoding-with-nvenc-in-ffmpeg

https://www.wowza.com/docs/server-specifications-for-nvidia-nvenc-and-nvidia-cuda-acceleration-with-wowza-transcoder

http://compression.ru/video/codec_comparison/hevc_2019/









