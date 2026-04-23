# Citations and References

This document lists academic papers, standards, and resources that inform the PoA Delegation Model.

## Foundational Papers

### Authorization Systems

**Zanzibar: Google's Consistent, Global Authorization System**
- Authors: Atul Adya, Daniel Myers, et al. (Google)
- Published: USENIX ATC 2019
- Link: https://research.google/pubs/pub48190/
- Key Contribution: Relationship-based authorization at global scale
- Relevance: Inspired delegation relationship modeling

**Macaroons: Cookies with Contextual Caveats for Decentralized Authorization**
- Authors: Arnar Birgisson, Joe Gibbs Politz, et al.
- Published: NDSS 2014
- Link: https://research.google/pubs/pub41892/
- Key Contribution: Attenuated tokens with caveats
- Relevance: Inspired PoA scope attenuation concept

### Delegation and Capabilities

**A Comparison of Two Privacy-Preserving Protocols for STDs Testing**
- Authors: H. Bussard, W. Molva
- Published: APSEC 2002
- Key Contribution: Delegation chains with privacy
- Relevance: Multi-hop delegation patterns

**Capability Myths Demolished**
- Authors: Mark S. Miller, Ka-Ping Yee, Jonathan Shapiro
- Published: Technical Report SRL2003-02
- Link: http://srl.cs.jhu.edu/pubs/SRL2003-02.pdf
- Key Contribution: Capability-based security model
- Relevance: Foundation for delegation without ambient authority

### Decentralized Identity

**Decentralized Identifiers (DIDs) v1.0**
- Authors: W3C Credentials Community Group
- Published: W3C Recommendation 2022
- Link: https://www.w3.org/TR/did-core/
- Key Contribution: Self-sovereign identity
- Relevance: Future direction for decentralized PoA

**Verifiable Credentials Data Model v1.1**
- Authors: W3C Verifiable Credentials Working Group
- Published: W3C Recommendation 2022
- Link: https://www.w3.org/TR/vc-data-model/
- Key Contribution: Credential issuance and verification
- Relevance: Similar trust model to PoA

## Standards and Protocols

### OAuth and Authorization

**The OAuth 2.0 Authorization Framework (RFC 6749)**
- Authors: D. Hardt (Ed.)
- Published: IETF RFC, October 2012
- Link: https://datatracker.ietf.org/doc/html/rfc6749
- Relevance: Foundation for authorization delegation

**OAuth 2.0 Token Exchange (RFC 8693)**
- Authors: M. Jones, A. Nadalin, et al.
- Published: IETF RFC, January 2020
- Link: https://datatracker.ietf.org/doc/html/rfc8693
- Relevance: Token delegation patterns

**JSON Web Token (JWT) (RFC 7519)**
- Authors: M. Jones, J. Bradley, N. Sakimura
- Published: IETF RFC, May 2015
- Link: https://datatracker.ietf.org/doc/html/rfc7519
- Relevance: Token format option for PoA

**AAuth: Agent Authorization**
- Authors: Dick Hardt
- Published: IETF Internet-Draft (in progress)
- Link: https://www.aauth.dev/
- Relevance: Agent-specific authorization protocol, closely aligned with PoA

### PKI and Trust

**Internet X.509 Public Key Infrastructure (RFC 5280)**
- Authors: D. Cooper, S. Santesson, et al.
- Published: IETF RFC, May 2008
- Link: https://datatracker.ietf.org/doc/html/rfc5280
- Relevance: Certificate chain trust model for PoA

**SPIFFE: Secure Production Identity Framework for Everyone**
- Authors: SPIFFE Community
- Published: CNCF Project
- Link: https://spiffe.io/
- Relevance: Workload identity for agents

### Cryptography

**Biscuit: Cryptographic Authorization Token**
- Authors: Geoffroy Couprie, et al.
- Published: Open Source Project
- Link: https://doc.biscuitsec.org/
- Relevance: Recommended token format for PoA

## Blog Posts and Technical Articles

**Exploring AAuth: Agent Auth Identity and Access Management for AI Agents**
- Author: Christian Posta (Solo.io)
- Published: 2024
- Link: https://blog.christianposta.com/exploring-aauth-agent-auth-identity-and-access-management-for-ai-agents/
- Relevance: Practical analysis of agent authorization

