# Portfolio of Audits & Responsible Disclosures

## About Me

I'm a cybersecurity professional with 3+ years of experience, focused on Web3 and blockchain security for the past two years. I specialize in auditing smart contracts and assessing the security of blockchain products.

I audit Solidity and Rust contracts across both EVM and non-EVM chains, with deep focus on **Ethereum** and **Solana**. Beyond smart contracts, I assess Web2 threats affecting blockchain systems, wallet extensions, backend infrastructure, and hybrid Web2/Web3 solutions — including **protocol-level review of L1 node clients, VM built-ins, and consensus code**.

Currently working as a **Smart Contract Auditor at [BlockApex](https://blockapex.io)**.

### At a glance

- **20+ protocols audited** across Solidity/EVM, Rust/Solana, Rust/NEAR, Substrate, and Go-based L1s
- **4 accepted security advisories in Klever (klever-go) blockchain core** — 1 Critical, 3 High — [fixed in v1.7.20](https://github.com/klever-io/klever-go/releases/tag/v1.7.20)
- **Hackathon winner** — REDACTED 2025 (Web2 security issues in Web3)
- **Public contest** — 13th place on ColorPool (Cantina): 1 High, 3 Medium
- **30+ responsible disclosures** to companies including Apple (BeatsByDre), Steam, eBay, DJI, OnePlus, Opera, VMware, and Unity

**For private audits and Penetration testing:**
[Twitter @0xabdullahx0](https://x.com/0xabdullahx0) · [LinkedIn](https://www.linkedin.com/in/mabdullah97/) · [Book a Call](https://calendly.com/mabdullah22)

---

## Blockchain Core & VM Disclosures

> Vulnerabilities found in L1 node client internals — VM built-in functions, native KApps, consensus, and indexing. All reported through coordinated disclosure, accepted by the vendor, and patched.

---

### Polkadot() - Rust L1 · July 2026
A DOS issue pertaining to eth-rpc was reported where single unauthenticated request could exhaust the memory of the eth-rpc adapter. The issue was fixed in https://github.com/paritytech/polkadot-sdk/pull/12547

|Severity|Component|Issue & Impact|
|----------|----------|-----------|
| High (Downgraded to Low due to Off-chain component)| eth-rpc | eth_feeHistory placed no bound on the length of rewardPercentiles, so a single unauthenticated request could exhaust the memory of the eth-rpc adapter.|

---

### Klever (`klever-go`) — Go L1 · July 2026

Four issues in the Klever node client, all **fixed in [v1.7.20](https://github.com/klever-io/klever-go/releases/tag/v1.7.20)** (affected: `<= v1.7.19`). Each was submitted with an executable Go PoC test proving harm, plus a fix recommendation.

| Advisory | Severity | Component | Issue & Impact |
|----------|----------|-----------|----------------|
| [GHSA-97cv-x867-6xhm](https://github.com/klever-io/klever-go/security/advisories/GHSA-97cv-x867-6xhm) | **Critical** | VM built-in (`kleverUpdateAccountPermission.go`) | Authorization performed against the attacker-controlled `RecipientAddr` instead of the authenticated `CallerAddr`. A permissionlessly deployed contract could rewrite the permission set of **any account with configured permissions** (every multisig/advanced-permission account) — no keys or victim signatures required — resulting in full account takeover and theft or permanent lock of all assets. |
| [GHSA-26r5-4mm2-px5c](https://github.com/klever-io/klever-go/security/advisories/GHSA-26r5-4mm2-px5c) | **High** | Native marketplace KApp (`core/kapp/market`) | "Zombie order" theft — `Buy` lacked the `IsClaimed` guard enforced by `Claim` and `CancelOrder`, and the early seller-accept settle path never reset `EndTime`. A settled order stayed indistinguishable from a live one; subsequent bidders were debited in full, could neither claim nor cancel, and their funds were permanently lost while the attacker siphoned the prior bid. |
| [GHSA-7c7c-373r-gfjj](https://github.com/klever-io/klever-go/security/advisories/GHSA-7c7c-373r-gfjj) | **High** | Elasticsearch indexer (`indexer/common.go`) | On-chain account names were spliced unescaped into the ES `_bulk` painless script. A single cheap `SetAccountName` transaction could break batch indexing (stale explorer data) or, via a sacrificial-op construction, achieve **arbitrary document create/overwrite/delete across every indexer index** — forging transactions, balances, blocks, and governance proposals for anyone trusting the explorer/API. Payload lives in replicated state, so it re-fires on any future re-index. |
| [GHSA-9wh6-9hq7-9688](https://github.com/klever-io/klever-go/security/advisories/GHSA-9wh6-9hq7-9688) | **High** | Consensus / validators (`core/kapp/validators`) | Runtime validator registration accepted a 96-byte BLS public key with no curve check, no prime-order subgroup check, and no proof-of-possession (`CheckPublicKeyValid` ran only at genesis). For the cost of minimum stake, an attacker could poison every consensus round containing that validator — sustained liveness degradation, and a full chain halt where the consensus group equals the eligible set. |

---

## Audit Reports

> Audits grouped by ecosystem. Private engagements are marked **Private** (report under NDA).

### Solana (Rust)

| Protocol | Audit Report |
|----------|--------------|
| Ensofi — DeFi Lending / Borrowing | [Audit Report](https://github.com/BlockApex/Audit-Reports/blob/master/Final%20Audit%20Report%20EnsoFi%20Lending.pdf) |
| Popfi — DeFi Perpetual DEX | [Audit Report](https://github.com/BlockApex/Audit-Reports/blob/master/Popfi%20Solana%20Final%20Audit.pdf) |
| Stakera — Lottery Protocol | [Audit Report](https://github.com/BlockApex/Audit-Reports/blob/master/Stakera%20Solana%20Final%20Audit%20Report.pdf) |
| Pumpkin.fun | [Audit Report](https://github.com/BlockApex/Audit-Reports/blob/master/Pumpkin.fun%20Final%20Audit%20Report%20%7C%20BlockApex.pdf) |
| Alethai.ai — pump.fun clone for AI agents | Private |
| Enjoyoors | Private |
| Zynk Labs | Private |
| American.fun | Private |

### EVM (Solidity)

| Protocol | Audit Report |
|----------|--------------|
| Amet Finance — Zero Coupon Bonds Issuance Protocol | [Audit Report](https://github.com/BlockApex/Audit-Reports/blob/master/Amet%20Finanace%20Final%20Audit%20Report.pdf) |
| Adot Finance — Bridge & NFT Marketplace on LightLink | [Audit Report](https://github.com/BlockApex/Audit-Reports/blob/master/ADOT%20Finance-%20Final%20Audit%20Report.pdf) |
| Toucan LightLink — Cross-Chain Governance & LayerZero OFTs | Private |
| Dorafactory (Dora Bridge) | Private |
| Livaat Metaverse | Private |
| Sonex | Private |
| TokenMetrics (TMAI) — Ethereum | Private |

### Other L1s / Non-EVM

| Protocol | Type | Audit Report |
|----------|------|--------------|
| Klever Blockchain (`klever-go`) — core, VM built-ins & consensus | Go | [4 accepted advisories](#klever-klever-go--go-l1--july-2026) (1 Critical, 3 High) |
| Axone Blockchain — AI orchestration | Go | [Audit Report](https://github.com/BlockApex/Audit-Reports/blob/master/Axone%20Blockchain%20-%20Final%20Audit%20Report.pdf) |
| ScriptTv — L1 Blockchain | Geth (Golang) | [Audit Report](https://github.com/BlockApex/Audit-Reports/blob/master/ScripTV%20Blockchain%20Audit%20Report.pdf) |
| Metapool | Rust, NEAR | [Audit Report](https://github.com/BlockApex/Audit-Reports/blob/master/Metapool%20NEAR%20Audit%20Report.pdf) |
| Polymesh | Substrate, L1 | Private |

### Infrastructure & Web2 / Web3 Hybrid

| Target | Type | Audit Report |
|--------|------|--------------|
| LightLink Bridge | Backend (WhiteBox Review) | [Audit Report](https://github.com/BlockApex/Audit-Reports/blob/master/Lightlink%20Bridge%20WhiteBox%20Review%20.pdf) |
| Stashed Wallet Extension | Chrome Wallet Extension (Pentest) | [Audit Report](https://github.com/BlockApex/Audit-Reports/blob/master/Stashed%20Wallet%20Extension%20%20Peneting%20Report%20%20Report%20%232.pdf) |
| Confidential — Hybrid Derivatives Exchange | Pentest | Private |

---

## Public Contests

| Date | Platform | Protocol | Position | Findings |
|------|----------|----------|----------|----------|
| Mar 2025 | Cantina | [ColorPool](https://cantina.xyz/competitions/7db75599-9dad-40aa-9fc7-e879803eea2b/leaderboard) | 13th | 1 High, 3 Medium |

---

## Hackathons

| Event | Submission | Result |
|-------|------------|--------|
| REDACTED (2025) | [Overlooked Web2 Vulnerabilities in the Web3 Realm](https://vigorous-clover-064.notion.site/Overlooked-web2-vulnerabilities-in-web3-Realm-1e5c1cbcc8e18046ba2cda9189deba0d) | 🏆 Winner — [Announcement](https://www.helius.dev/blog/redacted-hackathon-winners#guvenkaya-web2-security-issues-in-web3-5000) |

## Certifications
|Certification|Credentials|
|-------|------------|
|OSCP/OSCP+| https://credentials.offsec.com/profile/muhammadabdullah233831/wallet|

---

## Blog Posts

- [How a 100 USDT Position Generated $3.9M in Volume and Left Bad Debt on the Protocol](https://medium.com/@mahitman1/how-a-100-usdt-position-generated-3-9m-in-volume-and-left-bad-debt-on-the-protocol-f70c55a01baa)
- [Lessons from Auditing a Pump.fun Clone](https://medium.com/@mahitman1/lessons-from-auditing-a-pump-fun-clone-4c8a890d536a)
- [From Opportunity to Threat: My Encounter with a Blockchain Job Scam](https://medium.com/@mahitman1/from-opportunity-to-threat-my-encounter-with-a-blockchain-job-scam-9e0457754298)
- [How I Stopped a Wallet Hack and Got Almost Nothing](https://medium.com/@mahitman1/how-i-stopped-a-wallet-hack-and-got-almost-nothing-68babd824854)

---

## Responsible Disclosures

### Web3 / Crypto

| Issue | Company | Status |
|-------|---------|--------|
| Account takeover via VM built-in permission handler | Klever | [GHSA-97cv-x867-6xhm](https://github.com/klever-io/klever-go/security/advisories/GHSA-97cv-x867-6xhm) — Fixed (Critical) |
| Zombie-order theft in native marketplace `Buy` | Klever | [GHSA-26r5-4mm2-px5c](https://github.com/klever-io/klever-go/security/advisories/GHSA-26r5-4mm2-px5c) — Fixed (High) |
| Elasticsearch bulk injection via on-chain account name | Klever | [GHSA-7c7c-373r-gfjj](https://github.com/klever-io/klever-go/security/advisories/GHSA-7c7c-373r-gfjj) — Fixed (High) |
| Unvalidated BLS key at validator registration → consensus DoS | Klever | [GHSA-9wh6-9hq7-9688](https://github.com/klever-io/klever-go/security/advisories/GHSA-9wh6-9hq7-9688) — Fixed (High) |
| S3 bucket takeover leading to KYC information | Moneytoken | [Writeup](https://medium.com/@mahitman1/i-own-your-customers-22e965761abd) |
| Access to KYC information of a crypto exchange | Bilaxy | [Writeup](https://medium.com/@mahitman1/i-own-your-customers-22e965761abd) |
| SQL injection in Plutus.io | Plutus | [Writeup](https://medium.com/@mahitman1/hacking-a-crypto-debit-card-service-730f287aaee7) |
| SSRF leading to backend | Cargo.build | [Writeup](https://medium.com/@mahitman1/hacking-a-nft-platform-56fc59479d3b) |
| Free wallet top-up | CJDropshipping | [Writeup](https://medium.com/@mahitman1/free-wallet-topups-f814bb56640f) |
| Blind XSS in crypto exchange | Bilaxy | Acknowledged |
| Stealing user funds via CSRF | Bilaxy | Acknowledged |
| Access to KYC file of crypto exchange | Rekeningku | Acknowledged |
| Access to admin dashboard | Plutus.it | Acknowledged |
| Blind XSS in admin panel | DFlow | Acknowledged |
| SQL injection in Terravirtua | Virtua | Acknowledged |

<details>
<summary><strong>Web2 / Enterprise disclosures (click to expand)</strong></summary>

| Issue | Company | Status |
|-------|---------|--------|
| Nacos instance leading to backend keys | H&M | [Writeup](https://medium.com/@mahitman1/how-i-found-a-goldmine-but-got-no-gold-e912a89fa522) |
| Access to air conditioning panels | H&M | [Writeup](https://medium.com/@mahitman1/how-attacker-could-have-suffocated-the-company-staff-37a6b7192f12) |
| Access to multiple instances of 204 Netman | H&M | Acknowledged |
| XSS in BeatsByDre (Apple acquisition) | BeatsByDre | [Writeup](http://exploiting365.blogspot.com/2016/03/xss-in-beatsbydrecom.html) |
| XSS in Steam | Steam | [Writeup](http://exploiting365.blogspot.com/2016/03/xss-in-steamcommunity.html) |
| XSS in Apptentive | Apptentive | [Writeup](http://exploiting365.blogspot.com/2016/03/cross-site-scripting-xss-in-apptentive.html) |
| XSS in Hackpad | Dropbox | [Writeup](http://exploiting365.blogspot.com/2015/09/cross-site-scripting-in-hackpad.html) |
| XSS in eBay | eBay | [HOF](https://pages.ebay.com/securitycenter/security_researchers_acknowledgements.html) |
| XSS in Opera.com | Opera | [HOF](https://blogs.opera.com/security/2014/01/thanks-researchers-2014/) |
| XXE in Solaredge.com | SolarEdge | [HOF](https://www.solaredge.com/bug-bounty-leaderboard) |
| Access to Redis instance | Silvergoldbull | Acknowledged |
| Subdomain takeover | Silvergoldbull | Acknowledged |
| CSRFs in Skypixel.com | DJI | Acknowledged |
| RCE in Cybozu.co.jp | Cybozu | Acknowledged |
| Blind XSS in OnePlus | OnePlus | Acknowledged |
| Directory traversal in OnePlus | OnePlus | Acknowledged |
| Misconfigured S3 bucket | Sphero | Acknowledged |
| Account takeover using CSRF | Sphero | Acknowledged |
| Subdomain takeover | Sphero | Acknowledged |
| XSS in Unity3d.com | Unity | Acknowledged |
| XSS in Vmware.com | VMware | Acknowledged |
| Log4j in TCL | TCL | Acknowledged |
| Nacos panel misconfiguration leading to credentials | TCL | Acknowledged |

</details>
