<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 4ea92298dec9 -->
<div itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / token-psd" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/token-psd" />
  <meta itemprop="programmingLanguage" content="Solidity ^0.8.20 (OpenZeppelin ERC20, ERC20Burnable, Ownable, ReentrancyGuard, SafeERC20, MerkleProof) — zero build/test framework committed" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="en-US" />
</div>

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Official Languages (7/7):** [English](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.ja.md)

> **Architectural Role (`blockchain-cryptography` · `REPO-032`):** The foundational Governance Token (PSD) standard for the MetaRang DAO. Implements mathematical staking logic, treasury allocation rights, and distributed computational power for decentralized decision-making.
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / token-psd` (PSD Governance Token Monolith — Forensic Audit & Critical Remediation Charter)

Constitutional governance token repository for **World of MetaRang** (`REPO-032`, `PSD`), currently containing `4` tracked files with a single `343`-line Solidity monolith (`PSD.sol`) bundling 6 contracts (`ParadiasToken`, `LinearVesting`, `Treasury`, `SimpleDAO`, `MerkleAirdrop`, `ParadiasSupplyChain`). **DO NOT DEPLOY TO MAINNET:** Trail of Bits `sharp-edges` and Solidity forensics uncovered **2 CRITICAL production blockers**: (1) `SEC-PSD-01` — `ParadiasSupplyChain`'s constructor reverts 100% of deployments because `ParadiasToken` mints all `200,000 * 1e18` PSD to `initialOwner` while the constructor tries to approve/transfer from `address(this)` (`0` balance), permanently locks `20,000` PSD (`10%`) inside `SimpleDAO` (no withdrawal function), and traps ownership of all 4 sub-contracts inside `ParadiasSupplyChain` with zero admin proxies; (2) `SEC-PSD-02` — `SimpleDAO.vote()` permits 1-wei Sybil / flash-loan infinite vote multiplication (`balanceOf > 0` -> `forVotes++`, zero `ERC20Votes` snapshot, zero quorum, no-op `executeProposal()`). Additionally, `SEC-PSD-03` (burn-and-remint inflation loop, raw `transferFrom`, single-EOA `Ownable`) and `SEC-PSD-04` (`0` tests, `0` build manifests, missing `LICENSE`, `0%` ABI in `blockchain-abi`) require full rewrite under `MR-PSD-01-CONTRACT-REWRITE`.

> **Security & Public Repository Notice:** Never commit private keys, mnemonic seed phrases, production RPC keys, `.env` secrets, or unencrypted credentials to public branches, issues, or Pull Requests. Report smart-contract or DeFi vulnerabilities confidentially per `SECURITY.md`.

---

## 1. Architectural Role & 4D Governance Taxonomy

Constitutional governance token repository for **World of MetaRang** (`REPO-032`, `PSD`), currently containing `4` tracked files with a single `343`-line Solidity monolith (`PSD.sol`) bundling 6 contracts (`ParadiasToken`, `LinearVesting`, `Treasury`, `SimpleDAO`, `MerkleAirdrop`, `ParadiasSupplyChain`). **DO NOT DEPLOY TO MAINNET:** Trail of Bits `sharp-edges` and Solidity forensics uncovered **2 CRITICAL production blockers**: (1) `SEC-PSD-01` — `ParadiasSupplyChain`'s constructor reverts 100% of deployments because `ParadiasToken` mints all `200,000 * 1e18` PSD to `initialOwner` while the constructor tries to approve/transfer from `address(this)` (`0` balance), permanently locks `20,000` PSD (`10%`) inside `SimpleDAO` (no withdrawal function), and traps ownership of all 4 sub-contracts inside `ParadiasSupplyChain` with zero admin proxies; (2) `SEC-PSD-02` — `SimpleDAO.vote()` permits 1-wei Sybil / flash-loan infinite vote multiplication (`balanceOf > 0` -> `forVotes++`, zero `ERC20Votes` snapshot, zero quorum, no-op `executeProposal()`). Additionally, `SEC-PSD-03` (burn-and-remint inflation loop, raw `transferFrom`, single-EOA `Ownable`) and `SEC-PSD-04` (`0` tests, `0` build manifests, missing `LICENSE`, `0%` ABI in `blockchain-abi`) require full rewrite under `MR-PSD-01-CONTRACT-REWRITE`.

| Governance Dimension | Verified Ground-Truth Value | Canonical Reference |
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

## 2. Cross-Repository Architecture & Arbitrum One (`42161`) Topology

### 2.1 Cross-Repository Dependency & Blast-Radius Flowchart

```mermaid
flowchart LR
    ORCH["ParadiasSupplyChain Orchestrator [SEC-PSD-01: 100% REVERT]"] -->|"mint 200K PSD to initialOwner"| TOK["ParadiasToken (ERC20 + Burnable + Ownable) [SEC-PSD-03]"]
    ORCH -.->|"50% (100K) transferFrom(0 balance) -> REVERT"| VEST["LinearVesting (raw transferFrom)"]
    ORCH -.->|"30% (60K) transfer(0 balance) -> REVERT"| TR["Treasury (single-EOA whitelist)"]
    ORCH -.->|"10% (20K) permanently trapped (no withdraw!)"| DAO["SimpleDAO [SEC-PSD-02: 1-wei Sybil + No-Op]"]
    ORCH -.->|"10% (20K) single-hash Merkle"| AIR["MerkleAirdrop (un-timelocked root update)"]
    TOK -.->|"0% ABI Registered [SEC-PSD-04]"| ABI["blockchain-abi / shared-contracts / dao-governance"]
