# Web3 Indicators of Compromise (IOC) Dictionary

## Overview

Indicators of Compromise (IOCs) are digital forensic artifacts that suggest a security breach or malicious activity. In the Web3 context, IOCs help identify threats across blockchain networks, decentralized applications, and crypto-related infrastructure.

This dictionary provides comprehensive definitions, intelligence value, and Web3-specific applications for each IOC type in our threat intelligence registry.

---

## IOC Type 1: Wallet Addresses

### Definition
**Cryptocurrency wallet addresses** that have been identified as being involved in malicious activities such as phishing, ransomware, money laundering, or sanctions violations.

### What They Are
- Unique identifiers (public keys) for cryptocurrency accounts
- 42-character hexadecimal strings on Ethereum (0x...)
- Different formats across blockchains (Bitcoin: 1/3/bc1, Solana: base58)
- Can be EOAs (Externally Owned Accounts) or contract addresses

### Intelligence Sources
- **Chainalysis**: Commercial blockchain analytics platform
- **Elliptic**: Crypto compliance and investigation tools  
- **TRM Labs**: Transaction monitoring and risk management
- **OFAC SDN List**: US Treasury sanctions database
- **Community Reports**: ScamSniffer, MyCrypto BadHashes
- **Law Enforcement**: FBI, Europol seizure notices
- **Exchange Reports**: KYC/AML compliance data

### Why Valuable
1. **Immediate Protection**: Block transactions with known bad actors
2. **Pattern Recognition**: Identify associated addresses through clustering
3. **Compliance**: Meet regulatory requirements (AML/KYC)
4. **Risk Assessment**: Assign risk scores based on activity history
5. **Attribution**: Link addresses to real-world entities or campaigns

### Web3 Context
- **DeFi Protocols**: Block malicious users from lending/trading
- **Bridges**: Prevent cross-chain money laundering
- **DAOs**: Protect governance from Sybil attacks
- **NFT Marketplaces**: Block stolen asset trading
- **Wallets**: Warn users about dangerous counterparties

### Example Use Cases
```
✅ DEX blocks swap from sanctioned address
✅ Lending protocol rejects collateral from mixer
✅ Bridge refuses transfer to ransomware wallet
✅ DAO excludes Sybil addresses from voting
```

---

## IOC Type 2: Smart Contract Addresses

### Definition
**Smart contract addresses** that contain malicious code, vulnerabilities, or have been used in attacks such as rug pulls, honeypots, or exploit contracts.

### What They Are
- Deployed bytecode at specific blockchain addresses
- Immutable code (unless proxy/upgradeable patterns)
- Can be tokens, DeFi protocols, NFT collections, or utilities
- Deterministic addresses (CREATE2) or nonce-based (CREATE)

### Intelligence Sources
- **Static Analysis Tools**: Slither, Mythril, Securify
- **Audit Firms**: ConsenSys Diligence, Trail of Bits, OpenZeppelin
- **Vulnerability Databases**: SWC Registry, DeFiHacks
- **Bug Bounty Platforms**: Immunefi, HackerOne
- **Community Detection**: Rugpull.wtf, DeFiSafety scores
- **Formal Verification**: Certora, Runtime Verification

### Why Valuable
1. **Prevent Losses**: Block interaction with honeypots/rug pulls
2. **Vulnerability Management**: Track known exploitable contracts
3. **Code Quality Assessment**: Rate security of smart contracts
4. **Audit Status**: Verify professional security reviews
5. **Pattern Detection**: Identify common malicious code patterns

### Web3 Context
- **DeFi Integration**: Only allow audited token contracts
- **Wallet Protection**: Warn about interacting with honeypots
- **Exchange Listings**: Verify token contract security
- **Insurance**: Assess smart contract risk for coverage
- **Developer Tools**: IDE warnings for dangerous patterns

### Contract Threat Types
```solidity
🔴 HONEYPOT: Allows buying but blocks selling
🔴 RUG_PULL: Hidden functions to drain liquidity
🔴 FAKE_TOKEN: Impersonates legitimate projects
🔴 VULNERABLE_DEFI: Known exploitable vulnerabilities
🔴 MALICIOUS_LOGIC: Hidden backdoors or logic bombs
🔴 UNVERIFIED_SOURCE: Bytecode without source code
```

---

## IOC Type 3: Transaction Pattern Analysis

### Definition
**Behavioral patterns** in blockchain transactions that indicate malicious activity such as money laundering, wash trading, Sybil attacks, or coordination between addresses.

### What They Are
- Temporal patterns in transaction timing
- Value transfer patterns and amounts
- Address interaction networks and clustering
- Gas usage patterns and optimization techniques
- Cross-chain coordination patterns

