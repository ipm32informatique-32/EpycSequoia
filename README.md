# EpycSequoia
HAckintoshEPYC AMD SEQUOIA 

# Documentation Technique Complète — EFI OpenCore 1.0.8
## Plateforme : Supermicro H11SSL-i / AMD EPYC Rome 32C/64T (Zen 2) / MSI Radeon RX Vega 56 Air Boost 8 Go / Samsung 960 Pro NVMe
**Systèmes cibles :** macOS Sequoia 15.x — Préparé pour les mises à jour macOS Tahoe / GoldenGates (Darwin 24.x / 25.x)

---

## 1. Cahier des charges matériel & architecture

| Composant | Référence / Spécification | Prise en charge macOS |
| :--- | :--- | :--- |
| **Processeur** | AMD EPYC Rome (Zen 2 / Famille 17h) — 32 cœurs physiques / 64 threads SMT | Patches noyau `AMD-Vanilla` (`0x20` = 32 cœurs) + `ProvideCurrentCpuInfo = True` + SMT actif (64 threads XNU) |
| **Carte mère** | Supermicro H11SSL-i (Socket SP3, Chipset AMD SoC, BMC ASPEED AST2500) | Quirks mémoire MAT (`SetupVirtualMap = False`, `RebuildAppleMemoryMap = True`, `DevirtualiseMmio = False`) |
| **Carte graphique** | MSI Radeon RX Vega 56 Air Boost 8 Go HBM2 (Blower PCB Référence, `0x687F`) | 100 % natif + `WhateverGreen.kext` (auto-détection AGDP native) + `SMCRadeonSensors.kext` (v2.4.0) |
| **Stockage NVMe** | Samsung 960 Pro NVMe | Natif APFS / NVMe (`SetApfsTrimTimeout = 0`) |
| **Réseau Ethernet** | Dual GbE Intel (H11SSL-i) | `IntelMausi.kext` (1.0.8) *(alternative I210-AT si nécessaire : `AppleIGB.kext`)* |
| **USB** | Contrôleurs AMD XHCI | `XHCI-unsupported.kext` *(alternative : `XLNCUSBFix.kext`)* |
| **Bootloader** | OpenCore **1.0.8** (x64) | Validé `ocvalidate` sans erreur |
| **SMBIOS** | `iMac19,1` (sans puce T2) | Configuration validée affichant le Bureau Sequoia sur la Vega 56 |

---

## 2. Arborescence complète du dossier `EFI/` construit

```text
EFI/
├── BOOT/
│   └── BOOTx64.efi                  # Chargeur UEFI OpenCore 1.0.8
└── OC/
    ├── OpenCore.efi                 # Binaire principal OpenCore 1.0.8
    ├── config.plist                 # Configuration XML validée OC 1.0.8
    ├── ACPI/
    │   ├── SSDT-EC.aml              # Embedded Controller factice (7 195 octets)
    │   └── SSDT-CPUR.aml            # Déclaration topologie CPU AMD SP3/Zen 2 (1 952 octets)
    ├── Drivers/
    │   ├── OpenRuntime.efi          # Pilote Runtime obligatoire (NVRAM, mémoire, quirks)
    │   ├── ResetNvramEntry.efi      # Entrée Reset NVRAM dans le sélecteur OpenCore
    │   └── OpenHfsPlus.efi          # Lecture des volumes HFS+ (installeur / recovery)
    ├── Kexts/
    │   ├── Lilu.kext/               # v1.7.2 — Moteur de patch (1er chargé)
    │   ├── VirtualSMC.kext/         # v1.3.8 — Émulation SMC Apple (2e chargé)
    │   ├── SMCRadeonSensors.kext/   # v2.4.0 — Sondes température & puissance Vega 56 (3e chargé)
    │   ├── WhateverGreen.kext/      # v1.7.1 — Correctifs GPU AMD Vega 10 (4e chargé)
    │   ├── AppleALC.kext/           # v1.9.8 — Audio natif / HDMI Audio (5e chargé)
    │   ├── IntelMausi.kext/         # v1.0.8 — Contrôleur réseau Intel (6e chargé)
    │   └── XHCI-unsupported.kext/   # Injecteur USB XHCI AMD (7e chargé)
    ├── Resources/
    │   ├── Audio/
    │   ├── Font/
    │   ├── Image/
    │   └── Label/
    └── Tools/
        └── OpenShell.efi            # Shell UEFI de diagnostic
```

