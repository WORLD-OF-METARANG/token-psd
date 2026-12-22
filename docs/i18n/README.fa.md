<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 4ea92298dec9 -->
<div dir="rtl" lang="fa-IR" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / token-psd" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/token-psd" />
  <meta itemprop="programmingLanguage" content="Solidity ^0.8.20 (OpenZeppelin ERC20, ERC20Burnable, Ownable, ReentrancyGuard, SafeERC20, MerkleProof) — zero build/test framework committed" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="fa-IR" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**زبان‌های رسمی (۷/۷):** [English](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.ja.md)
> **Governance Role (`blockchain-cryptography` · `REPO-032`):** مخزن توکن حاکمیتی **متاورس رنگ (متارنگ)** (`REPO-032`، `PSD`) که در وضعیت فعلی شامل تنها `4` فایل و یک فایل یکپارچه `343` خطی (`PSD.sol`) با ۶ قرارداد (`ParadiasToken`، `LinearVesting`، `Treasury`، `SimpleDAO`، `MerkleAirdrop`، `ParadiasSupplyChain`) است. **هشدار قطعی عدم استقرار روی شبکه اصلی:** کالبدشکافی سالیدیتی و تحلیل `sharp-edges` تعداد **۲ آسیب‌پذیری بحرانی (`CRITICAL`)** را ثابت کرد: (۱) `SEC-PSD-01` — سازنده `ParadiasSupplyChain` در ۱۰۰٪ استقرارها Revert می‌شود (تمام `200,000` PSD به `initialOwner` مینت می‌شود در حالی که سازنده از موجودی صفر `address(this)` انتقال می‌دهد)، مبلغ `20,000` PSD (`10%`) در `SimpleDAO` برای همیشه قفل می‌شود و مالکیت هر ۴ قرارداد فرزند بدون هیچ تابع مدیریتی در ارکستراتور حبس می‌گردد؛ (۲) `SEC-PSD-02` — تابع `SimpleDAO.vote()` آسیب‌پذیر به حمله سیبیل/فلش‌لون با ۱ وی (1 wei) است (بدون اسنپ‌شات `ERC20Votes`، بدون حدنصاب و بدون اجرای واقعی دستور). یافته‌های `HIGH` (`SEC-PSD-03` حلقه Burn-and-Remint و `SEC-PSD-04` نبود کامل تست، فایل بیلد، `LICENSE` و `ABI`) نیز بازنویسی کامل در `MR-PSD-01-CONTRACT-REWRITE` را الزامی می‌سازد.
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / token-psd` (قرارداد توکن حاکمیتی PSD — کالبدشکافی امنیتی و منشور رفع بحران‌ها)

مخزن توکن حاکمیتی **متاورس رنگ (متارنگ)** (`REPO-032`، `PSD`) که در وضعیت فعلی شامل تنها `4` فایل و یک فایل یکپارچه `343` خطی (`PSD.sol`) با ۶ قرارداد (`ParadiasToken`، `LinearVesting`، `Treasury`، `SimpleDAO`، `MerkleAirdrop`، `ParadiasSupplyChain`) است. **هشدار قطعی عدم استقرار روی شبکه اصلی:** کالبدشکافی سالیدیتی و تحلیل `sharp-edges` تعداد **۲ آسیب‌پذیری بحرانی (`CRITICAL`)** را ثابت کرد: (۱) `SEC-PSD-01` — سازنده `ParadiasSupplyChain` در ۱۰۰٪ استقرارها Revert می‌شود (تمام `200,000` PSD به `initialOwner` مینت می‌شود در حالی که سازنده از موجودی صفر `address(this)` انتقال می‌دهد)، مبلغ `20,000` PSD (`10%`) در `SimpleDAO` برای همیشه قفل می‌شود و مالکیت هر ۴ قرارداد فرزند بدون هیچ تابع مدیریتی در ارکستراتور حبس می‌گردد؛ (۲) `SEC-PSD-02` — تابع `SimpleDAO.vote()` آسیب‌پذیر به حمله سیبیل/فلش‌لون با ۱ وی (1 wei) است (بدون اسنپ‌شات `ERC20Votes`، بدون حدنصاب و بدون اجرای واقعی دستور). یافته‌های `HIGH` (`SEC-PSD-03` حلقه Burn-and-Remint و `SEC-PSD-04` نبود کامل تست، فایل بیلد، `LICENSE` و `ABI`) نیز بازنویسی کامل در `MR-PSD-01-CONTRACT-REWRITE` را الزامی می‌سازد.

> **اعلان امنیتی و مخزن عمومی:** هرگز کلیدهای خصوصی (Private Key)، عبارت‌های بازیابی، کلیدهای RPC عملیاتی، فایل‌های `.env` محرمانه یا اعتبارنامه‌های رمزنگاری‌نشده را در شاخه‌ها، ایشوها یا Pull Requestهای عمومی ثبت نکنید. آسیب‌پذیری‌های قرارداد هوشمند و DeFi را صرفاً به‌صورت محرمانه مطابق `SECURITY.md` گزارش دهید.

---

## ۱. نقش معماری و طبقه‌بندی حاکمیتی چهاربعدی (4D Taxonomy)

مخزن توکن حاکمیتی **متاورس رنگ (متارنگ)** (`REPO-032`، `PSD`) که در وضعیت فعلی شامل تنها `4` فایل و یک فایل یکپارچه `343` خطی (`PSD.sol`) با ۶ قرارداد (`ParadiasToken`، `LinearVesting`، `Treasury`، `SimpleDAO`، `MerkleAirdrop`، `ParadiasSupplyChain`) است. **هشدار قطعی عدم استقرار روی شبکه اصلی:** کالبدشکافی سالیدیتی و تحلیل `sharp-edges` تعداد **۲ آسیب‌پذیری بحرانی (`CRITICAL`)** را ثابت کرد: (۱) `SEC-PSD-01` — سازنده `ParadiasSupplyChain` در ۱۰۰٪ استقرارها Revert می‌شود (تمام `200,000` PSD به `initialOwner` مینت می‌شود در حالی که سازنده از موجودی صفر `address(this)` انتقال می‌دهد)، مبلغ `20,000` PSD (`10%`) در `SimpleDAO` برای همیشه قفل می‌شود و مالکیت هر ۴ قرارداد فرزند بدون هیچ تابع مدیریتی در ارکستراتور حبس می‌گردد؛ (۲) `SEC-PSD-02` — تابع `SimpleDAO.vote()` آسیب‌پذیر به حمله سیبیل/فلش‌لون با ۱ وی (1 wei) است (بدون اسنپ‌شات `ERC20Votes`، بدون حدنصاب و بدون اجرای واقعی دستور). یافته‌های `HIGH` (`SEC-PSD-03` حلقه Burn-and-Remint و `SEC-PSD-04` نبود کامل تست، فایل بیلد، `LICENSE` و `ABI`) نیز بازنویسی کامل در `MR-PSD-01-CONTRACT-REWRITE` را الزامی می‌سازد.

| بُعد حاکمیتی | مقدار راستی‌آزمایی‌شده از کد منبع | مرجع رسمی |
| :--- | :--- | :--- |
| **Repository ID & Package** | `REPO-032` · `WORLD-OF-METARANG/token-psd` · `Metaverse-Rang-PSD-Governance-Token` (v`0.1.0-pre-audit`) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 1 — Science Branch** | `blockchain-cryptography` (Web3, Tokenomics, DeFi & Arbitrum ABI) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 2 — Execution Plane** | OnChain-Web3-Arbitrum (`arbitrum-one-smart-contract`) | `repo-topology/topology/repos.json` |
| **Dimension 3 — Criticality Tier** | `Tier-0-Constitutional` | `executive-specs/architecture/org-40-taxonomy.json` |
| **Dimension 4 — Audit Version & Readiness** | `AUDIT-v2026.12.19-R3` · **`92% (catalog baseline · CRITICAL deployment block)`** | `audit-engine` Forensic Vault |
| **Baseline Commit SHA (`origin/main`)** | `fcaa2d76257dcd3ef244aad5ebcc7a37c1324963` | `git rev-parse origin/main` |
| **Codebase Footprint** | `4` tracked files · `1` monolithic `.sol` file (`PSD.sol`, `343` LOC, `6` contracts) · `0` test files (`0` tests) · `0` LICENSE file · `24` indexed symbols | Direct AST & Git scan of `origin/main` |
| **Web3 & ABI Audit Posture** | `CRITICAL_UNDEPLOYABLE_DO_NOT_DEPLOY` · `2` CRITICAL blockers (`SEC-PSD-01`, `SEC-PSD-02`) · `0%` ABI parity | `audit-engine` Stage `stage8a-web3` |
| **License & Ownership** | `MISSING_LICENSE_FILE` (`PSD.sol:1` declares `MIT`, `README.md` cites `MIT`, org target `AGPL-3.0-only`) · CODEOWNER `@hosseinqadiri` | `LICENSE`, `.github/CODEOWNERS` |
| **Atomic-Lock Peers** | `blockchain-abi`, `dao-governance`, `shared-contracts`, `shared-sdk`, `ci-actions` | Cross-repo dependency mesh |
| **Primary Domains & Bale Group** | `metarang.com`, `arbiscan.io (Arbitrum One 42161)` · `repo:token-psd` (`team_chat_id: 4577890990`) | `github-bale-router/kv-seed.json` |

---

## ۲. معماری میان‌مخزنی و توپولوژی شبکه Arbitrum One (`42161`)

### ۲.۱ نمودار جریان وابستگی‌ها و شعاع اثر میان‌مخزنی

```mermaid
flowchart LR
    ORCH["ParadiasSupplyChain Orchestrator [SEC-PSD-01: 100% REVERT]"] -->|"mint 200K PSD to initialOwner"| TOK["ParadiasToken (ERC20 + Burnable + Ownable) [SEC-PSD-03]"]
    ORCH -.->|"50% (100K) transferFrom(0 balance) -> REVERT"| VEST["LinearVesting (raw transferFrom)"]
    ORCH -.->|"30% (60K) transfer(0 balance) -> REVERT"| TR["Treasury (single-EOA whitelist)"]
    ORCH -.->|"10% (20K) permanently trapped (no withdraw!)"| DAO["SimpleDAO [SEC-PSD-02: 1-wei Sybil + No-Op]"]
    ORCH -.->|"10% (20K) single-hash Merkle"| AIR["MerkleAirdrop (un-timelocked root update)"]
    TOK -.->|"0% ABI Registered [SEC-PSD-04]"| ABI["blockchain-abi / shared-contracts / dao-governance"]
