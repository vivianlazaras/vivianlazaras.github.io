# The Complexity of Digital Identity Verification

## Context and Framing

Ensuring safe access in digital spaces has become a paramount concern—whether confirming an individual's access rights or gating age-restricted content. At the same time, there is deep, well-founded distrust of governments and private entities gaining the ability to track individuals across sites.

This tension is sharpest for vulnerable populations, people with disabilities, and victims of persecution. Because of it, the push for standardized digital authentication and secure credentialing beyond basic single sign-on (SSO) has moved far slower than it otherwise could. Meanwhile, compliance with federal regulations like COPPA regarding age verification and protecting younger audiences has historically been inconsistent at best.

## Approaches to the Problem

### 1. ID Photo Recognition or Manual Review
This is relatively convenient for organizations to implement: the OCR and review pipelines are well established and do not require large language models or novel cryptography. However, collecting raw ID documents creates high-value targets for data breaches and leaked credentials, making it a liability for community trust.

### 2. Facial Recognition / Age Estimation
Facial analysis avoids requiring a government-backed identity provider, but it can be spoofed or produce false negatives. More critically, the underlying models are often opaque and difficult to audit—potentially violating the very privacy and federal regulations organizations are trying to comply with by collecting biometric data from vulnerable users.

### 3. Trusted Institutional Credentials & SSO

* **Direct Credentialing**  
  In practice, this is the model most closely aligned with current W3C web credential APIs: a site requests a credential from a user's wallet or keyring that is signed by a trusted identity provider. Once granted, however, the relying site receives the underlying claims directly and can store, correlate, or share them—compromising individual privacy. This trade-off was heavily debated during the initial protocol's development.

* **Zero-Knowledge Proof (ZKP) Chained Identity Linking**  
  A ZKP-based system lets a user prove a specific property—such as living in a given region or being older than a threshold age—without revealing the underlying credential value. Because the recipient only receives a mathematical proof rather than raw data, the credential itself cannot be leaked. This enables double-blind authentication: the root provider does not see where the attestation is used, and the relying site does not need to see who issued it while still verifying authenticity. The trade-off is that in cases of severe abuse or criminal investigation, there is no built-in mechanism to recover the underlying identity.

* **Threshold-Recoverable Anonymous Credentials (ZKP-based)**  
  This approach extends multi-level ZKP credentials with a revocation mechanism: if a credible legal claim is made regarding a criminal act, law enforcement can subpoena a threshold number of independent peers in the network to collaboratively de-anonymize the credential for prosecution. It introduces enough institutional friction to make routine marketing surveillance and cross-site profiling impractical, without completely preventing lawful accountability. Because the W3C has not centered this model in its digital credentialing standards, mainstream web authentication continues to favor patterns that make corporate profiling easier.