<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 4ea92298dec9 -->
<div dir="ltr" lang="zh-CN" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / token-psd" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/token-psd" />
  <meta itemprop="programmingLanguage" content="Solidity ^0.8.20 (OpenZeppelin ERC20, ERC20Burnable, Ownable, ReentrancyGuard, SafeERC20, MerkleProof) — zero build/test framework committed" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="zh-CN" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**官方语言 (7/7)：** [English](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.ja.md)
> **Governance Role (`blockchain-cryptography` · `REPO-032`):** **梅塔朗元宇宙世界 (MetaRang)** 治理代币核心仓库 (`REPO-032`，`PSD`)，当前仅包含 `4` 个跟踪文件及一个 `343` 行单体合约 `PSD.sol`（含 `ParadiasToken`、`LinearVesting`、`Treasury`、`SimpleDAO`、`MerkleAirdrop`、`ParadiasSupplyChain` 六个合约）。**严禁主网部署：** Trail of Bits `sharp-edges` 与 Solidity 取证审计发现 **2 项 CRITICAL 级阻断缺陷**：(1) `SEC-PSD-01` — `ParadiasSupplyChain` 构造函数在 100% 部署中必然 Revert（`200,000` PSD 铸造给 `initialOwner`，构造函数却尝试从余额为 0 的 `address(this)` 授权转账），且会永久锁死 `SimpleDAO` 中的 `20,000` PSD (`10%`) 并将 4 个子合约的 `Ownable` 权限永久锁死；(2) `SEC-PSD-02` — `SimpleDAO.vote()` 存在 `1 wei` 女巫/闪电贷无限刷票漏洞（无 `ERC20Votes` 快照、无法定人数、无实际执行调用）。另有 `SEC-PSD-03`（销毁后重铸通胀环、未封装 `transferFrom`）与 `SEC-PSD-04`（0 测试、缺少构建配置与 `LICENSE`、0% ABI 注册）需通过 `MR-PSD-01-CONTRACT-REWRITE` 彻底重构。
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / token-psd` (PSD 治理代币单体合约 — 深度安全取证审计与关键修复章程)

**梅塔朗元宇宙世界 (MetaRang)** 治理代币核心仓库 (`REPO-032`，`PSD`)，当前仅包含 `4` 个跟踪文件及一个 `343` 行单体合约 `PSD.sol`（含 `ParadiasToken`、`LinearVesting`、`Treasury`、`SimpleDAO`、`MerkleAirdrop`、`ParadiasSupplyChain` 六个合约）。**严禁主网部署：** Trail of Bits `sharp-edges` 与 Solidity 取证审计发现 **2 项 CRITICAL 级阻断缺陷**：(1) `SEC-PSD-01` — `ParadiasSupplyChain` 构造函数在 100% 部署中必然 Revert（`200,000` PSD 铸造给 `initialOwner`，构造函数却尝试从余额为 0 的 `address(this)` 授权转账），且会永久锁死 `SimpleDAO` 中的 `20,000` PSD (`10%`) 并将 4 个子合约的 `Ownable` 权限永久锁死；(2) `SEC-PSD-02` — `SimpleDAO.vote()` 存在 `1 wei` 女巫/闪电贷无限刷票漏洞（无 `ERC20Votes` 快照、无法定人数、无实际执行调用）。另有 `SEC-PSD-03`（销毁后重铸通胀环、未封装 `transferFrom`）与 `SEC-PSD-04`（0 测试、缺少构建配置与 `LICENSE`、0% ABI 注册）需通过 `MR-PSD-01-CONTRACT-REWRITE` 彻底重构。

> **安全与公开仓库声明：** 严禁将私钥、助记词、生产 RPC 密钥、`.env` 机密或未加密凭证提交至公开分支、Issue 或 Pull Request。请严格按照 `SECURITY.md` 机密上报智能合约或 DeFi 漏洞。

---

## 1. 架构角色与四维治理分类法 (4D Taxonomy)

**梅塔朗元宇宙世界 (MetaRang)** 治理代币核心仓库 (`REPO-032`，`PSD`)，当前仅包含 `4` 个跟踪文件及一个 `343` 行单体合约 `PSD.sol`（含 `ParadiasToken`、`LinearVesting`、`Treasury`、`SimpleDAO`、`MerkleAirdrop`、`ParadiasSupplyChain` 六个合约）。**严禁主网部署：** Trail of Bits `sharp-edges` 与 Solidity 取证审计发现 **2 项 CRITICAL 级阻断缺陷**：(1) `SEC-PSD-01` — `ParadiasSupplyChain` 构造函数在 100% 部署中必然 Revert（`200,000` PSD 铸造给 `initialOwner`，构造函数却尝试从余额为 0 的 `address(this)` 授权转账），且会永久锁死 `SimpleDAO` 中的 `20,000` PSD (`10%`) 并将 4 个子合约的 `Ownable` 权限永久锁死；(2) `SEC-PSD-02` — `SimpleDAO.vote()` 存在 `1 wei` 女巫/闪电贷无限刷票漏洞（无 `ERC20Votes` 快照、无法定人数、无实际执行调用）。另有 `SEC-PSD-03`（销毁后重铸通胀环、未封装 `transferFrom`）与 `SEC-PSD-04`（0 测试、缺少构建配置与 `LICENSE`、0% ABI 注册）需通过 `MR-PSD-01-CONTRACT-REWRITE` 彻底重构。

| 治理维度 | 源码核验真值 | 权威参考 |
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

## 2. 跨仓库架构与 Arbitrum One (`42161`) 拓扑

### 2.1 跨仓库依赖与影响半径流程图

```mermaid
flowchart LR
    ORCH["ParadiasSupplyChain Orchestrator [SEC-PSD-01: 100% REVERT]"] -->|"mint 200K PSD to initialOwner"| TOK["ParadiasToken (ERC20 + Burnable + Ownable) [SEC-PSD-03]"]
    ORCH -.->|"50% (100K) transferFrom(0 balance) -> REVERT"| VEST["LinearVesting (raw transferFrom)"]
    ORCH -.->|"30% (60K) transfer(0 balance) -> REVERT"| TR["Treasury (single-EOA whitelist)"]
    ORCH -.->|"10% (20K) permanently trapped (no withdraw!)"| DAO["SimpleDAO [SEC-PSD-02: 1-wei Sybil + No-Op]"]
    ORCH -.->|"10% (20K) single-hash Merkle"| AIR["MerkleAirdrop (un-timelocked root update)"]
    TOK -.->|"0% ABI Registered [SEC-PSD-04]"| ABI["blockchain-abi / shared-contracts / dao-governance"]
