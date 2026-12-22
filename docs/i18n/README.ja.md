<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 4ea92298dec9 -->
<div dir="ltr" lang="ja-JP" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / token-psd" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/token-psd" />
  <meta itemprop="programmingLanguage" content="Solidity ^0.8.20 (OpenZeppelin ERC20, ERC20Burnable, Ownable, ReentrancyGuard, SafeERC20, MerkleProof) — zero build/test framework committed" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ja-JP" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**公式言語 (7/7):** [English](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/docs/i18n/README.ja.md)
> **Governance Role (`blockchain-cryptography` · `REPO-032`):** **メタラング・メタバース (MetaRang)** の基本ガバナンストークンリポジトリ (`REPO-032`、`PSD`)。現在はわずか `4` ファイルと 6 コントラクトを単一ファイルにまとめた `343` 行の `PSD.sol` のみを含みます。**メインネット配備禁止:** `sharp-edges` および Solidity フォレンジック監査により **2 件の CRITICAL ブロッカー** が判明しました: (1) `SEC-PSD-01` — `ParadiasSupplyChain` コンストラクタは全 `200,000` PSD を `initialOwner` へ発行した直後に残高 0 の `address(this)` から承認・送金を行うため 100% Revert し、さらに `SimpleDAO` 内の `20,000` PSD (`10%`) を永久ロックし 4 子コントラクトの所有権も永久喪失します。(2) `SEC-PSD-02` — `SimpleDAO.vote()` は `ERC20Votes` スナップショットも定足数もなく `1 wei` で無限 Sybil/フラッシュローン投票が可能です。加えて `SEC-PSD-03`（バーン後再ミント等）および `SEC-PSD-04`（テスト 0 件、`LICENSE` 欠落、ABI 未登録）の全面再設計（`MR-PSD-01-CONTRACT-REWRITE`）が必須です。
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / token-psd` (PSD ガバナンストークン単一コントラクト — フォレンジック監査および重大脆弱性是正憲章)

**メタラング・メタバース (MetaRang)** の基本ガバナンストークンリポジトリ (`REPO-032`、`PSD`)。現在はわずか `4` ファイルと 6 コントラクトを単一ファイルにまとめた `343` 行の `PSD.sol` のみを含みます。**メインネット配備禁止:** `sharp-edges` および Solidity フォレンジック監査により **2 件の CRITICAL ブロッカー** が判明しました: (1) `SEC-PSD-01` — `ParadiasSupplyChain` コンストラクタは全 `200,000` PSD を `initialOwner` へ発行した直後に残高 0 の `address(this)` から承認・送金を行うため 100% Revert し、さらに `SimpleDAO` 内の `20,000` PSD (`10%`) を永久ロックし 4 子コントラクトの所有権も永久喪失します。(2) `SEC-PSD-02` — `SimpleDAO.vote()` は `ERC20Votes` スナップショットも定足数もなく `1 wei` で無限 Sybil/フラッシュローン投票が可能です。加えて `SEC-PSD-03`（バーン後再ミント等）および `SEC-PSD-04`（テスト 0 件、`LICENSE` 欠落、ABI 未登録）の全面再設計（`MR-PSD-01-CONTRACT-REWRITE`）が必須です。

> **セキュリティおよび公開リポジトリに関する注意:** 秘密鍵、シードフレーズ、本番RPCキー、`.env` シークレット、未暗号化の認証情報を公開ブランチ・Issue・Pull Requestにコミットしないでください。スマートコントラクトやDeFiの脆弱性は `SECURITY.md` に従い非公開で報告してください。

---

## 1. アーキテクチャ上の役割と4次元ガバナンス分類 (4D Taxonomy)

**メタラング・メタバース (MetaRang)** の基本ガバナンストークンリポジトリ (`REPO-032`、`PSD`)。現在はわずか `4` ファイルと 6 コントラクトを単一ファイルにまとめた `343` 行の `PSD.sol` のみを含みます。**メインネット配備禁止:** `sharp-edges` および Solidity フォレンジック監査により **2 件の CRITICAL ブロッカー** が判明しました: (1) `SEC-PSD-01` — `ParadiasSupplyChain` コンストラクタは全 `200,000` PSD を `initialOwner` へ発行した直後に残高 0 の `address(this)` から承認・送金を行うため 100% Revert し、さらに `SimpleDAO` 内の `20,000` PSD (`10%`) を永久ロックし 4 子コントラクトの所有権も永久喪失します。(2) `SEC-PSD-02` — `SimpleDAO.vote()` は `ERC20Votes` スナップショットも定足数もなく `1 wei` で無限 Sybil/フラッシュローン投票が可能です。加えて `SEC-PSD-03`（バーン後再ミント等）および `SEC-PSD-04`（テスト 0 件、`LICENSE` 欠落、ABI 未登録）の全面再設計（`MR-PSD-01-CONTRACT-REWRITE`）が必須です。

| ガバナンス次元 | コード検証済み事実値 | 正規リファレンス |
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

## 2. クロスリポジトリ構成と Arbitrum One (`42161`) トポロジ

### 2.1 リポジトリ間依存関係および影響範囲フローチャート

```mermaid
flowchart LR
    ORCH["ParadiasSupplyChain Orchestrator [SEC-PSD-01: 100% REVERT]"] -->|"mint 200K PSD to initialOwner"| TOK["ParadiasToken (ERC20 + Burnable + Ownable) [SEC-PSD-03]"]
    ORCH -.->|"50% (100K) transferFrom(0 balance) -> REVERT"| VEST["LinearVesting (raw transferFrom)"]
    ORCH -.->|"30% (60K) transfer(0 balance) -> REVERT"| TR["Treasury (single-EOA whitelist)"]
    ORCH -.->|"10% (20K) permanently trapped (no withdraw!)"| DAO["SimpleDAO [SEC-PSD-02: 1-wei Sybil + No-Op]"]
    ORCH -.->|"10% (20K) single-hash Merkle"| AIR["MerkleAirdrop (un-timelocked root update)"]
    TOK -.->|"0% ABI Registered [SEC-PSD-04]"| ABI["blockchain-abi / shared-contracts / dao-governance"]
