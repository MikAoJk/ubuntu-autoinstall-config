# Automated installation of Ubuntu
for more info see: https://github.com/canonical/autoinstall-desktop/tree/main?tab=readme-ov-file#using-ubuntu-live-server-to-automate-desktop-installation

# Steps to add the [autoinstall.yaml](autoinstall.yaml) to the root of the iso image
1. install xorriso
``` bash
sudo apt install xorriso
```
2. Download the ISO Image
https://ubuntu.com/download/desktop
3. Create the Custom ISO 
> [!NOTE]
> Change the input ISO path to match your download. Run this command from the repository root, or replace `autoinstall.yaml` with the path to your file.
``` bash
xorriso -indev ~/Downloads/ubuntu-26.04.1-desktop-amd64.iso \
  -outdev custom-ubuntu-26.04.1-desktop-amd64.iso \
  -volid "My AutoInstall Ubuntu Image" -joliet on \
  -map autoinstall.yaml /autoinstall.yaml \
  -boot_image any replay
```

4. Create a bootable USB flash drive with [an image writer](https://ubuntu.com/desktop/docs/en/latest/how-to/create-a-bootable-usb-stick/)
5. Boot your laptop or PC from the USB flash drive