```

### ۲.۲ نمودار توالی اجرا روی زنجیره، حضانت و راستی‌آزمایی ABI

```mermaid
sequenceDiagram
    participant Dev as Deployer
    participant Orch as ParadiasSupplyChain
    participant Tok as ParadiasToken
    participant Vest as LinearVesting
    participant DAO as SimpleDAO
    Dev->>Orch: new ParadiasSupplyChain(initialOwner, ...)
    Orch->>Tok: new ParadiasToken(initialOwner) [mints 200K to initialOwner]
    Orch->>Tok: approve(address(Orch), 100K) [Orch balance = 0!]
    Orch->>Vest: new LinearVesting(...) -> token.transferFrom(Orch, Vest, 100K)
    Vest-->>Orch: REVERT (ERC20InsufficientAllowance & ERC20InsufficientBalance)
    Note over DAO: Even if deployed standalone: 1 wei relayed across N EOAs = N votes (SEC-PSD-02)
```

---

## ۳. کالبدشکافی کد منبع و ماتریس کامل نمادهای استخراج‌شده

### ۳.۱ ساختار راستی‌آزمایی‌شده دایرکتوری‌های مخزن

```text
token-psd/
├── .github/
│   ├── CODEOWNERS                      # Canonical @hosseinqadiri ownership
│   └── workflows/metarang-core.yml     # ci-actions@v2 caller (ai-spec-gate.needs drift -> SEC-PSD-04)
├── PSD.sol                             # 343-LOC monolith (6 contracts: ParadiasToken, LinearVesting, Treasury, SimpleDAO, MerkleAirdrop, ParadiasSupplyChain)
├── README.md                           # 7-language synchronized documentation
└── [MISSING] LICENSE, foundry.toml, package.json, test/  # Tracked in SEC-PSD-04 & MR-PSD-01/02
```

### ۳.۲ فهرست کامل قراردادها، توابع و نمادهای اکسپورت‌شده (مبتنی بر AST)

تصویر کامل `24` نماد AST در `WORLD-OF-METARANG/code-graph/snapshots/repos/token-psd.symbols.json` بایگانی شده است:

| نماد / قرارداد / فایل | نوع | مسیر فایل و شماره خط |
| :--- | :--- | :--- |
| `ParadiasToken` | `contract` | `PSD.sol:14` |
| `ParadiasToken.MAX_SUPPLY` | `constant` | `PSD.sol:15` |
| `ParadiasToken.mint` | `function` | `PSD.sol:25` |
| `LinearVesting` | `contract` | `PSD.sol:32` |
| `LinearVesting.releasableAmount` | `function` | `PSD.sol:66` |
| `LinearVesting.release` | `function` | `PSD.sol:77` |
| `LinearVesting.getVestingInfo` | `function` | `PSD.sol:86` |
| `Treasury` | `contract` | `PSD.sol:99` |
| `Treasury.deposit` | `function` | `PSD.sol:119` |
| `Treasury.withdraw` | `function` | `PSD.sol:125` |
| `Treasury.setWhitelist` | `function` | `PSD.sol:133` |
| `Treasury.getBalance` | `function` | `PSD.sol:138` |
| `SimpleDAO` | `contract` | `PSD.sol:145` |
| `SimpleDAO.createProposal` | `function` | `PSD.sol:171` |
| `SimpleDAO.vote` | `function` | `PSD.sol:181` |
| `SimpleDAO.executeProposal` | `function` | `PSD.sol:197` |
| `SimpleDAO.getProposal` | `function` | `PSD.sol:206` |
| `MerkleAirdrop` | `contract` | `PSD.sol:220` |
| `MerkleAirdrop.updateMerkleRoot` | `function` | `PSD.sol:235` |
| `MerkleAirdrop.claim` | `function` | `PSD.sol:241` |
| `MerkleAirdrop.getClaimableAmount` | `function` | `PSD.sol:254` |
| `ParadiasSupplyChain` | `contract` | `PSD.sol:265` |
| `ParadiasSupplyChain.getSystemInfo` | `function` | `PSD.sol:328` |
| `MetaRang Unified Governance & CI` | `workflow` | `.github/workflows/metarang-core.yml:5` |

---

## ۴. راستی‌آزمایی قراردادها، توکنومیکس و انطباق سه‌جانبه ABI

### ۴.۱ ماتریس انطباق میان‌مخزنی قرارداد، توکنومیکس و ABI

| قرارداد / سطح همسایه | رابط / مشخصات فنی | وضعیت ممیزی (`AUDIT-v2026.12.19-R3`) |
| :--- | :--- | :--- |
| `ParadiasSupplyChain` (`PSD.sol:265-343`) | Single-tx factory allocating `50%` Vesting / `30%` Treasury / `10%` DAO / `10%` Airdrop | CRITICAL (`SEC-PSD-01`: 100% constructor revert, `20,000` PSD trapped in DAO, all 4 child owners locked) |
| `SimpleDAO` (`PSD.sol:145-216`) | Governance voting & proposal execution | CRITICAL (`SEC-PSD-02`: 1-wei Sybil / flash-loan infinite vote attack, 0 quorum, no-op `executeProposal()`) |
| `ParadiasToken` (`PSD.sol:14-29`) | Fixed `200,000 * 1e18` PSD governance token (18 decimals) | HIGH (`SEC-PSD-03`: burn-and-remint inflation by single EOA `owner`; misspelled `'Paradias Supply Chain'`; not Soulbound) |
| `LinearVesting` / `Treasury` / `MerkleAirdrop` | Vesting, whitelisted vault, Merkle claim | HIGH (`SEC-PSD-03`: raw `transferFrom`, missing zero-address checks, single-hash leaf, instant root overwrite) |
| `blockchain-abi` & `shared-contracts` | Arbitrum One (`42161`) ABI registry | ABSENT (`0%` — zero PSD contracts registered in `blockchain-abi`, `shared-contracts`, or `shared-sdk`) |
| `dao-governance` (`REPO-037`) | MetaRang DAO Governor / Timelock peer | DISCONNECTED (`SimpleDAO` stub has zero integration with `dao-governance`) |

### ۴.۲ قطعه کد رسمی یکپارچه‌سازی، راستی‌آزمایی و استفاده از ABI

```solidity
// Forensic Proof of SEC-PSD-01 (PSD.sol:288-299) — Deterministic Constructor Revert:
// Line 288: token = new ParadiasToken(initialOwner);        // Mints 200,000 PSD to initialOwner (Orch balance = 0)
// Line 292: token.approve(address(this), vestingAmount);    // Approves Orch to spend Orch's 0 balance
// Line 293: vesting = new LinearVesting(..., vestingAmount);// Calls token.transferFrom(Orch, Vesting, 100,000 PSD) -> REVERT!

