# Release checklist — doge-pay (project SSOT)

**Updated:** `2026-12-18T13:14:18Z`  
**Traces inbound:** [`../../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/delivery/release.md`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/delivery/release.md)

## Gates

- Source repository: GPL-compatible license decision, COPYRIGHT/NOTICE, upstream ledger, complete source/build instructions, locked dependencies and SBOM. DOGEstonia brand artwork usage policy separately approved. Plugin-directory compliance check.
- Packaging: new unique slug `dogestonia-pay`, namespace prefix, text domain, no upstream option collisions, installation/readme, migrations, uninstall retention, translation template. Test coexistence with CryptoPay installed but no duplicate enabled gateway ID.
- Supported WordPress/PHP/Woo versions, HPOS and Blocks declarations only after actual tests. Reproducible PHP/JS build, no unnecessary vendor framework/opaque bundle. Sandbox/live visibly separate.
- Merchant documentation: install, enable, public addresses, verify destination ownership, choose provider and quote policy, test route, monitor scheduler, change address, refund manually, exceptions/reconciliation, fee and privacy explanation.
- Threat review, **independent code review** and QA evidence; publish residual risks, bug reporting and **responsible disclosure** contact (author supplies), checksum and version.
- Mainnet enablement separately per route, documented index coverage, provider quotas, finality, late detection reservation window, price staleness and data retention/backup. LOVE remains disabled until its hard gate (full activation conditions in DECISIONS + REQ-03).
- Project owner reviews branding, public licensing and token metadata. Legal merchant/token compliance review before enabling routes. No deployment or real funds without explicit release authorization.

**Verified as-is:** plugin Absent → none of the above signed off in product code.

## Official implementation reference links

- WooCommerce payment gateway API: https://developer.woocommerce.com/docs/features/payments/payment-gateway-api
- Woo Blocks integration: https://developer.woocommerce.com/docs/block-development/extensible-blocks/cart-and-checkout-blocks/checkout-payment-methods/payment-method-integration
- Action Scheduler: https://actionscheduler.org/
- WP plugin directory guidelines: https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/
- DogeOS developer quickstart: https://docs.dogeos.com/en/developers/developer-quickstart
- Dogecoin Core: https://github.com/dogecoin/dogecoin
- USDC contract registry: https://developers.circle.com/stablecoins/usdc-contract-addresses
- Tether supported protocols: https://tether.to/en/supported-protocols/

Verify current official docs, issuer contracts and provider capabilities at implementation. These links serve as validation inputs, not claims that integration was executed.
