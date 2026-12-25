---
title: Droid VM 軟體紹介 -- 在 Android 上跑起原生效能的虛擬機，告別軟體模擬
published: 2026-12-25
description: ''
image: 'assets/droidvm-intro.jpg'
tags: [FOSS, KVM, Android]
category: 'Android related'
draft: false
lang: 'zh_TW'
---

Droid VM 虛擬機 App 可以說是 Android 上最易於使用的虛擬化類 App。</br>

# Droid VM 軟體紹介

[Droid VM](https://github.com/Droid-VM/droidvm) 是由 WoA 開發者 BigfootACA 所開發的虛擬機類軟體。是2026年新出現的虛擬機相關軟體，支援 `crosvm`, QEMU 作爲 backend，可以使用 Arm 傳統的 EL2 模式下的 hypervisor(`/dev/kvm`)，也支援 Qualcomm Gunyah(`/dev/gunyah`), Mediatek Genizone(`/dev/gzvm`) 等「重新」開發的新式 hypervisor。長期以來，Android 平臺跑虛擬機僅有兩種方案，要嘛用 Limbo Emulator，圖形化 frontend，使用直觀，易於上手，但是 QEMU 版本比較舊，整個專案目前也不再積極開發維護；要嘛就自己用 Termux 設定 Chroot 跑 QEMU。並且除去原型機以外的裝置默認拔掉 EL2 不給用，許多手機跑虛擬機只能用 software emulation，虛擬機執行效率卡卡的。隨着 Android 13 引入了 Android Virtualization Framework(AVF) 之後，手機晶片廠家才紛紛重新拾起那個被他們拔掉的「硬體虛擬化」機能，開始實作非標準化的 Hypervisor。</br>
</br>
Droid VM 本質上是將 `crosvm` QEMU 二者統合而實作的 GUI Frontend，支援跑保護虛擬機(Protected VM)，非保護虛擬機(Non-protected VM)和僞非保護虛擬機(Pseudo Non-protected VM)模式的支援。同時提供對於標準 Linux KVM Hypervisor，Qualcomm Gunyah，Mediatek Genizone 等 Hypervisor 的支援，較爲新(截至臺北當前時間:2026年12月25日)的版本還提供 AVF 的支援。</br>
Droid VM 是開源軟體，其原始碼按照 GPL v3 協定公開，其有方便中國使用者下載系統映像的網址或 API (api.classfun.cn)，因其爲中國網址，不排除有藉此蒐集使用者資訊並上傳的可能。需要使用 AdAway 等 AD Blocker 屏蔽連線，或禁止其存取網際網路。</br>

我覺得 Droid VM 比起 Limbo Emulator 而言，bug 沒有那麼多，除了高通 SM8650 晶片平臺的裝置因爲資源管理員(Resources Manager)問題，會導致虛擬機 OOM 而退出。雖然有改進過的 kernel module 可以使用，但經過我多次實驗，開啓虛擬機後，手機就當機重啓了。除非分配巨頁保留(Hugepages reserve)爲虛擬機提供足夠記憶體。8750 及之後的晶片改善了資源管理員的程式碼，不會有這個問題。</br>

<img src="/assets/droidvm-home.png">

<img src="/assets/droidvm-setting.png">

<img src="/assets/droidvm-uart.png">

# 特徵

目前有：

- 支援多虛擬機 backend: 支援管理/新增基於 CrosVM/QEMU/AVF 的虛擬機；
- 支援基於 EDK Ⅱ 的 UEFI 韌體啓動，也可以使用 direct kernel boot；
- GPU 3D加速：支援使用 VirGL, Gfxstream, 以及 software rendering；
- 多種控制方式：Surface passthrough, 內建 VNC，外置顯示器；
- 支援終端控制臺：以 Termux 爲基盤的控制臺，提供檢視 VM log, 虛擬機 boot UART 控制臺的能力；
- 如同 Virtualbox/VMWare 一樣創建/匯入虛擬機(`*.vmpkg` )檔案；
- 以及一般 QEMU/`crosvm` 的所有機能...

Droid VM 是整合了 QEMU，CrosVM 和 AVF 三種 Android 常見的設定虛擬機方法於一起虛擬機應用程式。可以簡單地看作是統合了 `crosvm`，QEMU 等基於命令列介面工具的 GUI Frontend。</br>
</br>

較舊的 Limbo 雖然也是基於 QEMU 的虛擬機 App，但因爲採用的 QEMU 版本較爲老舊，以及在較爲新的裝置上無法使用 KVM 而慢慢變得較爲少使用。針對 Pixel 6 及之後的 Tensor 晶片平臺[亦有 fork 進行維護](https://github.com/wasdwasd0105/limbo_tensor)，但是僅限於 Pixel 手機使用。而使用 Termux Chroot 的命令列設定也不夠直觀。沒有在 Linux 上設定過 QEMU 的使用者可能會無從下手。</br>

Droid VM 目前最新版是 0.0.6，但也有每夜由 GitHub Actions 自動建置的 nightly version，更新速度比較快，也會有比較新的功能可以使用，例如 WebUI，使用者可以從瀏覽器存取並管理虛擬機。

# Droid VM 的運作機理

Droid VM 存取硬體裝置可用的 Hypervisor，例如 Linux KVM，Qualcomm Gunyah，Mediatek Genizone 來提供執行基於硬體的虛擬機的能力。Droid VM 會利用 Root 權限，啓動自身的守護程式 `droidvmd`。然後 App Frontend 會藉助 `droidvmd` 調用 `crosvm` `qemu` 等工具程式創建虛擬機。Droid VM 應用則提供 VNC，Direct surface passthrough，以及管理虛擬機設定檔案。</br>

# 下載 Droid VM

參考[網站說明](https://droid-vm.github.io/en/)，下載和設定 Droid VM。Droid VM 要求手機必須可以解鎖 Bootloader，已經獲取 Root 權限。並支援硬體虛擬化。

# 設定虛擬機

下面 Piepaint 就來演示如何在手機上設定 Alpine Linux 虛擬機。</br>
</br>
首先，下載並安裝 Droid VM 應用，在 Root 管理員中授予 Droid VM Root 權限。之後完成 App 中的設定指引就可以了，之後不要忘記拒絕所有使用者條款。</br>

<img src="/assets/droidvm-home.png">

之後，點按「VM」標籤，虛擬機類型選擇「自訂」，虛擬機名稱填寫「Alpine Linux」或其它類似名稱。</br>

<img src="/assets/droidvm-guide-1.png">

接下來要選擇虛擬機所採用的 Hypervisor。如果妳使用 Tensor，Rockchip, Allwinner 等晶片，且裝置作業系統存在 `/dev/kvm` node，或是常見的 x86 處理器，「Hypervisor」 選項需選擇「Linux KVM」；如果妳使用 Qualcomm SM8650 及之後的晶片，且裝置支援使用 Gunyah Hypervisor，請使用「Qualcomm Gunyah」；如果是 Mediatek 晶片，支援使用 KVM 的晶片同第一種情況，支援 Genizone Hypervisor 的晶片需要選擇「MediaTek Genizone」。否則，請改用「Software」選項進行軟體模擬。</br>

<img src="/assets/droidvm-guide-2.png">

想要檢視裝置是否支援虛擬化，在有 Root 權限的 Shell 中，鍵入 `ls /dev` 命令語，然後檢視返還結果中是否包含有 `gunyah` `gzvm` 單語，如果包含，說明裝置支援 Gunyah 或者 Genizone Hypervisor。</br>
KVM Hypervisor 的檢定方法不同於上述二者。Linux 核心必須執行在 EL2 等級下才可以存取 Arm 裝置的 Hypervisor，否則該裝置僅可以作爲 VM Guest 使用，不能使用 VM Host 及虛擬機相關的機能。</br> 
確認 Linux kernel 是否執行於 EL2 等級，需要從 `dmesg` 中取得相關訊息，鍵入 `dmesg | grep EL2` 命令語，應該會看到下面的訊息：</br>

```yaml
# dmesg | grep EL2
[    0.005043] CPU: All CPU(s) started at EL2
```

或者使用 `dmesg | grep kvm` 命令語，如果出現 `VHE mode initialized successfully` 提示，代表裝置可以使用 KVM：</br>

```yaml
# dmesg | grep kvm
[    0.056568] kvm [1]: nv: 571 coarse grained trap handlers
[    0.056643] kvm [1]: nv: 710 fine grained trap handlers
[    0.056689] kvm [1]: IPA Size Limit: 36 bits (Reduced IPA size, limited VM/VMM compatibility)
[    0.056702] kvm [1]: Non-architectural vgic, tainting kernel
[    0.056704] kvm [1]: GICv3: no GICV resource entry
[    0.056705] kvm [1]: disabling GICv2 emulation
[    0.056707] kvm [1]: GICv3 sysreg trapping enabled ([G0G1D], reduced performance)
[    0.056735] kvm [1]: GIC system register CPU interface enabled
[    0.056740] kvm [1]: vgic interrupt IRQ33
[    0.056764] kvm [1]: VHE mode initialized successfully
```

執行 `ls /dev/kvm` 也會看到 `/dev/kvm` node 設備。如果妳的裝置沒有上述任一 Hypervisor，請改用「Software Emulation」，跑基於軟體模擬的虛擬機。裝置支援 Gunyah Hypervisor，卻沒有建置保護虛擬機韌體(Protected VM Firmware, `pvmfw`)的裝置可以通過移植其它建置了該韌體的裝置之韌體解決這個問題，但不屬於這篇文章的介紹範圍。</br>

之後選擇虛擬機所使用的 Backend，默認用 `crosvm` 就可以，若 `crosvm` 開不起來再改用 QEMU 試一試。</br>

設定虛擬機的開機韌體，如果 UEFI 韌體在妳的裝置上無法使用，請改用「Direct kernel boot」，使用預設的 Linux 核心，或是自己建置的核心開機。</br>

<img src="/assets/droidvm-guide-3.png">

如果使用 UEFI 韌體開機，請打開下面的「使用 UEFI 環境變數」選項的開關，可以支援作業系統設定 EFI 變數。否則裝系統時可能會有 `grub` 相關的錯誤。</br>

之後添加虛擬硬碟。和 Linux 常用的 Virt Manager 不同，需要先於「虛擬硬碟」選項中建立硬碟，制定大小和格式，這就是要安裝 Alpine Linux 的硬碟。</br>

<img src="/assets/droidvm-guide-6.png">

<img src="/assets/droidvm-guide-4.png">

<img src="/assets/droidvm-guide-7.png">

選擇先前建立好的硬碟，總線類型選擇「`VirtIO`」，再新增一個虛擬光碟，目錄爲下載好的 Alpine Linux Arm 安裝映像，總線選擇「`SCSI`」或者「`CDROM`」。</br>

設定網路，和 Linux 常用的 Virt Manager 不同，虛擬機的網路卡需要事先在「網路」選單中建立一個 Linux 或 gVisor bridge 網路，之後才可以再於虛擬機中新增並設定(在第一次打開 App 時，指引會自動建立一個 Linux bridge 網路介面)。</br>

<img src="/assets/droidvm-guide-5.png">

最後設定虛擬機畫面及 3D 加速，建議把「GPU-blit provider」設定爲「Vulkan(system)」，避免因爲驅動程式不相容導致問題。</br>

<img src="/assets/droidvm-guide-8.png">

全部完成設定後，儲存變更。之後點下「Start」來開機虛擬機！順利的話，妳應該會看到 Tianocore 的 boot logo，然後進入 Alpine Linux 的 Live CD。</br>

<img src="/assets/droidvm-booting.png">

<img src="/assets/droidvm-alpine.png">


開機後只會有 `tty` 畫面，鍵入 `root` 登入系統。
之後鍵入 `setup-alpine` 安裝 Alpine Linux，接着就會問一系列問題：

```bash
root@alpine:~# setup-alpine
# 鍵盤配置
Select keyboard layout: [us]
Select variant: [us-alt-int]

# 主機名稱
Enter system hostname: [alpine]

# 啟用網路界面
Which one do you want to initialize? [eth0]

# 使用DHCP
Ip  address for eth0? [dhcp]
Do you want to do any manual netowrk configuration? [n]

# 設定Root密碼
New password:

#設定時區
Which timezone are you in? [Asia/Taipei]

#是否設定代理伺服器

HTTP/FTP proxy URL? [none]

# 啟用community套件庫
Enter mirror number: [c]

# 讓Alpine自動抓取速度最快的套件庫站點
Enter mirror number: [f]

# 新增一般使用者帳號"hana"和設定密碼
Setup a user? [hana]
New password for hana:

# 跳過新增SSH金鑰
Enter ssh key or URL for hana: [none]

# 安裝OpenSSH伺服器
Which ssh server? [openssh]

# 將系統安裝至硬碟，Alpine會自動安裝GRUB
Which disk would you like to use? [vda]
How would you like to use it? [sys]
WARNING: Erase the above disk(s) and continue? [y]
```

安裝完成後重開機，登入 `root` 賬號，執行 `apk update && apk upgrade` 更新套件庫。</br>
安裝 `sudo` 套件，並設定 `hana` 為 `sudo` 的管理員：</br>

```bash
apk add sudo
```

執行 `visudo` 將一般使用者加入 `sudo`：</br>

```bash
hana ALL=(ALL:ALL) ALL
```

至此，整個 Alpine Linux 虛擬機也就設定完成了。