Les sources ASL correspondantes sont conservées dans le dossier `ACPI_Sources/` :
- `ACPI_Sources/SSDT-EC.dsl` : déclare `Device (EC)` (`_HID = "ACID0001"`) uniquement lorsque `_OSI ("Darwin")` est vrai.
- `ACPI_Sources/SSDT-CPUR.dsl` : déclare `Device (CPUR)` (`_HID = "ACPI0007"`) sous `\_SB` uniquement pour macOS afin de stabiliser l'énumération CPU sur plateformes AMD sans ACPI Apple natif.

---

## 3. Détail technique de la construction de `config.plist`

### 3.1 `ACPI`
- **`Add`** : `SSDT-EC.aml` activé (`Enabled = True`) ; `SSDT-CPUR.aml` désactivé temporairement (`Enabled = False`) pour diagnostic `EXITBS:START`.
- **`Patch`** : volontairement vide (aucun renommage ACPI à la volée).
- **`Quirks`** : `ResetLogoStatus = True`, tous les autres quirks à `False`.

### 3.2 `Booter -> Quirks` (Spécifique Supermicro H11SSL-i / BMC ASPEED)
Ces paramètres contournent les collisions mémoire du contrôleur BMC ASPEED (`0xCFC000`) et la carte mémoire serveur UEFI :
- `AvoidRuntimeDefrag = True`
- `DevirtualiseMmio = False` *(préserve les plages MMIO du BMC ASPEED AST2500 ; `boot.efi` dispose déjà de ~244 Mo de `KMR` avec `Above 4G Decoding = Enabled`)*
- `EnableSafeModeSlide = True`
- `EnableWriteUnprotector = False`
- `ProtectUefiServices = False`
- `ProvideCustomSlide = True`
- `RebuildAppleMemoryMap = True`
- `ResizeAppleGpuBars = -1`
- `SetupVirtualMap = False` *(impératif sur Supermicro H11)*
- `SyncRuntimePermissions = True`