```

### 2.2 链上执行、多签托管与 ABI 核验时序图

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

## 3. 代码库解剖与完整导出符号矩阵

### 3.1 已核验仓库目录结构

```text
token-psd/
├── .github/
│   ├── CODEOWNERS                      # Canonical @hosseinqadiri ownership
│   └── workflows/metarang-core.yml     # ci-actions@v2 caller (ai-spec-gate.needs drift -> SEC-PSD-04)
├── PSD.sol                             # 343-LOC monolith (6 contracts: ParadiasToken, LinearVesting, Treasury, SimpleDAO, MerkleAirdrop, ParadiasSupplyChain)
├── README.md                           # 7-language synchronized documentation
└── [MISSING] LICENSE, foundry.toml, package.json, test/  # Tracked in SEC-PSD-04 & MR-PSD-01/02
```

### 3.2 完整导出合约、函数与符号表 (AST 事实基线)

完整的 `24` 条 AST 符号快照已归档于 `WORLD-OF-METARANG/code-graph/snapshots/repos/token-psd.symbols.json`：

| 符号 / 合约 / 产物 | 类型 | 源文件与行号 |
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

## 4. 合约、代币经济学与三方 ABI 一致性核验

### 4.1 跨仓库合约、代币经济学与 ABI 核验矩阵

| 合约 / 关联仓库 | 接口 / 规范 | 审计核验状态 (`AUDIT-v2026.12.19-R3`) |
| :--- | :--- | :--- |
| `ParadiasSupplyChain` (`PSD.sol:265-343`) | Single-tx factory allocating `50%` Vesting / `30%` Treasury / `10%` DAO / `10%` Airdrop | CRITICAL (`SEC-PSD-01`: 100% constructor revert, `20,000` PSD trapped in DAO, all 4 child owners locked) |
| `SimpleDAO` (`PSD.sol:145-216`) | Governance voting & proposal execution | CRITICAL (`SEC-PSD-02`: 1-wei Sybil / flash-loan infinite vote attack, 0 quorum, no-op `executeProposal()`) |
| `ParadiasToken` (`PSD.sol:14-29`) | Fixed `200,000 * 1e18` PSD governance token (18 decimals) | HIGH (`SEC-PSD-03`: burn-and-remint inflation by single EOA `owner`; misspelled `'Paradias Supply Chain'`; not Soulbound) |
| `LinearVesting` / `Treasury` / `MerkleAirdrop` | Vesting, whitelisted vault, Merkle claim | HIGH (`SEC-PSD-03`: raw `transferFrom`, missing zero-address checks, single-hash leaf, instant root overwrite) |
| `blockchain-abi` & `shared-contracts` | Arbitrum One (`42161`) ABI registry | ABSENT (`0%` — zero PSD contracts registered in `blockchain-abi`, `shared-contracts`, or `shared-sdk`) |
| `dao-governance` (`REPO-037`) | MetaRang DAO Governor / Timelock peer | DISCONNECTED (`SimpleDAO` stub has zero integration with `dao-governance`) |

### 4.2 标准集成、核验与 ABI 调用示例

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

## 5. 精确安装、同步、构建与本地验证命令

```bash
# 1. Inspect monolithic contract inventory & line count
wc -l PSD.sol && grep -n "^contract " PSD.sol

