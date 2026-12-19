# PQC Migration Guide: 18-Month Sprint to Quantum-Resistant Infrastructure

**Companion to Article 39: "NSA Just Moved the PQC Deadline to 2027"**

---

## Executive Summary

**Deadline**: 2027 (CNSS Advisory 2.0)  
**Scope**: All TLS termination, HSM keys, DNSSEC, code signing, supply chain  
**Algorithms**: ML-KEM-768 (KEM), ML-DSA-65 (signatures), SLH-DSA (hash-based)  
**Hybrid Mode**: Classical + PQC during transition (mandatory for interoperability)

---

## Phase 1: Inventory (Weeks 1-4)

### TLS Termination Points
```bash
# AWS
aws elbv2 describe-load-balancers --query 'LoadBalancers[].LoadBalancerArn'
aws cloudfront list-distributions
aws apigateway get-rest-apis

# GCP
gcloud compute forwarding-rules list --global
gcloud compute target-https-proxies list

# Azure
az network lb list
az network front-door list

# Cloudflare
curl -X GET "https://api.cloudflare.com/client/v4/zones" \
  -H "Authorization: Bearer $CF_TOKEN"
```

**Output**: CSV with columns: `endpoint`, `provider`, `current_tls_version`, `cipher_suites`, `pqc_ready`

### HSM Inventory
| HSM | Location | Current Keys | Vendor | Firmware Version | PQC Roadmap |
|-----|----------|--------------|--------|------------------|-------------|
| Thales Luna | DC1 | RSA-3072, ECDSA P-256 | Thales | 7.7.1 | Q2 2027 ML-DSA |
| AWS CloudHSM | us-east-1 | RSA-3072 | AWS | N/A | Preview ML-DSA |
| YubiHSM 2 | Office | ECDSA P-256 | Yubico | 2.4.0 | Q1 2027 ML-DSA |

### Code Signing Inventory
```bash
# Find all signing keys
find . -name "*.key" -o -name "*.pem" -o -name "*.p12" | xargs -I {} openssl pkey -in {} -text -noout
```

### DNSSEC Zones
```bash
# List all zones with DNSSEC
dig +dnssec +multi example.com DNSKEY
```

---

## Phase 2: Quick Wins (Month 1-2)

### Cloudflare PQC-Hybrid (Enable Today)
```bash
# Dashboard: SSL/TLS → Edge Certificates → Post-Quantum Cryptography → Enable
# Or via API
curl -X PATCH "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/post_quantum_crypto" \
  -H "Authorization: Bearer $CF_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"value":"on"}'
```

**Verify**:
```bash
curl -v --tls-max 1.3 https://your-domain.com 2>&1 | grep -i "kem\|kyber"
```

### Go 1.22+ Upgrade (All Services)
```go
// go.mod
go 1.22

// Use ML-KEM-768
import "crypto/mlkem"
kem := mlkem.New768()
```

### HSM Vendor Calls (This Week)
| Vendor | Contact | Questions |
|--------|---------|-----------|
| Thales | support@thalesgroup.com | ML-DSA-65 firmware timeline, upgrade procedure, downtime |
| Utimaco | support@utimaco.com | ML-DSA-65 firmware, SLH-DSA support |
| AWS CloudHSM | AWS Support | ML-DSA preview access, key import/export |
| Azure Key Vault | Azure Support | ML-DSA preview, key migration path |
| Yubico | support@yubico.com | YubiHSM 2 ML-DSA firmware timeline |

---

## Phase 3: TLS & Supply Chain (Months 3-6)

### Cloud Provider PQC-Hybrid TLS
```hcl
# Terraform: AWS ALB with PQC
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.main.arn
  port              = 443
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-PQC-2024-01"  # PQC hybrid policy
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}
```

### Supply Chain Hardening
```yaml
# .github/workflows/release.yml
jobs:
  sign:
    uses: sigstore/cosign-installer@v3
    with:
      cosign-release: 'v2.2.0'  # Supports PQC
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: sigstore/cosign-installer@v3
      - run: |
          cosign sign --yes --predicate.slsa-provenance=provenance.intoto.json \
            --predicate.slsa-provenance-type=slsa-provenance \
            ghcr.io/yourorg/yourimage:${{ github.sha }}
```

### Go Services: ML-KEM-768 Integration
```go
package main

import (
    "crypto/mlkem"
    "crypto/tls"
)

func pqcTLSServer() *tls.Config {
    kem := mlkem.New768()
    return &tls.Config{
        CipherSuites: []uint16{
            tls.TLS_X25519_MLKEM768_WITH_AES_256_GCM_SHA384,
        },
    }
}
```

---

## Phase 4: HSM & Code Signing (Months 6-12)

### HSM Migration Checklist
- [ ] Vendor firmware upgrade scheduled
- [ ] Test ML-DSA-65 key generation in lab
- [ ] Test ML-KEM-768 key encapsulation in lab
- [ ] Key import/export procedure documented
- [ ] Rollback plan documented
- [ ] Maintenance window scheduled
- [ ] Monitoring alerts for PQC operations configured