// Required P0 Remediation Architecture (MR-PSD-01-CONTRACT-REWRITE):
// 1. Replace single-EOA Ownable + SimpleDAO with ERC20Votes + TimelockController / OpenZeppelin Governor.
// 2. Remove mint() after constructor cap minting so burned supply stays permanently deflated.
// 3. Mint allocation inside factory to address(this) BEFORE safeTransfer / SafeERC20 funding, then hand ownership to Safe/Timelock.
```

---

## ۵. دستورات دقیق نصب، همگام‌سازی، بیلد و اعتبارسنجی محلی

```bash
# 1. Inspect monolithic contract inventory & line count
wc -l PSD.sol && grep -n "^contract " PSD.sol

# 2. Verify repository file inventory (4 tracked files on origin/main, 0 tests, 0 LICENSE)
git ls-files

# 3. After MR-PSD-01-CONTRACT-REWRITE scaffolds Foundry + modular src/ contracts:
# forge build --sizes && forge test -vvv && slither src/ --fail-high
```

---

## ۶. ماتریس پیکربندی محیط، شبکه (`42161`) و مرزهای امنیتی

| کلید پیکربندی / پارامتر | حوزه / لایه شبکه | نقش عملیاتی و مرز امنیتی |
| :--- | :--- | :--- |
| `MAX_SUPPLY` | `PSD.sol:15` (`200_000 * 1e18`) | 18-decimal cap; compromised by `mint()` re-minting burned tokens (`SEC-PSD-03`). |
| `Allocations` | `PSD.sol:291-315` (`50/30/10/10%`) | `100K` Vesting, `60K` Treasury, `20K` DAO (permanently trapped!), `20K` Airdrop. |
| `Build / RPC Config` | ABSENT (`SEC-PSD-04`) | No `foundry.toml`, `hardhat.config.js`, `.env.example`, or Arbitrum One (`42161`) configuration exists yet. |
| `LICENSE` | MISSING (`SEC-PSD-04`) | Must add `AGPL-3.0-only` `LICENSE` aligned with `WORLD-OF-METARANG` constitutional standard. |

---

## ۷. حاکمیت ۴ دروازه سخت‌گیرانه `ci-actions@v2` و یافته‌های فعال ممیزی

### ۷.۱ چهار دروازه اجباری بدون استثنا (Zero-Override CI/CD)

| دروازه سخت‌گیرانه | ورک‌فلو قابل استفاده مجدد (`ci-actions@v2`) | دامنه اعمال قطعی |
| :--- | :--- | :--- |
| دروازه ۱: `governance` | `reusable-pr-governance.yml@v2` | راستی‌آزمایی عنوان استاندارد Conventional Commit، امضای DCO (`Signed-off-by`)، شناسه شهروندی (`Citizen-ID`)، `Task-UID` و اتصال `Closes WORLD-OF-METARANG/<repo>#<num>`. |
| دروازه ۲: `auto-ci` + `domain-pr-gates` | `reusable-auto-ci.yml@v2` و `reusable-domain-pr-gates.yml@v2` | تشخیص خودکار استک، اجرای تست‌های Foundry/Solidity/Node/JSON، بررسی اسکیمای ABI و الزام پایان خط LF. |
| دروازه ۳: `security-gate` | `reusable-security-gate.yml@v2` | اسکن سکرت Gitleaks، تحلیل ایستا Semgrep SAST، اسکن وابستگی Trivy، پین‌کردن ۴۰ کاراکتری Commit SHA اکشن‌ها و ممیزی تیم قرمز هوش مصنوعی تحت سیاست Zero-Override. |
| دروازه ۴: `ai-spec-gate` | `reusable-ai-spec-gate.yml@v2` | ممیزی خط‌به‌خط دیف PR در برابر مشخصات اجباری تسک در `task-hub` و سند دوزبانه تحویل در `docs/tasks/<TASK-UID>/README.md`. |

