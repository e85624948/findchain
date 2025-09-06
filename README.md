# Findchain - Missing Persons NFT Registry

🔍 **Verified claims and updates for missing persons on the blockchain**

## Overview

Findchain is a decentralized Missing Persons NFT Registry built on the Stacks blockchain using Clarity smart contracts. It provides a secure, transparent, and immutable platform for registering missing persons cases, tracking verification status, and managing updates through blockchain-based NFTs. Each missing person case is represented as a unique NFT with verified information and tamper-proof update history.

## Features

### 🆔 NFT-Based Person Registry
- **Unique Identity NFTs**: Each missing person case is represented as a non-fungible token
- **Immutable Records**: Tamper-proof storage of essential person information
- **Verification System**: Multi-level verification for data accuracy and legitimacy
- **Update Tracking**: Comprehensive history of all case updates and status changes

### 🔍 Missing Persons Management
- **Case Registration**: Authorized personnel can register new missing persons cases
- **Information Storage**: Secure storage of person details, last known location, and case metadata
- **Status Tracking**: Real-time updates on investigation progress and case status
- **Search Integration**: Efficient lookup and filtering capabilities for registered cases

### ✅ Verification & Claims System
- **Authority Verification**: Law enforcement and verified agencies can validate information
- **Claim Management**: System for processing tips, sightings, and status updates
- **Evidence Tracking**: Immutable record of all submitted evidence and updates
- **Reward System**: Optional reward mechanisms for verified information leading to resolution

### 👮 Law Enforcement Integration
- **Authorized Access**: Role-based permissions for different types of users
- **Multi-Jurisdiction Support**: Cross-agency collaboration and information sharing
- **Audit Trails**: Complete transparency of all actions and updates
- **Privacy Controls**: Sensitive information protection with appropriate access levels

## Smart Contract Architecture

The system consists of two main smart contracts:

### 1. **Person Registry (`person-registry.clar`)**
- Core missing person NFT creation and management
- Person information storage and verification
- Case status tracking and updates
- Authority and permission management

### 2. **Claims Verification (`claims-verification.clar`)**
- Tip and sighting submission system
- Verification workflow for submitted claims
- Reward management and distribution
- Evidence tracking and validation

## Use Cases

### 🚨 Emergency Services
- **Rapid Case Registration**: Quick setup of new missing person cases
- **Multi-Agency Coordination**: Seamless information sharing between jurisdictions
- **Public Appeal Management**: Controlled release of information to the public
- **Resource Allocation**: Priority-based case management and resource distribution

### 👨‍👩‍👧‍👦 Family & Community
- **Case Tracking**: Real-time updates on investigation progress
- **Community Engagement**: Secure platform for submitting tips and information
- **Transparency**: Clear visibility into case status and investigation efforts
- **Support Network**: Community-driven assistance in search efforts

### 📰 Media & NGOs
- **Verified Information**: Access to officially verified case details
- **Update Notifications**: Automated alerts for case developments
- **Statistical Reporting**: Aggregate data for research and reporting purposes
- **Awareness Campaigns**: Platform for raising public awareness

### 🔬 Research & Analytics
- **Pattern Recognition**: Analysis of trends and patterns in missing persons cases
- **Success Metrics**: Tracking of case resolution rates and effective strategies
- **Geographic Analysis**: Location-based insights and risk assessment
- **Timeline Analysis**: Understanding of case progression and resolution timelines

## Technical Specifications

### **NFT Standards**
- **SIP-009 Compliance**: Standard NFT implementation for interoperability
- **Unique Identifiers**: Sequential case numbers with cryptographic uniqueness
- **Metadata Standards**: Structured information storage with standardized fields
- **Transfer Restrictions**: Controlled ownership to prevent unauthorized transfers

### **Data Structure**
```clarity
;; Person Record Structure
{
  case-id: uint,                    ;; Unique case identifier
  person-name: (string-ascii 100),  ;; Full name of missing person
  last-known-location: (string-ascii 200), ;; Last verified location
  missing-since: uint,              ;; Block height when reported missing
  age-at-missing: uint,             ;; Age when reported missing
  physical-description: (buff 256), ;; Encrypted physical characteristics
  case-status: uint,                ;; Current investigation status
  reporting-agency: principal,      ;; Authority that registered the case
  verification-level: uint,         ;; Level of verification completed
  update-count: uint               ;; Number of updates to the case
}
```

### **Security Features**
- **Role-Based Access Control**: Different permission levels for various user types
- **Data Encryption**: Sensitive information encrypted to protect privacy
- **Audit Logging**: Complete trail of all actions and modifications
- **Verification Requirements**: Multi-step verification for all updates
- **Anti-Fraud Protection**: Measures to prevent false or malicious submissions

## Privacy & Ethics

### **Data Protection**
- **Minimal Information**: Only essential details stored on-chain
- **Encryption Standards**: Sensitive data encrypted with industry-standard methods
- **Access Controls**: Strict limitations on who can view detailed information
- **Right to Privacy**: Respect for family wishes regarding information disclosure

### **Ethical Considerations**
- **Family Consent**: All registrations require appropriate family or authority consent
- **Victim Protection**: Special considerations for vulnerable populations
- **Cultural Sensitivity**: Respect for cultural and religious considerations
- **Media Guidelines**: Responsible disclosure practices for public information

