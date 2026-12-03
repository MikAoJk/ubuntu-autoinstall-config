# Automated installation of Ubuntu
for more info see: https://github.com/canonical/autoinstall-desktop/tree/main?tab=readme-ov-file#using-ubuntu-live-server-to-automate-desktop-installation

# Steps to add the [autoinstall.yaml](autoinstall.yaml) to the root of the iso image
1. install xorriso
``` bash
sudo apt install xorriso
```
2. Download the ISO Image
https://ubuntu.com/download/desktop
3. Set Up A Working Director
> [!NOTE]
> remeber to change Downloads/ubuntu-26.04.1-desktop-amd64.iso to where your iso image from step 2 is 
``` bash
mkdir myiso && cp Downloads/ubuntu-26.04.1-desktop-amd64.iso myiso/
```
4. Mount the ISO Image
``` bash
cd myiso/ && mkdir isomount && sudo mount -o loop ubuntu-24.04.1-desktop-amd64.iso isomount
```
5. Extract the ISO Contents
``` bash
rsync -a isomount/ extracted
```
6. Copy the Autoinstall YAML File
> [!NOTE]
> remeber to change autoinstall.yaml to where your autoinstall file is
``` bash
sudo cp autoinstall.yaml .
```
7. Repackage the Modified ISO
``` bash
sudo xorriso -as mkisofs -r -V "My AutoInstall Ubuntu Image" -o ../custom-ubuntu.iso \
-J -l -b boot/grub/i386-pc/eltorito.img -c boot.catalog -no-emul-boot -boot-load-size 4 -boot-info-table .
```
8. Create a bootable USB flash drive with this guide: [create-a-bootable-usb-stick](https://ubuntu.com/desktop/docs/en/latest/how-to/create-a-bootable-usb-stick/?_gl=1*1nwiuw0*_gcl_au*MTY3NjMxNDM0Ni4xNzkwODYyNTYwLjEwODcxNzQ3ODQuMTc5NjI4MjE2OC4xNzk2Mjg2NTQzLjE2Mzk0MzgxMS4xNzk2MjgyMTY4LjE3OTYyODY1NDM.)
9. Boot your laptop or PC from the USB flash drive profit!!