# 2. Verify repository file inventory (4 tracked files on origin/main, 0 tests, 0 LICENSE)
git ls-files

# 3. After MR-PSD-01-CONTRACT-REWRITE scaffolds Foundry + modular src/ contracts:
# forge build --sizes && forge test -vvv && slither src/ --fail-high
```

---

## 6. 环境、网络 (`42161`) 与安全配置矩阵

| 配置键 / 参数 | 作用域 / 网络层 | 运维角色与安全边界 |
| :--- | :--- | :--- |
| `MAX_SUPPLY` | `PSD.sol:15` (`200_000 * 1e18`) | 18-decimal cap; compromised by `mint()` re-minting burned tokens (`SEC-PSD-03`). |
| `Allocations` | `PSD.sol:291-315` (`50/30/10/10%`) | `100K` Vesting, `60K` Treasury, `20K` DAO (permanently trapped!), `20K` Airdrop. |
| `Build / RPC Config` | ABSENT (`SEC-PSD-04`) | No `foundry.toml`, `hardhat.config.js`, `.env.example`, or Arbitrum One (`42161`) configuration exists yet. |
| `LICENSE` | MISSING (`SEC-PSD-04`) | Must add `AGPL-3.0-only` `LICENSE` aligned with `WORLD-OF-METARANG` constitutional standard. |

---

## 7. 零绕过四道 `ci-actions@v2` 治理硬门禁与活跃审计发现

### 7.1 四道强制零绕过 CI/CD 硬门禁

| 硬门禁 | 可复用工作流 (`ci-actions@v2`) | 确定性强制检查范围 |
| :--- | :--- | :--- |
| 门禁 1：`governance` | `reusable-pr-governance.yml@v2` | 校验 Conventional Commit 标题、`Signed-off-by` DCO 签名、`Citizen-ID`、`Task-UID` 与 `Closes WORLD-OF-METARANG/<repo>#<num>` 关联。 |
| 门禁 2：`auto-ci` + `domain-pr-gates` | `reusable-auto-ci.yml@v2` 与 `reusable-domain-pr-gates.yml@v2` | 执行技术栈检测、Foundry/Solidity/Node/JSON 验证、ABI 规范校验与严格 LF 换行检查。 |
| 门禁 3：`security-gate` | `reusable-security-gate.yml@v2` | 在零绕过策略下运行 Gitleaks 密钥扫描、Semgrep SAST、Trivy 依赖漏洞扫描、40 位 Action SHA 锁定及 AI 红队审查。 |
| 门禁 4：`ai-spec-gate` | `reusable-ai-spec-gate.yml@v2` | 逐行核验 PR 变更是否符合 `task-hub` 强制规范及双语交付文档 `docs/tasks/<TASK-UID>/README.md`。 |