### Intelligence Sources
- **Blockchain Analytics**: On-chain transaction graph analysis
- **Machine Learning Models**: Pattern recognition algorithms  
- **Heuristic Rules**: Known money laundering techniques
- **Network Analysis**: Graph theory applied to transactions
- **Timing Analysis**: High-frequency trading detection
- **Cross-Chain Tracking**: Multi-blockchain correlation

### Why Valuable
1. **Behavioral Detection**: Identify malicious actors by behavior
2. **Early Warning**: Detect attacks before completion
3. **Attribution**: Link seemingly unrelated addresses
4. **Compliance**: Detect AML violations automatically
5. **Fraud Prevention**: Identify wash trading and manipulation

### Web3 Context
- **DEX Protection**: Detect sandwich attacks and MEV
- **Gaming**: Identify bot networks and cheating
- **Governance**: Prevent coordinated voting attacks
- **DeFi**: Detect flash loan attacks and arbitrage abuse
- **NFT Markets**: Identify wash trading to inflate prices

### Detected Patterns
```
🚨 DUSTING_ATTACK: Small amounts to many addresses
🚨 SYBIL_NETWORK: Coordinated multi-address control
🚨 WASH_TRADING: Circular transaction patterns
🚨 LAYERING: Complex chains to obscure origin
🚨 RAPID_WITHDRAWAL: Sign of imminent rug pull
🚨 MIXER_USAGE: Privacy coin interaction patterns
```

---

## IOC Type 4: Domain & URL Analysis

### Definition
**Web domains and URLs** used in phishing attacks, fake wallet sites, fraudulent exchanges, or malware distribution targeting cryptocurrency users.

### What They Are
- Domain names and full URLs
- Typosquatting variations of legitimate sites
- Newly registered domains with suspicious patterns
- Domains with malicious SSL certificates
- URLs in phishing emails and social media

### Intelligence Sources
- **Domain Reputation Services**: VirusTotal, URLScan.io
- **Phishing Databases**: PhishTank, OpenPhish
- **DNS Intelligence**: Passive DNS databases
- **Certificate Transparency**: CT logs for SSL analysis
- **WHOIS Data**: Registration information analysis
- **Web Crawling**: Automated content analysis

### Why Valuable
1. **User Protection**: Block access to phishing sites
2. **Wallet Security**: Prevent seed phrase theft
3. **Brand Protection**: Detect impersonation attempts
4. **Early Detection**: Find threats before widespread use
5. **Attribution**: Link domains to threat actors

### Web3 Context
- **Browser Wallets**: Built-in phishing protection
- **DApp Stores**: Verify legitimate application domains
- **Community Protection**: Share threat intelligence
- **Exchange Security**: Block withdrawal to phishing sites
- **Educational Platforms**: Teach users about domain spoofing

### Domain Threat Types
```
🌐 PHISHING: Fake wallet connection sites
🌐 MALWARE_DISTRIBUTION: Downloads malicious software
🌐 FAKE_EXCHANGE: Impersonates trading platforms
🌐 FAKE_WALLET: Mimics wallet providers
🌐 FAKE_AIRDROP: Fraudulent token distribution
🌐 TYPOSQUATTING: Similar domains to legitimate sites
```

---

## IOC Type 5: Token/Asset Security

### Definition
**ERC-20 tokens, NFTs, and other digital assets** that contain malicious code, are used in scams, or pose risks to holders through hidden functions or economic manipulation.

### What They Are
- Smart contracts implementing token standards (ERC-20, ERC-721, etc.)
- Economic mechanisms (minting, burning, fees, blacklists)
- Liquidity pool configurations and token economics
- Governance tokens with centralized control risks

### Intelligence Sources
- **Token Analysis Tools**: Token Sniffer, Honeypot.is
- **DeFi Analytics**: DeFiPulse, DeBank risk assessments
- **Community Reports**: Reddit, Discord, Twitter warnings
- **Liquidity Analysis**: DEX liquidity pool monitoring
- **Code Audits**: Security firm token reviews
- **Economic Modeling**: Tokenomics risk assessment

### Why Valuable
1. **Investment Protection**: Avoid honeypots and rug pulls
2. **DeFi Safety**: Assess collateral token risks
3. **Exchange Listings**: Due diligence for new tokens
4. **Portfolio Management**: Risk assessment for holdings
5. **Market Integrity**: Prevent pump and dump schemes

### Web3 Context
- **DeFi Protocols**: Whitelist safe collateral tokens
- **DEX Aggregators**: Route around dangerous tokens
- **Portfolio Trackers**: Display risk warnings
- **Yield Farming**: Assess token reward risks
- **Cross-chain Bridges**: Verify token legitimacy