### Code Signing Migration
```bash
# Generate ML-DSA-65 keypair (when HSM supports it)
# For now: hybrid signing with cosign
cosign generate-key-pair --kms "aws-kms://arn:aws:kms:region:account:key/key-id" \
  --algorithm ml-dsa-65  # When supported

# Hybrid signing workflow
cosign sign --yes \
  --predicate.slsa-provenance=provenance.intoto.json \
  --predicate.slsa-provenance-type=slsa-provenance \
  --key-reference "kms://..." \
  ghcr.io/org/image:tag
```

---

## Phase 5: DNSSEC & Validation (Months 12-18)

### PQC DNSSEC Lab Setup
```bash
# Monitor IETF dnsop WG for PQC DNSSEC algorithm assignments
# Current candidates: ML-DSA-65, SLH-DSA
# Test with Unbound/BIND in lab
```

### Validation Checklist
- [ ] All TLS endpoints negotiate PQC-hybrid KEM
- [ ] All HSMs generate ML-DSA-65 / ML-KEM-768 keys
- [ ] All code signing uses ML-DSA-65
- [ ] All SBOMs include PQC algorithm metadata
- [ ] DNSSEC zones validated with PQC algorithms (when standardized)
- [ ] PQC key rotation runbooks documented and tested
- [ ] Monitoring alerts for PQC negotiation failures
- [ ] Incident response plan for PQC key compromise

---

## Monitoring & Alerting

```promql
# TLS PQC negotiation rate
rate(tls_handshakes_pqc_total[5m]) / rate(tls_handshakes_total[5m]) > 0.95

# HSM PQC operation latency
histogram_quantile(0.99, hsm_pqc_operation_duration_seconds_bucket) < 0.1

# Code signing PQC failure rate
rate(cosign_sign_failures_pqc_total[5m]) == 0

# DNSSEC PQC validation
dnssec_pqc_validation_success_total == dnssec_total
```

---

## Runbooks

### PQC Key Rotation Runbook
1. Generate new ML-DSA-65/ML-KEM-768 keypair in HSM
2. Update TLS certificates with hybrid KEM
3. Update DNSSEC keys (when PQC algorithms standardized)
4. Rotate code signing keys
5. Update SBOM metadata
6. Verify all endpoints negotiate PQC
6. Monitor for 24h
7. Revoke old classical keys

### PQC Key Compromise Incident Response
1. Revoke compromised key in HSM immediately
2. Generate replacement keypair
3. Emergency certificate reissuance (Let's Encrypt/ACME supports PQC)
4. Update all dependent systems
5. Post-incident review within 48h

---

## Budget Estimate

| Category | Estimated Cost | Timeline |
|----------|----------------|----------|
| HSM firmware upgrades | $50K-200K | Months 3-12 |
| Cloud PQC TLS (included) | $0 | Month 1-2 |
| Go 1.22+ upgrades | Engineering time | Month 1-2 |
| HSM vendor support contracts | $20K-50K/yr | Ongoing |
| Pen-testing PQC implementations | $30K-80K | Month 15-18 |
| **Total** | **$100K-350K** | **18 months** |

---

## References

- [CNSS Advisory 2.0](https://www.nsa.gov/Resources/Commercial-National-Security-Algorithm-Suite/)
- [FIPS 203: ML-KEM](https://csrc.nist.gov/pubs/fips/203/final)
- [FIPS 204: ML-DSA](https://csrc.nist.gov/pubs/fips/204/final)
- [FIPS 205: SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final)
- [Cloudflare PQC](https://blog.cloudflare.com/post-quantum-cryptography/)
- [Go 1.22 ML-KEM](https://pkg.go.dev/crypto/mlkem)
- [IETF dnsop PQC DNSSEC](https://datatracker.ietf.org/wg/dnsop/about/)
- [SLSA Level 2](https://slsa.dev/spec/v1.0/levels)
- [cosign PQC](https://github.com/sigstore/cosign)

---

## Quick Reference Card

```
☐ Inventory: TLS endpoints, HSMs, code signing, DNSSEC, supply chain
☐ Cloudflare PQC-hybrid: ENABLED
☐ Go 1.22+: ALL services upgraded
☐ HSM vendors: CONTACTED, firmware timeline confirmed
☐ Cloud PQC-hybrid TLS: ENABLED (Cloudflare, AWS, GCP, Azure)
☐ Go 1.22+: ML-KEM-768 in all services
☐ cosign PQC: keyless + PQC cert chain
☐ HSM firmware: UPGRADE scheduled
☐ Code signing: ML-DSA-65 migration planned
☐ DNSSEC PQC: LAB testing started
☐ Monitoring: PQC dashboards LIVE
☐ Runbooks: ROTATION + COMPROMISE documented
☐ Budget: APPROVED ($100K-350K)
☐ Timeline: 18 months (by Q1 2028)
```

---

**Last Updated**: December 2026  
**Next Review**: Monthly  
**Owner**: Platform Engineering / Security Engineering  
**Repo**: `github.com/rahmankhanjohn/sovereign-cloud-guides/pqc-migration-guide.md`