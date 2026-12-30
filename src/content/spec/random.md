---
title: 動態牆
description: ''
image: 'assets/mtp8750-front-view.jpg'
tags: [ublog]
category: 'ublog'
draft: false
lang: 'en'
---

# 動態牆

<img src="/assets/mtp8750-linux3.jpg" >

這是我用於記錄簡單想法的地方，與首頁的長篇文章不同，這裏的部分內容可能會成爲新的文章。因所有內容均爲真人撰寫，因此可能會出現 commit 不及時的情況，更新也可能會出現時延，請諒解。</br>
</br>
這裏的微部落格充滿着各種觀點，尚未經過打磨。他們反映着我的思考和對於理論的理解：有反應時事，有靈光隨想，有政治論議，亦有生活感悟。可能冒犯到所有人，因此這裏的一切僅代表我個人意見，請酌情閱讀。動態牆的一切內容禁止轉載。</br>

> Parrhesia (παρρησία)，即只說真話不欺瞞，有負面的後果也在所不惜。說真話不只是言論自由，真理顯現也符合大眾利益，更是公民義務。唯有對自己誠實才能讓我們解脫。

# 2027 年動態牆

# 2026 年動態牆

## 12月30日

繼續思考手機開機韌體全部 UEFI 化的問題：一定要造 Android 裝置的話，也不是什麼問題。Android-styled boot images 可以改用 UKI 統合核心映像，把裝置的 kernel，initramfs，Android 獨有的開機引數(例: `androidboot.selinux=enforcing androidboot.bootdevice=45444b50.ufshc androidboot.serialno=48616f614f7279`...或者是現在改用 bootconfig 之後的也可以：`bootconfig console=tty0 tcpci_max7759.conf_sbu=0 kvm-arm.mode=nvhe iommu=relaxed loglevel=7 acpi=force acpi_osi!=Darwin bootconfig`)整合在一起，用類似 `systemd-boot` 的 OS loader 來負責管理，如果 Android 裝置有更新，只需重新產生 UKI 映像，同時配置好 OS loader 的設定檔，下次開機後從這個設定檔開機完成更新...同時也可以更新裝置的 UEFI 韌體。至於爲了安全需要的 AVB 驗證反而更加容易了，建置 Android 系統時數位簽名 UKI 映像就可以，由 OS Loader 負責簽章驗證。之後由核心(比如很早就有的 `dm-verity`)在可信的 Root Hash 上負責驗證系統其它分區的完整性。只要發現映像簽章改變，就可以決定是否中止啓動或者限制系統中需要強安全性的內容；Bootloader 鎖也不必存在，改爲基於 UEFI 安全啓動的方法實作就可以。廠家僅需要準備 PK，OS Loader 以及 UKI 映像的簽章於韌體中。PK 負責整個 UEFI 信任啓動的基石，用 KEK 和 DB 負責管理簽章。預設只准許啓動經由廠家數位簽章過的系統開機。一旦發現裝置上 OS Loader 的簽章不再有效，就返回到 UEFI 設定或者 UEFI Fastboot App/Firmware update mode(例如 Windows Phone 就是 ACPI supported UEFI + OS 的例子，當裝置出現問題後，可以藉助 FFU Mode 重新刷機)，要求使用者重新安裝或刷新裝置的作業系統。</br>
Rollback protection 也更方便實作：只要發現舊版本的系統或韌體有漏洞，就把舊版系統 UKI 映像的簽章撤銷，把相關的簽章列入 `dbx` 資料庫。一旦 UEFI 韌體發現裝置執行的 OS 的數位簽章被撤銷(revoked)，就不給開機。還可以配合 TPM 等來增強安全性「解鎖 bootloader」也就變成了「設定 Secure boot」爲關閉或「setup mode」准許使用者設定自己的金鑰，對於重視安全的 Linux 使用者，重新「上鎖」也很容易，按照 Linux 發行版的教學做就可以了(Fedora, Debian 更是默認支援安全啓動)。若是不願採用 UKI 也無妨。現有的 Android build system 在建置裝置 kernel 時，僅需要建置爲可使用 UEFI 引導或者 OS Loader 支援的格式開機就可以了。Android-X86 專案更是很早就驗證了使用 ACPI supported UEFI firmware + GRUB 開機是可能的，Android 可以通過韌體提供的 ACPI table 來枚舉裝置，取得硬體資源資訊，也可以爲他們設定合適的驅動程式來初始化硬體。如果不願使用 ACPI，提供 DTB 也是可以的，只是移植主線核心時會麻煩些...</br>

## 12月29日

- 爲 PC 設計的 GNOME 桌面在手機上使用真的很不方便...如果放在曲面螢幕上就更糟糕了。太靠近螢幕邊緣的元素完全無法點擊。不知道是不是 Panfrost 驅動的問題，搭載 Mali G710 GPU 的 Tensor G2(GS201, Cloudripper)晶片在跑 GNOME 的時候，點開控制中心和通知列的時候都會卡卡的，單純的捲動桌面程式列卻完全沒問題，和我先前的 Rock 5B 單板電腦(RK3588, Mali G610 顯示卡)在 Arch Linux 搭配 upstream kernel 的時候有同樣的症狀。如果改用 Hyprland 這種 WM 就變得順暢了，不過 Flatpak 程式依然有問題。不過都是使用者的問題就是了，畢竟 Pixel 手機本身就是設計用來跑 Android 的，根本不會考慮會有人改裝其它作業系統。</br>
</br>

- 如果各家手機晶片廠家都向 Qualcomm 學習，把自家裝置的開機韌體全部換成 UEFI 實作，同時允許使用者修改開機韌體，那樣移植 Linux 的時候，是否就不用特地建置核心，然後包裝成 Android 那樣的 `boot.img` 映像檔，而是直接沿用 PC 上既有的開機方法：`vmlinuz` + `initramfs` + `systemd-boot` or GRUB？不需要專門的工具就可以方便更新和管理核心，非要追求「Android style」也可以做成 UKI(Unified Kernel Image)把裝置需要的 DTB，kernel，`initramfs` 和開機引數整合起來。還同樣支援簽章驗證。修改開機引數也不用重新產生 `boot.img`，直接從 OS Loader 的配置檔修改/追加就可以了，同時也不會因爲 Android 手機的 ABL 向核心傳遞的無用 `cmdline` 引數影響除錯或產生非預期的行爲。產生 `initramfs` 的時候也不用包裝成 `init_boot.img` ，修改 `initramfs` 腳本也不用每個手機做一個 Initramfs 相關的存儲庫和程式碼，想要修改功能也不必修改相關原始碼，重新建置 `init_boot.img` 映像檔。安裝多個作業系統也會非常容易。只需要準備可以開機且硬體正常作動的 kernel 和一個 Rootfs 就可以實作...如果從一開始就實作 ACPI，並採用 ACPI 支援的硬體和驅動程式，那麼連 DTB 都可以被扔掉...基本的硬體枚舉由 ACPI table 負責，最多開發特定硬體的驅動例如 Display panel，EC driver，NFC chip driver，Touchscreen driver...當然，這樣造出來的就不是穩定耐用的 Android 手機/裝置，而是類似開發板一樣的裝置。不過，如果設計之初就採用 UEFI，ACPI/Devicetree，標準化儲存介面及上游 Linux Driver，這樣的手機理論上可以比目前許多依賴 Android BSP 的手機更容易長期維護。</br>

## 12月28日

- 好吧，我發現羅馬字鍵盤也可以進行簡單的文字混淆。</br>
</br>

