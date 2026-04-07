## ROMs
- `Netcore-MG1200AC-V1.0.7.54189.bin`: extracted from flash
- `Netcore-MG1200AC-V1.2.7.57422.bin`: [Link][1]
- `Netcore-MG1200AC-SH-V1.2.1.331.bin`: [Link][1] 文件名中的“SH”指的是“三六零合作版”，即拼音“Sanliuling Hezuo”的首字母缩写
- `openwrt-rtl8197FS-8367R-ReleaseImage-v2.5-20160906.bin`: extracted from `rtk_openwrtSDK_v2.5.tar.gz`

  ```sh
  dd if=openwrt-rtl8197FS-8367R-ReleaseImage-v2.5-20160906.bin of=kernel.img bs=4 skip=4 count=290657
  dd if=openwrt-rtl8197FS-8367R-ReleaseImage-v2.5-20160906.bin of=rootfs.img bs=4 skip=421888 count=1078273
  ./mkfenglianimage.py -d kernel.img kernel.bin
  ./mkfenglianimage.py -T root -b 0x1fc000 -d rootfs.img rootfs.bin
  # burn rootfs.bin and kernel.bin by hot patching bootrom
  ```

## Boot Code
- `boot.v3.4.11.3.img`: Realtek RTL8197F boot code at 2017.03.01-14:21+0800 v3.4.11.3 (999MHz)
- `boot.v3.4.11B.img`: Realtek RTL8197F boot code at 2017.12.01-13:26+0800 v3.4.11B (999MHz)

[1]: https://www.mydigit.cn/thread-534825-1-1.html