```

### 2.2 オンチェーン実行・カストディ・ABI検証シーケンス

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

## 3. コードベース解剖と完全エクスポートシンボル一覧

### 3.1 検証済みリポジトリディレクトリ構造

```text
token-psd/
├── .github/
│   ├── CODEOWNERS                      # Canonical @hosseinqadiri ownership
│   └── workflows/metarang-core.yml     # ci-actions@v2 caller (ai-spec-gate.needs drift -> SEC-PSD-04)
├── PSD.sol                             # 343-LOC monolith (6 contracts: ParadiasToken, LinearVesting, Treasury, SimpleDAO, MerkleAirdrop, ParadiasSupplyChain)
├── README.md                           # 7-language synchronized documentation
└── [MISSING] LICENSE, foundry.toml, package.json, test/  # Tracked in SEC-PSD-04 & MR-PSD-01/02
```

### 3.2 エクスポート済みコントラクト・関数・シンボル完全表 (AST実測)

全 `24` エントリのASTシンボル・スナップショットは `WORLD-OF-METARANG/code-graph/snapshots/repos/token-psd.symbols.json` にアーカイブされています:

| シンボル / コントラクト / 成果物 | 種別 | ソースファイル・行番号 |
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

## 4. コントラクト・トケノミクス・3者間ABI整合性検証

### 4.1 クロスリポジトリ契約・トケノミクス・ABI整合性マトリクス

| コントラクト / 連携対象 | インターフェース / 仕様 | 監査検証ステータス (`AUDIT-v2026.12.19-R3`) |
| :--- | :--- | :--- |
| `ParadiasSupplyChain` (`PSD.sol:265-343`) | Single-tx factory allocating `50%` Vesting / `30%` Treasury / `10%` DAO / `10%` Airdrop | CRITICAL (`SEC-PSD-01`: 100% constructor revert, `20,000` PSD trapped in DAO, all 4 child owners locked) |
| `SimpleDAO` (`PSD.sol:145-216`) | Governance voting & proposal execution | CRITICAL (`SEC-PSD-02`: 1-wei Sybil / flash-loan infinite vote attack, 0 quorum, no-op `executeProposal()`) |
| `ParadiasToken` (`PSD.sol:14-29`) | Fixed `200,000 * 1e18` PSD governance token (18 decimals) | HIGH (`SEC-PSD-03`: burn-and-remint inflation by single EOA `owner`; misspelled `'Paradias Supply Chain'`; not Soulbound) |
| `LinearVesting` / `Treasury` / `MerkleAirdrop` | Vesting, whitelisted vault, Merkle claim | HIGH (`SEC-PSD-03`: raw `transferFrom`, missing zero-address checks, single-hash leaf, instant root overwrite) |
| `blockchain-abi` & `shared-contracts` | Arbitrum One (`42161`) ABI registry | ABSENT (`0%` — zero PSD contracts registered in `blockchain-abi`, `shared-contracts`, or `shared-sdk`) |
| `dao-governance` (`REPO-037`) | MetaRang DAO Governor / Timelock peer | DISCONNECTED (`SimpleDAO` stub has zero integration with `dao-governance`) |

### 4.2 標準統合・検証およびABI利用スニペット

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

## 5. 正確なインストール・同期・ビルド・ローカル検証コマンド

```bash
# 1. Inspect monolithic contract inventory & line count
wc -l PSD.sol && grep -n "^contract " PSD.sol