### Token Threat Types
```
💰 HONEYPOT: Can buy but cannot sell token
💰 HIDDEN_MINT: Undisclosed token creation ability
💰 UNLIMITED_MINT: Infinite token supply possible
💰 BLACKLIST_FUNCTION: Ability to freeze addresses
💰 PROXY_UPGRADE_RISK: Token logic can change
💰 LOW_LIQUIDITY_SCAM: Insufficient market depth
💰 PUMP_AND_DUMP: Coordinated price manipulation
```

---

## IOC Type 6: NFT Collection Verification

### Definition
**NFT collections and individual tokens** that involve stolen artwork, counterfeit projects, malicious metadata, or are used in pump-and-dump schemes.

### What They Are
- ERC-721/ERC-1155 smart contracts and token metadata
- Digital artwork and media files (images, videos, audio)
- IPFS hashes and metadata storage locations
- Collection provenance and ownership history

### Intelligence Sources
- **Art Recognition AI**: Reverse image search algorithms
- **Community Reporting**: Artist and collector reports
- **Metadata Analysis**: IPFS content verification
- **Provenance Tracking**: Ownership history analysis
- **Market Intelligence**: Sales pattern analysis
- **Social Media Monitoring**: Artist verification channels

### Why Valuable
1. **Artist Protection**: Prevent art theft monetization
2. **Buyer Safety**: Avoid purchasing counterfeits
3. **Market Integrity**: Maintain authentic NFT ecosystem
4. **Platform Reputation**: Protect marketplace credibility
5. **Legal Compliance**: Respect intellectual property rights

### Web3 Context
- **NFT Marketplaces**: Verify collection authenticity
- **Creator Platforms**: Protect original artists
- **Portfolio Apps**: Display authenticity warnings
- **Social Tokens**: Verify creator identity
- **Gaming NFTs**: Ensure legitimate game assets

### NFT Threat Types
```
🎨 STOLEN_ART: Unauthorized use of copyrighted work
🎨 MALICIOUS_METADATA: Hidden malware in NFT files
🎨 COUNTERFEIT_COLLECTION: Fake versions of popular NFTs
🎨 PUMP_AND_DUMP_SCHEME: Coordinated price manipulation
🎨 FAKE_BLUECHIP: Impersonates valuable collections
🎨 MALWARE_IPFS_LINK: Malicious content at metadata URL
```

---

## IOC Type 7: Cross-Chain Activity Tracking

### Definition
**Multi-blockchain transaction patterns** and address relationships that indicate the same entity operating across different networks, often for money laundering or regulatory evasion.

### What They Are
- Address correlations across different blockchains
- Bridge transaction patterns and timing
- Cross-chain arbitrage and MEV activities
- Multi-chain wallet usage patterns
- Asset movement timing across networks

### Intelligence Sources
- **Blockchain Bridges**: Cross-chain transaction logs
- **Multi-chain Analytics**: Nansen, Dune cross-chain queries
- **Address Clustering**: Behavioral fingerprinting across chains
- **CEX Data**: Exchange deposit/withdrawal correlations
- **Timing Analysis**: Coordinated multi-chain activities
- **Gas Pattern Analysis**: Similar optimization across chains

### Why Valuable
1. **Complete Picture**: Track entities across entire crypto ecosystem
2. **Regulatory Compliance**: Detect cross-border money laundering
3. **Risk Assessment**: Understand true exposure across chains
4. **Attribution**: Link addresses that appear unrelated
5. **Prevention**: Block coordinated multi-chain attacks

### Web3 Context
- **Bridge Security**: Detect suspicious cross-chain patterns
- **Multi-chain DEXs**: Assess counterparty risk holistically
- **Compliance Tools**: KYC/AML across multiple blockchains
- **Portfolio Management**: True multi-chain risk assessment
- **Investigation Tools**: Track criminal proceeds across chains

### Cross-Chain Threat Types
```
🔗 CROSS_CHAIN_LAUNDERING: Money washing across networks
🔗 MULTI_CHAIN_EXPLOIT: Attack spanning multiple chains
🔗 BRIDGE_EXPLOIT: Attacking cross-chain infrastructure
🔗 ARBITRAGE_MANIPULATION: Price manipulation across DEXs
```

---

## IOC Type 8: Social Engineering Detection

### Definition
**Social media accounts, communication channels, and personas** used to impersonate legitimate projects, provide fake support, or conduct phishing campaigns targeting crypto users.

