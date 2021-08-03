This package does support [NVENC](https://en.wikipedia.org/wiki/Nvidia_NVENC) but you must first have CUDA properly configured on the host. This is distro dependent but here is how to do it on some distros:

### Fedora

#### RPMFusion

```sh
# dnf install xorg-x11-drv-nvidia-cuda
# systemctl reboot
```

#### Negativo

```sh
# dnf install nvidia-driver-cuda
# systemctl reboot
```

### Archlinux

https://wiki.archlinux.org/title/NVIDIA#Hardware_accelerated_video_encoding_with_NVENC