### 3.3 `DeviceProperties -> Add`
- **Laissé vide (`{}`) pour stabilité native Vega 10** : toutes les tables génériques `PyVega` (`PP_PhmSoftPowerPlayTable` / `VegaTab_56.kext`) ont été purgées car incompatibles avec le SMU du VBIOS de la **MSI RX Vega 56 Air Boost** (provoquant écran gris brouillé et extinction des voyants GPU). Pour créer ultérieurement une courbe ventilateur 100 % issue de la ROM réelle `ATY,bin_image` de la carte, utiliser uniquement [Activer_Courbe_Ventilation_Vega56.command](file:///Volumes/HYPERSPIN/epyc/efi_build/Activer_Courbe_Ventilation_Vega56.command) depuis une session macOS stable.

### 3.4 `Kernel`
- **`Add`** : ordre strict respecté :
  1. `Lilu.kext`
  2. `VirtualSMC.kext`
  3. `SMCRadeonSensors.kext` *(v2.4.0 compilé SDK Sequoia 15.5 — successeur unifié de `RadeonSensor.kext` + `SMCRadeonGPU.kext`)*
  4. `WhateverGreen.kext`
  5. `AppleALC.kext`
  6. `IntelMausi.kext`
  7. `XHCI-unsupported.kext`
- **`Block`** : vide (`[]` — le SMBIOS `iMac19,1` ne charge pas `AppleIntelMCEReporter`).
- **`Emulate`** : `DummyPowerManagement = True` (désactive la gestion d'alimentation Intel XCPM incompatible avec AMD).
- **`Quirks`** :
  - `DisableLinkeditJettison = True`
  - `DisableRtcChecksum = True` *(neutralise les erreurs de checksum RTC sur Supermicro H11SSL-i)*
  - `PanicNoKextDump = True`
  - `PowerTimeoutKernelPanic = True`
  - `ProvideCurrentCpuInfo = True`
  - `SetApfsTrimTimeout = 0` *(évite les gels APFS TRIM sur Samsung 960 Pro NVMe lors de la création de session)*
- **`Patch`** : suite complète **`AMD-Vanilla`** officielle vérifiée binaire par binaire contre le noyau `x86_64` de **macOS Sequoia 15.x** (jusqu'à Darwin **25.99.99**) :
  - **4 variantes** `algrey | Force cpuid_cores_per_package` configurées pour **32 cœurs physiques (`0x20`)** :
    - `10.13-10.14` (`17.0.0`–`18.99.99`, 6 octets) : `B8 20 00 00 00 00`
    - `10.15-11.x` (`19.0.0`–`20.99.99`, 6 octets) : `BA 20 00 00 00 00`
    - `12.0-13.2` (`21.0.0`–`22.3.99`, 6 octets) : `BA 20 00 00 00 90`
    - **`13.3+` (`22.4.0`–`25.99.99`, 5 octets — Ventura 13.3+, Sonoma, Sequoia)** : `Find = wegaAAA=` (`C1 E8 1A 00 00`), `Mask = //3/AAA=` (`FF FD FF 00 00`), `Replace = uiAAAAA=` (`BA 20 00 00 00`), `ReplaceMask = //////8=` (`FF FF FF FF FF`).
  - **2 variantes** `algrey | _cpuid_set_generic_info | Disable check to allow leaf7` (`Base = _cpuid_set_info`) :
    - `10.13-14.x` (`17.0.0`–`23.99.99`) : `ADoPgg==` → `AAAPgg==`
    - **`15.0+` (`24.0.0`–`25.99.99`, Sequoia)** : `AAUPgg==` (`00 05 0F 82`) → `AAAPgg==` (`00 00 0F 82`).
  - Suppression des appels `rdmsr` / `wrmsr(0x8B)` incompatibles AMD (`_commpage_populate`, `_cpuid_set_generic_info`, `_i386_init`).
  - Contournement du panic `GenuineIntel` (`Goldfish64, algrey`) et forçage `CPUFAMILY_INTEL_PENRYN`.
  - Désactivation des tags PCIe 10 bits (`CaseySJ | probeBusGated`).
  - Suppression des panics d'horloge non monotone (`Visual | thread_quantum_expire / thread_invoke / thread_dispatch`).
  - Correctifs PAT (`_mtrr_update_action`) incluant la variante **15.0+ (Sequoia / Tahoe)** (`Algrey / Zormeister`, `MinKernel = 24.0.0`, `MaxKernel = 25.99.99`).

### 3.5 `Misc -> Security & Boot`
- `ScanPolicy = 0` (affiche tous les volumes bootables : USB, NVMe, APFS, HFS+).
- `SecureBootModel = Disabled` (requis pour l'installation de Sequoia, les mises à jour Tahoe/GoldenGates et d'éventuels root patches OCLP).
- `Vault = Optional`
- `PickerMode = Builtin`, `ShowPicker = True`, `Timeout = 5`.
- `Debug -> Target = 67` (logs détaillés à l'écran et en fichier texte sur la partition EFI en cas de besoin).

### 3.6 `NVRAM` (`7C436110-AB2A-4BBB-A880-FE41995C9F82`)
- **`boot-args`** : `-v keepsyms=1 debug=0x100 alcid=1 -no_compat_check`
  - **Pourquoi aucun argument `agdpmod=...` ne doit être forcé** : sur `iMac19,1` avec la Vega 56, tout override manuel (`agdpmod=pikera` ou `agdpmod=ignore`) désactive le patch combiné par défaut (`vit9696` + `pikera`) que `WhateverGreen` applique automatiquement en mode `detect` et coupe la sortie vidéo (« Pas de signal ») à l'arrivée sur le login. Sans `agdpmod=...`, `WhateverGreen` bascule l'affichage sur le Bureau.
- **`csr-active-config`** : `00000000` (Base64 : `<data>AAAAAA==</data>`, SIP natif intact — Vega 56 ne nécessite aucun patch OCLP).
- **`prev-lang:kbd`** : `<data>ZnItRlI6MjUy</data>` (`fr-FR:252` = hex `66722d46523a323532`, également ajouté à `NVRAM -> Delete`).

### 3.7 `PlatformInfo`
Restauré à l'identique sur la base validée **`iMac19,1`** :
- `SystemProductName` : `iMac19,1`
- `SystemSerialNumber` : `C02D9VZWJV3Q`
- `MLB` : `C020356094NLNV9CB`
- `SystemUUID` : `A6890858-63BD-4E3B-8401-E9618626AFE8`
- `UpdateSMBIOSMode` : `Create`

### 3.8 `UEFI`
- `ConnectDrivers = True`
- `Drivers` : `OpenRuntime.efi`, `ResetNvramEntry.efi`, `OpenHfsPlus.efi` (avec `HideVerbose = False` requis par OpenCore 1.0.8).
- `Quirks` : `EnableVectorAcceleration = True`, `ReleaseUsbOwnership = True`, `RequestBootVarRouting = True`, `ResizeGpuBars = -1`.
- `Unload` : tableau vide (clé requise par le schéma OpenCore 1.0.8).

---

## 4. Validation `ocvalidate.exe` (OpenCore 1.0.8)

Lors de la validation initiale avec `Utilities\ocvalidate\ocvalidate.exe`, 9 points spécifiques au schéma **OpenCore 1.0.8** ont été détectés et corrigés :
1. Suppression de `Booter -> Quirks -> ResizeUsePciRbIo` (déplacé uniquement dans `UEFI -> Quirks` en 1.0.8).
2. Ajout de la clé `HideVerbose = False` sur les 3 entrées de `UEFI -> Drivers`.
3. Ajout de la clé `UEFI -> Unload` (tableau vide).
4. Correction du masque binaire `Mask` (`/////////////wAAAAD//w==`) sur les 2 patches PAT 15.0+ (`Kernel -> Patch[21..22]`) pour couvrir les octets `0F 30` en fin de séquence `Find`.
5. Suppression des caractères accentués dans `UEFI -> Drivers -> Comment` (ASCII strict exigé par OpenCore).

**Résultat final de la validation :**
```text
NOTE: This version of ocvalidate is only compatible with OpenCore version 1.0.8!
Completed validating EFI\OC\config.plist in 1 ms. No issues found.
```

---

## 5. Checklist BIOS Supermicro H11SSL-i (Aptio Setup Utility)

### 5.1 PCIe / Subsystem (`Advanced -> PCIe/PCI/PnP Configuration`)
- **Above 4G Decoding** : `Enabled`
- **SR-IOV Support** : `Disabled`
- **Re-Size BAR Support** : `Disabled`
- **VGA Priority** : `Offboard` *(force l'affichage sur l'AMD Radeon RX Vega 56 plutôt que l'ASPEED AST2500)*
- **NVMe Firmware Source** : `Vendor Defined Firmware`
- **PCIe Link Speed (Slot GPU)** : `Gen3`

### 5.2 CPU / Northbridge — Activation des **64 threads SMT** (`Advanced -> CPU Configuration` & `AMD CBS`)
- **SVM Mode** : `Enabled`
- **SMT Mode / SMT Control** : **`Enabled`** *(ou `Auto` dans `Advanced -> CPU Configuration` et `Advanced -> AMD CBS -> CPU Common Options -> Performance -> SMT Control` — active les **64 threads logiques** dans `CPUID(1).EBX[23:16]`, reconnus nativement par XNU grâce à `ProvideCurrentCpuInfo = True` et au patch `0x20` = 32 cœurs physiques ; vérifier sous macOS avec `sysctl hw.physicalcpu hw.logicalcpu` → `32` / `64`)*
- **Downcore Control / CCD Control** : `Auto` *(tous les cœurs actifs)*
- **IOMMU** : `Disabled` *(impératif pour éviter les blocages DMA / `IOPCIFamily`)*
- **PCIe Tenacity** : `Disabled`
- **ASPM (PCIe Active State Power Management)** : `Disabled`
- **Global C-state Control** : `Auto` *(passer à `Disabled` uniquement en cas de panic au repos)*
- **Local APIC Mode** : `Auto` (ou `Compatibility` / `xAPIC` — les 64 threads mono-socket tiennent sous la limite APIC 255 de XNU)

### 5.3 Boot / CSM (`Boot` & `Security`)
- **Boot Mode Select** : `UEFI`
- **CSM Support** : `Disabled`
- **Fast Boot** : `Disabled`
- **Secure Boot** : `Disabled`

### 5.4 BMC / IPMI (`Advanced -> Serial Port Console Redirection`)
- **COM1 / COM2 / SOL Console Redirection** : `Disabled` *(empêche le BMC d'intercepter l'I/O vidéo GOP)*
- **Legacy Console Redirection** : `Disabled`
- **Serial Port for Out-Of-Band Management / Windows EMS** : `Disabled`

---

## 6. Procédure de déploiement et mise à jour Sequoia → Tahoe / GoldenGates

1. **Préparation de la clé USB** :
   - Formater une clé USB en **GPT (GUID Partition Table)** avec une partition **FAT32** (ou copier sur la partition ESP du Samsung 960 Pro après installation).
   - Copier intégralement le dossier `EFI/` à la racine de cette partition (`X:\EFI\BOOT\BOOTx64.efi`, `X:\EFI\OC\...`).
2. **Premier démarrage** :
   - Appliquer la checklist BIOS (Section 5), enregistrer et redémarrer.
   - Sélectionner la clé USB en mode **UEFI** dans le menu de boot (`F11` sur Supermicro).
   - Dans le sélecteur OpenCore, effectuer un **Reset NVRAM** si un ancien bootloader était présent, puis lancer l'installeur macOS Sequoia.
3. **Post-installation & mises à jour Tahoe / GoldenGates** :
   - Une fois macOS installé et stable sur le Samsung 960 Pro, copier le dossier `EFI/` dans la partition **ESP** du NVMe.
   - Avant toute mise à jour majeure vers **macOS Tahoe / GoldenGates**, vérifier la disponibilité des dernières versions de `Lilu.kext`, `VirtualSMC.kext`, `WhateverGreen.kext`, `AppleALC.kext` et des patches `AMD-Vanilla` (la plage `MaxKernel = 25.99.99` est déjà préconfigurée dans `config.plist`).
   - Une fois la stabilité confirmée en production, vous pourrez retirer `-v debug=0x100` des `boot-args` et passer `Misc -> Debug -> Target` à `0`.

---

## 7. Cause racine & Résolution du blocage `#[EB|LOG:EXITBS:START]` (16 tentatives initiales)

### Cause racine identifiée par désassemblage du noyau XNU Sequoia (`x86_64`)
1. **Corruption d'instruction x86_64 dans `_cpuid_set_info` (`Force cpuid_cores_per_package`)** :
   - Le `config.plist` initial ne contenait que **3** patches `Force cpuid_cores_per_package` au lieu des **4** officiels `AMD-OSX/AMD_Vanilla` : le patch **6 octets** de macOS `12.0-13.2` (`BA 20 00 00 00 90`) avait `MaxKernel = 25.99.99` au lieu de `22.3.99`.
   - Or, depuis macOS 13.3+ et sur **Sequoia 15.x** (`0xffffff800044c905`), la séquence `shrl $0x1a, %edx ; incl %edx` (`C1 EA 1A FF C2`) ne fait plus que **5 octets**, suivie immédiatement de `89 15 B8 48 A2 00` (`movl %edx, cpuid_cores_per_package(%rip)`).
   - Le 6e octet `0x90` (`NOP`) écrasait l'opcode `0x89` du `movl`, laissant `cpuid_cores_per_package = 0` et provoquant une exception fatale (`#DE` division par zéro) dès la première microseconde d'exécution de `_i386_init` juste après `#[EB|LOG:EXITBS:START]` (avant toute initialisation de console vidéo).
   - **Correction** : plafonnement du patch 6 octets à `MaxKernel = 22.3.99` et ajout du 4e patch officiel **5 octets** (`13.3+`, `MinKernel = 22.4.0`, `Replace = uiAAAAA=` / `BA 20 00 00 00`).
2. **Patch Sequoia `15.0+` manquant pour `Disable check to allow leaf7`** :
   - Ajout du patch officiel `15.0+` (`MinKernel = 24.0.0`, `Base = _cpuid_set_info`, `Find = AAUPgg==`, `Replace = AAAPgg==`) et plafonnement de l'ancien (`ADoPgg==`) à `MaxKernel = 23.99.99`.
3. **Configuration mémoire MAT Supermicro H11SSL-i (`Booter -> Quirks`)** :
   - `RebuildAppleMemoryMap = True`, `SyncRuntimePermissions = True`, `EnableWriteUnprotector = False`, `SetupVirtualMap = False`, `ProvideCustomSlide = True`, `EnableSafeModeSlide = True`, **`DevirtualiseMmio = False`**, `ResizeAppleGpuBars = -1`.
4. **Configuration graphique, Sondes & Courbe de ventilation : AMD Radeon RX Vega 56 8 Go HBM2 (`0x687F`)** :
   - **Support 100 % natif sous Sequoia** : la Vega 56 (`0x687F1002`, architecture Vega 10 identique à l'`iMacPro1,1`) est prise en charge nativement par `AMD10000Controller.kext`, `AMDRadeonX5000.kext` et `AMDRadeonX5000MTLDriver.bundle`.
   - **Monitoring thermique & électrique (`SMCRadeonSensors.kext` v2.4.0)** : remplace l'ancien duo déprécié `RadeonSensor.kext` + `SMCRadeonGPU.kext` et exporte directement la température GPU et la consommation en Watts dans `VirtualSMC` (lisible dans *Stats*, *iStat Menus*, *Macs Fan Control*, *Sensei*).
   - **Correction de l'écran « Pas de signal » et du plantage SMU Vega 56** :
     - **Restauration stricte de la base validée (`iMac19,1` + `boot-args` sans `agdpmod=...` + `DeviceProperties` vide)** : tout argument `agdpmod=pikera` ou `agdpmod=ignore` désactive l'auto-détection par défaut (`0x8006` = `vit9696` + `pikera`) de `WhateverGreen` et coupe le signal vidéo au login.
     - **Purge totale des tables génériques `PyVega`** : `DeviceProperties -> Add` est intégralement vide (`{}`) et `VegaTab_56.kext` supprimé de `EFI/OC/Kexts/` et `Kernel -> Add`.
     - **Courbe de ventilation à partir du vrai VBIOS de la carte** : une fois sur le Bureau macOS, exécuter [Activer_Courbe_Ventilation_Vega56.command](file:///Volumes/HYPERSPIN/epyc/efi_build/Activer_Courbe_Ventilation_Vega56.command) pour extraire le VBIOS réel (`ATY,bin_image`) de la MSI Air Boost et appliquer **50 % de base permanente** (`ucEnableZeroRPM = 0`, cible `38 °C`).
   - **Allocation BAR 64 bits (> 4 Go)** : avec **`Above 4G Decoding = Enabled`** et **`Re-Size BAR Support = Disabled`** dans le BIOS Supermicro, `npci=0x2000` a été retiré des `boot-args` afin qu'`IOPCIFamily` mappe nativement le BAR 64 bits HBM2 de la Vega 56 et active les interruptions MSI. *(Uniquement en cas de blocage sur `[ PCI configuration begin ]`, rajouter `npci=0x2000` ou désactiver `Above 4G Decoding`)*.
   - **Désactivation matérielle du VGA ASPEED sur Supermicro H11SSL-i** :
     1. Cavalier physique **`JPG1`** sur **`Pins 2-3` (Disabled)** *(coupe le VGA 2D ASPEED tout en gardant l'IPMI actif)*.
     2. BIOS `Advanced -> PCIe/PCI/PnP Configuration -> VGA Priority` = **`Offboard`**.
     3. Écran branché en **HDMI ou DisplayPort sur la Radeon RX Vega 56** (avec ses deux connecteurs d'alimentation PCIe 8 broches distincts bien branchés).