## Getting Started

### Prerequisites
- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Node.js and npm
- Git
- Stacks Wallet for testing

### Installation
```bash
# Clone the repository
git clone https://github.com/e85624948/findchain.git
cd findchain

# Install dependencies
npm install

# Run tests
npm test

# Check contracts
clarinet check
```

### Deployment
```bash
# Deploy to testnet
clarinet publish --testnet

# Deploy to mainnet
clarinet publish --mainnet
```

## Contract Interaction

### Register New Missing Person Case
```clarity
;; Register a new missing person case
(contract-call? .person-registry register-missing-person 
  "John Doe"                     ;; person-name
  "Downtown Shopping Center"     ;; last-known-location
  u25                           ;; age-at-missing
  0x1234...ABCD                 ;; physical-description (encrypted)
  u"Case initiated by family request") ;; additional-notes
```

### Submit Tip or Sighting
```clarity
;; Submit a verified tip about a missing person
(contract-call? .claims-verification submit-tip
  u1                            ;; case-id
  "Spotted at Central Station"  ;; tip-description
  u1234567890                   ;; timestamp
  0x5678...EFAB                 ;; evidence-hash
  u50)                          ;; confidence-level (1-100)
```

### Update Case Status
```clarity
;; Update case status (authorized personnel only)
(contract-call? .person-registry update-case-status
  u1                            ;; case-id
  u3                           ;; new-status (found/resolved)
  u"Person found safe and returned to family") ;; status-notes
```

## API Reference

### Public Functions
- `register-missing-person`: Register new missing person case (authorized only)
- `submit-tip`: Submit tip or sighting information
- `update-case-status`: Update investigation status
- `verify-claim`: Verify submitted tips and information
- `get-case-info`: Retrieve case information (public fields only)
- `get-case-updates`: View update history for a case

### Read-Only Functions
- `get-person-info`: Get basic person information
- `get-case-status`: Check current case status
- `get-total-cases`: View total registered cases
- `get-active-cases`: Count of currently active cases
- `get-verification-level`: Check verification status
- `search-by-location`: Find cases by geographic area

## Status Codes

### Case Status
- **0**: Recently Reported
- **1**: Under Investigation
- **2**: Active Search
- **3**: Found Safe
- **4**: Located - Deceased
- **5**: Case Closed - Unresolved
- **6**: False Report

### Verification Levels
- **1**: Initial Report (unverified)
- **2**: Law Enforcement Verified
- **3**: Multi-Agency Verified
- **4**: Court/Legal System Verified

## Governance

### **Authority Management**
- **Authorized Agencies**: Verified law enforcement and missing persons organizations
- **Permission Levels**: Hierarchical access based on role and verification
- **Appeal Process**: Mechanism for challenging case information or status
- **Quality Control**: Regular audits and verification of submitted information

### **Community Oversight**
- **Public Transparency**: Open access to non-sensitive case information
- **Feedback Mechanisms**: Community input on system improvements
- **Success Metrics**: Regular reporting on case resolution rates
- **Continuous Improvement**: Iterative updates based on real-world usage

## Future Enhancements

### Phase 2 Development
- [ ] **Mobile Application**: iOS and Android apps for easy access
- [ ] **Real-time Notifications**: Push alerts for case updates
- [ ] **Advanced Search**: AI-powered search and matching capabilities
- [ ] **International Integration**: Cross-border case coordination
- [ ] **Facial Recognition**: Secure biometric matching (with consent)
- [ ] **Social Media Integration**: Automated monitoring and alerting

### Long-term Vision
- [ ] **Global Network**: International missing persons database
- [ ] **Predictive Analytics**: Risk assessment and prevention tools
- [ ] **Legal Integration**: Direct connection to court systems
- [ ] **Victim Services**: Support resources and referral systems

## Legal Considerations

### **Compliance**
- **Data Protection Laws**: GDPR, CCPA, and other privacy regulations
- **Law Enforcement Guidelines**: Cooperation with official investigations
- **Evidence Standards**: Admissible evidence collection and handling
- **International Law**: Cross-border information sharing protocols

### **Liability**
- **Information Accuracy**: Disclaimers regarding user-submitted information
- **Privacy Protection**: Safeguards for sensitive personal information
- **False Information**: Penalties for knowingly submitting false reports
- **System Limitations**: Clear communication of platform capabilities

## Support

For support and questions:
- **Emergency**: Always contact local law enforcement first (911, etc.)
- **Technical Issues**: Create an issue on GitHub
- **General Questions**: Email: support@findchain.org
- **Law Enforcement**: Dedicated support line: +1-800-FINDCHAIN

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Implement your changes with comprehensive tests
4. Commit your changes (`git commit -m 'Add amazing feature'`)
5. Push to the branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- **Missing Children Organizations**: For guidance on best practices
- **Law Enforcement Agencies**: For operational requirements and feedback  
- **Privacy Advocates**: For ensuring ethical implementation
- **Blockchain Community**: For technical guidance and support

---

**Findchain: Using blockchain technology to bring missing persons home safely**

*Built with care, deployed with purpose, operated with integrity*