### What They Are
- Twitter/X accounts impersonating crypto projects
- Discord and Telegram bots offering fake support
- Fake influencer accounts promoting scams
- Impersonation of team members or celebrities
- Coordinated social media manipulation campaigns

### Intelligence Sources
- **Social Media APIs**: Twitter, Discord, Telegram monitoring
- **Account Analysis**: Creation date, follower patterns, activity
- **Content Analysis**: NLP for scam detection
- **Network Analysis**: Coordinated inauthentic behavior
- **Community Reports**: User-generated threat intelligence
- **Brand Monitoring**: Official project social accounts

### Why Valuable
1. **User Education**: Warn about impersonation attempts
2. **Community Protection**: Prevent social engineering attacks
3. **Brand Defense**: Protect project reputation
4. **Early Detection**: Find scams before they scale
5. **Attack Attribution**: Link social campaigns to threat actors

### Web3 Context
- **Community Platforms**: Discord/Telegram bot protection
- **Social Trading**: Verify influencer authenticity
- **Customer Support**: Detect fake support channels
- **Governance**: Prevent social manipulation of votes
- **Education Platforms**: Teach social engineering awareness

### Social Threat Types
```
📱 TWITTER_IMPERSONATION: Fake project accounts
📱 DISCORD_SCAM_BOT: Automated phishing messages
📱 TELEGRAM_FAKE_SUPPORT: Impersonated customer service
📱 FAKE_GIVEAWAY: Fraudulent token/NFT distributions
📱 DIRECT_MESSAGE_PHISHING: Private message scams
```

---

## IOC Type 9: Infrastructure Analysis

### Definition
**Servers, IP addresses, domains, and network infrastructure** used to host phishing sites, distribute malware, operate botnets, or provide command-and-control services for crypto-related attacks.

### What They Are
- IP addresses hosting malicious content
- DNS servers and nameservers used by attackers
- CDN endpoints serving malicious content
- Tor exit nodes and proxy services
- Command and control (C2) server infrastructure

### Intelligence Sources
- **Threat Intelligence Feeds**: Commercial and open source feeds
- **Honeypots**: Decoy systems attracting attackers
- **Passive DNS**: Historical DNS resolution data
- **IP Reputation Services**: AbuseIPDB, Talos Intelligence
- **Malware Sandboxes**: Dynamic analysis infrastructure IOCs
- **Network Scanning**: Internet-wide infrastructure discovery

### Why Valuable
1. **Network Defense**: Block malicious infrastructure
2. **Attack Attribution**: Link infrastructure to threat actors
3. **Threat Hunting**: Proactive threat discovery
4. **Incident Response**: Understand attack infrastructure
5. **Prevention**: Block access before attacks succeed

### Web3 Context
- **RPC Protection**: Block malicious node endpoints
- **Wallet Security**: Prevent connection to malicious infrastructure
- **DApp Hosting**: Verify legitimate hosting infrastructure
- **API Security**: Block requests from malicious IPs
- **Mining Pools**: Detect cryptojacking infrastructure

### Infrastructure Threat Types
```
🏗️ PHISHING_HOST: Servers hosting fake wallet sites
🏗️ MALWARE_DISTRIBUTION: Infrastructure serving malicious files
🏗️ COMMAND_AND_CONTROL: Botnet coordination servers  
🏗️ CRYPTOJACKING_POOL: Unauthorized mining infrastructure
🏗️ PROXY_ABUSE: Anonymization services for attacks
```

---

## IOC Type 10: File Hash Verification

### Definition
**Cryptographic hashes** of files, smart contract bytecode, wallet applications, and other software that have been identified as malicious, compromised, or potentially dangerous.

### What They Are
- SHA-256, MD5, SHA-1 hashes of malicious files
- Smart contract bytecode hashes
- Wallet application hashes (legitimate and malicious)
- Browser extension hashes
- Mobile app signatures and hashes

### Intelligence Sources
- **Malware Databases**: VirusTotal, Hybrid Analysis
- **Security Vendors**: Antivirus signature databases
- **Blockchain Scanners**: Contract bytecode analysis
- **App Store Intelligence**: Mobile app security analysis
- **Code Repositories**: GitHub, NPM package analysis
- **Threat Research**: Security firm malware analysis

### Why Valuable
1. **File Verification**: Confirm authenticity of downloads
2. **Malware Detection**: Identify known malicious files
3. **Supply Chain Security**: Verify legitimate software
4. **Incident Response**: Match files to known threats
5. **Forensic Analysis**: Link files across investigations

### Web3 Context
- **Wallet Downloads**: Verify official wallet applications
- **Smart Contract Deployment**: Check for known malicious bytecode
- **Browser Extensions**: Verify crypto-related extensions
- **Mobile Apps**: DeFi and wallet app verification
- **Development Tools**: Verify build tool integrity

