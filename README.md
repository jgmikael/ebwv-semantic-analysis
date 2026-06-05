# EBWV Semantic Analysis

**EU Business Wallet Vocabulary - Comprehensive Semantic Analysis & Model Comparison**

🌐 **Live Website:** [https://jgmikael.github.io/ebwv-semantic-analysis/](https://jgmikael.github.io/ebwv-semantic-analysis/)

---

## 📊 Overview

This repository contains a comprehensive semantic analysis of vocabulary models for the **EU Business Wallet (EBWV)**, comparing three approaches:

1. **PoX Diagram** - Conceptual proxy model
2. **General PowerOfAttorney** - Detailed legal model
3. **NCBV (Nordic Core Business Vocabulary)** - Production-proven Nordic vocabulary

**Analysis Date:** June 5, 2026

---

## 🎯 Key Findings

### ✅ Strong Foundation

**NCBV** provides an excellent production-proven foundation:
- Deployed in Finnish and Nordic systems (Suomi.fi, Mina Ombud)
- Sophisticated representation rule modeling (3-tier: Role-based, Membership-based, Composite)
- Comprehensive mandate semantics
- Cross-border ready with multiple identifier schemes

### 📋 Core Recommendations

**Adopt these terms:**
- **Mandate** (not PowerOfAttorney/Proxy) - Neutral umbrella term
- **Mandator/Mandatee** (not Principal/Attorney) - Clear, symmetric terminology
- **Agent** - Upper class for Person/LegalEntity/AI agents
- **Representation Rule** - NCBV's proven complexity model

### 🔧 Critical Gaps - W3C VC Integration

The analysis identifies critical gaps for Verifiable Credential implementation:
- Missing W3C VC properties: `validFrom`, `validUntil`, `credentialSubject`, `issuer`
- No `credentialStatus` (revocation mechanism)
- No JSON-LD `@context` for VC issuance
- No SHACL shapes for validation

---

## 📂 Repository Contents

### Website Files
- `index.html` - Main analysis website
- `styles.css` - Responsive styling
- `script.js` - Interactive features

### Documentation (Coming Soon)
- Full analysis document (39 KB)
- Implementation roadmap (11 KB)
- CSV data exports
- Example credentials

---

## 🚀 Implementation Roadmap

### Phase 1: Core Vocabulary (Week 1-2)
- Create `ebwv-core.ttl` importing NCBV
- Define W3C VC extension properties
- Map NCBV equivalences

### Phase 2: Examples (Week 3)
- CEO mandate credential
- Procurement mandate with restrictions
- Tax filing authorization
- Composite representation rules

### Phase 3: Validation & Testing (Week 4)
- SHACL validation testing
- JSON Schema generation
- Interoperability testing

### Phase 4: Documentation (Week 5)
- Implementation guide
- Use case documentation
- API reference

### Phase 5: Stakeholder Review (Week 6-8)
- NCBV Working Group
- W3C VC Community
- eIDAS 2.0 / EU DG DIGIT

### Phase 6: Production Pilot (Week 9-12)
- Finnish pilot (Suomi.fi)
- Swedish pilot (Mina Ombud)
- Cross-border procurement use case

**Total Timeline:** 12 weeks  
**Budget Estimate:** €50,000 - €70,000

---

## 📊 Analysis Scope

### Concepts Analyzed: 24

- Root authority object (Mandate)
- Party roles (Mandator, Mandatee)
- Agent abstraction
- Scope of authority
- Restrictions and limitations
- Representation rules
- Evidence and source
- Geographic scope
- Identifiers
- And 15 more...

### Source Models Compared: 3

Detailed feature-by-feature comparison across:
- PoX Diagram
- General PowerOfAttorney Model
- NCBV (Nordic Core Business Vocabulary)

---

## 🔗 Resources

- **NCBV Vocabulary:** [https://iri.suomi.fi/model/ncbv/](https://iri.suomi.fi/model/ncbv/)
- **W3C VC Data Model 2.0:** [https://www.w3.org/TR/vc-data-model-2.0/](https://www.w3.org/TR/vc-data-model-2.0/)
- **eIDAS 2.0:** European Digital Identity Framework
- **EBSI:** European Blockchain Services Infrastructure

---

## 🤝 Contributing

This analysis is open for review and feedback. To contribute:

1. Review the [live website](https://jgmikael.github.io/ebwv-semantic-analysis/)
2. Open an issue for discussion
3. Submit pull requests for improvements

---

## 📄 License

This analysis is provided under an open framework for collaborative semantic work in the EU digital identity space.

---

## 📧 Contact

For questions or collaboration:
- Open an issue in this repository
- Review the detailed analysis on the website

---

## 🌟 Status

**Current:** Analysis Complete  
**Next:** Implementation Phase 1 (Core Vocabulary)  
**Target:** Production-ready EBWV vocabulary aligned with NCBV and W3C VC standards

---

**Generated:** June 5, 2026  
**Repository:** [https://github.com/jgmikael/ebwv-semantic-analysis](https://github.com/jgmikael/ebwv-semantic-analysis)