```

### 2.2 On-Chain Execution, Custody & ABI Verification Sequence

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

## 3. Codebase Anatomy & Complete Exported Symbols Matrix

### 3.1 Verified Repository Directory Layout

```text
token-psd/
├── .github/
│   ├── CODEOWNERS                      # Canonical @hosseinqadiri ownership
│   └── workflows/metarang-core.yml     # ci-actions@v2 caller (ai-spec-gate.needs drift -> SEC-PSD-04)
├── PSD.sol                             # 343-LOC monolith (6 contracts: ParadiasToken, LinearVesting, Treasury, SimpleDAO, MerkleAirdrop, ParadiasSupplyChain)
├── README.md                           # 7-language synchronized documentation
└── [MISSING] LICENSE, foundry.toml, package.json, test/  # Tracked in SEC-PSD-04 & MR-PSD-01/02
```

### 3.2 Complete Exported Contracts, Functions & Symbols (AST Ground-Truth)

Full `24`-entry AST symbol snapshot archived in `WORLD-OF-METARANG/code-graph/snapshots/repos/token-psd.symbols.json`:

| Symbol / Contract / Artifact | Kind | Source File & Line |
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

## 4. Contracts, Tokenomics & 3-Way ABI Parity Verification

### 4.1 Cross-Repository Contract, Tokenomics & ABI Parity Matrix

| Contract / Peer Surface | Interface / Specification | Audit Verification Status (`AUDIT-v2026.12.19-R3`) |
| :--- | :--- | :--- |
| `ParadiasSupplyChain` (`PSD.sol:265-343`) | Single-tx factory allocating `50%` Vesting / `30%` Treasury / `10%` DAO / `10%` Airdrop | CRITICAL (`SEC-PSD-01`: 100% constructor revert, `20,000` PSD trapped in DAO, all 4 child owners locked) |
| `SimpleDAO` (`PSD.sol:145-216`) | Governance voting & proposal execution | CRITICAL (`SEC-PSD-02`: 1-wei Sybil / flash-loan infinite vote attack, 0 quorum, no-op `executeProposal()`) |
| `ParadiasToken` (`PSD.sol:14-29`) | Fixed `200,000 * 1e18` PSD governance token (18 decimals) | HIGH (`SEC-PSD-03`: burn-and-remint inflation by single EOA `owner`; misspelled `'Paradias Supply Chain'`; not Soulbound) |
| `LinearVesting` / `Treasury` / `MerkleAirdrop` | Vesting, whitelisted vault, Merkle claim | HIGH (`SEC-PSD-03`: raw `transferFrom`, missing zero-address checks, single-hash leaf, instant root overwrite) |
| `blockchain-abi` & `shared-contracts` | Arbitrum One (`42161`) ABI registry | ABSENT (`0%` — zero PSD contracts registered in `blockchain-abi`, `shared-contracts`, or `shared-sdk`) |
| `dao-governance` (`REPO-037`) | MetaRang DAO Governor / Timelock peer | DISCONNECTED (`SimpleDAO` stub has zero integration with `dao-governance`) |

### 4.2 Canonical Integration, Verification & ABI Usage Snippet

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

## 5. Exact Install, Sync, Build & Local Verification Commands

```bash
# 1. Inspect monolithic contract inventory & line count
wc -l PSD.sol && grep -n "^contract " PSD.sol

# 2. Verify repository file inventory (4 tracked files on origin/main, 0 tests, 0 LICENSE)
git ls-files