### ۷.۲ فهرست یافته‌های فعال قرارداد هوشمند، `sharp-edges`، `insecure-defaults` و CI (`AUDIT-v2026.12.19-R3`)

| شناسه یافته | شدت | مسیر فایل:خط و انتساب کامیت | شواهد کالبدشکافی و اثر امنیتی |
| :--- | :---: | :--- | :--- |
| `SEC-PSD-01` | **CRITICAL** | `PSD.sol:280-325` (`18da8dfd | 2026-07-25 | Parsa.Rad | Update and rename PSD.sol.txt to PSD.sol`) | **100% un-deployable `ParadiasSupplyChain` constructor, permanently locked `20,000` PSD DAO allocation & child-contract ownership lockout** — `ParadiasSupplyChain` constructor deploys `new ParadiasToken(initialOwner)` (minting all `200,000 * 1e18` PSD to `initialOwner`), then calls `token.approve(address(this), vestingAmount)`, `new LinearVesting(...)` (which calls `transferFrom(msg.sender, ...)` from `ParadiasSupplyChain` with `0` balance and `0` allowance — guaranteed revert!), and `token.transfer(...)` from `address(this)`. Furthermore, `token.transfer(address(dao), daoAmount)` permanently traps `20,000` PSD (`10%`) inside `SimpleDAO` (no withdrawal function exists), and all 4 sub-contracts assign `Ownable(msg.sender)` to `ParadiasSupplyChain`, which has zero admin proxy functions — permanently bricking `Treasury.setWhitelist`, `SimpleDAO.createProposal`, and `MerkleAirdrop.updateMerkleRoot`. |
| `SEC-PSD-02` | **CRITICAL** | `PSD.sol:145-216` (`18da8dfd | 2026-07-25 | Parsa.Rad | Update and rename PSD.sol.txt to PSD.sol`) | **`SimpleDAO` 1-wei Sybil / flash-loan infinite vote multiplication, missing `proposalId` check, zero quorum & no-op execution** — `SimpleDAO.vote()` checks only `token.balanceOf(msg.sender) > 0` (line 186) and increments `p.forVotes++` / `p.againstVotes++` without `ERC20Votes` historical snapshots, token locking, or `proposalId` bounds validation. An attacker with `1 wei` of PSD can relay it across arbitrary newly created addresses in a single transaction to fabricate unlimited votes. `executeProposal()` enforces zero quorum and performs no on-chain state execution beyond `p.executed = true`. |
| `SEC-PSD-03` | **HIGH** | `PSD.sol:14-29, 62, 109-136, 220-261` (`18da8dfd | 2026-07-25 | Parsa.Rad | Update and rename PSD.sol.txt to PSD.sol`) | **Burn-and-remint inflation loop, raw `transferFrom`, single-EOA `Ownable` custody & single-hash `MerkleAirdrop` root overwrite** — `ParadiasToken` mints `100%` of `MAX_SUPPLY` in constructor yet exposes `mint()` checking `totalSupply() + amount <= MAX_SUPPLY`, allowing the single EOA `owner` to re-mint tokens whenever holders call `burn()` (`ERC20Burnable`). `LinearVesting` constructor (line 62) uses raw `transferFrom` instead of `safeTransferFrom`; `Treasury` (line 109) and `MerkleAirdrop` (line 230) lack `_token != address(0)` checks; `MerkleAirdrop` uses single-hash `keccak256(abi.encodePacked(msg.sender, amount))` without `chainid`/`address(this)` domain separation and permits instant un-timelocked `updateMerkleRoot()`. |
| `SEC-PSD-04` | **HIGH** | `PSD.sol:1,18; README.md:6,182; .github/workflows/metarang-core.yml:34` (`18da8dfd | 2026-07-25 | Parsa.Rad; 886bf5c9 | 2026-07-28 | Parsa.Rad; fcaa2d76 | 2026-12-17 | hosseinqadiri`) | **Zero test suite, zero build/dependency manifest, missing `LICENSE`, misspelled token name, zero ABI registration & CI queue violation** — Repository contains only 4 tracked files with `0` unit tests (contradicting fake `Tests-Passing` badge in `README.md:6`), no `foundry.toml` or `package.json`, no `LICENSE` file (contradicting `README.md:182` and org `AGPL-3.0-only` standard), misspelled `'Paradias Supply Chain'` ERC-20 name, zero ABI entry in `blockchain-abi`, and `metarang-core.yml:34` setting `ai-spec-gate.needs: [governance]` instead of `[governance, security-gate]`. |

