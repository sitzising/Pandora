# VersatileTools

<p align="center">
  **Advanced Apple Device Research & Management Toolkit**
  <br/>
  進階 Apple 裝置研究與管理工具箱<br>
 📄 Ramdisk is for security testing purposes only and must be used with permission<br>
  Ramdisk 僅供安全測試之用，使用前必須獲得許可
<br>
  🎉Thanks to unlocktools for providing ramdisk 
 <br>
🎉感謝 unlocktools 提供 ramdisk
<br>
 Ramdisk device range ( A7-A13 )
 <br>
 Ramdisk裝置範圍 ( A7-A13 )
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-In%20Development-0078D4?style=for-the-badge&logo=windows" alt="Windows"/>
  <img src="https://img.shields.io/badge/Linux-In%20Development-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux"/>
  <img src="https://img.shields.io/badge/macOS-Planned-000000?style=for-the-badge&logo=apple" alt="macOS"/>
</p>

<p align="center">
  Developed by <strong>TuringStudio</strong>
</p>

<p align="center">
  <a href="#繁體中文">繁體中文</a> ·
  <a href="#english">English</a>
</p>

---

# 繁體中文

## 專案介紹

**VersatileTools** 是一款面向 Apple 裝置開發者、技術人員、安全研究人員及進階使用者的綜合工具箱。

專案整合韌體管理、iOS 降級研究、越獄工具、安全性分析、啟用狀態診斷、系統救援及裝置檢測等功能，提供模組化且可擴充的操作環境。

VersatileTools 致力於簡化複雜的 Apple 裝置維護流程，並提供統一的工具整合與研究平台。

## 平台支援

| 作業系統 | 開發狀態 |
|---|---|
| Windows | 🚧 開發中 |
| Linux | 🚧 開發中 |
| macOS | 📋 規劃中 |

> 平台支援狀態以各版本實際發布內容為準。

## 核心功能

### 01. 裝置管理（Device Management）

- Apple 裝置識別與偵測
- 硬體及軟體資訊查看
- 裝置連線狀態監控
- iOS 版本與 Build Number 識別
- 裝置狀態檢查
- USB 通訊輔助工具

### 02. 韌體管理（Firmware Management）

- IPSW 韌體搜尋與下載
- 韌體相容性分析
- BuildManifest 資訊檢查
- SHSH Blob 管理
- 韌體簽署狀態查詢
- 韌體資訊驗證與分析

### 03. iOS 降級研究（Firmware Downgrade Research）

- 支援的 iOS 降級流程
- 韌體相容性檢測
- SHSH 降級還原準備
- 還原環境準備
- 韌體安裝狀態監控
- 降級可行性分析

### 04. 越獄研究與工具（Jailbreak Research & Utilities）

- 第三方越獄工具整合
- 越獄相容性檢測
- Exploit 相容性分析
- 越獄環境準備
- 啟動與恢復輔助工具
- 越獄狀態檢查

### 05. 啟用系統診斷（Activation Diagnostics）

- 裝置啟用狀態檢查
- 啟用錯誤診斷
- 官方啟用流程輔助
- 啟用相關系統資訊
- 網路連線與啟用問題排查
- 裝置設定診斷

### 06. 安全性與漏洞研究（Security & Vulnerability Research）

- 公開漏洞資訊
- Exploit 相容性分析
- 安全性研究工具
- Boot Chain 啟動鏈分析
- 研究環境準備
- 授權環境中的漏洞測試

### 07. 系統救援與啟動工具（System Recovery & Boot Utilities）

- DFU Mode 操作輔助
- Recovery Mode 工具
- 韌體還原
- 啟動環境診斷
- 還原錯誤分析
- 系統救援輔助

### 08. 進階裝置診斷（Advanced Diagnostics）

- 系統日誌檢查
- 裝置硬體資訊
- 診斷報告產生
- USB 通訊分析
- 韌體 Metadata 檢查
- 故障排查工具

## 支援裝置

- iPhone
- iPad
- 相容的 Apple 行動裝置

實際相容性取決於裝置世代、處理器架構、iOS 版本、韌體可用性、安全性限制，以及整合工具本身的支援能力。

## 專案架構

VersatileTools 採用模組化架構，讓各個功能元件可以獨立開發、維護及擴充。

### 設計原則

- 模組化與可擴充架構
- 清晰的功能模組分離
- 跨平台相容性
- 可重複使用的工具整合
- 透明的裝置相容性資訊
- 安全執行與診斷報告

## 開發路線圖（Development Roadmap）

- [ ] 裝置偵測與識別
- [ ] 裝置資訊管理
- [ ] 韌體中心
- [ ] IPSW 下載管理
- [ ] BuildManifest 分析
- [ ] SHSH Blob 管理
- [ ] 韌體相容性分析
- [ ] DFU 與 Recovery Mode 工具
- [ ] 韌體還原流程
- [ ] iOS 降級研究工具
- [ ] 越獄工具整合
- [ ] 啟用診斷
- [ ] 安全性研究工具
- [ ] 漏洞相容性資料庫
- [ ] 系統日誌分析
- [ ] 進階裝置診斷
- [ ] 跨平台支援

> 路線圖項目代表開發方向，不代表所有功能目前均已完成。

## 第三方工具整合

VersatileTools 可整合或呼叫其他成熟的開源專案及技術工具。

所有第三方整合均須遵守其各自的授權條款、使用規範與相容性要求。第三方專案的著作權及所有權仍歸原權利人所有。

## 安全性與負責任使用

VersatileTools 用於合法的裝置管理、授權安全性研究、軟體開發及技術教育。

使用者必須：