# 3. After MR-PSD-01-CONTRACT-REWRITE scaffolds Foundry + modular src/ contracts:
# forge build --sizes && forge test -vvv && slither src/ --fail-high
```

---

## 6. Environment, Network (`42161`) & Security Configuration Matrix

| Config Key / Parameter | Scope / Network Plane | Operational Role & Security Boundary |
| :--- | :--- | :--- |
| `MAX_SUPPLY` | `PSD.sol:15` (`200_000 * 1e18`) | 18-decimal cap; compromised by `mint()` re-minting burned tokens (`SEC-PSD-03`). |
| `Allocations` | `PSD.sol:291-315` (`50/30/10/10%`) | `100K` Vesting, `60K` Treasury, `20K` DAO (permanently trapped!), `20K` Airdrop. |
| `Build / RPC Config` | ABSENT (`SEC-PSD-04`) | No `foundry.toml`, `hardhat.config.js`, `.env.example`, or Arbitrum One (`42161`) configuration exists yet. |
| `LICENSE` | MISSING (`SEC-PSD-04`) | Must add `AGPL-3.0-only` `LICENSE` aligned with `WORLD-OF-METARANG` constitutional standard. |

---

## 7. Zero-Override 4-Gate `ci-actions@v2` Governance & Active Audit Findings

### 7.1 Four Mandatory Zero-Override CI/CD Hard Gates

| Hard Gate | Reusable Workflow (`ci-actions@v2`) | Deterministic Enforcement Scope |
| :--- | :--- | :--- |
| Gate 1: `governance` | `reusable-pr-governance.yml@v2` | Validates Conventional Commit PR title, `Signed-off-by` DCO footer, `Citizen-ID` (`HM-\d{4,10}`), `Task-UID`, and `Closes WORLD-OF-METARANG/<repo>#<num>` linkage. |
| Gate 2: `auto-ci` + `domain-pr-gates` | `reusable-auto-ci.yml@v2` & `reusable-domain-pr-gates.yml@v2` | Executes stack detection, Foundry/Solidity/Node/JSON verification, ABI schema checks, and strict LF line-ending validation. |
| Gate 3: `security-gate` | `reusable-security-gate.yml@v2` | Runs Gitleaks secret scanning, Semgrep SAST, Trivy dependency/CVE scanning, 40-char Action SHA pinning enforcement, and AI Red-Team audit under Zero-Override policy. |
| Gate 4: `ai-spec-gate` | `reusable-ai-spec-gate.yml@v2` | Audits line-by-line PR diff compliance against the linked `task-hub` mandatory specification and bilingual `docs/tasks/<TASK-UID>/README.md` handoff deliverable. |

### 7.2 Active Smart-Contract, `sharp-edges`, `insecure-defaults` & CI Watchlist (`AUDIT-v2026.12.19-R3`)

| Finding ID | Severity | File:Line Anchor & Commit Attribution | Verified Forensic Evidence & Impact |
| :--- | :---: | :--- | :--- |
| `SEC-PSD-01` | **CRITICAL** | `PSD.sol:280-325` (`18da8dfd | 2026-07-25 | Parsa.Rad | Update and rename PSD.sol.txt to PSD.sol`) | **100% un-deployable `ParadiasSupplyChain` constructor, permanently locked `20,000` PSD DAO allocation & child-contract ownership lockout** — `ParadiasSupplyChain` constructor deploys `new ParadiasToken(initialOwner)` (minting all `200,000 * 1e18` PSD to `initialOwner`), then calls `token.approve(address(this), vestingAmount)`, `new LinearVesting(...)` (which calls `transferFrom(msg.sender, ...)` from `ParadiasSupplyChain` with `0` balance and `0` allowance — guaranteed revert!), and `token.transfer(...)` from `address(this)`. Furthermore, `token.transfer(address(dao), daoAmount)` permanently traps `20,000` PSD (`10%`) inside `SimpleDAO` (no withdrawal function exists), and all 4 sub-contracts assign `Ownable(msg.sender)` to `ParadiasSupplyChain`, which has zero admin proxy functions — permanently bricking `Treasury.setWhitelist`, `SimpleDAO.createProposal`, and `MerkleAirdrop.updateMerkleRoot`. |
| `SEC-PSD-02` | **CRITICAL** | `PSD.sol:145-216` (`18da8dfd | 2026-07-25 | Parsa.Rad | Update and rename PSD.sol.txt to PSD.sol`) | **`SimpleDAO` 1-wei Sybil / flash-loan infinite vote multiplication, missing `proposalId` check, zero quorum & no-op execution** — `SimpleDAO.vote()` checks only `token.balanceOf(msg.sender) > 0` (line 186) and increments `p.forVotes++` / `p.againstVotes++` without `ERC20Votes` historical snapshots, token locking, or `proposalId` bounds validation. An attacker with `1 wei` of PSD can relay it across arbitrary newly created addresses in a single transaction to fabricate unlimited votes. `executeProposal()` enforces zero quorum and performs no on-chain state execution beyond `p.executed = true`. |
| `SEC-PSD-03` | **HIGH** | `PSD.sol:14-29, 62, 109-136, 220-261` (`18da8dfd | 2026-07-25 | Parsa.Rad | Update and rename PSD.sol.txt to PSD.sol`) | **Burn-and-remint inflation loop, raw `transferFrom`, single-EOA `Ownable` custody & single-hash `MerkleAirdrop` root overwrite** — `ParadiasToken` mints `100%` of `MAX_SUPPLY` in constructor yet exposes `mint()` checking `totalSupply() + amount <= MAX_SUPPLY`, allowing the single EOA `owner` to re-mint tokens whenever holders call `burn()` (`ERC20Burnable`). `LinearVesting` constructor (line 62) uses raw `transferFrom` instead of `safeTransferFrom`; `Treasury` (line 109) and `MerkleAirdrop` (line 230) lack `_token != address(0)` checks; `MerkleAirdrop` uses single-hash `keccak256(abi.encodePacked(msg.sender, amount))` without `chainid`/`address(this)` domain separation and permits instant un-timelocked `updateMerkleRoot()`. |
| `SEC-PSD-04` | **HIGH** | `PSD.sol:1,18; README.md:6,182; .github/workflows/metarang-core.yml:34` (`18da8dfd | 2026-07-25 | Parsa.Rad; 886bf5c9 | 2026-07-28 | Parsa.Rad; fcaa2d76 | 2026-12-17 | hosseinqadiri`) | **Zero test suite, zero build/dependency manifest, missing `LICENSE`, misspelled token name, zero ABI registration & CI queue violation** — Repository contains only 4 tracked files with `0` unit tests (contradicting fake `Tests-Passing` badge in `README.md:6`), no `foundry.toml` or `package.json`, no `LICENSE` file (contradicting `README.md:182` and org `AGPL-3.0-only` standard), misspelled `'Paradias Supply Chain'` ERC-20 name, zero ABI entry in `blockchain-abi`, and `metarang-core.yml:34` setting `ai-spec-gate.needs: [governance]` instead of `[governance, security-gate]`. |