### File Threat Types
```
📄 SMART_CONTRACT: Malicious deployed bytecode
📄 JAVASCRIPT_MALWARE: Web-based crypto stealing scripts
📄 PHISHING_HTML: Fake wallet connection pages
📄 FAKE_WALLET_APP: Malicious wallet applications
📄 MALICIOUS_BROWSER_EXTENSION: Compromised crypto extensions
```

---

## IOC Integration Matrix

### By Use Case

| IOC Type | DeFi | NFT | Gaming | Bridges | Wallets | Exchanges |
|----------|------|-----|--------|---------|---------|-----------|
| Wallet Addresses | ✅ High | ✅ High | ✅ Medium | ✅ Critical | ✅ Critical | ✅ Critical |
| Smart Contracts | ✅ Critical | ✅ High | ✅ High | ✅ Medium | ✅ High | ✅ High |
| Transaction Patterns | ✅ High | ✅ Medium | ✅ High | ✅ High | ✅ Medium | ✅ Critical |
| Domains/URLs | ✅ Medium | ✅ Medium | ✅ Low | ✅ Low | ✅ Critical | ✅ High |
| Token/Assets | ✅ Critical | ✅ Medium | ✅ High | ✅ High | ✅ High | ✅ Critical |
| NFT Collections | ✅ Low | ✅ Critical | ✅ High | ✅ Low | ✅ Low | ✅ High |
| Cross-Chain | ✅ Medium | ✅ Low | ✅ Low | ✅ Critical | ✅ Medium | ✅ High |
| Social Engineering | ✅ Low | ✅ Medium | ✅ Medium | ✅ Low | ✅ High | ✅ Medium |
| Infrastructure | ✅ Medium | ✅ Low | ✅ Low | ✅ Medium | ✅ High | ✅ Medium |
| File Hashes | ✅ Low | ✅ Low | ✅ Low | ✅ Low | ✅ Critical | ✅ Medium |

### By Detection Speed

| IOC Type | Real-time | Hourly | Daily | Weekly |
|----------|-----------|---------|-------|---------|
| Wallet Addresses | ✅ | ✅ | ✅ | ✅ |
| Smart Contracts | ✅ | ✅ | ✅ | - |
| Transaction Patterns | ✅ | ✅ | - | - |
| Domains/URLs | ✅ | ✅ | ✅ | ✅ |
| Token/Assets | ✅ | ✅ | ✅ | - |
| NFT Collections | - | ✅ | ✅ | ✅ |
| Cross-Chain | ✅ | ✅ | ✅ | - |
| Social Engineering | ✅ | ✅ | ✅ | ✅ |
| Infrastructure | ✅ | ✅ | ✅ | ✅ |
| File Hashes | ✅ | ✅ | ✅ | ✅ |

---

## Implementation Priority

### Tier 1 (Critical - Implement First)
1. **Wallet Addresses** - Highest impact, established data sources
2. **Smart Contracts** - Critical for DeFi safety, good tooling available
3. **Token/Assets** - Essential for DEX/lending protection

### Tier 2 (High Value - Implement Second)  
4. **Transaction Patterns** - Complex but high value for behavior detection
5. **Domains/URLs** - Important for wallet/user protection
6. **Cross-Chain** - Growing importance as multi-chain adoption increases

### Tier 3 (Specialized - Implement Based on Use Case)
7. **NFT Collections** - Critical for NFT platforms, less universal
8. **Social Engineering** - Important for community platforms
9. **Infrastructure** - Specialized use cases, complex implementation
10. **File Hashes** - Niche applications, mainly wallet/app verification

---

## Data Quality Considerations

### Confidence Levels
- **High (90-100%)**: Government sanctions, confirmed exploits
- **Medium (70-89%)**: Community consensus, multiple sources
- **Low (50-69%)**: Single source, unverified reports

### Update Frequencies
- **Real-time**: Active exploits, exchange hacks
- **Hourly**: Phishing campaigns, social engineering
- **Daily**: Token analysis, NFT verification
- **Weekly**: Infrastructure changes, policy updates

### False Positive Management
- **Whitelist Process**: Appeal mechanism for legitimate addresses
- **Time Decay**: Reduce confidence over time without updates
- **Multi-source Verification**: Require multiple confirmations
- **Context Sensitivity**: Risk scores based on use case

---

This IOC dictionary serves as the foundation for implementing comprehensive Web3 threat intelligence across the ecosystem. Each IOC type provides unique value and should be implemented based on specific security needs and risk tolerance.