- 僅存取及修改自己擁有或獲得授權管理的裝置。
- 遵守適用法律法規及第三方軟體授權。
- 僅在獲得授權的環境中進行安全性測試。
- 尊重裝置所有權驗證與啟用安全機制。
- 在韌體還原或系統修改前備份重要資料。

本專案不鼓勵未經授權的存取、裝置盜竊、欺詐性啟用或規避裝置所有權保護機制。

## 免責聲明

VersatileTools 是獨立的第三方專案，與 Apple Inc. 並無隸屬、授權或官方合作關係。

Apple、iPhone、iPad、iOS 及相關商標均屬於其各自權利人。

部分功能可能依賴第三方軟體、公開研究成果、外部服務或特定裝置的安全性條件。

本專案不保證所有韌體版本、降級方法、越獄方案或裝置操作均可使用。

## 授權條款

本專案依照儲存庫根目錄中的 `LICENSE` 檔案所載條款授權。

---

# English

## Introduction

**VersatileTools** is a comprehensive Apple device research and management toolkit designed for developers, technicians, security researchers, and advanced iOS enthusiasts.

It brings together firmware management, iOS downgrade research, jailbreak utilities, activation diagnostics, vulnerability analysis, system recovery, and advanced device diagnostics in a unified and modular environment.

The project aims to simplify complex Apple device workflows while providing an extensible platform for technical research and tool integration.

## Platform Support

| Operating System | Development Status |
|---|---|
| Windows | 🚧 In Development |
| Linux | 🚧 In Development |
| macOS | 📋 Planned |

> Platform availability is determined by the actual published releases.

## Core Features

### 01. Device Management

- Apple device detection and identification
- Hardware and software information
- Device connection monitoring
- iOS version and build identification
- Device status inspection
- USB communication utilities

### 02. Firmware Management

- IPSW firmware discovery and downloads
- Firmware compatibility analysis
- BuildManifest inspection
- SHSH Blob management
- Firmware signing status information
- Firmware verification and inspection

### 03. Firmware Downgrade Research

- Supported iOS downgrade workflows
- Firmware compatibility detection
- SHSH-based restore preparation
- Restore environment preparation
- Firmware installation monitoring
- Downgrade feasibility analysis

### 04. Jailbreak Research & Utilities

- Third-party jailbreak tool integration
- Jailbreak compatibility detection
- Exploit compatibility analysis
- Jailbreak environment preparation
- Boot and recovery utilities
- Jailbreak status inspection

### 05. Activation Diagnostics

- Activation status inspection
- Activation error diagnostics
- Official activation workflow assistance
- Activation-related system information
- Connectivity and activation troubleshooting
- Device setup diagnostics

### 06. Security & Vulnerability Research

- Public vulnerability information
- Exploit compatibility analysis
- Security research utilities
- Boot chain analysis
- Research environment preparation
- Vulnerability testing in authorized environments

### 07. System Recovery & Boot Utilities

- DFU Mode assistance
- Recovery Mode utilities
- Firmware restoration
- Boot environment diagnostics
- Restore error analysis
- System recovery assistance

### 08. Advanced Diagnostics

- System log inspection
- Device hardware information
- Diagnostic report generation
- USB communication analysis
- Firmware metadata inspection
- Troubleshooting utilities

## Supported Devices

- iPhone
- iPad
- Compatible Apple mobile devices

Actual compatibility depends on hardware generation, processor architecture, iOS version, firmware availability, security mitigations, and integrated tool capabilities.

## Architecture

VersatileTools follows a modular architecture designed to support independent functional components.

### Design Principles

- Modular and extensible architecture
- Clear separation of functional components
- Cross-platform compatibility
- Reusable tool integrations
- Transparent compatibility information
- Safe execution and diagnostic reporting

## Development Roadmap

- [ ] Device detection and identification
- [ ] Device information management
- [ ] Firmware Center
- [ ] IPSW download management
- [ ] BuildManifest inspection
- [ ] SHSH Blob management
- [ ] Firmware compatibility analysis
- [ ] DFU and Recovery Mode utilities
- [ ] Firmware restoration workflows
- [ ] iOS downgrade research tools
- [ ] Jailbreak tool integration
- [ ] Activation diagnostics
- [ ] Security research utilities
- [ ] Vulnerability compatibility database
- [ ] System log analysis
- [ ] Advanced device diagnostics
- [ ] Cross-platform support

> Roadmap items describe development goals and do not necessarily represent completed features.

## Third-Party Integrations

VersatileTools may integrate or interact with established open-source projects and technical utilities.

All third-party integrations are subject to their respective licenses, terms, and compatibility requirements. Third-party projects retain their original copyrights and ownership.

## Security & Responsible Use

VersatileTools is intended for legitimate device management, authorized security research, software development, and technical education.

Users must:

- Only access and modify devices they own or are authorized to manage.
- Follow applicable laws and third-party software licenses.
- Perform security testing only in authorized environments.
- Respect device ownership verification and activation security mechanisms.
- Back up important data before firmware restoration or system modifications.

This project does not endorse unauthorized access, device theft, fraudulent activation, or circumvention of device ownership protections.

## Disclaimer

VersatileTools is an independent third-party project and is not affiliated with, endorsed by, or sponsored by Apple Inc.

Apple, iPhone, iPad, iOS, and related trademarks belong to their respective owners.

Some functionality may depend on third-party software, public research, external services, or device-specific security limitations.

No guarantee is made that a particular firmware version, downgrade method, jailbreak, or device operation will be supported.

## License

See the `LICENSE` file in the repository root for the applicable licensing terms.

---

<p align="center">
  **VersatileTools**
  <br/>
  Explore. Analyze. Restore. Customize.
  <br/>
  Advanced Tools for Apple Devices.
  <br/>
  <strong>Developed by TuringStudio</strong>
</p>