# 2. Verify repository file inventory (4 tracked files on origin/main, 0 tests, 0 LICENSE)
git ls-files

# 3. After MR-PSD-01-CONTRACT-REWRITE scaffolds Foundry + modular src/ contracts:
# forge build --sizes && forge test -vvv && slither src/ --fail-high
```

---

## 6. 環境・ネットワーク (`42161`)・セキュリティ設定マトリクス

| 設定キー / パラメータ | スコープ / ネットワーク層 | 運用上の役割とセキュリティ境界 |
| :--- | :--- | :--- |
| `MAX_SUPPLY` | `PSD.sol:15` (`200_000 * 1e18`) | 18-decimal cap; compromised by `mint()` re-minting burned tokens (`SEC-PSD-03`). |
| `Allocations` | `PSD.sol:291-315` (`50/30/10/10%`) | `100K` Vesting, `60K` Treasury, `20K` DAO (permanently trapped!), `20K` Airdrop. |
| `Build / RPC Config` | ABSENT (`SEC-PSD-04`) | No `foundry.toml`, `hardhat.config.js`, `.env.example`, or Arbitrum One (`42161`) configuration exists yet. |
| `LICENSE` | MISSING (`SEC-PSD-04`) | Must add `AGPL-3.0-only` `LICENSE` aligned with `WORLD-OF-METARANG` constitutional standard. |

---

## 7. ゼロオーバーライド4ゲート `ci-actions@v2` ガバナンスと検出済み監査項目

### 7.1 必須の4つのゼロオーバーライド CI/CD ハードゲート

| ハードゲート | 再利用ワークフロー (`ci-actions@v2`) | 決定論的強制チェック範囲 |
| :--- | :--- | :--- |
| ゲート 1: `governance` | `reusable-pr-governance.yml@v2` | Conventional Commitタイトル、DCO署名 (`Signed-off-by`)、`Citizen-ID`、`Task-UID`、`Closes WORLD-OF-METARANG/<repo>#<num>` 連携を検証。 |
| ゲート 2: `auto-ci` + `domain-pr-gates` | `reusable-auto-ci.yml@v2` および `reusable-domain-pr-gates.yml@v2` | スタック自動検出、Foundry/Solidity/Node/JSON 検証、ABIスキーマ検証、厳格なLF改行チェックを実施。 |
| ゲート 3: `security-gate` | `reusable-security-gate.yml@v2` | ゼロオーバーライド方針下でGitleaks機密スキャン、Semgrep SAST、Trivy依存関係スキャン、40文字Action SHA固定、AIレッドチーム監査を実行。 |
| ゲート 4: `ai-spec-gate` | `reusable-ai-spec-gate.yml@v2` | 連携した `task-hub` 必須仕様およびバイリンガル引継ぎ文書 `docs/tasks/<TASK-UID>/README.md` に対するPR差分の行単位監査を実行。 |

