# Checks Reference

The engine runs ~800 checks across 18 categories: security headers and CSP, TLS/certificates, DNS and email auth (SPF/DMARC/DKIM/DNSSEC), cookies, exposed secrets and API keys, server misconfiguration, information disclosure, client-side and DOM risks, supply chain, software inventory with CVE enrichment (OSV / NVD / CISA KEV / EPSS), reputation, active probing, and the security gaps common in **AI-generated code**.

Every single check has its own page explaining the risk and how to fix it:

- Browse all checks: **https://vulnradar.dev/checks**
- By category: **https://vulnradar.dev/checks/category**

Machine-readable index for tools and LLMs: https://vulnradar.dev/llms.txt (full detail at /llms-full.txt).