---

## 8. `task-hub` Issue-First Workflow, XP Attribution & 5 Governance Vaults

Every smart-contract, DeFi script, ABI, or documentation change across the 40-repository **World of MetaRang** ecosystem follows a strict single-point-of-entry lifecycle governed by `WORLD-OF-METARANG/task-hub`. Direct pushes to `main` are strictly forbidden. Contributors resolve an approved `Task-UID` under `task-hub`, attach the target repository sub-issue via GitHub's native Sub-Issues API before pushing any branch, sign every commit with DCO (`git commit -s`), document deliverables in bilingual `docs/tasks/<TASK-UID>/README.md`, and open a Pull Request using the 4-section bilingual XP Ledger template. Upon squash-merge, `task-hub` computes verified engineering XP, updates the contributor's verifiable international open-source resume, and broadcasts a signed 11-field receipt to the repository's Bale working group.

**Synchronized 5-Vault Governance Archive (`AUDIT-v2026.12.19-R3` · `37/40` Coverage):**
- **Vault 1 (`audit-engine`):** `catalog/blockchain-cryptography/token-psd/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`v2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/token-psd.symbols.json` (`24` entries)
- **Vault 3 (`repo-topology`):** `topology/agents-guides/token-psd.GEMINI.md` (mirrored to root `GEMINI.md`)
- **Vault 4 (`executive-specs`):** `architecture/dossiers/blockchain-cryptography/token-psd-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/token-psd.md` (`Schema.org/SoftwareSourceCode`)

---

<!-- METARANG-GOV-GRAPH:START -->
## Live Governance, Cross-Repo Topology & Master Sheet Graph

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **Canonical Role & Layer:** `token-psd` · `blockchain` / `blockchain-cryptography` (`ci_profile: solidity-foundry`) — Arbitrum Solidity ERC-20 PSDToken (2B max supply) sovereign utility token | قرارداد هوشمند توکن PSD روی آربیتروم با سقف عرضه ۲ میلیارد
- **GOV-STAGE-11 Delivery Route:** Direct governance-gated `PR -> main` (`dokploy_stage_enabled: false`)
- **Governance Control Plane:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Living Constitution `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Upstream Providers:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **Downstream Consumers (`LOCKSTEP` Peers):** None (independent leaf/control-plane node)
- **Cataloged Core Algorithms (`GOV-ALGO-10`):** [`ALG-TOK-03`](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/PSD.sol#L66-L74) (releasableAmount) · [Central Registry](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Live 10-Tab Master Google Sheet (Public Commenter Deep-Links):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
