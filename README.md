# Awesome-B2B-Invoice-Payment-Network

# Awesome B2B Invoice & Payment Network [![Awesome](https://awesome.re)](https://awesome.re)

Top B2B Invoice Payment Network (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source B2B invoice & payment network software, Peppol & electronic invoicing exchange gateways (Invopop / Oxalis / Factur-X alternatives), B2B EDI & supply-chain messaging engines (Bots / Smooks / Apache Camel), open-source ERP, procurement & accounts payable/receivable suites (Odoo / ERPNext / Akaunting / Invoice Ninja), payment orchestration & bank rail processors (Hyperswitch / Moov ACH / Fineract), and commercial SaaS B2B invoice & payment networks.

## Contents

- [Open-Source Software](#open-source-software)
  - [E-Invoicing Networks, Peppol Access Points & Global Tax Schemas (Tradeshift / Tungsten Alternatives)](#e-invoicing-networks-peppol-access-points--global-tax-schemas-tradeshift--tungsten-alternatives)
  - [Open-Source ERP, Procurement & Procure-to-Pay (P2P) Suites (Coupa / Ariba Alternatives)](#open-source-erp-procurement--procure-to-pay-p2p-suites-coupa--ariba-alternatives)
  - [Open-Source Invoicing, Accounts Payable (AP) & Accounts Receivable (AR) Suites (Bill.com / Melio Alternatives)](#open-source-invoicing-accounts-payable-ap--accounts-receivable-ar-suites-billcom--melio-alternatives)
  - [B2B Payment Orchestration, ACH / SEPA / ISO 20022 Rails & Ledgers (Tipalti Alternatives)](#b2b-payment-orchestration-ach--sepa--iso-20022-rails--ledgers-tipalti-alternatives)
  - [B2B EDI Translators, AS2 Messaging & Integration Frameworks](#b2b-edi-translators-as2-messaging--integration-frameworks)
  - [AI Invoice OCR, Data Extraction & AP Automation Utilities](#ai-invoice-ocr-data-extraction--ap-automation-utilities)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### E-Invoicing Networks, Peppol Access Points & Global Tax Schemas (Tradeshift / Tungsten Alternatives)

* [Invopop GOBL (Go Business Language)](https://invopop.com) - Open-source engine and JSON/XML schema framework for generating, validating, and exchanging compliant B2B electronic invoices (Peppol, Factur-X, ZUGFeRD, CFDI, SDI, Verifactu) across international networks. ([Source Code](https://github.com))
* [Oxalis (Peppol Access Point)](https://github.com) - Leading open-source reference implementation of a Peppol Access Point enabling automated, standardized cross-border B2B and B2G e-invoice exchange.
* [phase4 (Peppol & AS4 Messaging)](https://github.com) - Open-source Java AS4 messaging library widely deployed in European Peppol and eDelivery B2B invoice networks.
* [Mustangproject (Factur-X / ZUGFeRD)](https://mustangproject.org) - Open-source Java library and CLI tool for creating, reading, and validating hybrid PDF/A-3 + XML e-invoices for European B2B transactions. ([Source Code](https://github.com))
* [KoSIT Validator (EN 16931)](https://github.com) - Official open-source XML validation engine for European electronic invoicing standards (XRechnung / UBL / CII).

### Open-Source ERP, Procurement & Procure-to-Pay (P2P) Suites (Coupa / Ariba Alternatives)

* [Odoo (Purchase, Accounting & E-Invoicing)](https://odoo.com) - Modular open-source ERP uniting purchase orders, three-way vendor bill matching, AI invoice OCR, Peppol e-invoicing, SEPA/NACHA batch payouts, and customer portals. ([Source Code](https://github.com))
* [ERPNext (Buying, Selling & Accounting)](https://erpnext.com) - Comprehensive open-source ERP featuring supplier portals, RFQ/purchase order workflows, automated payment orders, dunning notices, and multi-currency ledgers. ([Source Code](https://github.com))
* [Dolibarr ERP & CRM](https://dolibarr.org) - All-in-one open-source ERP/CRM suite with built-in supplier orders, vendor bills, customer invoicing, mass payment reminders, and SEPA transfers. ([Source Code](https://github.com))
* [iDempiere](https://idempiere.org) - Mature open-source Java ERP and supply-chain platform supporting multi-organization procure-to-pay workflows, EDI, and automated accounting. ([Source Code](https://github.com))

### Open-Source Invoicing, Accounts Payable (AP) & Accounts Receivable (AR) Suites (Bill.com / Melio Alternatives)

* [Invoice Ninja](https://invoiceninja.com) - Leading open-source invoicing, vendor bill, and payment suite featuring self-service client/vendor portals, recurring invoices, automated reminders, and 40+ payment gateways. ([Source Code](https://github.com))
* [Akaunting](https://akaunting.com) - Free, open-source online accounting software for small businesses supporting vendor bills, customer invoicing, client portals, and multi-currency payments. ([Source Code](https://github.com))
* [Crater](https://craterapp.com) - Clean, open-source web and mobile invoicing application built with Laravel and Vue for managing quotes, recurring invoices, and online payments. ([Source Code](https://github.com))
* [BigCapital](https://bigcapital.ly) - Modern open-source core accounting and financial reporting application featuring automated invoicing, bill tracking, and bank reconciliation. ([Source Code](https://github.com))

### B2B Payment Orchestration, ACH / SEPA / ISO 20022 Rails & Ledgers (Tipalti Alternatives)

* [Hyperswitch (Juspay)](https://hyperswitch.io) - Open-source, modular financial switch and payment orchestrator written in Rust supporting multi-processor B2B payment routing, smart retries, and reconciliation. ([Source Code](https://github.com))
* [Moov ACH & ISO 20022](https://moov.io) - Open-source Go libraries and HTTP services for reading, writing, and validating NACHA ACH, Fedwire, and ISO 20022 (`pain.001`) files for automated B2B bank disbursements. ([Source Code](https://github.com))
* [Formance Ledger (Numary)](https://formance.com) - Open-source programmable financial ledger and money-movement orchestration platform for multi-party B2B marketplaces and clearing networks. ([Source Code](https://github.com))
* [Apache Fineract](https://apache.org) - Mature open-source core banking and financial services platform supporting batch payment files, multi-currency accounts, and double-entry ledgers. ([Source Code](https://github.com))

### B2B EDI Translators, AS2 Messaging & Integration Frameworks

* [Bots Open Source EDI Translator](https://readthedocs.io) - Mature open-source Python Electronic Data Interchange (EDI) translator supporting X12, EDIFACT, TRADACOMS, XML, and CSV for B2B purchase orders and invoices. ([Source Code](https://github.com))
* [OpenAS2](https://openas2.org) - Open-source Java implementation of the Applicability Statement 2 (AS2) protocol for secure, encrypted, non-repudiable B2B EDI document transmission over HTTP/S. ([Source Code](https://github.com))
* [Apache Camel](https://apache.org) - Versatile open-source enterprise integration framework with components for AS2, EDI, SWIFT/ISO 20022, SFTP, and ERP APIs. ([Source Code](https://github.com))

### AI Invoice OCR, Data Extraction & AP Automation Utilities

* [Invoice2Data](https://github.com) - Open-source Python library and CLI tool extracting structured vendor, tax, line-item, and total fields from incoming PDF invoices.
* [Docling (IBM Research)](https://github.com) - Open-source document parsing toolkit converting complex multi-page PDF invoices, purchase orders, and remittance advices into clean JSON/Markdown.
* [n8n](https://n8n.io) - Fair-code / open-source workflow automation platform with native ERP, PostgreSQL, email, Slack, and AI Agent nodes for automating AP invoice approval routing. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Sage Network (Sage Business Cloud)](https://sage.com) - Connected cloud accounting, payroll, and B2B digital network enabling automated e-invoicing, supplier-buyer transaction syncing, and instant payments.
* [BILL (formerly Bill.com)](https://bill.com) - AI-powered financial operations platform and B2B payment network connecting millions of businesses to automate accounts payable (AP), accounts receivable (AR), and ACH/wire/check payments.
* [Coupa Business Spend Management (BSM)](https://coupa.com) - AI-driven enterprise Business Spend Management platform and supplier network unifying procurement, e-invoicing, AP automation, treasury, and supply-chain collaboration.
* [SAP Business Network (formerly Ariba Network)](https://sap.com) - World's largest B2B trading partner network connecting millions of buyers and suppliers for automated catalogs, purchase orders, e-invoicing, and supply-chain finance.
* [Tradeshift](https://tradeshift.com) - Cloud-based business commerce and e-invoicing network enabling global buyers and suppliers to collaborate on purchase orders, compliant e-invoices, and early payments.
* [Basware](https://basware.com) - Global enterprise accounts payable automation and networked purchase-to-pay platform offering touchless invoice processing and compliant e-invoicing across 175+ countries.
* [Tungsten Automation (formerly Kofax / Tungsten Network)](https://tungstenautomation.com) - Global B2B e-invoicing and workflow automation network ensuring compliant electronic invoice delivery, tax validation, and intelligent document processing.