### 7.2 活跃智能合约、`sharp-edges`、`insecure-defaults` 与 CI 审计清单 (`AUDIT-v2026.12.19-R3`)

| 发现编号 | 严重等级 | 文件:行号锚点与提交归因 | 取证证据与安全影响 |
| :--- | :---: | :--- | :--- |
| `SEC-PSD-01` | **CRITICAL** | `PSD.sol:280-325` (`18da8dfd | 2026-07-25 | Parsa.Rad | Update and rename PSD.sol.txt to PSD.sol`) | **100% un-deployable `ParadiasSupplyChain` constructor, permanently locked `20,000` PSD DAO allocation & child-contract ownership lockout** — `ParadiasSupplyChain` constructor deploys `new ParadiasToken(initialOwner)` (minting all `200,000 * 1e18` PSD to `initialOwner`), then calls `token.approve(address(this), vestingAmount)`, `new LinearVesting(...)` (which calls `transferFrom(msg.sender, ...)` from `ParadiasSupplyChain` with `0` balance and `0` allowance — guaranteed revert!), and `token.transfer(...)` from `address(this)`. Furthermore, `token.transfer(address(dao), daoAmount)` permanently traps `20,000` PSD (`10%`) inside `SimpleDAO` (no withdrawal function exists), and all 4 sub-contracts assign `Ownable(msg.sender)` to `ParadiasSupplyChain`, which has zero admin proxy functions — permanently bricking `Treasury.setWhitelist`, `SimpleDAO.createProposal`, and `MerkleAirdrop.updateMerkleRoot`. |
| `SEC-PSD-02` | **CRITICAL** | `PSD.sol:145-216` (`18da8dfd | 2026-07-25 | Parsa.Rad | Update and rename PSD.sol.txt to PSD.sol`) | **`SimpleDAO` 1-wei Sybil / flash-loan infinite vote multiplication, missing `proposalId` check, zero quorum & no-op execution** — `SimpleDAO.vote()` checks only `token.balanceOf(msg.sender) > 0` (line 186) and increments `p.forVotes++` / `p.againstVotes++` without `ERC20Votes` historical snapshots, token locking, or `proposalId` bounds validation. An attacker with `1 wei` of PSD can relay it across arbitrary newly created addresses in a single transaction to fabricate unlimited votes. `executeProposal()` enforces zero quorum and performs no on-chain state execution beyond `p.executed = true`. |
| `SEC-PSD-03` | **HIGH** | `PSD.sol:14-29, 62, 109-136, 220-261` (`18da8dfd | 2026-07-25 | Parsa.Rad | Update and rename PSD.sol.txt to PSD.sol`) | **Burn-and-remint inflation loop, raw `transferFrom`, single-EOA `Ownable` custody & single-hash `MerkleAirdrop` root overwrite** — `ParadiasToken` mints `100%` of `MAX_SUPPLY` in constructor yet exposes `mint()` checking `totalSupply() + amount <= MAX_SUPPLY`, allowing the single EOA `owner` to re-mint tokens whenever holders call `burn()` (`ERC20Burnable`). `LinearVesting` constructor (line 62) uses raw `transferFrom` instead of `safeTransferFrom`; `Treasury` (line 109) and `MerkleAirdrop` (line 230) lack `_token != address(0)` checks; `MerkleAirdrop` uses single-hash `keccak256(abi.encodePacked(msg.sender, amount))` without `chainid`/`address(this)` domain separation and permits instant un-timelocked `updateMerkleRoot()`. |
| `SEC-PSD-04` | **HIGH** | `PSD.sol:1,18; README.md:6,182; .github/workflows/metarang-core.yml:34` (`18da8dfd | 2026-07-25 | Parsa.Rad; 886bf5c9 | 2026-07-28 | Parsa.Rad; fcaa2d76 | 2026-12-17 | hosseinqadiri`) | **Zero test suite, zero build/dependency manifest, missing `LICENSE`, misspelled token name, zero ABI registration & CI queue violation** — Repository contains only 4 tracked files with `0` unit tests (contradicting fake `Tests-Passing` badge in `README.md:6`), no `foundry.toml` or `package.json`, no `LICENSE` file (contradicting `README.md:182` and org `AGPL-3.0-only` standard), misspelled `'Paradias Supply Chain'` ERC-20 name, zero ABI entry in `blockchain-abi`, and `metarang-core.yml:34` setting `ai-spec-gate.needs: [governance]` instead of `[governance, security-gate]`. |