### 7.2 アクティブなスマートコントラクト・`sharp-edges`・`insecure-defaults`・CI 監視項目 (`AUDIT-v2026.12.19-R3`)

| 検出ID | 重要度 | ファイル:行アンカーとコミット帰属 | 検証済みフォレンジック証拠と影響 |
| :--- | :---: | :--- | :--- |
| `SEC-PSD-01` | **CRITICAL** | `PSD.sol:280-325` (`18da8dfd | 2026-07-25 | Parsa.Rad | Update and rename PSD.sol.txt to PSD.sol`) | **100% un-deployable `ParadiasSupplyChain` constructor, permanently locked `20,000` PSD DAO allocation & child-contract ownership lockout** — `ParadiasSupplyChain` constructor deploys `new ParadiasToken(initialOwner)` (minting all `200,000 * 1e18` PSD to `initialOwner`), then calls `token.approve(address(this), vestingAmount)`, `new LinearVesting(...)` (which calls `transferFrom(msg.sender, ...)` from `ParadiasSupplyChain` with `0` balance and `0` allowance — guaranteed revert!), and `token.transfer(...)` from `address(this)`. Furthermore, `token.transfer(address(dao), daoAmount)` permanently traps `20,000` PSD (`10%`) inside `SimpleDAO` (no withdrawal function exists), and all 4 sub-contracts assign `Ownable(msg.sender)` to `ParadiasSupplyChain`, which has zero admin proxy functions — permanently bricking `Treasury.setWhitelist`, `SimpleDAO.createProposal`, and `MerkleAirdrop.updateMerkleRoot`. |
| `SEC-PSD-02` | **CRITICAL** | `PSD.sol:145-216` (`18da8dfd | 2026-07-25 | Parsa.Rad | Update and rename PSD.sol.txt to PSD.sol`) | **`SimpleDAO` 1-wei Sybil / flash-loan infinite vote multiplication, missing `proposalId` check, zero quorum & no-op execution** — `SimpleDAO.vote()` checks only `token.balanceOf(msg.sender) > 0` (line 186) and increments `p.forVotes++` / `p.againstVotes++` without `ERC20Votes` historical snapshots, token locking, or `proposalId` bounds validation. An attacker with `1 wei` of PSD can relay it across arbitrary newly created addresses in a single transaction to fabricate unlimited votes. `executeProposal()` enforces zero quorum and performs no on-chain state execution beyond `p.executed = true`. |
| `SEC-PSD-03` | **HIGH** | `PSD.sol:14-29, 62, 109-136, 220-261` (`18da8dfd | 2026-07-25 | Parsa.Rad | Update and rename PSD.sol.txt to PSD.sol`) | **Burn-and-remint inflation loop, raw `transferFrom`, single-EOA `Ownable` custody & single-hash `MerkleAirdrop` root overwrite** — `ParadiasToken` mints `100%` of `MAX_SUPPLY` in constructor yet exposes `mint()` checking `totalSupply() + amount <= MAX_SUPPLY`, allowing the single EOA `owner` to re-mint tokens whenever holders call `burn()` (`ERC20Burnable`). `LinearVesting` constructor (line 62) uses raw `transferFrom` instead of `safeTransferFrom`; `Treasury` (line 109) and `MerkleAirdrop` (line 230) lack `_token != address(0)` checks; `MerkleAirdrop` uses single-hash `keccak256(abi.encodePacked(msg.sender, amount))` without `chainid`/`address(this)` domain separation and permits instant un-timelocked `updateMerkleRoot()`. |
| `SEC-PSD-04` | **HIGH** | `PSD.sol:1,18; README.md:6,182; .github/workflows/metarang-core.yml:34` (`18da8dfd | 2026-07-25 | Parsa.Rad; 886bf5c9 | 2026-07-28 | Parsa.Rad; fcaa2d76 | 2026-12-17 | hosseinqadiri`) | **Zero test suite, zero build/dependency manifest, missing `LICENSE`, misspelled token name, zero ABI registration & CI queue violation** — Repository contains only 4 tracked files with `0` unit tests (contradicting fake `Tests-Passing` badge in `README.md:6`), no `foundry.toml` or `package.json`, no `LICENSE` file (contradicting `README.md:182` and org `AGPL-3.0-only` standard), misspelled `'Paradias Supply Chain'` ERC-20 name, zero ABI entry in `blockchain-abi`, and `metarang-core.yml:34` setting `ai-spec-gate.needs: [governance]` instead of `[governance, security-gate]`. |

