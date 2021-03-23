:question: While some rules and safe steps need to be respected to avoid damaging units, we recommend using following IDE environment, system configuration, and scripts to work efficiently and safely.

---

# Windows

## CLion

1. ⬇️ Download [CLion](https://www.jetbrains.com/clion/download/download-thanks.html?platform=windows)
2. ⬇️ Install [cygwin64](https://cygwin.com/setup-x86_64.exe) with packages vim, make, cmake, gcc, gdb
3. ⬇️ Install [ARM EABI](https://developer.arm.com/-/media/Files/downloads/gnu-rm/10-2020q4/gcc-arm-none-eabi-10-2020-q4-major-win32.exe?revision=9a4bce5a-7577-4b4f-910d-4585f55d35e8&la=en&hash=068C813EEFFB68060B5FB40E6541BDE7159AFAA0) compiler
4. Configure CLion with `Settings > Build, Execution, Deployment > Toolchain > Cygwin > Make` : write manually the full path to make (do not trust auto-detect). Then select `cygwin` under `Makefile` and `Build Tools > Make`

    ![CLion Settings](https://cloud.femto-st.fr/nextcloud/index.php/apps/files_sharing/publicpreview/YqqCXw2gfdTwiKz?x=2554&y=922&a=true&file=clion%2520config.png&scalingup=0)

5. Open a project and select the Makefile in your working directory
6. Build the project

⚠️ At compiling *Makefile*, you can encounter this kind of error where arm compiler does not find some files because it does not recognizes **cygwin** path. This may be fixed with **minGW**, feel free to try, my own attempt failed, and as this is a non-blocking event it is not worth the loss of time:

```bash
Compiler exited with error code 1: C:\Program Files (x86)\GNU Arm Embedded Toolchain\10 2020-q4-major\bin\arm-none-eabi-gcc.exe -xc -Os -Wall -Wextra -mthumb -mcpu=cortex-m0 -ffreestanding -fdata-sections -ffunction-sections -g -Iinclude/ -c -fpch-preprocess -v -dD -E
arm-none-eabi-gcc.exe: error: /cygdrive/c/Users/rtribhou/AppData/Local/Temp/response-file6161604473888880214.txt: No such file or directory
arm-none-eabi-gcc.exe: error: /cygdrive/c/Users/rtribhou/AppData/Local/Temp/compiler-file11894493322689201128: No such file or directory
arm-none-eabi-gcc.exe: fatal error: no input files
compilation terminated.
```

# Linux

## CLion

1. ⬇️ Install [CLion](https://www.jetbrains.com/clion/download/download-thanks.html?platform=linux) ou `sudo snap install clion --classic`
2. ⚙️ Install packages make, perl
3. ⬇️ Install [ARM EABI](https://developer.arm.com/-/media/Files/downloads/gnu-rm/10-2020q4/gcc-arm-none-eabi-10-2020-q4-major-x86_64-linux.tar.bz2?revision=ca0cbf9c-9de2-491c-ac48-898b5bbc0443&la=en&hash=68760A8AE66026BCF99F05AC017A6A50C6FD832A) compiler
4. Configure build project to run with root privilege

# IDE configuration and routines

If you manage to successfully configure your environments, you should get something like as follow.

![CLion IDE](https://cloud.femto-st.fr/nextcloud/index.php/apps/files_sharing/publicpreview/6JXwXkWfLe68DJF?x=2554&y=922&a=true&file=CLion%2520IDE.png&scalingup=0)

*CLion IDE with (1) tstack firmware code (2 & 3) python GUI (4) GUI console output (5) gateway relay script (6) m3_ice commands*

→ `arm-none-eabi-size Tstack_ondemand_v6.5/Tstack_ondemand_v6.5.elf` to get program size.

## 🔐Programming-safe script

Each time you compile a new firmware in (1) you can test it straight away writing the following command below in (5) which uploads the new firmware, update the CFO and sets chips ID automatically.

→ `py m3_relay.py -p "../pm-firmware/Tstack_ondemand_v6.5/Tstack_ondemand_v6.5.hex"`