---

## 8. `task-hub` Issue-First 工作流、XP 归属与五大治理金库

**梅塔朗元宇宙世界 (MetaRang)** 全部 40 个仓库中的所有智能合约、DeFi 脚本、ABI 及文档变更均严格遵循 `WORLD-OF-METARANG/task-hub` 单一入口治理流程，严禁直接推送 `main`。贡献者须先获取已批准的 `Task-UID`，在推送分支前通过 GitHub 原生 Sub-Issues API 绑定子 Issue，对每次提交附加 DCO 签名 (`git commit -s`)，编写双语交付文档 `docs/tasks/<TASK-UID>/README.md`，并按四段式双语模板提交 PR。

**同步五大治理金库归档 (`AUDIT-v2026.12.19-R3` · `37/40` 覆盖率)：**
- **Vault 1 (`audit-engine`):** `catalog/blockchain-cryptography/token-psd/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`v2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/token-psd.symbols.json` (`24` entries)
- **Vault 3 (`repo-topology`):** `topology/agents-guides/token-psd.GEMINI.md` (mirrored to root `GEMINI.md`)
- **Vault 4 (`executive-specs`):** `architecture/dossiers/blockchain-cryptography/token-psd-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/token-psd.md` (`Schema.org/SoftwareSourceCode`)

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## 实时治理、跨仓库拓扑与主表（Master Sheet）图谱

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **规范角色与架构层:** `token-psd` · `blockchain` / `blockchain-cryptography` (`ci_profile: solidity-foundry`) — Arbitrum Solidity ERC-20 PSDToken (2B max supply) sovereign utility token | قرارداد هوشمند توکن PSD روی آربیتروم با سقف عرضه ۲ میلیارد
- **GOV-STAGE-11 交付路径:** 标准受控 `PR -> main` 流程 (`dokploy_stage_enabled: false`)
- **治理控制平面仓库:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [动态治理宪章 `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **上游提供方:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **下游消费方（`LOCKSTEP` 协同节点）:** 无（独立节点或控制平面）
- **已编目核心算法（`GOV-ALGO-10`）:** [`ALG-TOK-03`](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/PSD.sol#L66-L74) (releasableAmount) · [中央注册表](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **10 标签页主 Google Sheet 实时公开链接（Commenter 权限）:** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