---

## ۸. جریان کاری Issue-First در `task-hub`، ثبت امتیاز XP و ۵ خزانه حاکمیتی

هرگونه تغییر در قراردادهای هوشمند، اسکریپت‌های DeFi، فایل‌های ABI یا مستندات در اکوسیستم ۴۰ مخزنی **متاورس رنگ (متارنگ)** تابع چرخه حاکمیتی تک‌نقطه ورود `WORLD-OF-METARANG/task-hub` است. پوش مستقیم روی شاخه `main` مطلقاً ممنوع است. مشارکت‌کنندگان ابتدا شناسه تاییدشده `Task-UID` را از `task-hub` دریافت کرده، زیر‌ایشوی مخزن مقصد را پیش از پوش از طریق Sub-Issues API متصل می‌کنند، تمامی کامیت‌ها را با DCO (`git commit -s`) امضا کرده، خروجی را در `docs/tasks/<TASK-UID>/README.md` مستند می‌کنند و PR را با قالب دوزبانه ۴ بخشی ثبت می‌نمایند. پس از ادغام، `task-hub` امتیاز XP مهندسی را محاسبه، رزومه بین‌المللی متن‌باز مشارکت‌کننده را به‌روزرسانی و رسید ۱۱ فیلدی امضاشده را به گروه بله مخزن ارسال می‌کند.

