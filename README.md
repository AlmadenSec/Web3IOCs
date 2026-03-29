# Web3IOCs

A structured dictionary of Indicators of Compromise (IOCs) for detecting malicious activity across blockchain and Web3 environments. Designed for security analysts, threat intelligence teams, and on-chain monitoring systems.

## Contents

| File | Description |
|------|-------------|
| `IOC_Dictionary.md` | Definitions and detection guidance for 10 IOC categories |

## IOC Categories

| # | Category | Description |
|---|----------|-------------|
| 1 | **Wallet Addresses** | Accounts linked to phishing, ransomware, or sanctions violations |
| 2 | **Smart Contract Addresses** | Contracts with malicious code, honeypots, or rug pull mechanisms |
| 3 | **Transaction Pattern Analysis** | Behavioral signatures for wash trading, Sybil attacks, and laundering |
| 4 | **Domain & URL Analysis** | Phishing sites, fake exchanges, and malware-serving domains |
| 5 | **Token/Asset Security** | ERC-20 tokens with hidden minting, blacklists, or economic exploits |
| 6 | **NFT Collection Verification** | Stolen artwork, counterfeit collections, fraudulent metadata |
| 7 | **Cross-Chain Activity Tracking** | Multi-chain address correlations for illicit fund movement |
| 8 | **Social Engineering Detection** | Phishing campaigns, impersonation, and coordinated manipulation |
| 9 | **Infrastructure Analysis** | Hosting, DNS, and server configs supporting malicious operations |
| 10 | **File Hash Verification** | Malware signatures and compromised checksums for wallets and dApps |

## Data Sources & Tools

| Category | Sources / Tools |
|----------|----------------|
| Wallet screening | Chainalysis, Elliptic, OFAC SDN List |
| Contract analysis | Slither, Rugpull.wtf |
| Domain reputation | VirusTotal, PhishTank |
| Token analysis | Token Sniffer |
| Transaction patterns | ML on temporal patterns and address interaction graphs |
| NFT provenance | Art recognition AI, metadata provenance tracking |

## Implementation Priority

**Tier 1 — Core Screening**
Wallet address and smart contract screening

**Tier 2 — Behavioral Detection**
Domain analysis and transaction pattern detection

**Tier 3 — Specialized Monitoring**
NFT verification, cross-chain tracking, infrastructure analysis, and file hash validation — implemented per use case

## Related

See [Web3Behaviors](https://github.com/0xAlmadenCapMgmt/Web3Behaviors) for the behavioral threat taxonomy these IOCs map to.

## License

Public repository — see LICENSE for details.