**Zero Trust Architecture (NIST SP 800-207)**
- Authors: Scott Rose, Oliver Borchert, et al. (NIST)
- Published: August 2020
- Link: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf
- Relevance: Zero trust principles applied to PoA

## Legal and Regulatory References

### Power of Attorney (Legal Context)

**Uniform Power of Attorney Act (UPOAA)**
- Published: National Conference of Commissioners on Uniform State Laws (US)
- Year: 2006
- Link: https://www.uniformlaws.org/
- Relevance: Legal framework inspiring PoA terminology

**European Union General Data Protection Regulation (GDPR)**
- Published: EU
- Year: 2018
- Link: https://gdpr.eu/
- Relevance: Privacy and data protection compliance for agent delegation

**Power of Attorney - Germany (Vollmacht)**
- Governed by: German Civil Code (BGB)
- Relevance: Example of notarized PoA with central registry

**Power of Attorney - France (Procuration)**
- Governed by: French Civil Code
- Relevance: Example of PoA with notary attestation

## AI and Agents

**Foundation Models and Multi-Agent Systems**
- Authors: Various (OpenAI, Anthropic, Google DeepMind)
- Published: 2023-2024
- Relevance: Context for why agent authorization is needed

**LangChain Agent Framework**
- Link: https://python.langchain.com/docs/modules/agents/
- Relevance: Example of agent orchestration requiring delegation

**AutoGPT and Autonomous Agents**
- Link: https://github.com/Significant-Gravitas/Auto-GPT
- Relevance: Real-world need for agent delegation and control

## Security Research

**Threat Modeling for AI Systems**
- Authors: OWASP AI Security and Privacy Guide
- Link: https://owasp.org/www-project-ai-security-and-privacy-guide/
- Relevance: Security considerations for agent systems

**The Confused Deputy Problem**
- Authors: Norm Hardy
- Published: 1988
- Relevance: Classic delegation security issue addressed by PoA

## Related Projects and Implementations

**OpenFGA (Open Source Fine-Grained Authorization)**
- Link: https://openfga.dev/
- Relevance: Zanzibar-inspired authorization, potential integration

**SpiceDB**
- Link: https://authzed.com/spicedb
- Relevance: Relationship-based authorization, potential integration

**Keycloak**
- Link: https://www.keycloak.org/
- Relevance: Identity and access management, potential integration

**Istio Authorization**
- Link: https://istio.io/latest/docs/reference/config/security/authorization-policy/
- Relevance: Service mesh authorization, integration point

## Industry Standards Bodies

**IETF (Internet Engineering Task Force)**
- Link: https://www.ietf.org/
- Relevance: Target for PoA protocol standardization

**W3C (World Wide Web Consortium)**
- Link: https://www.w3.org/
- Relevance: Web standards, potential VC/DID integration

**OASIS (Organization for the Advancement of Structured Information Standards)**
- Link: https://www.oasis-open.org/
- Relevance: Security standards, potential participation

**Cloud Native Computing Foundation (CNCF)**
- Link: https://www.cncf.io/
- Relevance: Cloud-native security, SPIFFE/SPIRE home

## Books

**"Security Engineering" by Ross Anderson**
- Publisher: Wiley, 3rd Edition, 2020
- Relevance: Comprehensive security principles

**"Zero Trust Networks" by Evan Gilman and Doug Barth**
- Publisher: O'Reilly, 2017
- Relevance: Zero trust architecture patterns

**"Designing Data-Intensive Applications" by Martin Kleppmann**
- Publisher: O'Reilly, 2017
- Relevance: Distributed systems patterns for PoA infrastructure

## Citation Format

When citing the PoA Delegation Model in academic work:

**APA**:
```
Ben Aissi, A., & Huss, R. (2026). Power of Attorney Delegation Model for AI Agents.
GitHub. https://github.com/akram/poa-delegation-model
```

**BibTeX**:
```bibtex
@misc{benaissi2026poa,
  author = {Ben Aissi, Akram and Huss, Roland},
  title = {Power of Attorney Delegation Model for AI Agents},
  year = {2026},
  publisher = {GitHub},
  url = {https://github.com/akram/poa-delegation-model}
}
```

## Contributing References

If you know of relevant papers, standards, or resources that should be included, please submit a pull request or open an issue!

---

*Last updated: April 2026*
