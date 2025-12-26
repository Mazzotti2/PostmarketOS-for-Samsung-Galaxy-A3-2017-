# postmarketOS for Samsung Galaxy A3 (2017)
Pre-build image of Samsung a3y17lte with xfce4.
postmarketOS wiki for [smaung-a3y17lte](https://wiki.postmarketos.org/wiki/Samsung_Galaxy_A3_2017_(samsung-a3y17lte))

## Downloads
You can find pre-built Recovery ZIP images in the **[Releases](https://github.com/Mazzotti2/PostmarketOS-for-Samsung-Galaxy-A3-2017/releases)** section.

## Installation using TWRP adb sideload
This is the recommended method for Samsung devices to avoid partitioning issues:

1. Download the latest `.zip` from the Releases page and latest [TWRP](https://dl.twrp.me/a3y17lte/)
2. Boot your device into **TWRP Recovery**.
3. Connect the phone to your PC via USB.
4. In TWRP: Go to **Advanced** -> **ADB Sideload** -> **Swipe to Start**.
5. On your PC, run:

   ```bash
   adb sideload your_filename.zip
   ```

7. In TWRP click **Reboot** -> **System**

## Defalut password for user and sudo is 1
