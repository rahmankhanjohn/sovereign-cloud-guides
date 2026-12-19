# Sovereign Cloud Guides

**Markdown guides for sovereign cloud infrastructure: PQC migration, sovereign DNS, HSM key ceremonies, Oracle→Postgres migration, PQC TLS.**

Maintained by [Rahman Khan](https://github.com/rahmankhanjohn) | [Pico Public Cloud](https://picopublic.cloud)

---

## Guides

| Guide | Description | Article |
|-------|-------------|---------|
| [PQC Migration Guide](pqc-migration-guide.md) | 18-month sprint to quantum-resistant infrastructure | Article 39 |
| [DNS Failover Budget](dns-failover-budget.md) | Measuring real user-visible failover recovery | Article 41 |
| [Oracle to Postgres Migration](oracle-to-postgres-migration.md) | Migration tooling, tooling, validation | Articles 38, 42, 44 |
| [Sovereign DNS & GSLB](sovereign-dns-gslb.md) | Kaliakair-Jashore GSLB design, sub-90s failover | Article 43 |
| [Time-Series on Postgres](time-series-on-postgres.md) | epoch.picopublic.cloud architecture | Article 40 |
| [CloudNativePG at Scale](cloudnativepg-at-scale.md) | 10,000 clusters, one operator | Article 45 |

---

## Quick Start

```bash
# Clone
git clone https://github.com/rahmankhanjohn/sovereign-cloud-guides.git
cd sovereign-cloud-guides

# Browse guides
ls *.md
```

---

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a Pull Request

All guides follow the same format:
- Executive summary
- Phase-based implementation
- Scripts and commands
- Runbooks and checklists
- Budget estimates
- References

---

## License

Apache 2.0 - see [LICENSE](LICENSE)

---

## Author

Rahman Khan | Products and Solutions at Pico Public Cloud
[LinkedIn](https://linkedin.com/in/rahmankhanjohn) | [GitHub](https://github.com/rahmankhanjohn)