---

## 8. `task-hub` Issue-First ワークフロー・XP帰属・5大ガバナンス金庫

40リポジトリで構成される **メタラング・メタバース (MetaRang)** エコシステムにおけるすべてのスマートコントラクト、DeFiスクリプト、ABI、ドキュメント変更は `WORLD-OF-METARANG/task-hub` の単一窓口ライフサイクルに従います。`main` への直接プッシュは厳禁です。コントリビュータは承認済み `Task-UID` を取得し、ブランチプッシュ前に GitHub Sub-Issues API でサブIssueを紐づけ、全コミットに DCO (`git commit -s`) 署名を付し、`docs/tasks/<TASK-UID>/README.md` と4セクションのバイリンガルPRテンプレートで提出します。

**同期済み5大ガバナンス金庫アーカイブ (`AUDIT-v2026.12.19-R3` · `37/40` カバレッジ):**
- **Vault 1 (`audit-engine`):** `catalog/blockchain-cryptography/token-psd/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`v2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/token-psd.symbols.json` (`24` entries)
- **Vault 3 (`repo-topology`):** `topology/agents-guides/token-psd.GEMINI.md` (mirrored to root `GEMINI.md`)
- **Vault 4 (`executive-specs`):** `architecture/dossiers/blockchain-cryptography/token-psd-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/token-psd.md` (`Schema.org/SoftwareSourceCode`)

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## ライブ・ガバナンス、リポジトリ間トポロジー＆マスターシート・グラフ

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **標準ロールとアーキテクチャ層:** `token-psd` · `blockchain` / `blockchain-cryptography` (`ci_profile: solidity-foundry`) — Arbitrum Solidity ERC-20 PSDToken (2B max supply) sovereign utility token | قرارداد هوشمند توکن PSD روی آربیتروم با سقف عرضه ۲ میلیارد
- **GOV-STAGE-11 デリバリー経路:** 標準ガバナンス保護 `PR -> main` (`dokploy_stage_enabled: false`)
- **ガバナンス制御プレーン:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [リビング憲法 `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **上流プロバイダー:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **下流コンシューマー（`LOCKSTEP` ピア）:** なし（独立ノード）
- **登録済みコアアルゴリズム（`GOV-ALGO-10`）:** [`ALG-TOK-03`](https://github.com/WORLD-OF-METARANG/token-psd/blob/main/PSD.sol#L66-L74) (releasableAmount) · [中央レジストリ](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **ライブ 10 タブ Master Google Sheet（公開コメント権限ディープリンク）:** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