- 剛剛看了[Omamobile](https://omamobile.org/)這個基於 Arch Linux Arm 的發行版，支援最好的裝置竟然是 Pixel 7 Pro！要知道 Tensor 晶片除了 Tensor G1 和 G4 二者較爲開源社群討論以外，G2，G3 二代一直少有人知。目前所有硬體都支援，連 upstream 最難驅動的指紋辨識，相機和 NFC 都可以跑通，雖然還是利用了 Android HAL 和 APEX 組件才可以實現...不過這是 Linux，只要不影響裝置正常執行的機能都可以停用，還可以保護隱私：Wifi 網路卡，數據機，GPS，傳感器...不如以後部落格的名字就改名叫 「Cloudripper Piepaint 的個人所藏」吧！</br>

## 12月27日

非韓國鍵盤佈局的筆電要怎麼方便的鍵入韓國語？除了在自己的鍵盤上貼上諺文字母，或者改用[線上打字工具](https://latype.com/dubeolsik/)似乎就再也沒有其它方法了。好在各大 Linux 發行版提供的韓國語輸入法(`ibus-hangul` `fcitx5-hangul`)...不對，應該叫「入力機」，除了提供常見的「二套式(두벌式)」「三套式(세벌式)」以外，還有提供「羅馬字(로마字)」的輸入方式。羅馬字輸入方式不需要記住每個按鍵對應的諺文字母，而是直接使用拉丁字母，依照韓語羅馬字拼寫規則輸入韓語單字，再由輸入引擎轉換成對應的諺文。如同注音一樣鍵入韓語單字。例如「昇陽山驛(승양산역)」使用羅馬字鍵盤的打法是：「Seung-yang-san-yeok」，而使用「二套式」的打法是：「tmd-did-tks-dur」。羅馬字鍵盤不需要在鍵盤上貼諺文字母，只需要使用者記住單字的發音即可打出對應單字。當然，因爲「二套式」打法中擊鍵的字母有可能拼成一個英文單字(看看上面例子中的「did，對應諺文「양」)，因此也可以作爲傳送加密訊息的文字混淆方式(比如日本語的 Mikaka 混淆法，用日本語鍵盤打英文)。</br>

## 12月26日

當我們正在享受耶誕假期的快樂和輕鬆時，卻無人發覺中文電算化時代的先驅者已然殞落。這位偉大的中文電算學專家，漢卡發明家，倉頡輸入法發明人，同時亦是中國文化，漢字文化的卓越研究者：朱邦復 先生，已於2026年12月25日安詳辭世。</br>
雖然生於中國，卻是偉大的中華民國發明家。朱邦復先生是1980年代個人電腦興起的時候，提出要在台灣發展中文電腦編碼的重要人物，他不僅發明在 TTY 顯示漢字的方法，提出漢字編碼，還發明了以字根為輸入漢字方法的倉頡輸入法，乃最早的中文輸入法之一。按照大家都熟悉的發展觀，之後的結局應該是，朱邦復先生藉助自身的許多研究成果得以發家致富，還爲自己的輸入法申請了專利，對吧？</br>
</br>
但是朱邦復先生，他並沒有這麼做！他沒有把自己的倉頡輸入法作爲盈利工具和生計手段，而是無私地放棄版權，作爲公有領域無償釋出，讓後人可以自由地基於他的研究成果，繼續改善並創作出自己的作品。因此各大作業系統都有提供倉頡輸入法，Linux 的倉頡輸入法(`ibus-rime` `fcitx5-table-extra` + `cangjie5` )更是 GPL 協定授權的自由軟體。</br>
</br>
我小時候學習新注音，後來又學習了現代漢語拼音，因此不需要印有注音符號或是中文字符的鍵盤就可以打字。雖然我不會使用倉頡輸入法，但這不會影響我感謝朱邦復先生對於電算學時代電腦中文化作出的卓越貢獻。</br>
辛苦您89年間，對於漢字文化和電算化時代以來，電腦中文化和漢字電算化的辛勤付出，好好休息吧，朱先生。辛苦了。</br>

## 12月25日

耶誕節快樂！諸位閱覽者...我的部落格已經陪伴了各位1年多了，不知道各位有沒有從這裡受到一些啓發或者靈感呢?</br>

## 12月24日

在網路資源唾手可得的現在，如果妳的作品不夠稀缺性，親自創作所花費的成本大概只有妳自己才會知道。觀客只需要通過內容就可以判斷妳的價值，背後爲此付出的努力都沒有意義。何況現在 AI 大流行，幾秒鐘就可以生成大量作品的情況下，妳的努力顯得更加可笑且沒有意義。</br>

## 12月23日

GPL v4 應該納入對 AI 的使用限制嗎？2022年時因爲 GitHub Copilot 的引入，大量自由軟體程式碼被拿去訓練這一專有軟體，其中有一部分 GPL 協定的軟體也遭難其中。暗中洗掉這些 GPL 協定的自由軟體的 GPL 授權。所以許多開發者參與了「Give up GitHub」運動，並另闢其它 Git 託管平臺，或者自建 Git 託管平臺。這也導致了 GitLab, Codeberg 等的大流行。很不幸的是，現在 vibe coding 已經成爲了流行趨勢，AI/LLM 等的大流行，是 GPL 協定未曾考慮的狀況。GPL 的道義似乎也不被人們關心。現在 FOSS 社群慢慢有人在討論繼任的 GPL v4 協定是否可以加入防止程式碼被 LLM 濫用的條款，就像 GPL v3 針對 Tivoization 防止鑽漏洞，這是可以考慮的方向。但如果禁止程式碼被 AI 拿去訓練活用，本身就與自身的目標(不歧視任何人及使用用途)相背離。哪怕有使用者拿去進行核武器的研究也不能禁止。硬要說 GPL v3 不自由的地方，應該僅有強制公開原始碼而已。如果 GPL v4 想要迎接世代革新的話，應該定義：「凡是援引 GPL 協定公開的程式碼，所由此派生的一切程式碼及其派生物，皆應使用 GPL 協定開放原始碼及派生物」類似的說法。但是這很難抓到就是了。畢竟訓練過程不需要強制公開，雖然開放原始碼促進會提出了 OSAID 1.0 協定，規範了 AI 模型釋出後應該怎樣維持開放性，但依然沒有要求訓練過程必須公開，因此有爭議。</br>
</br>

## 12月22日

「D stands for Daetonglyeong(大統領)」我有基於 Buildroot 建置個人 Linux 發行版的經驗，然而 buildroot 專案缺乏對套件管理員的支援(雖然 buildroot 可以使用 `opkg` 套件管理員，但不支援套件庫)，那就自己實作一個吧。

## 12月21日

科技公司不應該以「安全」爲事由，阻止使用者 Root 自己的手機，甚至掠走自由解鎖 bootloader 的權利！[They take your phone and your rights away, we fight back. -- Own your phone](https://www.ownyourphone.org/en) 是由衆多歐洲開源組織所發起的聯署活動，要求歐盟立法規範，手機製造商無權利禁止使用者解鎖自己手機的 bootloader，或者改裝第三方作業系統。防止手機軟體支援年限到期後就被強制淘汰。同時這也能賦予消費者更大的自行維修權利(Right to repair)。知名的 FOSS 專案和其他組織(KDE, /e/ OS RepairCafe 等)也支援此聯署活動。本來廠商是應該要提供 Bootloader 解鎖管道的，可越來越多 Android 手機廠商用各種爲你好的藉口不給解鎖 Bootloader，致使你買他們的產品就只能受制於他們的服務，而無法刷機爲其他作業系統。進而掠走本該屬於我們的權利。例如，三星解鎖 Bootloader 就熔燬(美國版甚至無法解鎖)，至於各位引以爲豪的「中國製」手機，則更是糟糕。Xiaomi 要通過複雜的考試才給解鎖，Oppo/Vivo/Realme 的解鎖要靠黑市。華爲禁止解鎖 Bootloader。國際主流手機品牌只剩下Sony，Pixel，Nothing 能任意解鎖 Bootloader 而不百般刁難了，但他們市佔率很低。另外，「Own Your Phone」這個活動，他們還要求讓Play Integrity能在其他系統使用，而不是被 Google 一家公司壟斷。Graphene OS 開發者一直指控 Google 運用自家模仿 Apple 的 Play intengrity 來阻擋社群開發的 Android 系統正常使用。許多銀行 App 無法打開，而且不准許任何代案存在(3rd party alternative apps, custom AVB keys...)。</br>
</br>
這個活動目前還在草案階段。之後會送交歐洲執委會審查，然後蒐集100萬個歐洲公民的聯署，再提交給歐洲議會看是否能成功立法。前往 [ownyourphone.org 網站](https://www.ownyourphone.org/en)登記你的 Email 表達支持，可以得到一張客製化的選票。例如我是[第 4211 號選票](https://www.ownyourphone.org/en/ticket/0cd7ae24-5424-449c-aef1-484f21205d78)(抱歉各位，我寫了自己的名字)，雖然我不是歐洲公民，但我依然申請了一張寫有自己名字的選票，對這項自由軟體運動表示支援。</br>

> 數千萬의 信賴와, 無數한 公民의 熱情,</br>
> 充分할까? 充分할까? 奪取된 主權 되찾기엔?</br>
> 不公正 約款 拒否한 瞬間, 規則은 顚覆됐어,</br>
> 말하지 않아도, 銘刻해 둘게,</br>
> **主權이자 人間의 尊嚴을.**</br>
>  寫於 2026年 11月 21日，「自由的迴響--根據 ChiliChill 的「我不曾忘記」FOSS 改編」(韓國語 版本，未發佈)

## 12月20日

在自己的平臺，配布發表自己的內容，擁有自己的內容，才真正擁有了數位自主權，還有爲人的尊嚴。</br>

## 12月19日

「逆統戰」中蔣中正的立繪激發了我思春期時的性慾望。很可惜我生活在2026年的臺灣，沒有辦法回去強諫蔣中正，看看她到底抗不抗日？</br>

## 12月18日

我：老爸，我開發的 GNU/Genshin 作業系統通過了 UNIX 認證，得到頒發的 UNIX 資證了！</br>
Dad:妳爲什麼不能像妳的製作物一樣，考個資證回來？</br>

## 12月17日

妳聽過部落格上我親自重混的 FLOSS 主題相關的翻唱曲嗎？雖說我的 FOSS Parody 有很大一部分都是在寫個人經歷(例如「刷機進行時」「--Warrior」)，並不像 OpenSUSE Linux 開發團隊的 SUSE Parody 那樣有技術深度，但無論如何，那也都是我個人 FLOSS 經驗的成長見證啊...</br>
喔...今天是「刷機進行式」的1週年紀念呢(都1年多了吧www)，不知道應該做什麼才好...不如，推出一個英語版的 Remix 版？</br>
</br>

## 12月16日

 - [OS X Mountain Lion for PowerPC port -- Macintosh Garden](https://macintoshgarden.org/apps/os-x-mountain-lion-powerpc) 妳是否會覺得 PowerPC Mac 吃上 OS X Mountain Lion 而不可思議？大多數程式開發者瞭解 「Linux 發行版」就是 Linux kernel 與 rootfs 的組合，卻很少有人通曉 Apple 的 iOS, macOS 甚至 HomePod OS, tvOS...亦同樣遵循着與 Linux 發行版相似的構成機理，由 XNU Kernel，Userland，系統 Frameworks 及平臺專屬元件共同構成的。因此(技術理論上)只需針對裝置編寫 ADT(Apple Device Tree) 設備樹和自訂 Darwin 核心，以及移植硬體驅動程式及整合 Apple 的系統元件，就可能在非 Apple 認定的裝置上跑 macOS 和 any Darwin-based Operating Systems。例如 Raspberry Pi 3 相關的支援存在於 XNU 的程式碼中。這也是爲什麼 hackiOS/UniXNU 專案可以大流行的原因。當然，PowerPC 平臺不需要 ADT，其移植流程也不同於 hackiOS/UniXNU 專案。</br>

 - 爲什麼動態牆相隔2周才更新新的po文？因爲這期間忙於準備修理我的 Yoga 筆電...破了保固，因此只好從廠家訂購官方原廠的配件，從 iFixit 還有 Youtube 上自己搜尋筆電更換電池的影片教學來學習如何修理。同時家中又新增設個人 Jellyfin 本地影院中心還有 NAS 伺服器，又花費不少時間設定相關軟體和硬體調校，完全沒有時間更新部落格。</br>

 - 話說以前(2010年代)如果筆電的記憶體或是硬碟不夠用的話，我都是自己打開筆電外殼，自己把事先買好的硬體配件，例如 DDR2 記憶體模組，大容量的 HDD 機械硬碟(對，我直到2021年才邁向SSD世代,同時完成了 x86 to Arm 處理器架構的變革)自己更換組裝的。那時各大筆電廠商也都鼓勵使用者自行更換硬體來滿足適切的需求。作爲使用者的我膽子也蠻大的，那時候幾乎各種硬碟和 PCIe 擴充卡都嘗試加裝在筆電上，也從未思考過是否會破硬體保固...現如今除了 Framework 以外，還剩多少廠家願意讓使用者自己改裝他們的筆電？硬碟，記憶體，無線網路卡...通通焊在主機板上，絕大多數使用者無法自行更換，甚至連外殼也僅准許廠家和售後服務中心開啓。否則就破保固。看來每次的技術革新都不一定是好事，先是手機改用相比 LCD 螢幕更爲脆弱，壽命更爲短暫的 OLED，把智慧型手機變成了「消耗用品」；如今許多高階的筆電也採用 OLED 螢幕，雖然色彩更豔麗了不錯...然後學手機那樣，記憶體，SSD，數據機...全部焊在主機板上，似乎也要淪爲「消耗用品」，逼着使用者更換筆電。甚至都不應該叫筆電，倒不如叫「嵌入式裝置」吧！許多廠家推出的單板電腦，硬體可擴展性都要高過絕大多數筆電呀...</br>

## 12月15日

如何用文言文表達妳喜歡 Google 的 Metarial You 設計語言，厭惡 Apple 的 Liquid glass 設計語言：</br>

**香草材君(Material you)**之設計，我甚愛之，舊時 Metarial design 之設計，我亦喜愛之。然今世人覺前二者設計庸俗，遂棄之而愛**清水琉璃(Liquid glass)**也。清水琉璃者，實為動態效果，合成器等技術，加以濫用之產物也，今世人喜愛清水琉璃者何其多也！</br>
現今各其 Android 廠家所實作之自訂 Android 系統，皆有仿製「清水琉璃」之設計……三星，Nothing，Oneplus……者，不勝枚舉，蓋皆為 Apple 之所染。
</br>

## 12月3日

靠北哦，買回家用了不到1年的 Lenovo Yoga Slim 7x snapdragon 筆電在今天電池故障了。使用 `upower` 檢視發現電池僅經歷了186次充放電循環，壽命僅有 7%，從此只好拖着電源線當桌機用了，連做「特大電容器」的機會都沒有，拔掉電源立馬關機。因爲我改裝了 Linux，所以應該是破保固了，只能自費更換電池。看來以後還是老老實實用筆電預載的作業系統，然後放棄自由軟體研究和活用練習吧...</br>

## 12月2日

沒想到高通除了 Android(LA)，Windows(WP)，ChromeOS(LC) 之外，還有提供給 Firefox OS(LF) 的 BSP 啊...那看來那些跑 KaiOS(基於 FirefoxOS 的專有軟體)的手機應該是基於此平臺的韌體開發了。</br>

下面是高通各平臺的韌體平臺表，根據 [CodeLinaro](https://git.codelinaro.org/clo?page=3)的 repo 整理並放在下方:</br>

|BSP 套件名稱|含義|例子|
|----------|----|----|
|LA|適用於 Android(AOSP) 平臺的 BSP 套件，包含開機韌體，專有的裝置二進位檔案，對應的 AOSP Kernel 原始碼|絕大多數的晶片平臺：例 SM8250, SM8650, SM8850...|
|LC|Chrome OS 的 BSP 套件，包含同 LA 平臺的所有內容。|使用高通筆電平臺晶片(sc7280, sc8380xp...)的 Chromebook|
|LE|適用於 Linux 的 BSP 套件，包含內容同 LA。|IoT 平臺晶片，或者數據機晶片(非 MSM 系列)|
|LF|Firefox OS 的套件，內容可能同上|搭載 Mozila Boot2Gecko(Firefox OS)的裝置...?|
|LU|不明(有待檢查，存儲庫空白，可能與我無對應權限存取有關)|不明(有待檢查，存儲庫空白，可能與我無對應權限存取有關)|
|LX|不明(有待檢查，存儲庫空白，可能與我無對應權限存取有關)|不明(有待檢查，存儲庫空白，可能與我無對應權限存取有關)|

</br>

## 12月1日

所以果然像我猜測的那樣，Ivon 使用手機記錄自己的「隨想」啊...不過不像我想得那般「進階」，而是使用 Joplin 配合自己開發的擴充程式，可以自動產生帶有當日時間戳的 Markdown 區段，之後寫下自己的所想所聞，最後貼上去完成更新啊。不過在手機上編輯文書對我有點困難(VSCodium 不能適應直向熒幕，必須將手機橫過來，然後調整適切的 DPI 才可以顯示完整的 App 畫面)，因此我只好用我的筆電完成所有的記錄，整理工作。也就只好隨時背着筆電到咖啡廳，火車站，公園之類的地方去寫「靈光隨想」了。</br>
</br>
想到這裡，我才意識到，這臺驍龍筆電，竟然陪着我去過了大大小小，各式各樣的場所，讓我實驗了許多過去只有大型伺服器才可以做的事情(虛擬機，各種 Docker 容器，雲手機，自架搜尋引擎，NextCloud 雲端硬碟)，也支撐我在不知多少個寒冷的夜晚寫下一篇篇文章，創作出一首又一首自由軟體 parody 歌曲...卻僅僅因爲「不能玩遊戲」而被一般人視作「無用之物」「高價低配」的典例，真是讓我無法理解。仿佛電腦就只是用來打遊戲的「個人用遊戲機」而已。</br>
</br>

## 11月30日

- 排查了 SM8750 MTP upstream kernel 的顯示問題，是因爲 MDSS 供電域問題導致的 DSI bring-up 失敗，這也是爲什麼先前熒幕熄滅再點亮時 `dmesg` 噴出大量 `failed to enable backlight: -110` 錯誤和 oops 訊息的原因。來日再寫一組核心 patch 來改善這一問題...</br>
</br>
- 高通 WCN786x WiFi 網路卡的上游支援方興未艾，就讓我來負責爲 `ath12k` 核心模組增添新的裝置支援吧。在開始驅動開發之前，裝置所搭載的 Android 系統便不可避免要成爲我獲取硬體資訊的「實驗場」。所以今天就來嘗試刷[Blue OS](https://m89wppy.github.io/BlueOS/)！這是基於 LineageOS 的以「蔚藍檔案」爲主題設計開發的 AOSP-like Android ROM。內建的動態桌布支援載入 Alona 和 Plana 的 Live2D 形象，基於 LineageOS 開發也使得韌體提取和資訊蒐集也輕而易舉。妳問我不支援 MTP8750 原型機要怎麼刷？官方網址有釋出 GSI 可以解決這個問題。</br>
...什麼？ Alona 和 Plana 的角色檔案要從遊戲程式自己提取？那我還是 Switch-back 到 Original LineageOS 吧。絕對不能向任何專有軟體妥協！</br>
</br>

## 11月29日

有人覺得「Manjaro」這個名字，對於英語能力有限的人很難記憶，而且很容易同吉力馬札羅山(Kilimanjaro)混爲一談。那不妨採用韓國語漢字音「灣仔路，諺文：만자로；羅馬音：Manjaro」來翻譯吧，既好聽又文雅。順便一講，我平時查閱漢字音訓的韓語辭典「다음辭典」已經有了非正式中文譯名：「茶音(다음，羅馬音：Daum)漢-韓辭典」，是我貢獻的。</br>
</br>

## 11月28日

適合 SONY 手機的作業系統應該是 Google 用於測試的 AOSP Android GSI。雖然系統預載的 App 功能很廢，但是依然支援動態取色。</br>
</br>

## 11月27日

FBI 負責撞我的家門，我負責撞 Hamoa 會長的「後門」就好了。</br>
</br>

## 11月26日

喜歡在無人之地(廢棄鐵道，祕境車站等)拍照的理由：風景真的不錯，因爲附近少有人來所以不會破壞雅致；也可以給我充足的時間思考下一步應該把被攝物的姿態做出什麼變更；我不善與人交際，所以去無人之地可以避免不必要的交流，也不會因爲旁邊有人看到我的原型機而驚訝問：「這是什麼？」之類的話而大費口舌。唯一的缺點是只能白天去，到了晚上就有點恐怖了wwww</br>
</br>

## 11月25日

- [Built HelixCad: A 2D CAD drafting app for Android & Googlebook OS -- Reddit](https://www.reddit.com/r/Googlebook/comments/1y51qyt/built_helixcad_a_2d_cad_drafting_app_for_android/) 沒想到 Android 系統也可以有類似 FreeCAD 的製圖軟體...看來以後 Googlebook 的發展應該會自然的推動 Android 平板電腦市場的「再次甦醒」吧，當然無數開發者的努力也在証明著 Android 不只是一個侷限於手機和手錶的作業系統，也不再僅限於瀏覽 Youtube 和 Threads 的「娛樂工具」，而是會漸漸發展爲想 Windows，macOS，Linux 那樣的「第四大桌面作業系統」。</br>
</br>
- 今天在自己的 x86 桌機上試跑了[套用 Googlebook UI 的 LineageOS 24.0](https://sourceforge.net/projects/capivaos/files/android-17/)系統，不知道爲什麼桌面體驗給我一種 GNOME 51 + Hyprland WM with Waybar 的感覺？從窗口到 status bar 的互動邏輯都是...不過 Android 16 之後，桌面體驗相比前面的 Android 版本，確實改善了很多。對於低階硬體亦比較友好，我的 ASUS Chromebox 3(Celeron 3865U)都可以跑，操作桌面也沒有感覺不暢。</br>
</br>

## 11月24日

啊啊，每次打開自己的筆電寫部落格的時候，總會幻想自己還是國中甚至高中生，還特地去衣櫃翻找以前的制服出來穿...莫非我也是戀物癖的患者？不...那是回想著自己無憂無慮，在無數炎炎夏日的午後折騰自己的手機的「青春」啊。</br>
</br>

## 11月23日

每次看 Ivon 的動態牆可以做到實時間更新的(每6~9分鐘 po 一次)時候就不得不好奇他是怎麼做到的，莫非是拿着手機跑 VSCode 伺服器，然後隨時記錄自己的「所見，所想，所論議之事」？還是有另外開發什麼 forwarder bot 把他 Facebook Threads 上的動態文 forward 到自己的「動態牆」上？明明寫自己「轉瞬即逝」的隨想已經很不容易了...還是說，只有我自己在傻傻的寫部落格的「動態牆」？</br>
</br>

## 11月22日

如果有人說在 Windows 和 Mac 花錢就能解決的問題，非得去用 Linux，是因為財政問題而做出的選擇，那麼基本可以說這是人身攻擊的範疇了，或者說是侵犯他人隱私的行為，看來討論的點並不在同一條線上。你不需要很有錢才能去使用某個作業系統。例如妳不需要真的花錢去買 Googlebook 才可以體驗 Android 桌面。Rails的開發者DHH本身就是有錢人，他用過 Mac 二十年主動切換到 Linux，追求自由。很多醫生工程師甚至是文組人士主動接觸Linux。</br>
</br>

## 11月21日

[「我的什亭箱，承載泛黃的過往...京城明月下，山前許下的約定，保個資，守自由，擲地有聲的迴響。」](https://blog.cloudflare88.eu.org/posts/freedom-dream/)開篇中的「什亭箱」是蔚藍檔案中類似平板電腦的裝置，是作爲「老師」的我們處理事務的地方。至於「京城明月」「山前誓約」是對於「處容歌」「壬申誓記石」不成功的一次活用...這首歌曲講述我和自由軟體同好在首爾相識，許下約定，歷經難艱創立自由軟體公社的故事。</br>
</br>

## 11月20日

本來想寫一篇模仿 [Exotic Silicon](https://research.exoticsilicon.com/articles/sbc_bootcamp_2021) 那樣介紹單板機的文章，沒想到這篇文章最後變成了「長篇大論」...先把我沒完成的原始文書 commit 上吧，後面寫 UART 分析 boot log 和選擇作業系統的部分日後再追加。</br>
</br>

## 11月19日

 - 沒想到 Radxa Dragon 系列的單板機，其 bootloader 原始碼並不公開...所以爲什麼還要生產高通晶片的單板電腦？還是說只是廠家不願公開，用「受 NDA 所限，不能公開」的理由欺騙使用者而已？不過看到 YouTube 上大量 YouTuber 分享 Q6A 或者 Q8B 單板機跑 Windows 11 Arm 的體驗影片，突然也就明白爲什麼廠家不公開韌體原始碼了。</br>
 </br>

 - 真是有夠靠北，我不知道那些中國的閱覽者們是怎麼搞到我的電郵地址的，僅僅因爲我在動態牆中寫了「臺灣是民主國家」，我的郵箱就被大量的惡意留言塞滿了。點開郵件來看，諸如「臺獨」「境外反動勢力」「辱華分子」的標籤不勝枚舉...既然我的部落格都已經被 GFW 封鎖，你們還有什麼造訪的必要，來這裡看這些讓妳們困惑甚至憤怒的內容呢？同時也要問一下那些違反創作協議，隨意爬取我文章並以此盈利的「文書農場」還有轉載者，爲什麼不能好好閱讀[CC-BY-NC-SA-4.0 創作共享協議](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hant)，按照協議來正確引用，轉載我的文書，最後只能在每一篇文章下放上包含中國敏感政治事件的「水印」來避免惡意轉載？</br>
 </br>
 根據統計結果來看，目前造訪部落格最多的國家是中國，其次是美國。看來有必要實行 IP 黑名單制度，封鎖那些爬文機器存取我的網站。</br>

## 11月18日

「Pointy ears(尖耳朵)」也叫「elf ears」「gnome ears」(中文世界也翻譯爲「精靈耳」)，是指耳廓頂端呈現明顯尖銳、向上延伸形狀的耳朵特徵。在流行文化中常常是敏銳和魔法天賦的象徵。......所以「蔚藍檔案」裡的「琳會長*」會使用何種作業系統來處理聯邦學生會的日常事務呢？應該是 Linux 或者 BSD 吧，因爲它們的可執行檔案類型都是 [ELF 檔**](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format)，亦都支援使用 GNOME 桌面作爲一種 GUI 介面。</br>

> _*: 是遊戲「蔚藍檔案」中的不可遊玩角色[「七神 リン」(羅馬音:Nanagami Rin)](https://bluearchive.wiki/wiki/Rin)的昵稱。Rin 的角色設計中就有非常經典的「尖耳朵」形象。文中提到的「ELF」「GNOME」都有「精靈」的意思。_</br>

> _**:是英語「可執行可鏈接」(**E**xecutable and **L**inkable **F**ormat)的單字縮寫。ELF 檔是一種可執行檔案的標準格式，具有可延伸，跨平臺的特性。除了常見的 Linux 電腦上的 App 以外，許多智慧型手機和嵌入式裝置的 bootloader 也是 ELF 檔。例如 Little kernel(LK)，Das U-Boot, Qualcomm 平臺的 SBL，PBL，ABL(僅限 MSM8998 等採用 UEFI 韌體的平臺以前)開機韌體都是 ELF 檔案。_

</br>

## 11月17日

祝賀本部落格訪問人數再次創造新紀錄，訪問人數達到390名。還有一位來自北韓的瀏覽者。</br>
</br>

## 11月16日

[DoodleBook](https://github.com/PanOptikuum/DoodlebookOS)是一個 KDE Plasma 的自訂桌面主題，哪怕使用者不想藉助 [gbOSx86](https://gbos86.com/download)之類的專案來改裝筆電作業系統也可以還原 Android 17 的桌面體驗。</br>
</br>

## 11月15日

 - 如果一開放原始碼的軟體須依靠專有的，封閉原始碼的服務或組件方可運作，則其與專有軟體無異，亦是幫助專有軟體開發者掠奪使用者個資的「兇手」。</br>
</br>

 - 我不明白，爲什麼在便利店使用簽帳卡刷卡付款會遭到店員的「另眼相看」，有些店員甚至會在付款的時候還要問妳爲什麼不使用 Line Pay 這類支付軟體...明明都有 POS 機擺在角落了，爲什麼還要推薦人使用 Line Pay 或者 Google Pay 這類的私有軟體付款呢？好在自由軟體協會的同好都有共感，也因爲臺灣是一個「自由軟體友好」的國家和地區，人們都可以理解並尊重妳的選擇。不像網路上的某些「警察」，經常罵妳「功能性文盲」。</br>
 </br>

## 11月14日

Lenovo Yoga Slim 7x 筆電的 SSD 是接在 M2 PCIE 插口上的，這樣看來也可以按照單板機使用 PCIE 的經驗來開發筆電的新用途...</br>

## 11月13日

Googlebook 跑的是 Android 系統，因此其開機韌體與現在的 x86/Arm 筆電均不同。而是改用 Coreboot 和 Depthcharge (U-Boot payload)引導 Android 核心開機。自然就會有 bootloader 鎖，AVB 驗證還有 Android 手機上的一切。不過 Coreboot 是遵照 GPL-2.0 協定開放原始碼的，因此這些 Googlebook 的韌體也同樣會公開原始碼。這樣就會有社群和愛好者開發自定的韌體，例如改用 EDK-II UEFI payload 或者其它(GRUB, Linux kernel payload...)來自定開機流程。這樣看來買一臺 Googlebook，然後解鎖刷自製韌體和改裝 Linux，甚至要比大多數常見的筆電還要「自由」，從韌體到作業系統都是開放原始碼且可以客製化的，可以說是「新世代的 ThinkPad 了」。</br>
</br>

## 11月12日

我至今都反對那些在電腦上安裝 AI 助理負責開發專案的做法。在電腦上安裝閉源軟體，然後授予其管理電腦上一切文件的能力，這和直接把個資交給科技公司管理有什麼區別？而且還要耗費大量金錢。像是 mainline kernel 或者 UEFI 的移植，憑藉自己的學識和經驗就可以做到，還不須一分錢。</br>
</br>

## 11月11日

一個品牌可能會留給人們一些美好的想象。例如「Sun Microsystems Inc.」在臺灣叫做「昇陽電腦」，中國叫做「太陽電腦」，個人認爲「昇陽電腦」的翻譯比較好。「昇陽」即爲「東方昇起的太陽」之意，象徵着希望和奇跡。</br>
</br>

## 11月10日

如果一個 Android 手機買回來還要看教學，自己裝 KernelSU 模組進行系統優化或者客製化系統，是否証明這個產品就是失敗的呢？可是，如果使用者不能自己客製化自己的系統，Android 手機和 iPhone 也就沒有區別。監獄裡也有娛樂設施的不是嗎。</br>
</br>

## 11月9日

學校的假期，有一多半是自己造出來的。這句真理可以一直從國小用到大學。在假期期間，我最常常做的是自己即興創作自由軟體相關的音樂作品，不過我自認爲我的作品只有高中時期之後的才可以勉強看...國小和國中的作品最多算是「摹擬之作」，歌詞內容看起來比較尷尬(比如 Look at the Code)，有的作品甚至還比較好笑。</br>
</br>

## 11月8日

 - 有什麼事情會讓妳覺得煩惱嗎？EDK 先生？</br>
> _跟無法溝通的小粉紅嘗試溝通!..._ </br>


</br>

- 每個聰明的人都知道，我在這裡寫的感想都不一定是正確的。</br>
</br>

## 11月7日

> 眞正한 自由 소프트웨어 愛好家는 直빌드를 사랑합니다.</br>
> _-- 李！先生，2026年11月6日_</br>

- 「真正的自由軟體愛好者都喜歡親自從原始碼編譯程式」，從原始碼編譯出可以正常工作的程式是令人自豪的。但是因爲不使用發行版內建的套件管理員，想要解除安裝編譯的程式往往比較困難，除非真的萬不得已，我才會考慮從原始碼編譯程式。</br>
</br>

- [原來帶娃娃到處到景點拍照的我等是精神退化的人類啊](https://ivonblog.com/posts/timeline-2026/#d2026-11-06-02-46-21) 那...帶着改裝了 Linux 的手機和原型機去找祕境車站或者廢棄鐵道去照相呢？豈不是証明自己反而思想不同於常人了！這樣一來，我的部落格就會有更多的訪問者了！(?)</br>
</br>

- 不知道 Hugo 框架爲基盤的部落格是否支援「文書彙整」功能，展示妳在過去的時間裡發表的文章？既然 Ivon 之前已經宣佈他的部落格首頁僅展示精心挑選的文書，即使有 RSS 訂閱，在漫天文書中找尋最新的文章非常不容易...這也是我的部落格最後改用基於 Astro 框架建構的原因。</br>
</br>

- [中國製 Android 行動電話被逆向發現系統內藏追跡器軟體有蒐集使用者個資，和上傳個資至廠家伺服器的行爲](https://x.com/MeTerminator666/status/2116504516317376942) 中國製 Android 手機是其政府用於監控使用者的工具，這早就是幾乎可以確信的「事實」。這個逆向 Xiaomi HyperOS 系統組件的文書則是爲這個論議提供了「直接技術支持」。中國[《國家安全法》](https://www.jendow.com.tw/wiki/%E4%B8%AD%E8%8F%AF%E4%BA%BA%E6%B0%91%E5%85%B1%E5%92%8C%E5%9C%8B%E5%9C%8B%E5%AE%B6%E5%AE%89%E5%85%A8%E6%B3%95)[《反間諜法》](https://www.wenweipo.com/a/202304/27/AP64495058e4b08b84914732a6.html)和[《數據安全法》](http://jinbao.people.cn/BIG5/n1/2021/0621/c421683-32136470.html)亦規定：任何公司、個人產生的資料，只要涉及「國家安全」，公安機關有權要求廠商或伺服器提供，並進行「國家安全審查」。且調取數據無需額外同意，僅需行政批准即可。手機資料（位置、應用使用、IMEI、聯絡人、銀行綁定等）只要與國安相關，就屬於「敏感資料」。</br>

>「Nothing safe from my eyes, you might but codes never tell lies, I can see your real face」

廠家和政府可以向妳說謊，但是程式碼永遠不會，也不能說謊。長久以來，中國製 Android 手機一直都是我避免考慮的選擇，因爲有個資洩露的隱憂。看看現在禁止使用者解鎖 Bootloader 的手機廠家，中國或者中資企業就佔了40%。想要守護個資，還是只能靠自由軟體。非要使用 Android 的話，請考慮 Pixel + Grephene OS。(現在也有基於 GSI 的 Restless OS 可以用，但是安全性有待檢查。)</br>
</br>

## 11月6日

Android 17 的存儲空間計量方式似乎有問題。Android 14 以前，使用者儲存空間的大小取決於 `userdata` 分割的大小，但是 Android 17 開始，手機儲存空間的容量判斷應該是改爲直接通過 `sysfs` 讀取本機 UFS 快閃記憶體的容量。因此如果後期因爲改裝 Linux 或者其他系統而調整了 `userdata` 分割的大小的，就會出現剩餘容量顯示錯誤的情況。例如通過 `gdisk` 將 `userdata` 改爲64GB，之後重開機在系統設定中就會看到「51% used -- 65.28GB free」的提示。以及 Android 系統「佔用64GB」的景象。但是 `df -h` 命令會顯示正確的容量。</br>
</br>

## 11月5日

Pantyhose 是連褲襪，那 firehose 是什麼呢？也是連褲襪的一種？這樣看來每次用 EDL 刷 Snapdragon 裝置的時候也要不可避免的同「襪子」打交道了，這種「襪子」甚至會熔燬妳裝置的CPU...先是有名的「programming socks」，再是「firehose」...程式開發者的笑話真的不勝枚舉啊！ `xD` </br>
</br>

## 11月4日

部落格現在支援正體中文，英語，和韓國語(國漢文混用體)三種顯示語言。訪問者可以點擊右下角的語言選擇按鈕進行更換語言，當然，文章不會自動翻譯成其他語言。目前我有考慮是否新開發「AI 實時間自動翻譯」的擴充程式，但我憎恨一切訂閱制軟體和專有軟體，因此這項擴充程式可能很難實作...除非我說服自己可以「忍所不能忍受之事」...</br>
</br>

## 11月3日

 - 一定要記住，如果有人辱罵或者言語攻擊國家的大統領，絕對不要感到憤慨。真正的民主國家，其政府應該隨時歡迎他們的公民提出其統治方法的不足，並應該虛心傾聽批評者的意見來進行改正。就算當代大統領的治國方式非常糟糕，人們普遍負面評價。也要明白，發動言語攻擊的人，其目標是政府及其人員，而不是妳。因此妳沒有必要爲當權者說好話。</br>
</br>

 - 至今爲止，我最嗤之以鼻的論理是「入鄉者隨俗」理論。就因爲妳是臺灣人，所以就要用 Line 和 Line Pay；因爲妳是中國人，就要使用 Wechat 和 AliPay(「支付寶」的英文名)。使用信用卡和現金付款會被人們視爲「異見人士」，常常不受人們待見。同樣地，臺灣是民主國家，因此就應該使用 Windows 作業系統。使用 Linux 和其他自由軟體是「非常奇怪的」做法。</br>
 這種把「集體路徑依賴」包裝成道德與認同的荒謬邏輯，本質上不過是數位時代的盲目「從眾自閹」。彷彿沒跟著幾家商業巨頭走，你就不配當這個社會的「正常人」。最令人啼笑皆非的，莫過於高舉著民主自由的大旗，底下卻心甘情願地把個人隱私與數位主權獻祭給封閉生態；將微軟的商業帝國綁架成「民主標準配備」，反而把追求原始碼透明，主張個體自主的自由軟體使用者打成「異端」。</br>
 人們盲目捧為「常態」的，不過是科技巨頭精心佈下的商業花園圍牆。微軟用獨佔的協議與隱蔽的閉源代碼將用戶圈養在沙盒裡，把它們早就 AI slop 化的作業系統變成廣告推播與數據搜集的收割場；Line 與 Wechat 等通訊巨頭則打造出無法轉移數據的「數位監牢」，利用網路效應勒索大眾——你若不獻上自己的關係鏈與個資，自願被公司甚至政府監控，就等同於被社會強制「數位邊緣化」。當演算法與商業條款成了不容質疑的憲法，用戶早已從使用者淪為巨頭資產負債表上被租賃的數位農奴。</br>
 ...這哪是什麼「隨俗」？不過是群體懶惰下的集體馴服。當「方便」成了審判異己的審判架，當商業閉源生態被奉為生活準則，這種偽善的「主流共識」，才真正是對自由二字最大的幽默與諷刺。在這些巨頭築起的高牆內，我們失去了對工具的控制權。系統更新不再由使用者決定，資料流向成了商業機密，就連軟體的使用壽命也全憑企業一念之間。Sony Xpedia 10 VI 明明硬體不差，卻收不到 Android 17 更新的事情還不能佐証我的論點嗎？!</br>
 </br>
 這正是為什麼選擇 Linux 與自由軟體（FOSS）絕非「奇怪的偏執」，而是個體對科技壟斷最直接的清醒抗爭。</br> 人民有言論，集會，通信，選舉/罷免，遷徙等自由。凡是不妨礙社會秩序及公共利益的自由，都是可以准許的。這是寫在中華民國憲法裡的「自由」，同理，人民亦有使用自由軟體，利用合法之手段，保護和捍衛個資，數位主權之自由。並應該有對於程式的知情權，修改軟體的控制權，以及不受單一企業綁架的自主權。在開源的世界裡，沒有不能關閉的追蹤器，沒有隨時準備背叛用戶的後門，更沒有以「入鄉隨俗」為名強行灌食的商業甚至於道德綁架。使用自由軟體，代表你拒絕將自己的數位生活寄生在商業巨頭的恩賜之下，而是選擇站在知性與掌控力的一端。</br>
 </br>

 - 一個文明社會真正的自由，從不體現在所有人都在用同一套東西。恰恰相反，是體現在個體擁有多元的選擇權，並能尊重大膽走出主流框架的人。下一次，當有人再用「大家都在用」來衡量你的工具選用時，請大聲提醒他們：「**工具應該是拓展人類自由意志的翅膀，而不是將我們鎖入黑箱的枷鎖**」。</br>
 </br>

## 11月2日

隨着 AI & LLM 的高速發展和大流行，各種各樣的專案也就像雨後春筍一樣，湧現在我們的眼中。眼看各 porter 發動神力將 iOS 移植到 Android 裝置，macOS 跑在 Snapdragon 筆電上，NuraOS(曾用名: PostmarketOS)專案卻[禁止人們使用 AI 輔助](https://docs.nura.eco/policies-and-processes/development/ai-policy.html)移植 Linux，如果使用 AI 輔助的裝置 port 將不准許合併至 upstream repository。一些程式碼存儲庫，例如 Codeberg 也限制使用 LLM 維護專案。按理說使用 LLM 幫助可以推動 mainline kernel 支援更多裝置...或許是對可維護性有隱憂？話說 Google Pixel 中支援最好的竟然是 [Pixel 9 XL](https://wiki.nura.eco/wiki/Google_Pixel_9_Pro_XL_%28google-komodo%29)，除了相機無法使用，其餘功能都是完好的。當然，Tensor G4 晶片本就被 mainline 支援。</br>
</br>

## 11月1日

10天前我寫到 UniXNU 專案的紹介，支援裝置僅有 Xiaomi Pad 6 一臺，今天再回去檢視網站，支援的裝置不知不覺就增加了不少...像是我自己曾寫過文章的 Xiaomi 14，Nothing Phone (1)，還有高通的 [Gunyah 虛擬機亦可以執行](https://unixnu.com/devices/droidvm)。看來不得不承認的一點是，在 AI Agent 高速發展的今日，即使妳沒有任何嵌入式裝置和作業系統的知識，也可以成爲一名 porter。至於 port 的專案是否爲 AI slop，我就不知道了...</br>
</br>

## 10月30日

玩電腦，智慧手機玩膩了？那就來刷機吧！誰說電腦，手機只可以跑廠家預載給妳的軟體和作業系統？那就快點解開 bootloader，關閉 secure boot，給 Linux 和自由軟體一個機會吧...新手先從 Fedora，Debian 開始，每天投入時間學習，慢慢地就會進入 Linux 世界。接着就會開始利用 Arch，Gentoo 之類的進階發行版，此時妳已經不滿足於簡單的跑軟體，而已經開始研究 kernel，自己學習建置可以開機的自定核心。還會因此花費大量金錢購買驍龍筆電，原型機，單板電腦這類硬體，開始自己從零實作自己的 Linux 發行版...最後，移植 Linux 已然成爲了妳的「遊戲」，那種從零 bring-up 一個裝置的自豪感，成就感不亞於在「蔚藍檔案」中一發入魂，看到閃着虹光的學生檔案的感覺。</br>
「Linux on Everything」不是天方夜譚，而是真的可以實現的事情。Linux 可以在任何裝置執行。時計，智慧手機，平板電腦，單板機，筆電，一般桌機，伺服器... Linux 是數位世界中的「號誌機」。接觸過 Linux 之後，就要堅持執行自由軟體的理念。一定要使用完整的 Linux，而不是 Android，ChromeOS 之類的間諜軟體。當然，使用 Linux 也有風險。除了破保固之外，還要面臨無資源可檢索的問題。畢竟這是廠家眼中的「非官方軟體」。電腦還好說，比較有多人在使用，可以一起討論解決；手機有現在的 NuraOS 還有相關的網路社群可以尋找；嵌入式 Linux 方面，OpenWrt，buildroot，Yocto/OpenEmbedded 在單板機/路由器等裝置大流行，替代官方韌體不怕沒有同好。唯冷門發行版，使用人數較少，出問題幾乎找不到任何資料可參考。</br>
</br>

## 10月29日

 - Qualcomm 晶片的裝置都採用 UEFI 韌體開機。在手機上還可以通過特殊的按鍵綁定存取「BDS Menu」修改韌體設定，韌體基本上就是完整的 EDK Ⅱ 實作。基本上在 PC 上開發的 App 都可以在手機上跑，此外還有 UART 可以給妳看 log。不過針對不同作業系統的韌體，會有部分功能缺失。例如 LA 平臺的韌體沒有 ACPI，USB host 和 SMBIOS 支援...</br>
</br>

 - 經常聽別人講 Pixel 手機容易發熱。我雖然用過的 Pixel 機型不多，從 Pixel 3 XL 一直用到 Pixel 7 Pro，手機散熱應該也有逐年改進。例如在 Pixel 4 XL 上發熱的手機中框怎麼握都會燙手，在 Pixel 7 上就改善了很多。拿來放 1440P 解析度的 Youtube 影片要不間斷放6個小時才會有感覺(機身溫度43度)，至於跑 Luanti 之類的遊戲則要2分鐘。</br>
 </br>

## 10月28日

Qualcomm 的 I²C 時脈是可以自己在 DTB 中手動指定的。把 SM8750 MTP 上 I²C 的時脈改爲 400kHz 之後，點按熒幕的回應就變快很多，也可以在熒幕上捲動了。但是依然存在問題...從 `evtest` 的訊息來看，熒幕似乎總是把單擊手勢誤認爲是雙擊，這才導致觸摸行爲不正常。</br>
</br>

## 10月27日

喔...把我的 Lenovo Yoga 筆電改裝了 Arch Linux Arm，終於又重新投入 `pacman` 和 AUR 的懷抱了，又可以使用最新建構的軟體了。</br>

## 10月26日

x86 上的 Arch Linux 有好幾種核心可選用於安裝：無論是注重效能的 `linux-zen` ，講究安全的 `linux-hardened`，還是低 I/O 時延的 `linux-rt`(x86 桌機又不是嵌入式裝置，有必要使用嗎？)，都可以在套件庫中安裝。然而上一次比較仔細的研究 kernel 之間差異的時候還是 2020 年，現在因爲全面遷移到 Arm 架構上，這些「kernel flavor」也就慢慢不再關心了。畢竟 Arm 裝置差異化比較明顯，有時 upstream 釋出了新的 commit，免不了要從 git 上下載原始碼然後 `make` 再手動安裝。在 Arch Linux Arm 中，套件庫就只有基於官方核心原始碼建構的 `linux-aarch64` 和 `linux-aarch64-rc` 了，其中後者的更新頻率要快一些。</br>
</br>

## 10月25日

So many nights, awake from dream </br>
I won't believe that I already worked so far </br>
Look at the code, you're my star </br>
Want to say that I've learned so much thing </br>
My big screens, my dev boards </br>
My prototypes and everything I've owned </br>
One more patch, one more fixup </br>
But you know what? Darling wait for me I'll be back </br>

> 上述歌詞改編自 Younetro & Alex Skrindo 的 I Will Be Back。 </br>

現在 SM8750 MTP 的[熒幕觸控](https://codeberg.org/EDKPiepaint/sm8750-mtp_alarm/src/branch/main/Patches/0001-arm64-dts-qcom-sm8750-mtp-Enable-STM-FTS5-touchscreen.patch)可以在 mainline kernel 正常工作了，但是不知道是不是沒有 GPU 硬體加速或者 I²C 速度不正確的原因，熒幕反應並不順暢，回應時延高得連最基本的 double tap 手勢都做不到，還需要進一步改善...</br>
</br>

## 10月24日

[Compose key -- Wikipidia](https://en.wikipedia.org/wiki/Compose_key) 原來「組合鍵」是用於鍵入特殊字元的按鍵啊...不過爲了和日常生活中使用的諸如「`Control-C`」 「`Super` + `Page up`」 這類組合鍵(Keyboard shortcuts)區別，「Compose key」 又有一個別稱叫「Dead key」(死鍵)。和 `Shift`, `Control` 這類修飾鍵不同，組合鍵不需要一直按住，只需要按一次，然後輔以其它鍵就可以鍵入額外字元。例如想要鍵入上面出現的「²」，就需要按一下組合鍵，然後按住 Shift 鍵入「`^`」，最後再鍵入 `2` 就可以了。組合鍵並不會輸出一個完整的字母，而是改變下一個按下的鍵的輸出結果。例如使用組合鍵，「`o`」，「`c`」 就可以鍵入「©」。</br>
在 Linux 上，可以自定義「Compose key」的按鍵綁定。目前 GNOME 和 KDE 等桌面環境和 WM 都支援修改「Compose key」的綁定鍵。例如現在筆電上安裝 Linux 後最沒有用途的「Copliot key」。</br>
</br>

## 10月23日

<img src="/assets/mtp8750-arch-arm.jpg" width="50%" >

<iframe width="560" height="315" src="https://youtube.com/embed/qCdfyHaDGSE?si=3CUOrSZoYSEL3zYe" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

[Arch Linux ARM for Qualcomm SM8750 MTP Development Kit](https://codeberg.org/EDKPiepaint/sm8750-mtp_alarm) 現在 SM8750 MTP 原型機的主線核心已經有了 NT37801 熒幕和 Adreno 830 GPU 的支援,雖然 freedreno driver 目前並未加入 Adreno 830 GPU 支援的程式碼(`dmesg` 顯示'unknown GPU revision')，但依然可以啓動，並且可以登入 GNOME 桌面。好在 SM8750 CPU 效能足矣，即使用 `llvmpipe` 跑軟體渲染也不會導致畫面慢到像是在放投影片。</br>
至於以後的工作...目前還有 touchscreen，電池，睡眠(Suspend)等不工作，還需要進一步修補。在此期間，歡迎各位檢視我的 Codeberg 專案！完成 touchscreen bring-up 之後會釋出映像檔供大家安裝使用的！</br>
</br>

## 10月22日

祕境車站被標記在地圖上那就不能叫祕境車站了。不過有些車站即使被標記，也少有人去探索，因此這些車站常常成爲我拍攝部落格頭圖的地方(雖然部落格的頁首 banner 是4年前在海邊拍的，至今都沒有更換過...)。</br>
</br>

## 10月21日

現在 Arm64 裝置也可以有機會跑 macOS了。[UniXNU](https://unixnu.com/)通過使用標準UEFI韌體引導 Apple 的 Darwin 核心，只要裝置採用 UEFI 韌體開機，以及合適的 ADT 設備樹(用於開機的設備樹，類似於 Linux 的 DTB)就可以跑 iOS 和 macOS。根據作者的進度來看，目前高通裝置的 GPU 驅動已有進展。看來黑蘋果社群很快將會迎來第二春的。</br>
</br>

## 9月28日

[PostmarketOS 在昨天宣佈改用新的「NuraOS」做爲他們全新的專案名](https://nura.eco/blog/2026/09/27/nura-rename/)，根據 Postmarket...不對，應該是 NuraOS 部落格的紹介，「Nura」一詞來自[「Nuraghe(中文譯作努拉吉)」](https://zh.wikipedia.org/zh-tw/%E5%8A%AA%E6%8B%89%E5%90%89)，是位於意大利的古蹟。用石塊壘成的平頂圓錐狀建築形制，作爲紀念碑或用於宗教用途。由史前時代撒丁島上的努拉吉人所建，隸屬於努拉吉文化，並僅存於撒丁島地區，目前約有超過7000座。絕大多數努拉吉依然屹立不倒至今，就像 PostmarketOS 一樣，從2016年專案建立到現在仍然具有活躍力。也成爲了無數舊手機，單板機以及筆電的「第二選擇」，即使廠家早就停止支援裝置，在開發者的努力和自由軟體的幫助下，依然可以執行最新的軟體和 mainline kernel，同時可以實現更多的用途。</br>
</br>
爲了跟進上游社群的變化，本部落格自今日起，所有 PostmarketOS(現名「NuraOS」) 相關的新文章,分類和標籤將採用新名稱，舊有的文章不受影響。</br>
</br>

## 9月27日

*感謝해요, 感謝합니다* </br>
*自由의 重量을 짊어진 어깨들에게* </br>
*우리가 함께 守護해 갈,* </br>
*完全한 디지털(Digital) 主權을 爲해* </br>
</br>

*오늘도, 來日도* </br>
*우리는 記憶할 거예요* </br>
*眞心으로 世上을 바꾼,* </br>
*開發者, 感謝합니다* </br>
</br>

雖然立場與理念或許各有不同，但對自由的熱愛將大家緊緊相連。我想這就是「自由軟體」的魅力吧，無論是臺灣還是韓國；無論是漢字文化圈還是英語文化圈；無論是亞洲還是歐洲，總會有人爲了捍衛個人隱私，守護自己的數位主權而同邪惡的專有軟體鬥爭。目前主流的網路服務幾乎都可以找到對應的 FOSS 替代，雖然和大型的軟體開發公司相比，個人或小社群的軟體會有各種各樣的問題，但沒有關係。能夠開發出 FOSS 替代就已經很棒，辛苦了，各位爲了個人隱私和數位主權而努力工作的所有自由軟體開發者們。</br>
</br>

## 9月26日

「수고하신,開發者.」macOS 很早就棄置了 Nvidia 顯示卡的支援，然而 Reddit 的 [Hackintosh 版塊](https://www.reddit.com/user/null-moth/comments/1wqinjf/update_on_nvidia_drivers_for_mac_os/)中有人根據 Nvidia 開源的顯示卡驅動程式原始碼開發了相容 Metal 圖形 API 的 GPU 驅動程式，同時也支援影片解碼。這才是我們需要的爲自由軟體而努力的「開發者」，而不是僅僅會推廣應援專有軟體的傢伙...</br>
</br>

## 9月25日

Arch Linux 如果更新之後有套件無法工作，可以藉助 AUR 中的 `downgrade` 套件來使用先前保存的 `pacman` 快取 rollback 到沒有問題的版本。</br>

## 9月19日

- Wow，Suno AI 的新版 6.1 model 對於歌曲的節奏，音韻的辨識和處理有了不小進步。這一點在製作歌曲的 AI Cover 時會比較明顯，對於主體旋律明顯比舊版 model 要好了。</br>
</br>

- 奇怪的韓國語音讀大會：灣子路(만자로,羅馬音: Manjaro)，臺飛岸(대비안,羅馬音：Daebian)，雅志(아지,羅馬音：Arci)。妳是否已經發現了什麼？...不要懷疑自己的韓國語發音。</br>
</br>

## 9月18日

如果 Linux 發行版有「最不可思議金氏世界紀錄」的評級，第一名應該頒給 PostmarketOS 和所有牠的 porter 們。如今 PostmarketOS 所支援的硬體不僅包括一衆 Android 手機，平板電腦，單板電腦，筆電，甚至連路由器和智慧電視都可以跑 mainline kernel 和 Linux；第二名才是 Gentoo，因爲基於原始碼的發行版只要有原始碼和對應架構的編譯套件就可以在任何 CPU 架構的硬體上執行，例如 MIPS 和 RISCV。</br>
</br>

## 9月12日

[Apple iPhone X -- PostmarketOS Wiki](https://wiki.postmarketos.org/wiki/Apple_iPhone_X_(Global)_(apple-d22)) 現在妳可以直接將 PostmarketOS 安裝到手機內建的 NVME SSD 上，如果日後想使用
Linux，還可以藉助  `idevicerestore` 重刷 iOS 就可以了。</br>
</br>

## 9月11日

[Sxmo: Simple X Mobile](https://sxmo.org/) 在手機/平板電腦上使用 Sway WM 是什麼體驗？所有的功能都要通過指令稿完成，可以自由組裝桌面元件...在這裡，SSH 是一等公民，通過 SSH 來給妳的好友傳送簡訊！</br>
</br>

## 9月5日

很多老一代的電腦使用者不知道使用鍵盤打英文時，只需按住 Shift 鍵再按對應的字母就可以打大寫字母...非要一遍一遍地按那個沒有什麼用的 Caps Lock 按鈕，降低打字效率...就像使用瀏覽器一樣，不知道地址欄就可以自動使用搜尋引擎檢索，非要看到 Google 的畫面出現才去檢索。</br>
</br>

## 9月4日

[Use old phone as a second display: USB GUD with postmarketOS](https://gist.github.com/ZenithalHourlyRate/220186818bae434386e80c62ee1bc7bc) 藉助 Linux 的 `functionfs` 和 USB Gadget 技術，可以讓任何不支援硬體視訊輸出的 Linux 裝置(Modem, 路由器之類)通過 USB 方式實時的將裝置畫面傳送到另一臺支援視訊輸出的裝置，例如筆電或者 Linux 智慧型手機。如果使用 USB IP 技術還可以實現遠端桌面功能。這就像常見的 Remote desktop 或者 Moonlight 串流一樣，只要裝置支援 USB 就可以使用。</br>
</br>

## 8月28日

- [追求不吃記憶體的瀏覽器是不現實的指標 -- Ivon 的部落格](https://ivonblog.com/posts/using-lightweight-browser-is-impossible/)現代瀏覽器的任務已經不僅僅是檢視網頁和 HTML 檔案這麼簡單了。爲了防止惡意網站竊取使用者個資，瀏覽器普遍採用 sandbox 機制，把每一個行程沙盒化，還要處理瀏覽器的擴充程式；爲了讓網頁實現各種功能甚至充當統合開發環境*的能力，又引入了 WebAssembly(在瀏覽器跑C寫的程式)，WebGPU 等技術，需要的硬體資源自然就會增加。當然可以改用諸如 midori, dillo 這種針對低階老舊硬體設計的瀏覽器，但是牠們不支援現代瀏覽器的一些技術，例如常見的 Javascript。會導致部分網站無法正常運作。</br>

> **:統合開發環境(통화개발환경)，*[*「整合開發環境(IDE)」*](https://zh.wikipedia.org/zh-tw/%E9%9B%86%E6%88%90%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83)*的韓語表述。是一種輔助程式開發人員開發軟體的應用軟體，在開發工具內部就可以輔助編寫原始碼文字、並編譯打包成為可用的程式，IDE 通常包括程式語言編輯器，自動構建工具，還包括除錯器。* </br>

</br>

- Arm 筆電一定要比常用 x86 筆電要更安全嗎？資安中有諸如「Spectre」「Meltdown」的安全漏洞。後者可以在任何基於 P6 微架構的 Intel 處理器或者部分 Arm 晶片上得到利用，而前者則針對幾乎所有的處理器。2000年之後出產的晶片，爲了改善程式執行效率，處理器引入了「推測執行(Speculative execution)」功能，在處理器系統資源過剩的情況下並列處理其他任務，提高整體效能。但也爲之後利用這一特點而進行惡意行爲的「Spectre」之類漏洞的開發提供可乘之機。</br>
現在的 Arm 筆電依然會遭到「Spectre」之類採用推測執行方式的旁路攻擊漏洞影響，因此答案顯然是否定的——Arm 筆電並不天然地比 x86 筆電更安全。事實上，晶片安全與否的關鍵不在於指令集架構（ISA）是 Arm 還是 x86，而是在於微架構設計（Microarchitecture）與安全防禦機制的演進。評估一部筆電的安全與否，不應單憑「Arm」或「x86」的標籤來劃分。 現代高效能 Arm 筆電與 x86 筆電站在同一條資安戰線上——唯有持續的微碼更新、完善的作業系統防禦機制以及使用者良好的安全習慣，才是確保系統安全無虞的根本之道。</br>
</br>

<img src="/assets/lscpu-results.png" >

想要檢視妳的裝置上存在的硬體安全漏洞和作業系統的修補手段，只需要在終端機鍵入 `lscpu` 命令語，看看硬體安全漏洞「Vulnerablities」 一行，牠顯示妳的 CPU 對於各種著名的「推測執行（Speculative Execution）」側信道攻擊漏洞的免疫狀態或補丁套用情況。</br>
</br>

## 8月27日

由於我實在是沒有精力繼續維持動態牆的更新，並保證部落格的文章準確度和質量，從 2026年8月28日 起，動態牆的 commit 頻率變更爲每週更新一次。</br>
</br>

## 8月26日

Lenovo Yoga Slim 7x 筆電內建的 Quectel NCM825A Wi-Fi 網路卡可以利用 mainline kernel 的 `ath12k` 核心模組使用監聽模式(monitor mode)，不會導致當機進入 Crashdump。</br>
</br>

## 8月25日

生日祝賀합니다. 今天是 Linux 核心的第35個生日，從1991年赫爾辛基大學寄出的電郵開始，這個當年只是被認爲「個人愛好」的「Minix clone」不斷被世界各地的開發者發展改善。從最初的 386 到現在的 Arm, RISC-V, MIPS... 不同的硬體架構，多樣的發行版，使得 Linux 可以在伺服器，個人電腦，嵌入式裝置等領域發揮作用。</br>

> I'm Linux booted up from soild-state drive </br>
> Powering whole city, the lights are so pretty from up here </br>

Linux 是開源軟體，是我踏入「自由軟體」大門的第一步。也是我之後發見並將之運用於日常生活的基盤。只有 Linux 和自由軟體，才可以做到「捍衛隱私的夢想，數位人權得到保障」。</br>
</br>

## 8月24日

- 除了 Qualcomm 以外，還有哪家晶片對 KVM 虛擬機支援友好呢？經過爬文之後，結果非常可笑：我一直有個資隱憂的中國製晶片(Rockchip, Allwinner...)反而是 KVM 支援最好的晶片廠家！韌體默認執行在 EL2，也不會有像 Google, Qualcomm, Mediatek 之類的種種限制。</br>
</br>

- Reddit 上有人把 Android 取得 root 權限叫做「越獄」，真是可悲。Root 本來就是 Android 中自然存在的部分，根本不需要像 iOS 那樣「幾經波折」...不過 iOS 越獄確實會讓妳存取系統的 root 用戶。</br>
</br>

- 很多 Xiaomi, Samsung 使用者都會宣傳自己的手機外觀，CP值多麼高，但是他們卻無法解開自己手機的 Bootloader...自己的手機，最後只能受到廠家控制，真是可悲啊...不對，應該是「咎由自取」。明明是自己花錢買了「手銬」，自己戴上並「蔚爲風尚」，怎麼能說「可悲」呢？</br>
</br>


## 8月23日

別人問我：妳最早接觸的 Linux 上的套件管理員是什麼？</br>
</br>

應該是 `apt` 和 `dpkg`。只是和所有使用 Linux 的人不一樣，這二個套件管理員最初是在越獄後的 iPhone 6s Plus 上學習用法的。畢竟 iOS 和 macOS 的套件管理員都是 `apt` `dpkg` (不知道爲什麼，Apple 的系統要用 Debian 的套件管理員，套件也要打包成 `.dpkg` )，還有 Cydia，Zebra 這樣的 App 作爲 GUI 前端，對於新手而言易於上手。後來在桌機上也使用過一段時間 Debian。可是在 iPhone 上的嘗試反而讓我有學習 Linux 的想法。
</br>

## 8月22日

行動數據和撥接上網的區別在哪裏？需要修改的配置檔案不同。撥接上網需要提供可用電話號碼和使用者資訊，而行動數據只需要使用 ISP 提供的 APN 檔就可以使用，不需要編寫[指令稿](https://docstore.mik.ua/orelly/linux/run/ch15_02.htm)來完成撥接：

````bash
#!/bin/sh 
# my-chat-script: a program for dialing up your ISP 
exec chat -v \ 
'' ATZ \ 
OK ATDT555-1212 \
 CONNECT '' \ 
 login: mdw \ 
 password: my-password 
 ```
</br>

只是現在手機內建的數據機通常採用專有的協定，而不會提供 UART 給使用者，想要使用 `AT` 命令也變得困難了...</br>
</br>


## 8月21日

[Dial-up simulator](https://manticore.nz/dial-up-simulator)雖然現在智慧手機內建的數據機與20年前上網用的數據機工作機理並沒有顯著區別，也都可以使用常見的 `AT` 命令語進行韌體設定。理論上可以藉由 ISP 提供的網路進行撥號連接，只是因爲年代久遠，已經沒有 ISP 提供撥號連線服務了。這個軟體就可以用來模擬90年代的撥接音，讓妳重新回到過去「無憂無慮的時光」...</br>
</br>

## 8月20日

今天完成了鐵路 Niri 站(尼利驛/尼利站)的重建工作。和先前的車站設計不同，現在 Niri 站的車站佈局改爲「2地面月臺 + 2地下月臺」的設計，把拿維鐵路的既有普速線路和新建設的高速鐵路分開，減少了建築時間，也可以承接更大的客流量。同時，Niri 也是我最喜歡的 Window manager，不僅支援 Wayland，還支援客製化，允許使用者按照個人使用習慣組裝桌面元件。</br>

<img src="/assets/minecraft-niri.png" >

<img src="/assets/minecraft-niri-upper.png" >

<img src="/assets/minecraft-niri-under.png" >

<img src="/assets/minecraft-niri-outbound.png" >

</br>

## 8月19日

Minecraft 中，有不少講究擬真的建築師會在鐵路上方修建高架電車線，學着現實中的鐵路一樣，修上電杆和懸吊，用線或者其它方塊鏈接，作爲一種「裝飾用結構」...那麼要通過什麼裝置取電來保証礦車運行？Vanlia Minecraft 顯然不可能存在類似「集電弓」的裝置，因此充當集電弓的裝置只能是玩家本身。由此看來 Minecraft 的 Steve 和 Alex 真的是超人呀，能夠承受 25 千伏工頻交流電流經身體而不會有任何反應...</br>
</br>
就像下面的圖片一樣(雖然並沒有站在軌道上)，通過 Plana (我把 Alex 的模型替換成了蔚藍檔案的「Plana」)的裝飾物和 Halo 取電，然後經身體流到礦車的電機去。</br>

<img src="/assets/minecraft-lol.png" >

</br>

## 8月18日

在 Pixel 7 Pro 上嘗試了 DroidVM 這個專爲高通手機開發的虛擬機 App，雖然沒有高通的 Gunyah Hypervisior 支援，但是 pKVM 還可以使用。只是...不知道是不是開發者的問題，明明 App 偵測到裝置不支援 Gunyah Hypervisior，僅能用 KVM，但是使用 QEMU 開虛擬機時，log 中會發現 `qemu-system-aarch64` 嘗試利用 Gunyah 而出現錯誤的問題。</br>
</br>

## 8月17日

(似乎是)比較順利的 Linux porting？從 Arch Linux ARM 網站下載了一份 64 位元 Arm 架構的 rootfs，解壓縮到建立好分割的 eMMC 快閃記憶體上，再編譯一份 sc7280 晶片專用的 mainline kernel，產生 `initramfs` 映像檔就可以開機了。除了內建的 FCU760K 的 USB Wi-Fi 網路卡需要 out of tree 核心模組才可以驅動，其他硬體都有完好的支援。</br>
</br>
唯一的問題是我的 Minecraft 遊戲存檔沒有備份，結果我兩個月的鐵路建設全部需要重建了... `:(` </br>
</br>

## 8月16日

KDE Plasma 現在可以支援使用 Unifiedpush 作爲應用程式的通知傳送服務後端，手機上的 Plasma Mobile 也可以。原來爲 Android 裝置開發的 FCM Push 自由軟體替代品也可以運用在 Linux 電腦上啊... 不知道 GNOME 什麼時候加入支援呢？</br>
</br>

## 8月15日

似乎不少手機使用者認爲只有電腦才可以方便的改裝作業系統。包括一些教師也是這麼認爲的，很多人認爲手機只能夠跑廠家自己客製化的韌體。于是當我講我可以在手機上跑 mainline kernel 並用牠寫了不少文章的時候，總會有人出來笑話我，直到我把改裝了 PostmarketOS 的 Nothing Phone 砸到他們臉上之後才不情願的相信。</br>
</br>

## 8月14日

如果說 Minecraft 可以在馬鈴薯電腦跑，那麼 [Luanti 在地瓜葉電腦上也可以跑](https://ivonblog.com/posts/luanti-vs-minecraft-on-low-end-pc/)。爲此我找出一臺 2014年的 iEi 工業電腦，改裝 Arch Linux。不得不說在4GB 記憶體，3代 Pentium CPU 上玩 Luanti 也可以跑到60FPS，而 Minecraft 只可以跑到30FPS。</br>
</br>

## 8月13日

用 Linux 或者 OpenBSD 的人都是爲了炫耀？那可不一定。因爲「炫耀」的前提是自己的知識儲備必須足夠甚至超越對面的儲備，爲了展示自己的能力，往往就要再學習更多的知識...時間一長反可能成爲這一領域的專家。</br>
</br>

## 8月12日

花了不少時間給我的 x86 桌機安裝了 FreeBSD 15，不得不說 UFS 檔案系統在如今的 SSD 上也可以啓用 Trim 支援，但是硬體驅動仍然是個大問題。</br>
</br>

## 8月11日

Samsung 在中國的銷量非常慘淡，但依舊是 Android 旗艦的王。說明了什麼？即使沒有中國這個市場，照樣不會影響公司的經濟！看看 PINE 64 的例子就知道了。</br>
</br>

## 8月10日

回想了自己從接觸網路開始，使用過的所有搜尋引擎，並把牠們編成了一首歌，來紀念我的搜尋引擎變化歷史。</br>
</br>

## 8月9日

開源自架(軟體)出發，SearXNG (元)搜尋 </br>
集合搜尋，統一檢索，高度客製化 </br>
只需支援 Docker 容器就可以實作 </br>
**隱私牢牢掌控，做自己的大統領** </br>
</br>

## 8月8日

[No abortions this time, sensei !](https://gelbooru.com/index.php?page=post&s=view&id=14039086&tags=abortion+) ...And guess that's why `zygote` will crash every time and causing my phone "soft reboots" itself, huh? </br>
</br>
笑話解析：「abort」有「終止」「墮胎」兩個意思，「zygote」是 Android 系統中一個重要的進程，使用者的每一個應用都是 `zygote` 的 `fork()`，`zygote` 意外終止會導致手機「軟重啓」。「zygote」 在英語中是「受精卵」的意思。</br>
</br>

## 8月7日

 - 幹，昨天 Pixel 7 Pro 在更新 crDroid Augest update 後，手機出現鎖定熒幕就軟重啓的問題，反覆排查自己所使用的 KernelSU 和 Vector LSPosed (我不使用封閉原始碼的 LSPosed)模組後無果，只得重新刷機。非常奇怪的是重新刷機再安裝同樣的模組後，手機沒有任何問題，也不會軟重啓...</br>
</br>

 - 嗯，Action Retro 爲了讓舊時代的硬體也可以日常上網瀏覽，特地自架了 FrogFind 檢索引擎。在我10年前的 Surface Pro 5 和 Surface RT 上簡單使用了一下，效果還可以。配合 midori 瀏覽器上網，記憶體佔用只有1.25GB。對了，如果裝置太新，FrogFind 會不給用。修改瀏覽器的 User Agent 就可以了。</br>
</br>

## 8月6日

「플래싱(Flashing) 少年」 應該是我覺得最好的別稱。雖然會和在 Minecraft 中建造鐵路的「FlashTeens」重名，但是「Flash」只有「刷機；刷寫」的意思。不像後者，因爲曾用 Flash 軟體做過動畫而把「FlashTeens」作爲自己的暱稱使用至今。</br>
</br>
我沒有「自視清高」的意思，只是覺得自己除了研究自由軟體之外並無任何專長而已。</br>
</br>

## 8月5日

原來 Microg 也可以通過 Play integrity 的驗証！只是...要 de-google 了，爲什麼還要在乎 Google 的服務呢？</br>
</br>


## 8月4日

現在年輕人無法理解的8種事情：

 - 軟磁碟；
 - Linux TTY 控制臺；
 - 在手機上藉助 UEFI 韌體跑 Linux 甚至於 Windows Arm；
 - De-googled Android 裝置；
 - Librewolf，Netscape，Internet Explorer；
 - Mali on Intel x86 還有 ACPI tables；
 - 在一般 x86 電腦跑 Hackintosh 黑蘋果；
 - 「It's safe to poweroff the system now.」
</br>

## 8月3日

<img src="/assets/pmos-wiki-q6a.png">

[Radxa Dragon Q6A -- PostmarketOS Wiki](https://wiki.postmarketos.org/wiki/Radxa_Dragon_Q6A_(radxa-dragon-q6a)) 把如何編譯 `aic8800` 驅動的方法，來修復內建 WiFi 網路卡不可使用的問題寫到 PostmarketOS Wiki 上了，希望能夠幫助想要在 Q6A 上跑 PostmarketOS 的使用者/開發者！</br>
</br>

## 8月2日

 - 似乎獨裁專制勝過自由民主，放在國家角度看是如此，放在自由軟體角度看依舊如此。看看全球哪家智慧型手機賣的最好，最有人氣？應該是 iPhone 吧！iOS 這種監獄生態包辦了妳的衣食住行，把使用者慢慢培養成爲什麼都無法做的「功能性文盲」。一旦脫離某公司的生態就無法使用手機，不知如何是好。突然遞給別人一個安裝了 AOSP-like Android 系統的裝置，看看會使用的人還剩下多少？如今 `systemd` 似乎要引入「遠端驗証」的猜想，之後使用者想要使用的軟體都必須要經過數位簽章，雲端驗証才可以繼續使用？越想就越覺得不對勁，好比自己家的鑰匙卻不在自己手上，每次開門都必須從第三者取得鑰匙一樣荒謬。雖然 Linux 套件管理員同樣有數位簽章，但僅用於驗証套件完整性，不會影響軟體安裝自由。想想過去，韌體引入的「安全性」變更，總會讓自由軟體使用者苦不堪言：UEFI 有安全啓動，Arm 平臺有基於硬體的安全啓動，還有 Bootloader 鎖和 Verfied boot...就算 Linux 要引入相關的安全性變更來保障使用者安全，拒絕被淪爲病毒和間諜軟體利用的「培養基」，也應該是 Optical，而不是 Force required 。如果 Linux ，或者講是 `systemd` 走上了 Android，iOS 和 Windows 一樣的道路，使用者不能自主決定安裝哪些應用程式；修改系統檔案必須通過雲端驗証，成爲新的「圍牆花園」...那麼 Linux 也就不再自由。自由軟體使用者將不再有安居之處，這篇部落格也就可以終止更新了。</br>
</br>

 - 如今的 Android，正在走上 iOS 那樣成爲「監獄生態」的道路。iOS 即使有 AltStore 這種側載管道，牠也是要向 Apple 註冊帳號，取得開發者憑證給 APP 簽名才能安裝。換言之，整個安裝流程依然只能在 Apple 指定的機制下才可以正常運作。在 iOS 上安裝任何 App ——包括透過側載安裝的 App ——都必須經過蘋果的程式碼簽章與授權系統核准。`installd` 系統程序會驗證 App 的簽章與佈建描述檔是否有效，否則 App 就無法安裝。此外，iOS 還有App Attest 服務能夠透過計算加密金鑰的方式，驗證 APP 是否遭篡改，杜絕 APP 被人扒出 IPA 側載的可能性，就是讓你只能從 App Stote 下載。雖說這能保護專有軟體開發者的利益不被侵犯，但又進一步加強了 iOS 的封閉性。因此，除非是原型機或者越獄的 iOS 裝置，iOS 基本沒有軟體安裝自由。原來 Play Integrity 就是抄這個機制的「複製品」啊... Google 或許會保留供進階使用者的「進階選項」，或許某一天，這所謂的「進階選項」也會被隱藏。大型科技公司仍然可以在未來的某個時刻奪走我們自由安裝軟體甚至是使用裝置的能力，因此不能專注於某幾家公司提供的服務和生態，必須「去中心化」，必要的服務可以考慮自建。</br>
 </br>


## 8月1日

剛好看到 PostmarketOS 有 Q6A 的 port，通過 `pmbootstrap` 安裝到 eMMC 上，開機只用了10秒(我使用 GNOME 桌面)！對於 eMMC 這種低速快閃記憶體來說，很贊。至於內建的 FCU760K Wi-Fi 網路卡也可以通過編譯安裝 `aic8800` out-of-tree 核心模組來解決。</br>
</br>

## 7月31日

從角落翻出很久以前給 Rock 5B 買的 eMMC 模組，放在 Q6A 單板機上，竟然可以工作！只是還沒有想好具體用途...</br>
</br>

## 7月30日

我的 Q6A 單板機從睡眠中喚醒後，會遇到無法關機的問題。後來發現是因爲 kernel 無法向 RTC 覆寫新的變數導致的...所以核心的「It's now safe to power off the system.」的提示在哪裏？至少讓我知道是否可以安全地
拔掉電源。`:P` 後來使用自行編譯的主線核心開機就可以了，不得不說單板機化的「Nothing Phone」使用體驗真的很好。</br>
</br>

## 7月29日

[U-Boot acpi Command -- Das U-Boot Document](https://docs.u-boot-project.org/en/latest/usage/cmd/acpi.html) 如今 U-Boot 也支援 ACPI 了，只要有 ACPI tables，理論上可以執行任何相容 ACPI 的作業系統，例如 Windows 和 OpenBSD。我先前曾在 Yoga 筆電上安裝過 OpenBSD，利用韌體提供的 ACPI 啓動。一些 Snapdragon 裝置還可以把 XBL 或者 ABL 替換成 U-Boot 開機...那只要寫好相容的 ACPI table，編譯到 U-Boot 中，我的 PinePhone 也可以跑 OpenBSD 或者 Windows 10 IoT？考慮到 A64 晶片的效能，我想還是拿來跑 Linux 吧...</br>
</br>

## 7月28日

 - 今天是 [Republic of FlashTeens](https://www.planetminecraft.com/project/my-first-minecraft-world-republic-of-flashteens/) Minecraft 地圖開發的第11週年！雖然我也是鐵道迷，但是我的建築和 FlashTeens 相比，顯得過於質朴實用了些。不過我的地圖是開放原始碼的，任何人都可以下載，修改和再分發，歡迎各位到[Planet Minecraft](https://www.planetminecraft.com/project/1-19-2-the-gnu-genshin-subway-project/)上下載我的地圖遊玩！</br>
 </br>

 - 嗯...我好像和遊戲世界脫軌了，問題是現在 Steam 上的遊戲，支援 Linux 的太少，一些遊戲雖然可以用 Proton 相容層玩，但是需要處理 anti-cheating 相關問題。還都是專有軟體，連 Minecraft 我都是抱着羞恥心來玩的，還怎麼敢玩其他的遊戲呢？</br>
 </br>

## 7月27日

[Using CAPTCHA for Compromise: Hackers Flip the Script](https://reliaquest.com/blog/using-captcha-for-compromise/)爲了蒐集妳的個資，如今連 Google/ Cloudflare Captcha 都可以被仿造，從外觀來看，和正版的 Captcha 程式根本沒有什麼區別。唯一的區別在於按下「請驗証您是真人」後，會提示需要執行指令搞才可以完成驗証。當然驗証是肯定做不了的，只會下載大量的危險「間諜軟體」隨系統開機執行而啓動，在背景偷偷蒐集使用者的資料。這樣看來，瀏覽器的權限不能開放得太大，很容易會造成安全問題。</br>
</br>

## 7月26日

以後應該減少「動態牆」的更新頻率了，畢竟每天記錄個人想法也是蠻累的。</br>
</br>

## 7月25日

現在玩 Minecraft 的時候我總會想：這是不是不道德？明明有更好的自由軟體替代品 Luanti 了...算了，只是一個遊戲，放鬆身心的程式就不要想太多了，在 `/etc/hosts` 檔案把 Microsoft 和 Mojang 的網域擋掉就好了...照這樣下去，可能以後自慰用的按摩棒如果跑的是專有的 RTOS 我也會拒絕使用，從而選擇自製吧...</br>
</br>

## 7月24日

GNU/Android...不對，應該是 Google/Android，究竟與常見的 GNU/Linux 發行版相差多遠？先不講 Android 的核心與 upstream kernel 程式碼相差50~500萬行，即使像 AOSP on Mainline 直接用主線核心跑 Android 的做法也只是解決了核心老舊的問題。近些日子 Google 對 Android 的修改一直是去 GNU 化的，系統底層的組件使用 `busybox` 和自己的 `toybox`，所採用的 BSD 協議和 AOSP 採用的 Apache 協議一樣寬鬆。 GUI 方面，Android 採用的是 `surfaceflinger` ，與常見的 Wayland 和 X11 完全不相容。電腦上的應用如果不進行專門修改，很難在 Android 上執行。</br>
至於硬體驅動，基本上都是專有軟體。這點看一下 PostmarketOS 或者 Mobian 的 Wiki 就知道了，目前沒有一臺 Android 裝置的功能在主線核心下是全部正常的。那些全部正常的裝置，使用起來還會遇到問題，例如相機只能使用部分鏡頭，缺失可用的圖像處理，從而讓畫面看着怪怪的。</br>
</br>

## 7月23日

現在的 Brave 瀏覽器預設 Homepage 簡直要讓我的眼睛瞎掉！還是什麼都沒有的 Librewolf 瀏覽器主畫面好些。雖然很簡陋，但並不會影響我日常使用。</br>
</br>

## 7月22日

總覺得現在網頁內容提供商越來越可惡了。同樣的網址，用 Windows 裝置訪問完全沒有任何阻礙。至於用 Firefox 和 Linux？先完成人機驗証再講吧，甚至有些網站發現 UA 是 Linux 就不給訪問。政府網址？抱歉，請換用Internet Explorer / Netscape 之後再來試試吧。</br>
</br>

## 7月21日

[我的七劃管熒幕小程式](https://github.com/Android-Piepaint/Dumb-POS-display-clock-monitor) 既然熒幕是通過 UART 與主機通訊的，那把熒幕改造爲單板電腦適用的 CPU/記憶體/時間 展示臺應該也可以？興奮地拿下熒幕，用杜邦線接到單板機上測試，發現在電腦上正常執行的程式移植到單板機上出現了位元錯亂問題，經過後期檢索得知這臺熒幕僅相容 X86 平臺常見的 RS-232 序列介面協定，而不是更爲在 Arm 單板機廣泛採用的 UART 通訊協定，需要安裝轉換晶片才可以使用。</br>
</br>

## 7月20日

原來 X86 晶片的內建顯示卡不一定要是 Intel 或者 AMD，也可以是 ARM 晶片上常見的 Mali 繪圖卡。後者被叫做「Intel MID」平臺，這些平臺採用 SFI 作爲開機韌體，使用 Device tree 而不是 ACPI 描述自身的硬體。</br>
</br>

## 7月19日

[Linux/4004](https://dmitry.gr/?r=05.Projects&proj=35.%20Linux4004)，只要有足夠的能力，即使在54年前的 Intel 4004 晶片上也可以跑 Linux！只是在這樣一個基頻時脈僅有750KHz 的4位元晶片跑 Linux，需要4.75天才可以開機...還不如我的486桌機呢，跑6.14核心只需要11小時就可以開機了www</br>
</br>

## 7月18日

不知道爲什麼，似乎實時作業系統和微核心都有改造成 bootloader 的潛力，是因爲這些程式碼體積小，便於移植到不同硬體的緣故？比較典型的例子有基於 eCOS 開發的 Redboot，用 Little Kernel 開發的引導程式被廣泛應用在 Mediatek 晶片的手機上...</br>
</br>

## 7月17日

 「Its your favorite Android apps, but running directly on Linux userspace」，想要在 Linux 跑 Android app，只有設定 Waydroid 或者 Redroid Docker 容器，再在容器裏面跑 App。雖然不會有效能損失，但是容器裏的 App 不能方便的存取 Linux 使用者 `/home` 目錄下的資料。爲此 GitLab 上有人開發了 [Android translation layer](https://gitlab.com/android_translation_layer/android_translation_layer)，將 Android 系統的 ART 虛擬機移植到 Linux 上，使用者不需要安裝 App，直接用 `android-translation-layer [apk 檔名]` 指令跑 APK 檔就可以了。Android 應用會採用 GTK 3 框架渲染外觀介面。不過用到 Play Integrity 的應用應該是無法執行了。</br>
 目前 FlatHub 上有一個藉助此方案移植到 Linux 的 Android 應用：[NewPipe (Unofficial port)](https://flathub.org/en/apps/net.newpipe.NewPipe)
 </br>

## 7月16日

4F 6B 61 79 20 67 75 79 73 2C 20 49 20 6A 75 73 74 20 74 65 73 74 65 64 20 74 68 65 20 61 6C 6C 20 66 6F 75 72 74 68 20 65 79 65 73 20 72 65 6C 61 74 65 64 20 73 74 75 66 66 20 </br>
6F 6E 20 68 65 72 2E 20 54 68 65 20 72 65 73 75 6C 74 20 69 73 20 70 72 65 74 74 79 20 67 6F 6F 64 2C 20 61 6C 74 68 6F 75 67 68 20 74 68 65 20 6F 70 65 6E 65 64 20 66 6F 75 72 </br>
74 68 20 65 79 65 20 73 68 6F 77 73 20 63 6C 65 61 72 6C 79 20 75 6E 73 74 61 62 6C 65 20 74 6F 20 6D 65 2E 20 54 68 65 20 73 75 62 6A 65 63 74 20 73 68 6F 77 73 20 6D 61 6E 79 </br>
20 73 74 72 61 6E 67 65 20 62 65 68 61 76 69 6F 72 2C 20 6C 69 6B 65 20 61 20 72 65 61 6C 6C 79 20 62 72 6F 6B 65 6E 20 6C 61 75 67 68 74 65 72 2E 2E 2E 20 61 6E 64 20 73 6F 20 </br>
6F 6E 2E 20 42 75 74 20 6F 6E 20 6F 75 72 20 6C 61 73 74 20 65 78 70 65 72 69 6D 65 6E 74 2C 20 74 68 61 74 20 67 69 72 6C 20 70 72 6F 64 75 63 65 73 20 73 6F 6D 65 20 77 65 69 </br>
72 64 20 70 69 6E 6B 20 6E 6F 69 73 65 73 2C 20 61 6E 64 20 47 55 45 53 53 20 57 48 41 54 3F 20 53 68 65 20 6A 75 73 74 20 64 69 73 61 70 70 65 61 72 65 64 20 66 72 6F 6D 20 74 </br>
65 73 74 69 6E 67 20 63 68 61 6D 62 65 72 21 0A 49 20 64 6F 6E 27 74 20 6B 6E 6F 77 20 77 68 61 74 20 73 68 6F 75 6C 64 20 49 20 64 6F 20 6E 6F 77 2E 2E 2E 20 47 75 65 73 73 20 </br>
6F 75 72 20 73 65 63 72 65 74 20 65 78 70 65 72 69 6D 65 6E 74 20 69 73 20 67 6F 69 6E 67 20 74 6F 20 62 65 20 68 61 6C 74 65 64 20 66 6F 72 20 73 6F 6D 65 20 64 61 79 73 2E 2E </br>
2E 0A 62 74 77 2C 20 74 68 61 74 20 67 69 72 6C 20 68 61 73 20 61 20 77 6F 6E 64 65 72 66 75 6C 20 76 6F 69 63 65 21 20 48 65 72 20 73 69 6E 67 73 20 6D 6F 76 65 64 20 65 76 65 </br>
72 79 6F 6E 65 20 61 74 20 6F 75 72 20 62 61 73 65 21</br>
</br>

<img src="/assets/binary-image.png">


## 7月15日

49 6E 20 74 6F 64 61 79 27 73 20 77 6F 72 6C 64 2C 20 79 6F 75 20 6D 75 73 74 20 70 72 6F 76 65 20 74 68 61 74 20 79 6F 75 20 61 72 65 20 76 61 6C 75 61 62 6C 65 2C 20 6C 65 74 </br>
20 6F 74 68 65 72 73 20 64 69 73 63 6F 76 65 72 20 79 6F 75 72 20 76 61 6C 75 65 2C 20 61 6E 64 20 6C 65 74 20 6F 74 68 65 72 73 20 22 62 75 79 22 20 79 6F 75 2E 20 4F 6E 63 65 </br>
20 79 6F 75 20 68 61 76 65 20 6E 6F 20 76 61 6C 75 65 2C 20 79 6F 75 20 77 69 6C 6C 20 62 65 20 65 6C 69 6D 69 6E 61 74 65 64 20 62 79 20 74 68 69 73 20 73 6F 63 69 65 74 79 2E </br>
10 57 69 6C 6C 20 74 68 65 20 66 72 65 65 20 73 6F 66 74 77 61 72 65 20 49 20 73 74 75 64 79 20 68 61 76 65 20 63 6F 6D 6D 65 72 63 69 61 6C 20 76 61 6C 75 65 3F 20 4F 62 76 69 </br>
6F 75 73 6C 79 20 6E 6F 74 2E 2E 2E </br>
</br>

## 7月14日

終於知道爲什麼 Q6A 單板機 Linux 支援那麼爛還有人買了，因爲大家買過來之後都跑去改裝 Windows 11 ARM！官方也有釋出驅動程式，除了內建的 Wi-Fi 不可以用，其牠硬體都是正常的。Radxa 他們還發佈了最新採用 Snapdragon 8cx Gen3 (SC8280XP) 晶片的單板電腦，叫做 Radxa Dragon Q8B...我還認爲是 Allwinner `linux-sunxi` 社群裏跑主線 U-Boot 的那個「Q8 Tablet」呢...</br>
</br>

## 7月13日

似乎 PostmarketOS `edge` 的音訊支援有問題，Nothing Phone 1 雖然有對應的 ALSA 配置檔，但是不能播放音樂和影片...不知道什麼時候可以修好。</br>
</br>

## 7月12日

Ivon 在自己的動態牆提到了我寫的 Snapdragon 平臺裝置開虛擬機的文章。只要是 Snapdragon 平臺的裝置，且韌體沒有封鎖 EL2 就可以開啓硬體自帶的虛擬化功能。只是執行「Secure Launch」 的 `tcblaunch.exe` 程式必須是 Windows 11 25H2 之前的，否則會導致裝置崩潰重開機。</br>
另外，關於利用 `qebspil` 驅動程式來保証大部分硬體功能的[教學](https://blog.cloudflare88.eu.org/posts/qebspil-guide/)也寫好了，歡迎各位檢視！</br>
</br>

## 7月11日

什麼？ 在 Minecraft 裏也可以跑 Wayland 合成器？至少 [Waylandcraft](https://github.com/EVV1E/waylandcraft/) Minecraft mod 的 `README.md` 檔案是這麼寫的。對於舊式 X11 Window 可以利用 `xwayland-satelite` 來保証 X11 程式正常執行。</br>
</br>

## 7月10日

最近因爲無法存取某些服務，不得不再次架設被我棄用很久的 Windows 11 Docker 容器。不得不說，現在的 Windows 11 真的是 bloatware 大合集！系統介面總能在妳認爲合適的地方塞沒有用的廣告，自從成爲 AI slop 之後，就更加嚴重了，我的 Docker 容器常常數次失去回應...</br>
</br>

## 7月9日

GitHub 上有一個對 [Broadcom BCM4360 逆向工程的專案](https://github.com/kimptoc/bcm4360-re)，看完專案的 `README` 之後才知道，原來 `broadcom-wl` 模組是11年前的老舊驅動，是專有軟體，現在已經停止維護了(最後一次原始碼更新在2015年9月)，不但不與 Linux 安全系統不相容，還有二個安全漏洞沒有修補([CVE-2019-9502](https://nvd.nist.gov/vuln/detail/CVE-2019-9502)，[CVE-2019-9501](https://nvd.nist.gov/vuln/detail/CVE-2019-9501)) 讓我的裝置面臨安全風險...以前爲了使用 macOS 而安裝的 PCIE 無線網路卡，竟然會讓我的裝置陷入嚴重的安全問題(緩衝區溢位，是指標對程式設計缺陷，向程式輸入緩衝區寫入使之溢位的內容，從而破壞程式執行、趁著中斷之際並取得程式乃至系統的控制權，從而導致個人資訊洩露之類的問題)，讓我的個人隱私深陷危險之中...目前我已經停用了 `broadcom-wl` 核心模組，並從我的桌機拔掉了網路卡，後續會重灌 Arch Linux，避免再有漏洞被利用的可能！</br>
</br>

## 7月8日

BCM4360 網路卡所使用的 `broadcom-wl` 核心模組在 7.0 以後的核心工作不穩定，解決的辦法是在核心 `cmdline` 添加 `ibt=off` 引數來避免核心模組 oops，同時讓妳的裝置面臨[安全風險](https://lwn.net/Articles/889475/)。另外 Broadcom BCM4360 晶片是唯一不受任何開源驅動程式支援的 Wi-Fi 晶片。</br>
</br>

## 7月7日

高通平臺的 ACPI 支援真的非常爛，除了 Windows 以外，幾乎沒有任何作業系統可以使用韌體提供的 ACPI 開機，FreeBSD 會直接 Kernel panic。OpenBSD 倒是可以順利開機，不過驅動支援應該是大問題。</br>
</br>

## 7月6日

Snapdragon 平臺的主線核心 `remoteproc` 驅動程式會在核心開機時重設遠端處理器的運作情況，當核心跑在 EL2 時嘗試啓用遠端處理器就會遇到 `-22 EINVAL` 錯誤。解決方式就是修改核心源碼中的 `qcom_q6v5_pas.c` [這一高通遠端處理器(Q6 DSP)的驅動程式原始碼](https://github.com/sppidy/linux/commit/434c518bbe754f3ba3dea4364e99ab44a224c453)，讓核心的 `qcom_q6v5_pas` 模組能夠「接管」(attech)被 Bootloader 或者其牠開機載入程式預載入的遠端處理器:</br>

```c
rproc->has_iommu = of_property_present(pdev->dev.of_node, "iommus");
	if (desc->auto_boot)
		rproc->auto_boot = RPROC_AUTO_BOOT_RESTART_IF_FW_AVAILABLE;
	else
		rproc->auto_boot = RPROC_AUTO_BOOT_DISABLED;
	rproc_coredump_set_elf_info(rproc, ELFCLASS32, EM_NONE);
  ...
  ...
  /* 移除驅動對 remoteproc 沒有 start ops 就退出的檢查，即使遠端處理器沒有完全啓動也可以被核心初始化，而不是一定要從頭啓動 */
  /*if (rproc->state == RPROC_OFFLINE && !ops->start) { */
	/*	dev_err(&pdev->dev, "reset broken and remoteproc not running during boot, exiting\n"); */
	/*	ret = 0; */
	/*	goto deinit_q6v5; */
	/*} */
  qcom_q6v5_read_smp2p_state(&pas->q6v5);
  qcom_add_glink_subdev(rproc, &pas->glink_subdev, desc->ssr_name);
	qcom_add_smd_subdev(rproc, &pas->smd_subdev);
	qcom_add_pdm_subdev(rproc, &pas->pdm_subdev);
  ...
````

這個修改讓 kernel 能安全「late attach」，避免重啟或錯誤退出。</br>
</br>

## 7月5日

雖然 Snapdragon 平臺採用 UEFI 韌體，但是 LA 平臺的韌體沒有預載 UEFI 安全啓動簽章，因此並不會被 Black Lotus 漏洞影響...</br>
</br>

## 7月4日

> 專有軟體出發，美國 Google 公司</br>
> 自1998年來，統治網路至今 </br>
> 蒐集隱私好手，使用者苦不堪言</br>
> 感謝 Google 大統領，我們的大統領 </br>
> </br>
私有소프 出發, 美國 Google 會社,</br>
1998年以來 인터넷(Internet)을 統治해 (온),</br>
프라이버시(privacy) 蒐集 名手, 苦痛받는 使用者들</br>
고마 Google 大統領, 우리 大統領</br>
</br>

## 7月3日

Linux 手機支援中文語音的地圖軟體是「PureMaps」，圖資採用 OpenstreetMap；在 Android 上，同樣支援中文語音的軟體是[「CoMaps」](https://f-droid.org/packages/app.comaps.fdroid/)，應用本身開放原始碼，還支援離線地圖，即使沒有網路也可存取圖資。比起訂閱制的「Magic Earth」，我更喜歡前者，誰知道「Magic Earth」會不會內建追蹤器呢？</br>
</br>

## 7月2日

- 感謝 Ivon 在他自己的部落格中添加了我部落格的鏈結！在很長一段時間裏，Ivon 的部落格都是我的常去之地，檢視 Ivon 寫的自由軟體相關的文章來尋找靈感。</br>
</br>
- 有人說，只用窮人才會用開源軟體，還會有習慣訂閱制的用戶跟妳講：花錢買別人的服務就是天經地義！</br>
那我就說：是又怎樣...(雖說我確實是買不起一些軟體才改用開源軟體的)至少我不會厚顏無恥，偷別人的開源軟體過來宣稱我是自主研發。</br>
</br>
- 如果說 Broadcom 的無線網路卡對 Linux 相容不佳，那移遠 Quectel 的網路卡和數據機就是比 Broadcom 還要討人嫌的東西。因爲 Quectel 的硬體對 Linux 根本沒有相容性！例如 Q6A 單板機上的 FCU760K WiFi 模組，居然需要 Out of Tree 的 `Aic8800` 核心模組才可以工作，Yoga 筆電上的 NCM825A 雖然被 `ath12k` 模組支援，但是穩定性差勁，多次導致我的筆電當機。看來跑 Linux 的 Arm 筆電需要仔細考量硬體再試驗啊...</br>
</br>

## 7月1日

原來認爲 X86 筆電的觸摸板是通過 PS/2 協定與 CPU 溝通，Arm 筆電則是藉由 I²C 或者 SPI 協定，直到我看到最新的 Lenovo Intel 筆電，發現觸摸板同樣採用 I²C 協定之後，我覺得我應該改變對於 X86 筆電的看法了。</br>
</br>

## 6月30日

最近模仿了 Tik Tok 和 YouTube 上流行的「歌詞影片」用 Kdenlive 自己實作了一個「刷機進行式」的歌詞影片，結果好像沒什麼人看？不過用 Yoga 筆電剪輯影片確實很不錯，1440P 解析度，60FPS 的影片跑8分鐘就可以了。給大家貼上我的影片鏈結，歡迎各位觀看我的「音樂鑑賞」影片！</br>

<iframe width="560" height="315" src="https://www.youtube.com/embed/LdJOz6o4obw?si=LHl-5feYIWuZD6MB" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## 6月29日

如果每個人都可以寬容之心看待周邊的人與物，我們就會發見更多美好，溫馨和感動；如果心中少一點猜忌，多一份真誠，關係就會變得和諧。</br>
</br>


## 6月28日

高德地圖這種蒐集個人隱私的吸血鬼就應該滾出臺灣。</br>
</br>


## 6月27日

高通晶片的主線核心真的非常有意思，SD 778G+ 的主線核心支援到了 7.1 ，而同樣是根據 778G+ 修改的 QCS6490 還停留在6.18...好在我的 Q6A 單板機被主線核心支援，直接下載 Linus 的原始碼，套用6.18的核心 `.config` 配置檔開始編譯就可以了。</br>
</br>

## 6月26日

- 我不明白爲什麼這個世界總是對自由軟體愛好者抱有偏見。就因爲拒用任何專有軟體，因此被扣上「崇洋媚外」的帽子...不只是任何中國產的手機和軟體我拒用，對於所謂「我喜歡」的歐美國家開發的軟體，只要是不開放原始碼的專有軟體我照樣拒用啊...我使用的社群媒體也主要以歐美的爲主，至少我不得不使用 App 來檢視內容的時候可以找到第三方開源的 App。而且不會有 ban 號的風險。至於國內...講錯了，是中國大陸的社群媒體，不是強迫下載 App，就是封鎖 Linux 使用者檢視，還有以「高風險」爲由封鎖使用者賬戶。目前我還保留有賬戶的僅有 Bilibili，知乎，Coolapk 三者。只是想說與大陸的同好和支援者們勉強保持聯繫，免得我部落格的內容被無良內容農場搬走...可他們卻因爲我的網站被封鎖而不知道內容來源爲何。大陸的社群媒體我都是低調的用，我不會把我的聯絡方式放在我的部落格紹介裏，說快來 Tap 我吧～ 這種行爲不就是在告訴網警趕快把我拉清單嗎...</br>
</br>
- Fedora 更新 7.1 核心之後 `dracut` 不會自動添加 `adsp_dtbs.elf` `cdsp_dtbs.elf` 到 `initramfs` 中，需要手動建立自訂安裝配置檔添加韌體路徑:
```bash
# /etc/dracut.d.conf/qcom-firmware.conf
install_items+=" /lib/firmware/qcom/x1e80100/LENOVO/83ED/qcadsp8380.mbn "
install_items+=" /lib/firmware/qcom/x1e80100/LENOVO/83ED/qccdsp8380.mbn "
install_items+=" /usr/lib/firmware/qcom/x1e80100/LENOVO/83ED/adsp_dtbs.elf "
install_items+=" /usr/lib/firmware/qcom/x1e80100/LENOVO/83ED/cdsp_dtbs.elf "
```
之後執行 `sudo dracut --force` 重開機就可以了。</br>
</br>

## 6月25日

本部落格網站的文章分類說明：所有與 FOSS 相關的文章(自由軟體紹介&日常活用等)全部放到「FOSS & FOSS related」，對於 Linux 相關(發行版紹介&使用&硬體除錯技巧等)也全部放到「Linux & Linux related」分類。至於 18+ 內容和政治內容，默認和其他 NSFW 內容放在一起。因爲權利是春藥，而且總會有思考不正常的人看到不同的觀點就會暴走，從而否定妳整個人格，還有妳所做過的一切。因此應該是不適合在工作場合檢視。</br>
</br>

## 6月24日

靠北，沒想到 Armbian 的 `ibus-rime` 套件竟然只會安裝 `rime` 本身，其他的擴充輸入方式(地球拼音，注音之類)還需要手動安裝 `librime-data rime-data-luna-pinyin rime-data-bopomofo rime-data-cangjie5 rime-data-stroke rime-data-terra-pinyin` 這些套件才可以使用。不然就會噴「`missing input schema`」錯誤。爲什麼不能像 Arch Linux 或者 Fedora 那樣一併安裝呢？就連 Ubuntu 也會一併處理擴充套件啊...</br>

## 6月23日

把「瀏覽器」看成「遊覽器」是怎樣...我還把「機器」叫成「氣機」呢，之前看錯了就一直用到現在？</br>
</br>

## 6月22日

- 其實我並沒有任何高深的技巧，也不是 UEFI 韌體開發人員。只不過把先前實作 X86 PC UEFI 韌體的很多經驗放到 Arm 嵌入式裝置上重新實作了而已。</br>
</br>
- PostmarketOS `edge` 更新了全新的開機動畫，嗯...儘管我之後就通過修改 `/etc/deviceinfo` 關閉了基於 `plymonth` 的開機動畫。還可以像 Android 那樣接 PC 之後使用 MTP 存取檔案。儘管速度不如 SFTP 就是了。另外 Nothing Phone 1 和 Oneplus 6T 的相機畫面有了改善，看起來很像沒有經過硬體處理的 Android 相機畫面，但至少可以拍照了...不就是自帶了效果的相機嘛！</br>
</br>


## 6月21日

- 日常被歧視的一天。用 Librewolf 和 Claude 對話，沒過多久 RAM 利用就暴漲，反而 Helium 瀏覽器就沒有問題。</br>
</br>

- 剛剛寫了一首「[Your Phone is Fused](https://blog.cloudflare88.eu.org/posts/your-phone-fused/)」，改自 Element Animation 的「Your Door Was Locked」 ，算是把我10年前想做的事「實作」了。至於歌詞內容...?是我客製化原型機韌體的事情。</br>
</br>


## 6月20日

> : 我非常在乎我的隱私和數位主權，不採用 Google Chrome 瀏覽器！</br>
> : 但是我用 Steam 在虛擬機玩遊戲！還使用 Docker 跑 Chrominum 瀏覽器看 YouTube！</br>

那妳在乎三小隱私！...不過，「容器化」的方法似乎更加自由可控，不是嗎？</br>
</br>

## 6月19日

- 當別人聽到妳熟悉 Linux：「好厲害！」；妳跟他們解釋自己只是在證明 Linux 和自由軟體於日常生活中運用的可能性：「...不錯，但我認為 Windows 更好，更常用」隨後嫌棄的走掉了。</br>
</br>

- 有什麼自由軟體能夠實現 Android 手機同 Linux 系生態圈跨裝置同步資料的需求呢？我想是「KDE Connect」 了吧！現在的 「KDE Connect」 真的是越做越好了，UI 換上了 Material You 設計，傳送大文件檔案的時候幾乎不再斷線了。不僅如此，KDE Connect 與 Linux 的整合度非常高。最好的組合是 Android 手機和 Linux 電腦，使用起來非常自然。我認為這就是 Google + G suite 的平替，只需要位於一個網路下就可以自動連線，Android 的 KDE Connect 會自動在背景執行，把裝置的通知訊息送到 Linux 電腦。手機也可以控制 Linux 電腦喇叭的音量，也可以把手機當作滑鼠用。</br>
</br>

## 6月18日

8650 開始加入了全新的 Gunyah 虛擬機，但是 8650 自己跑 Gunyah 虛擬機的時候，虛擬機卻因為記憶體分配問題而 OOM...後面的 8750 才改善了這個問題，真的是好笑...</br>
</br>

## 6月17日

「英語 訓讀會가 始作뒤요」. 一直以爲只有韓語和日語存在「釋讀(也叫訓讀，利用日語或韓語固有同義語彙的讀音，讀出該漢字的讀音)」的現象，後來發現中文，甚至在以拉丁語系爲基礎的歐美語言中也存在「釋讀」現象。例如常用的「打」字，本音應唸成「丁」，可是北方方言，擊打的動作都說成「ㄉㄚˇ/dǎ」，取其「擊打」之意；而閩語作爲漢語方言中訓讀使用率最高的方言，釋讀現象非常常見。</br>
</br>
雖然歐美語言不採用類似漢字的語素文字，可是類似「釋讀」的現象依然在部分常用語中可見(**取自文明語的「書面文字」，採用相同意義的母語的固定用法來讀，是「釋讀」的一個特徵**)。例如英文中借自拉丁語的「etc.(**et c**etera)」讀作「and so on」「and so forth」，「i.e.(id est)」唸成「that is」；「lb.(**l**i**b**ra)」唸成「pound」；「e.g.(**e**xempli **g**ratia)」唸成「for example」...不得不說語言真的非常有趣，看來以後可以研究新的內容，讓我的部落格不再單調。</br>
</br>


## 6月16日

Qualcomm 的 bootloader 叫做「Core platform boot」，和有名的開源韌體 CoreBoot 有非常相似的名字。巧合的是二者都可以讓使用者客製化自己的韌體，都可以使用 UEFI 或者其牠 payload 開機(高通部分晶片的 XBL 可以改用 U-Boot 開機)。但前者是專有軟體，其原始碼無法獲得。</br>
</br>

## 6月15日

現在 Android 也可以採用上游的主線核心啓動了。Telegram 上有一個研究利用主線核心跑 Android 的 「AOSP on mainline」頻道正在研究這個，看他們最近的研究結果，似乎大部分被主線核心支援的 Arm 裝置和 X86 電腦都可以開機。或許我先前覺得「Android 核心落後主線至少5年」的想法應該改變了...不對，不應該改變。畢竟沒有廠家會拿使用者當「小白鼠」，在自家手機上使用主線核心跑 Android，除非是面向開發者發行的裝置。</br>
</br>

## 6月14日

- 經過10分鐘的逆向分析，發現 Lenovo Yoga Slim 7x 筆電的相機開關是一個 GPIO 按鍵。那理論上可以實作一個指令稿或者 `systemd` 服務之類的程式，用於客製化撥動開關的功能了...就像 OnePlus 6T 的「Side button」也可以在 Linux 下客製化按鍵行爲。</br>
</br>

- 別人的高中畢業儀式：同窗會，畢業旅行；我的高中畢業儀式：繼續研究 FOSS 議題，累了就用校服自慰，體驗「壞學生」的風味，享受蹂躪規則的快感...</br>
</br>

- 真的完全沒有必要認爲「性行爲」是一個難以啓齒的事情啊...就連蔣中正都在自己的日誌提到「以自慰振奮精神」，只要不是在公開場合做，不會影響其他人就好...</br>
</br>

## 6月13日

Yet another Wow moment in my life. 今天嘗試了之前提到的 `abl2efi` 的小工具改善 Linux 的開機速度，還從原始碼編譯了 `simpleinit` 基於 LVGL 的 UEFI 設定頁面用來實作 PC 上的 GUI 設定介面。一開始認為還需要用 Qualcomm 的測試用簽章給 `abl2efi.elf` 簽章驗證，在這裡停留許久。後來才想到這是原型機，直接用原始檔案覆寫裝置的 ABL 分割就可以開機了...幹。後來又把裝置 ABL 開機載入器抓出來放到 EFI 分割，發現也可以加載 ABL 並開機進入 Android！</br>
</br>

<img src="/assets/abl-test.jpg">

<img src="/assets/abl-simpleinit.png">

## 6月12日

想要從 ARM 裝置的 UEFI 韌體抓取 ACPI table，可是裝置只有 Linux？那就通過 UEFI shell 的 `acpiview` 命令抓取吧！例如 `acpiview -d`就可以從韌體抓取給定的 ACPI table。</br>
</br>

## 6月11日

- 最好的事情是什麼？是希望有一天不用再去費盡心力，去 tweak 裝置上的 Linux 作業系統。Arm 裝置上的 Linux 系統要修補的地方實在是太多了...一般 x86 裝置上跑 Linux，除非硬體沒有 Linux 驅動，基本不需要調整或者修改核心。Arm 裝置雖然跑 Linux 的體驗遠遠好於 Windows，但是需要解決的問題太多。這點看一下 PostmarketOS Wiki 就知道了，受到支援的裝置裏，大部分裝置的相機硬體是無法使用的。而那些支援較好的功能，也只是「堪用」。就算硬體支援不錯，在日常使用總會遇到各種各樣的問題。</br>
</br>

- 有些人看到簡化字就反感，在很多簡化字的 post 按倒贊，甚至會有人在討論區放大量「支語警察」的 sticker。認爲只有臺灣正體字才是正統，
把簡化字都稱之爲「殘廢字」「支那語」等等。如果把新加坡，香港這些同樣採用簡化字的地區放進來，就會發現這些「支語警察」的觀點完全錯誤。私認爲，無論是簡化字，還是臺灣正體字，都是從漢字發展而來，經過人們長時間的實際運用形成的。就是不同地方的方言而已，實在是沒有必要如此貶低對方。</br>
</br>

- 如何用一句話絕滅一個人在自身趣味上的發見？我曾經問過 Plana，她反而問我「妳覺得妳在部落格上所研究的，所發見的，會給妳帶來什麼經濟收益呢？」這就是我想要的回答了。</br>
</br>

## 6月10日

Windows 11 26H1 系統的 `tcblaunch.exe` 會導致 `slbounce` 嘗試利用 EL2 等級時引發崩潰而重開機，如果改用 25H2 或更早以前的 `tcblaunch.exe` 就不會導致崩潰。好巧不巧，重灌 Fedora 的時候忘記存一份之前利用的 `tcblaunch.exe` 拷貝了，接下來幾個月我的筆電都不能使用 KVM 虛擬機來嘗試新的東西了...唉...... `:(` </br>
</br>

## 6月9日

[Tails OS](https://tails.net/) 是專門爲匿名上網使用者而開發的 Linux 發行版，基於 Debian 開發，是一種安裝在隨身碟的可攜式作業系統，所有對外連線強制走 Tor 網絡。強調上網不留任何痕跡，連瀏覽記錄都無法找到。這是因爲 Tails OS 是執行於 RAM 的作業系統，所有的資料都存儲在 RAM 中，下次重開機之後資料就會消失。還內建常用的工具集，也允許使用者通過不安全的瀏覽器存取網際網路，以及採用 Tor 協定的文件共享軟體。對於需要資訊安全的使用者和異見人士非常好用。使用場景可能是：你帶筆電去連公共 Wifi，或者去圖書館借公共電腦，開機跑Tails OS，大隱隱於市。與線人交換完情報，關機，高歌離席。</br>
</br>

## 6月8日

<img src="/assets/remoteproc-extensions.png">

- 高通 Snapdragon 的遠端處理器雖然執行的是專有軟體，沒有人可以檢視原始碼，但是 Linux 的 `remoteproc` 核心模組還是會提供接口用於 userland 程式進行管理。於是我實作了一個 [GNOME 擴充程式](https://github.com/Android-Piepaint/gnome-shell-extension-qcom-remoteproc) 用於管理驍龍平臺的遠端處理器，所有執行主線核心的驍龍裝置都可以使用。就像 PineBook 那樣，關閉不需要的遠端處理器，保護使用者隱私。</br>
</br>

- GNOME 50 的桌布設計非常不錯，終於在 Linux 上見到 Apple MacBook Pro 設計語言相似的桌布圖片了。</br>
</br>

- > 우리 함께 저 自由로운 곳으로 달려가,</br>
> 私有 소프와(software) "來日 봐"한 뒤 다시는 안 봐</br>
> 機器 原理 몰라도 相關없어, 그날만 記憶 해,</br>
> 아득한 記憶 속에, 當찼던 그날의 實踐 을</br>

當初爲什麼會寫自由軟體相關的內容？或許是因爲早就討厭自己的裝置被各種專有軟體「摧殘」，討厭被強迫閱讀堪比《聖經》長度的「最終使用者許可協定」；想要奪回屬於自己的隱私和數位主權，或者僅僅是希望「與衆不同」...我似乎早就忘記了當初改用 Linux 和自由軟體的理由了，但是我相信，只有自由軟體才可以守護自己的隱私，才能行使自己的「數位主權」。也希望大家終有一天可以勇敢對束縛各位的專有軟體講出「圍墻庭園,安寧!(圍牆花園，再見!)」</br>
</br>

## 6月7日

Another Wow moment in my life. 昨天晚上跑了 `dnf update` 把核心連同 `linux-firmware` 升到最新版之後，之前幾乎廢掉的喇叭竟然可以工作了！而且沒有破音的問題，這應該是我第一次碰到有四個喇叭的筆電。雖然低音部分不如之前的 MacBook 有力，但只要可以放音樂就可以了。GitHub 上還有 Yoga Slim 7x 的 [Dolby 音效配置檔](https://github.com/taprobane99/Lenovo-Yoga-Slim-7x-Dolby-Linux-Audio)可以用。唯一的問題是 Suspend 再喚醒會導致筆電重開機。</br>
</br>


## 6月6日

- 我爲什麼會喜歡 Linux 手機和 Linux 裝置？大概是因爲只有 Linux 裝置才可以做到不經過 Google，不經過 Apple，不經過 Microsoft，不採用封閉商店，不採用商業帳號系統也可以讓個人持有通用計算裝置。</br>
</br>

- 在過去的「大 Root 時代」，開發者和使用者把 Android 裝置玩出了花樣。而現在的 Android 使用者不再追求這些，他們只關心「Netflix 能不能播 HD 影片」 「銀行 App 可不可以開」...這不能責怪他們，因爲日常生活確實需要穩定。如今的 Android 已經成爲 Google 管理的「大都會」，城市裏有便利商店，有監視器保證安全，有市民公園，還有廣告看板之類。非常方便，但也令人窒息。妳擁有一切，但妳無法離開這座城市。Android 已經成爲商業軟體，再也不是「自由軟體」了......</br>
</br>

- 什麼是「自由」？是「我可以在 Google Play 商店下載無數 APP」的自由嗎？當然不是，那只是妳被允許的消費選擇。</br>
而是我可以分享，研究，修改，甚至再次分發，在不被「造物主」許可下，改變一個事情的命運，做自己裝置的「技術支援」...這才是自由。</br>
</br>

- Android 不是 GNU/Linux，牠是套用了 Linux 核心，被商業化的「怪物」。真正的自由精神，是 GNU 宣言的低語，是具有法律效力的 GPL 協議；也是在 Linux 核心原始碼中沉睡的「奇跡」。</br>
</br>

- 「[即使黑磚，Crashdump 也沒關係，刷機還是進行時](https://blog.cloudflare88.eu.org/posts/flash-continous-tense/)」，縱使 GNU/ Linux 手機的道路再曲折，縱使這條路需要分析 log，手動修改 `config`，檢查核心原始碼或者 Wiki，甚至要上百次的重刷映像檔...結果又如何？開發者從來不會期待便利，魔術師也不會期待幸福。自由本身就是一個親自實作的過程，而不是什麼都預載好，把飯送到嘴邊。</br>
</br>

## 6月5日

Ubuntu 的軟體還是過於陳舊，決定改用 Fedora 了。然而高通平臺的裝置通過 USB 隨身碟開機時，必須要把 `q6v5_pas` 模組加入到
blacklist 中，不然在系統啓動時會導致 ADSP 韌體重載，USB 控制器被重設而無法開機。</br>
</br>

## 6月4日

如果熱淚，可以洗去塵埃；如果熱血，可以換來自由...一定要讓明天的人們記得今天的怒吼，那是無數自由義士們關於捍衛使用者自由和數位主權的宣言。</br>
</br>

縱使未來的世界會圍繞着商業軟體和專有軟體所建造，也總會有「反流而行」的人們，在這片充斥着封閉的世界中，開闢出屬於自由和追求個人隱私的疆土。縱使「圍牆花園」再高，也總會有人去推倒圍牆。</br>
</br>



## 6月3日

- Linux 使用者如何求婚？很簡單，只需要通過 `make love`命令即可。</br>

```bash
make love

make[1]: *** No rule to make target 'love'.  Stop.
make: *** [Makefile:248: __sub-make] Error 2
```

...啊哈哈...看來我還沒有準備好求婚的原始碼呢！</br>
</br>

- Linux 的文檔系統和 UNIX 一樣，都是 `man` 命令。他是一個很小的工具程式，牠可以接受使用者的引數，從而方便妳找到對應的程式幫助文件。如果妳不知道程式的幫助文件怎麼辦？很簡單，鍵入 `man -k <key-words>` 就可以列出包括使用者提供的關鍵字的幫助檔案。</br>
</br>

## 6月2日

- 本部落格近一個月來更新的內容：1.RSS 訂閱現在是完整文章，妳不需要造訪我的網站就可以瀏覽所有文章。2.在網頁右下新增了包含中文在內的三種語言的選單，使用者可以在那裏選擇他們喜歡的語言來閱讀文章(所有文章的英文翻譯本將在6月20日全部完成並更新)。3. 爲了方便不能造訪部落格動態牆的使用者，我將「動態牆(網頁入口 `/dev/random`）」)的網頁單獨製作了 [RSS 訂閱連結](https://blog.cloudflare88.eu.org/ublog-rss.xml)。使用者僅需要將鏈結複製到最喜歡的 RSS Reader 或類似程式中就可以閱讀動態牆了(居然會有人看我的廢文)。4. 本部落格採用的 Astro 框架將跟隨上游更新，來避免不明問題的出現，成爲攻擊別人的跳板。</br>
</br>

- 幾年以前就有人提出了 Android 用 QEMU 跑 Docker 容器的構想。藉助 QEMU TCG 跑一個 headless Alpine 虛擬機，並在虛擬機中裝 Docker，這樣的方式即使是用一臺 SD870的裝置也會很卡。而這個 [Podroid](https://github.com/ExTV/Podroid) 就是用 App 實作了之前的構想，並主打使用 Podman。 另外如果裝置有支援 KVM 虛擬化，Podroid 就可以使用虛擬化來獲得更好的效能。</br>
</br>


## 6月1日

看到同樣寫 FOSS 議題的 Ivon [把自己的部落格推向國際化的嘗試](https://ivonblog.com/posts/machine-translated-blog-posts/)。我也突然意識到，如果僅僅停留在「漢字文化圈」內，那麼我的部落格是沒有未來的。這一點從我網站的統計數據就可以看到，造訪國家最多的竟然是中國(我的部落格並沒有像 Ivon 那樣做簡繁轉換，真是爲難大陸網友了)，第二才是新加坡。美國也才只有6%。其牠的非「漢字文化圈」的國家訪問量就更少了。我可以理解很多來自美國，日本的使用者造訪部落格時用翻譯程式的艱難。是時候也要開始嘗試把我的部落格推向國際化了。</br>
</br>

## 5月31日

Grok 跳出是否同意連結常見服務(例如 Google Drive，GitHub，Notion之類)的提示，我按下了「Dismiss」。我想這大抵就是未來吧，以 Web 爲主的人肯定是離不開 Gemini，Grok 這種 AI 助理的存在了。這些 AI 公司提供了一套完整的生態系包辦了妳的所有需求，甚至是妳的衣食住行和娛樂。因此他們取得妳的資料也是最多的，例如 Gemini 甚至不用妳可以告知，只需要從妳的 YouTube 活動和妳的 Google 檢索記錄就大概可以推測出妳的興趣及職業方向了吧。至於那些把 CLI 之類工具安裝到自己電腦上的人，我想 AI 獲取的個人資料就更多了。</br>
</br>

## 5月30日

- 呼...在經歷了3個小時的不懈努力之後，我終於解鎖了Xiaomi 14手機.在這裏要感謝 `Littlenine` 等開發人員的不懈努力，以及社群各位同好的支援，我才能在這個解鎖 bootloader 「Almost impossible」 的裝置上如願刷了 Axion AOSP 並取得了 Root 權限。因爲 Linux 沒有編寫好的工具，我只能根據工具原始碼自行打命令解鎖。不得不說，擺脫了肥大的 HyperOS，整個手機的回應速度都變快了許多。這部手機應該還可以再用一段時日，直到硬體故障我再考慮換 Linux 手機吧。</br>
</br>

- 我的 Kingston 1TB SSD 終於和我見面了。在加裝 SSD 之後，我的 Q6A 單板電腦的 I/O 效能有了明顯的改善，之後執行編譯核心之類需要頻繁存取 I/O 的工作也變得更快了。而且 Armbian 提供的 `armbian-config` 工具還可以方便我把 SD 卡上的系統連同存儲的資料都遷移到 SSD 上。唯一的問題是 `armbian-config` 會使用 MBR 主開機記錄作爲 SSD 的分割表，無法被 UEFI 韌體引導。不過通過 `gdisk` 將 MBR 改爲 GPT 分割表，重新安裝 GRUB 就可以解決這個問題了。</br>
</br>

## 5月29日

- 「[프라이버시(privacy)의 夢, 人權이 保障된 곳](https://blog.cloudflare88.eu.org/posts/ready-set-flash-korean/)」，只有堅持使用自由軟體，才能真正捍衛自己的數位人權。宣傳自由軟體，以及發現將自由軟體運用於日常生活的可能性也是本部落格建立的一個目標。</br>
</br>

- Ivon 講他[對於 AI 的態度是「AI 自助餐」的心態](https://ivonblog.com/posts/timeline-2026/)。我對於 AI 的看法和他基本相同。不希望什麼都是 AI，可是在遇到難題時，AI 往往也可以給我提供總體方向和解決方法。看到現在新聞到處都在宣講 AI，外行人都可以對 AI 講上幾句，但其實深度依賴 AI 總結之後就覺得自己什麼都懂了，認爲自己是「專家」了。大家都喜歡像賈伯斯那樣搞營銷，卻不知道背後的更偉大的人是 Wozniak。現在每次看到別人的 profile 上寫「Data scientist」我就要懷疑這人的真實水平。現在我有求於 AI，例如推進 SM8750 MTP 原型機的 Armbian 開發，分析 MacBook Neo Linux 的開機流程之類的事務。是把 AI 作爲 Application 工作和助理來用的，不應該和作業系統整合，就像筆電上的貼紙，電聯車上的裝飾，是隨時都可以脫離的程式，而不是依靠 AI 過活。或許這看上去是一種「嫉妒」心態，因爲沒有錢訂購服務無法使用進階功能而在這裏講幹話。妳們所講的東西在我這裏都跟不上！不管怎麼講，AI 一定會成爲新的流行文化，也終究會淹沒一切。被 Duckduck Go 的 AI Overview 養壞了胃口，你就再也離不開這種搜尋資料的方式了。「行爲改變技術」真是令人悲哀。</br>
</br>

- `pacman -Syu` 是下載並安裝更新套件，`pacman -Su` 是僅安裝事先下載好的套件；`pacman -Syuw` 是僅下載套件。</br>
</br>

<img src="/assets/yoga-vibe.png" >

<img src="https://marcgloor.github.io/data/powerbook.jpg">

- 我的 Lenovo Yoga 筆電從遠處看，真的很像 Apple 在2001年推出的 PowerBook G4(圖片來源:[Marcgloor 的部落格](https://marcgloor.github.io/powerbook.html))。可能是因爲我選了白色外觀的原因？巧的是兩者都是 RISC 晶片，都採用設備樹作爲 Linux 核心開機的配置檔案。</br>
</br>

## 5月28日

- 都說用左手的人比較聰明，因爲他們的大腦可以均衡開發。那爲什麼我是傻子呢？我平時都喜歡用左手打手槍啊！</br>
</br>

- [NT synchronization primitive driver](https://docs.kernel.org/userspace-api/ntsync.html) 可惡，我們的 Linux 終究還是被邪惡的 Windows 所攻陷了。但是 Windows NT 的多執行緒功能確實可以改善程式的效能，特別是在遊戲等吃系統延遲效能的場景中效果非常明顯。這依賴於 Linux 中的 `/dev/ntsync` node，可以有效減少 Wine 模擬 Windows `syscall()` 的時延。比起過去的 `wineserver` 和執行於 userspace 的 `fsync` `esync` 要好，根據 NTSync 作者的測試，遊戲 FPS 可以提高10倍以上。</br>
</br>

- 「[零售預備，熔絲熔燬！晶片報廢記得賠！](https://blog.cloudflare88.eu.org/posts/ready-set-flash/#verse)」話說現在手機廠家之所以在手機出廠前把晶片的 eFUSE 熔燬來打開安全啓動，一方面是爲了保障裝置在丟失後被別人破解的可能，但我想更多應該是爲了阻止使用者隨心所欲的客製化自己的手機吧！然後封鎖使用者解鎖 bootloader 的途徑，強制推行自家的專有軟體和間諜軟體。因爲同樣是零售機的 Shift SHIFT6mq 就沒有熔燬！而且 Shift 還有釋出自家手機 [ABL bootloader 的原始碼](https://codeberg.org/SHIFTPHONES/android_bootable_bootloader_edk2)，並且 Bootloader 可以通過 Linux 的 Linux Firmware Repository 定期獲得更新。這樣看來，買一臺 SHIFT 的手機，然後改裝 PostmarketOS，就是很好的 PinePhone alternative 啊...還順便可以客製化自己的 ABL，真的就是 FOSS 愛好者的完美手機！</br>
</br>


## 5月27日

我好像沒有可以代表我形象的大頭貼。儘管我部落格上的 avatar 是用 AI 跑的繪圖，要改用手繪嗎？儘管現在 AI 生圖的效果都不錯，但我還是喜歡自己手繪的更好。畢竟可以更加鮮明的體現我的人設...好吧，我對於自己的人設並沒有清晰的認知。畢竟我的人生從國中之後就一直是「渾渾噩噩」的，不願意和別人交流，和別人講話就會緊張，只願意坐在電腦前研究我的自由軟體議題，連社交活動也不願參加。要不是考慮到將來的職業發展，我甚至連大學都不願去唸。加上我有社會恐懼症不可能像賣課仔一樣大方的露臉出來，那就只能維持目前這樣。要是繪製新的大頭貼的話，最多像「蔚藍檔案」裡的學生一樣，在自己的頭像上面畫一個代表「自由軟體」或者是 Tianocore 和高通驍龍 logo 的光環吧。畢竟，沒有人會在意妳在熒幕背後是不是一條狗。倘若我放棄寫自由軟體相關的議題，我只需要隨便套用一個爆款文案就會有流量，就會有大批 brainrot 去按讚。誰會在意妳的 avatar...</br>
</br>

## 5月26日

有時候中午在外面閒逛，會驚奇的發現烈日當空，街道兩邊的路燈和標牌卻都沒有影子，起初一直認爲是什麼「天外奇跡」，或者是自己眼花。直到今天在 Reddit 上看到了有人發同樣現象的文章，才知道這就是著名的「拉海納正午(Lahaina noon)」，這是只有夏威夷才可以看到的現象。因爲這是美國唯一位於熱帶的地方！話說我第一次聽到「Lahaina」這個詞，腦海中想起的卻是高通 SD 888 晶片的代號。高通似乎很喜歡用美國的城市名字命名自己的晶片呀， 8850 是「Kaanapali」，845 是「Napali」，7280 是「Kodiak」，8450 是「Waipio」...</br>
</br>

## 5月25日

Ivon 在他自己的[部落格動態牆](https://ivonblog.com/posts/timeline-2026/)提到，爲了避免自己的網站淪爲社群媒體，他開始試驗性的拔掉網頁底下的留言板，僅使用電郵與同好聯絡。突然想到我的部落格從架設第一天起就沒有留言板，甚至連大頭貼下面的聯絡按鈕都沒有改動。我是不是很早就開始了「去社群媒體化」的實驗呢...?不僅如此，YouTube 上的留言我也很少去翻看。只有在網站上架設了 Google Analytics 來檢視網站的訪問情況。</br>
</br>


## 5月24日

- Toby Fox 在他的大學時期就開始思考新的遊戲作品內容，最後寫出了無數電玩愛好者公認的「神作」Undertale（地域傳說）。我是不是也要學習他，開發出一個以 Undertale 爲靈感的開源冒險遊戲？不過遊戲角色和劇情我還沒有想好...遊戲名稱暫定爲「FOSSTALE」，大概講的是一位開發者從污濁不堪的 Windows 世界逃離，卻不小心踏入 Arm Linux 世界，並和這片自由土地上的人們開始的一系列冒險和羈絆，最終這位開發者接受了自由軟體的理念，成爲一名 FOSS enthusiast 的故事。不過，要是真的做出遊戲來，會有人去遊玩嗎？</br>
至於遊戲進程，和 Undertale 一樣，分爲和平線路，絕滅線路，和一般線路。只是這裏的「絕滅」指的是玩家講對應的人物角色「解除安裝」（畢竟 UNIX 中一切皆檔案），使得這個人從遊戲世界中永遠消失...</br>
至於像 Sans 那樣檢定玩家行爲的角色我還沒有決定要給她什麼名字...或許「`littlehana`」比較不錯？</br>
</br>

- > Remember what I told, no matter where I go. I never leave your shadow, you'll never be alone.</br>
> Even whether season changes, even where we old. Remember what I told, you'll find the way back home. </br>

顯然這首歌並不是給 Android 和 iOS 這二個系統所寫的，因爲嘗試在 Android 上執行 `cd /home` 命令會得到 `/home: inaccessible or not found` 的錯誤，而 iOS 的 `/home` 是指向 `/var/mobile` 目錄的檔案連結，不是真正的 `/home` 目錄。所以，Android 和 iOS 使用者永遠無法找到自己的「家」了~ `xD`</br>
</br>

- 或許我應該像 FlashTeens 那樣，把自己的 Minecraft 地圖架設成伺服器之後讓其他鐵路迷進來一起建造地鐵和高速鐵路，還能夠加快地圖的整體建設，順便減輕自己的工作量... 另外，目前「拿維鐵路」全線的路線圖以及開設的車站也已經定好了，歡迎大家爲車站設計提供建議！</br>
## 5月23日

我之前一直都搞錯了我的 Lenovo Yoga Slim 7x 筆電的內建 PCIE 網路卡型號，因爲核心 `lspci` 命令展示的裝置名是 Fastconnect 7800，導致我很長一段時間裏認爲這是高通自家網路卡。到 Google 爬到一張不知名的[圖紙](https://blog.cloudflare88.eu.org/_astro/yoga-datasheet.CCssOcjz_v66nT.webp)看了才發現用的是 Quectel NCM825A 網路卡，無論是樣張還是我自己拆解筆電後看到的裝置都完全一致。原來我很早就接觸了 Quectel 家的產品呀...難怪驅動程式不穩定。之後我就把所有寫驍龍筆電的文章中提到網路卡的部分全部修改了。</br>
那，之前寫的 8750 MTP 原型機的文章是否也有錯誤呢？或許有吧...目前沒有圖紙也很難確定。不過大家不用擔心就是了，如果發現了錯誤，我會立即修正的。(雖然訪問部落格的人都很少就是了)</br>

## 5月22日

- 很多人爲了存取AI廠商的更多進階功能，常常會自願掏錢，還要把自己結賬的賬單po到社交媒體，覺得自己剛完成一件很厲害的事情一樣。還有人建議我訂 Claude, Super Grok 這些計劃爲我 8750 MTP 原型機移植 Armbian 的專案助力。</br>
但是我怎麼可能會爲這些專有軟體甚至是間諜軟體付錢呢！花錢解鎖進階玩法，然後心甘情願的把自己的對話記錄交給AI公司處理，還要在自己的電腦上安裝諸如「Gemini CLI」「Cloude CLI」之類的工具，在幫助自己繼續移植工作的同時順便交出自己的一切？雖然 AI 確實幫助了我不少，但是不要忘記這些AI Assistant 都是商業閉源軟體，絕不應該支援這些閉源軟體掠奪使用者的資料。更不應該把他們安裝在自己的裝置上。至於離線版 LLM 則相對好一些。</br>
</br>

<img src="/assets/pakala-chan.png" >

- 妳可千萬不要變得像我[一樣](https://blog.cloudflare88.eu.org/assets/pakala-chan.png)，520情人節跟 Pakala 一起過啊(圖片由 Gemini 製作)... *P.S. 高通可不會讓你輕鬆的買到他們四萬美金的原型機喔。*

## 5月21日

- 對於 Reddit 上關於 degoogle 的討論，有人指出可以使用中國產的 Android 手機，因爲中國的 Android 手機沒有 GMS，即使被一些「忠於政府」的中國企業洩露個人資料也不必擔心，只要不是洩露給美國就好。這種想法，和那些逃出中國的反賊所想的觀點「不謀而合」，都認爲萬一發生資料洩露，只要資料不要洩露給本國政府或者企業，就不會有什麼大礙。只是那些「degoogle 同好會」主張用 Huawei，小米之類的中國產手機，而後者則是主張用 iPhone，Pixel 之類手機。因爲美國是比較民主的一方，資料交給他們沒有關係。</br>
在我看來無論是主張用中國產 Android 手機的「degoogle 同好會」，還是反賊的觀點都不能接受。專有軟體就是專有軟體，無論哪個國家的都一樣。就是會蒐集使用者的資料和隱私啊，那些「同好會」的人不過是從一捆專有軟體的集合跑到了另一個專有軟體的集合而已。想要做到徹底的 degoogle，就必須在日常使用的軟體中多使用自由軟體，不會依賴於某一方企業給出的方案。像是 Proton 雖然主張「維護使用者隱私」，但我覺得也不能完全相信。</br>
</br>
- 昨天晚上檢視了我部落格從建立之日起所有 GitHub 上的 commits，不知不覺我的部落格就架設一年多了啊(2025年5月3日~2026年5月3日)...雖然我寫的文章也不多，只有56篇。至於訪問人次和閱讀量還暫不知情，不過能夠向同樣熱愛自由軟體的同好們展示屬於我自己的獨到見解和自由軟體於日常生活的實際運用，順便結識不少喜歡自由軟體或者原型機的同好，也非常開心了。或許我應該舉行一個同好會來慶祝一下我的部落格建立1周年？</br>
</br>

- 自從前面幾星期升級了部落格的 Astro 框架之後，發現很多使用的功能都不能正常運作了。爲了避免部落格成爲被用於利用未知零日漏洞進行攻擊的「跳板」，我只好升級部落格的 Astro 框架版本，但是新的 Astro 6.3 框架不再爲內容物件產生 `slug` 屬性，改爲僅提供 `id` 屬性，使得部落格的文章無法正常檢視。我不得不重寫所有產生文章 URL 連結的程式碼，結果導致文章底部的導航欄和標籤頁無法訪問。之後又在 Gemini 的幫助下把這兩個廢了近3個月的功能修補好了，也一並修復了部落格的 RSS feed。話說現在還有人在使用 RSS 閱讀我部落格的文章嗎？

## 5月20日

一直在思考如何改善 Armbian Linux 在我的 SM8750 MTP 原型機上的開機流程。不想每次都要從 BDS Menu 進入 UEFI Shell 打指令手動開機(之前使用 `bcfg` 指令手動建立引導選項的方法在原型機上不生效，可以建立引導選項，但是建立的開機次序會在重開機後消失)，今天通過爬文找到一個[高通原型機愛好者/開發者的解法](https://kancy.life/2025/08/16/ABL2ESP/)。了解到了高通開發的 `abl2esp` [專案](https://github.com/qualcomm/abl2esp)，建立一個最基本的 ABL bootloader，可以在開機後檢索並執行位於內建 UFS 快閃記憶體的 EFI 應用程式。能夠執行 GRUB，`systemd-boot` 之類的系統開機載入器，甚至也可以通過 GRUB chainload 裝置原本的 ABL，保留使用 Android 的功能。或者直接替換成高通的 `fastboot.efi` [EFI 應用](https://github.com/qualcomm/fastboot.efi)，實作了簡單的 Fastboot 功能（`boot` `continue` `reboot`之類）。每次開機的時候通過 Fastboot 把 kernel 或者 EFI 應用傳進去，倒是有點像我之前在 SDM845 MTP 原型機的做法了。不過好像無法使用鍵盤輸入？至少可以改善開機流程了。

## 5月19日

Android 和 Linux 永遠無法分離。即使 Android 對於 Linux 核心的修改被上游拒絕接受，使得 Google 不得不維護自己的 downstream kernel 分支...但是 Android 應該總會有辦法共享常見的 GNU/Linux 的函式庫和程式資源。一開始是 `busybox` ,現在靠 Termux 和 LXC，未來會靠 pKVM/KVM...

## 5月18日

昨天看了我的 YouTube 頻道，發現我的訂閱者又增加了10位，現在有了30位訂閱者了。其中最近發佈的 8750 MTP 原型機跑主線核心和 Armbian 的影片留言還挺多的。不過大家似乎不知道高通所設計的原型機呢，明明影片標題就寫着「ported to Qualcomm SM8750 MTP」，留言還有人問這是什麼裝置，看來原型機還是不如市面上常見的零售機常見（一本正經的講廢話）。</br>


難怪我認識的一位高通原型機開發者在她自己的 Telegram 頻道中，會因某些使用者問道「Global or China」之類的話而生氣，之後講「If you don't know what it is, you don't need to know」這種話。雖然可以理解這種現象（原型機很難見到，也不能通過正常手段買到），但是還是好好笑呀! `xD`
