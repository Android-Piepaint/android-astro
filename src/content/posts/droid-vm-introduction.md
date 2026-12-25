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

[Droid VM](https://github.com/Droid-VM/droidvm) 是由 WoA 開發者 BigfootACA 所開發的虛擬機類軟體。是2026年新出現的虛擬機相關軟體，支援 `crosvm`, QEMU 作爲 backend，可以使用 Arm 傳統的 EL2 模式下的 hypervisor(`/dev/kvm`)，也支援 Qualcomm Gunyah(`/dev/gunyah`), Mediatek Genizone(`/dev/gzvm`) 等「重新」開發的新式 hypervisor。長期以來，Android 平臺跑虛擬機僅有兩種方案，要嘛用 Limbo Emulator，圖形化 frontend，使用直觀，易於上手，但是 QEMU 版本比較舊，整個專案目前也不再積極開發維護(最近一次 commit 提交於2022年)；要嘛就自己用 Termux 設定 Chroot 跑 QEMU。並且除去原型機以外的裝置默認拔掉 EL2 不給用，許多手機跑虛擬機只能用 software emulation，虛擬機執行效率卡卡的。隨着 Android 13 引入了 Android Virtualization Framework(AVF) 之後，手機晶片廠家才紛紛重新拾起那個被他們拔掉的「硬體虛擬化」機能，開始實作非標準化的 Hypervisor。</br>
</br>
Droid VM 本質上是將 `crosvm` QEMU 二者統合而實作的 GUI Frontend，支援跑保護虛擬機(Protected VM)，非保護虛擬機(Non-protected VM)和僞非保護虛擬機(Pseudo Non-protected VM)[^1]模式的支援。同時提供對於標準 Linux KVM Hypervisor，Qualcomm Gunyah，Mediatek Genizone 等 Hypervisor 的支援，較爲新(截至臺北當前時間:2026年12月25日)的版本還提供 AVF 的支援。</br>
Droid VM 是開源軟體，其原始碼按照 GPL v3 協定公開，其有方便中國使用者下載系統映像的網址或 API (api.classfun.cn)，因其爲中國網址，不排除有藉此蒐集使用者資訊並上傳的可能。對於重視隱私的使用者，建議優先使用發行版官方提供的映像下載網址，並可透過 AdAway 或其他防火牆工具限制不必要的第三方連線。</br>

我覺得 Droid VM 比起 Limbo Emulator 而言，bug 沒有那麼多，SM8650 平臺的 Gunyah 記憶體管理存在已知問題，在啟動虛擬機時可能出現記憶體分配失敗，導致虛擬機因 OOM 而退出。雖然可以嘗試使用修改過的 Kernel Module 或 Hugepage Reserve Module 解決記憶體分配問題，但這些方案仍有一定風險。我在 SM8650 裝置上實際測試時，安裝修改後的 Kernel Module 甚至出現了 kernel panic 及重新啟動的問題。</br>

相較之下，SM8750 及更新的晶片改善了 Gunyah 記憶體管理，因此這類問題已大幅減少。</br>

<img src="/assets/droidvm-home.png" width="50%">

<img src="/assets/droidvm-setting.png" width="50%">

<img src="/assets/droidvm-uart.png" width="50%">

# 特徵

目前有：

- 支援多虛擬機 backend: 支援管理/新增基於 CrosVM/QEMU/AVF 的虛擬機；
- 支援基於 EDK Ⅱ 的 UEFI 韌體啓動，也可以使用 direct kernel boot；
- GPU 3D加速：支援使用 VirGL, Gfxstream, 以及 software rendering；
- 多種控制方式：Surface passthrough, 內建 VNC，外置顯示器；
- 支援終端控制臺：以 Termux 爲基盤的控制臺，提供檢視 VM log, 虛擬機 boot UART 控制臺的能力；
- 如同 Virtualbox/VMWare 一樣創建/匯入虛擬機(`*.vmpkg` )檔案；
- 以及一般 QEMU/`crosvm` 的所有機能...

DroidVM 主要整合了 QEMU 與 CrosVM 兩種 Virtual Machine Monitor(VMM)，並支援透過 Linux KVM，Qualcomm Gunyah，MediaTek GenieZone 等 Hypervisor 執行虛擬機。此外，專案亦涉及 Android Virtualization Framework(AVF)的整合，使其能夠與 Android 原生虛擬化環境進行配合(僅限於 Headless VM)[^2]。可以簡單地看作是統合了 `crosvm`，QEMU 等基於命令列介面工具的 GUI Frontend。</br>
</br>

較舊的 Limbo 雖然也是基於 QEMU 的虛擬機 App，但因爲採用的 QEMU 版本較爲老舊，以及在較爲新的裝置上無法使用 KVM 而慢慢變得較爲少使用。針對 Pixel 6 及之後的 Tensor 晶片平臺[亦有 fork 進行維護](https://github.com/wasdwasd0105/limbo_tensor)，但是僅限於 Pixel 手機使用。而使用 Termux Chroot 的命令列設定也不夠直觀。沒有在 Linux 上設定過 QEMU 的使用者可能會無從下手。</br>

Droid VM 目前最新版是 0.0.6，但也有每夜由 GitHub Actions 自動建置的 nightly version，更新速度比較快，也會有比較新的功能可以使用，例如 WebUI，使用者可以從瀏覽器存取並管理虛擬機。

# Droid VM 的運作機理

Droid VM 存取硬體裝置可用的 Hypervisor，例如 Linux KVM，Qualcomm Gunyah，Mediatek Genizone 來提供執行基於硬體的虛擬機的能力。Droid VM 會利用 Root 權限，啓動自身的守護程式 `droidvmd`。然後 App Frontend 會藉助 `droidvmd` 調用 `crosvm` `qemu` 等工具程式創建虛擬機。Droid VM 應用則提供 VNC，Direct surface passthrough，以及管理虛擬機設定檔案。</br>

# 下載 Droid VM

參考[網站說明](https://droid-vm.github.io/en/)，下載和設定 Droid VM。Droid VM 要求手機必須可以解鎖 Bootloader，已經獲取 Root 權限。並支援硬體虛擬化。若不想 Root 裝置，也有 ADB/Shizuku 模式可以使用。</br>

# 設定虛擬機
:::note
本文以 Alpine Linux 的 aarch64 安裝映像為例。請勿下載 x86_64 ISO，否則 Guest CPU 架構與虛擬機硬體平台不相容。
:::

下面 Piepaint 就來演示如何在手機上設定 Alpine Linux 虛擬機。</br>
</br>
首先，下載並安裝 Droid VM 應用，在 Root 管理員中授予 Droid VM Root 權限。之後完成 App 中的設定指引就可以了，之後不要忘記拒絕所有使用者條款。</br>

<img src="/assets/droidvm-home.png" width="50%">

之後，點按「VM」標籤，虛擬機類型選擇「自訂」，虛擬機名稱填寫「Alpine Linux」或其它類似名稱。然後設定虛擬機的 CPU 核心數量和記憶體容量。建議至少分配兩個 vCPU 和 2048 MB RAM。如果準備安裝帶有圖形桌面環境的 Linux 發行版，建議分配 4096 MB 或更多記憶體。需要注意的是，不應將手機的大部分實體記憶體全部分配給虛擬機，否則可能導致 Android Host 發生 OOM 甚至直接當機。</br>

<img src="/assets/droidvm-guide-1.png" width="50%">

接下來要選擇虛擬機所採用的 Hypervisor。如果妳使用 Tensor，Rockchip, Allwinner 等晶片，且裝置作業系統存在 `/dev/kvm` node，或是常見的 x86 處理器，「Hypervisor」 選項需選擇「Linux KVM」；如果妳使用 Qualcomm SM8650 及之後的晶片，且裝置支援使用 Gunyah Hypervisor，請使用「Qualcomm Gunyah」；如果是 Mediatek 晶片，支援使用 KVM 的晶片同第一種情況，支援 Genizone Hypervisor 的晶片需要選擇「MediaTek Genizone」。否則，請改用「Software」選項進行軟體模擬。</br>

<img src="/assets/droidvm-guide-2.png" width="50%">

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

執行 `ls /dev/kvm` 也會看到 `/dev/kvm` node 設備。如果妳的裝置沒有上述任一 Hypervisor，請改用 QEMU 搭配 Software Emulation 跑基於軟體模擬的虛擬機。裝置支援 Gunyah Hypervisor，卻沒有建置保護虛擬機韌體(Protected VM Firmware, `pvmfw`)的裝置可以通過移植其它建置了該韌體的裝置之韌體解決這個問題，但不屬於這篇文章的介紹範圍。</br>

之後選擇虛擬機所使用的 Backend，默認用 `crosvm` 就可以，若 `crosvm` 開不起來再改用 QEMU 試一試。</br>

設定虛擬機的開機韌體，如果 UEFI 韌體在妳的裝置上無法使用，請改用「Direct kernel boot」，使用預設的 Linux 核心，或是自己建置的核心開機。</br>

<img src="/assets/droidvm-guide-3.png" width="50%">

如果使用 UEFI 韌體開機，請打開下面的「使用 UEFI 環境變數」選項的開關，可以支援作業系統設定 EFI 變數。並在支援的情況下保存開機項目及其他 UEFI 設定。如果安裝 GRUB 時出現 EFI Variables 或 NVRAM 相關錯誤，應先檢查虛擬機的 UEFI 變數儲存設定及韌體支援情況。</br>
如果想要使用自訂 EDK Ⅱ UEFI 韌體，請改用 QEMU backend，`crosvm` 則使用內建的 UEFI 韌體。</br>

之後添加虛擬硬碟。和 Linux 常用的 Virt Manager 不同，需要先於「虛擬硬碟」選項中建立硬碟，制定大小和格式，這就是要安裝 Alpine Linux 的硬碟。</br>

<img src="/assets/droidvm-guide-6.png" width="50%">

<img src="/assets/droidvm-guide-4.png" width="50%">

<img src="/assets/droidvm-guide-7.png" width="50%">

選擇先前建立好的硬碟，總線類型選擇「`VirtIO`」，再新增一個虛擬光碟，目錄爲下載好的 Alpine Linux Arm 安裝映像，總線選擇「`SCSI`」或者「`CDROM`」。</br>

設定網路，和 Linux 常用的 Virt Manager 不同，虛擬機的網路卡需要事先在「網路」選單中建立一個 Linux 或 gVisor bridge 網路，之後才可以再於虛擬機中新增並設定(在第一次打開 App 時，指引會自動建立一個 Linux bridge 網路介面)。Droid VM 支援 Linux/gVisor 的 L2 bridging 和 L3 Routing 機能(gVisor 僅支援 L3 Routing)。 </br>

:::tip
什麼是 Linux/gVisor Bridge?
Linux / gVisor Bridge 並不是 gVisor 官方單一命名的某個協定，而是指將 gVisor 沙箱(Sentry)內建的使用者空間網路堆疊 `netstack`，透過 Linux 網路介面與主機或其他容器/沙箱串接起來的橋接拓撲。在架構上，gVisor 的 netstack 為了安全隔離，通常不會直接拿主機的 socket 處理連線，而是透過底層 link layer(常見為 `AF_PACKET` raw socket，共用記憶體或外部 netproxy)收發包含鏈路層／網路層標頭的封包；主機端則常用 `veth` pair，Linux Bridge（或 CNI bridge 外掛）與路由規則把這些封包送到目的地。</br>

DroidVM 提供兩種不同的虛擬網路實作：Linux Bridge 和 gVisor Bridge。前者利用 Linux 核心提供的網路橋接功能，後者則使用 gVisor 的使用者空間網路堆疊(User-space Network Stack)處理虛擬機的網路連線。</br>

二層橋接(L2 Bridging)，運作於乙太網路的影格層(Ethernet Frame/ MAC)，把沙箱的虛擬網卡掛進同一個廣播網域(Broadcast Domain)中，沙箱可與主機或同節點工作負載處於同一 IP 子網路，對傳統依賴同網段廣播/探索的協定較友善。</br>

三層路由(L3 Routing)，在 IP 封包層做轉發，每個沙箱或網路命名空間通常擁有獨立的 IP 子網路或點對點位址，跨網段或進出主機皆走路由表。</br>
他們的長短點如下：</br>

|類型|特徵|長點|短點|
|----|----|----|----|
|L2 Bridging|據 MAC 位址進行轉發；共用廣播網域；貼近傳統 LAN 拓撲|協定相容性高；同網段接入直覺；維運簡單|安全能力弱；跨節點擴充能力有限；對沙箱／gVisor 較不貼合；依賴上游網路橋接能力，Wi-Fi 等介面可能需要 Pseudo-bridge(僞橋接)|
|L3 Routing|子網切分，邊界明確；控制面與可觀測性強；依賴轉發與狀態管理|隔離與策略控制強；跨節點與叢集擴展佳；便於觀測，易於除錯|配置與拓撲門檻高；依賴廣播的協定受限；硬體資源開銷大|

Linux Bridge 支援 L2，L3 兩種模式，效能較好，亦支援 Secondary Networks 等功能。gVisor Bridge 則僅支援 L3 Routing，但提供 IPv6 SNAT 和 IPv6 Port Forwarding 等進階功能。</br>

對一般使用者而言，建議優先使用 Linux Bridge + L3 Routing，這也是 DroidVM 官方文件所推薦的預設網路配置。</br>
:::

<img src="/assets/droidvm-guide-5.png" width="50%">

最後設定虛擬機畫面及 3D 加速，如果使用 Native Display，可以根據裝置本身的 Vulkan 驅動程式支援情況調整 GPU-blit provider。一般可以先嘗試 Vulkan(system)，但這個選項並非所有裝置都能完整支援。如果遇到畫面異常或相關擴充功能缺失，可以改用 CPU Copy 等後備方式。</br>

<img src="/assets/droidvm-guide-8.png" width="50%">

全部完成設定後，儲存變更。之後點下「Start」來開機虛擬機！順利的話，妳應該會看到 Tianocore 的 boot logo，然後進入 Alpine Linux 的 Live CD。</br>

<img src="/assets/droidvm-booting.png" width="50%">

<img src="/assets/droidvm-alpine.png" width="50%">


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

[^1]:需要使用 Gunyah Hypervisor + CrosVM 才可以設定，因爲 Gunyah 不能執行非保護虛擬機而設立的折衷方法。
[^2]:僅限於 Headless VM