**آرشیو همگام ۵ خزانه حاکمیتی (`AUDIT-v2026.12.19-R3` · پوشش `۳۷/۴۰`):**
- **Vault 1 (`audit-engine`):** `catalog/blockchain-cryptography/token-psd/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`v2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/token-psd.symbols.json` (`24` entries)
- **Vault 3 (`repo-topology`):** `topology/agents-guides/token-psd.GEMINI.md` (mirrored to root `GEMINI.md`)
- **Vault 4 (`executive-specs`):** `architecture/dossiers/blockchain-cryptography/token-psd-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/token-psd.md` (`Schema.org/SoftwareSourceCode`)

---

<!-- METARANG-GOV-GRAPH:START -->
## گراف زندهٔ حاکمیت، توپولوژی میان‌مخزنی و گوگل‌شیت مرکزی

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **نقش رسمی و لایهٔ معماری:** `token-psd` · `blockchain` / `blockchain-cryptography` (`ci_profile: solidity-foundry`) — Arbitrum Solidity ERC-20 PSDToken (2B max supply) sovereign utility token | قرارداد هوشمند توکن PSD روی آربیتروم با سقف عرضه ۲ میلیارد
- **مسیر تحویل GOV-STAGE-11:** مسیر استاندارد `PR -> main` با گیت‌های حاکمیتی (`dokploy_stage_enabled: false`)
- **مخزن‌های صفحهٔ کنترل حاکمیت:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [قانون اساسی زنده `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **تأمین‌کنندگان بالادستی:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **مصرف‌کنندگان پایین‌دستی (همتایان `LOCKSTEP`):** ندارد (گره مستقل یا صفحهٔ کنترل)
- **الگوریتم‌های ثبت‌شدهٔ هسته (`GOV-ALGO-10`):** [`ALG-TOK-03`](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/PSD.sol#L66-L74) (releasableAmount) · [رجیستری مرکزی](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **گوگل‌شیت مرکزی ۱۰ تبه (لینک‌های مستقیم عمومی با سطح Commenter):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->

</div>
