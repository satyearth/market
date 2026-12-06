# Machii Bazzar — Market Capitalization Coverage & Synchronization Report

**Report Generated:** Sunday, 6 December 2026 at 5:38:17 pm  
**Exchange Session Date:** 2026-12-04  
**Primary Identifier:** International Securities Identification Number (ISIN)

---

## 1. Executive Summary

| Metric | Count / Value | % of Total Universe | Status |
| :--- | :--- | :--- | :--- |
| **Total Eligible Instruments** | **5,439** | 100.0% | Complete EOD Universe |
| **Total NSE Listed Equities** | **3,205** | 58.9% | Verified |
| **Total BSE Listed Equities** | **4,751** | 87.4% | Verified |
| **Dual-Listed Equities** | **2,517** | 46.3% | ISIN-Deduplicated |
| **Instruments with Verified Market Cap** | **5,394** | **99.17%** | Verified Instrument Coverage |
| **Eligible Share-Capital Equities (Excl. RE/PP/CCPS)** | **5,394 / 5,416** | **99.59%** | Company Share-Class Denominator (23 non-common excluded) |
| **Instruments with Missing Market Cap** | **45** | **0.83%** | Documented & Unpriced / Non-Common |
| **Aggregate Verified Market Cap** | **₹5,18,08,123 Cr** | — | Real EOD Capitalization |

---

## 2. Multi-Source Ingestion Breakdown

| Source Priority | Source Description | Securities Resolved | Quality / Verification Level |
| :---: | :--- | :---: | :--- |
| **Priority 1** | NSE Official Daily Market Cap Archive (`mcap*.csv`) | 3191 | Exchange-reported EOD Market Cap & Issue Size |
| **Priority 2** | Price × Verified Outstanding Shares | 1849 | Calculated from verified share counts |
| **Priority 3** | Benchmark Blue-Chip Cache (`benchmark_stocks_verified.json`) | 0 | Verified benchmark equities |
| **Priority 4** | BSE Security Master (`bse_list_securities_verified.json`) | 0 | Exchange equity master |
| **Priority 5** | India Listed Company Catalog (`api.dharun.dev/v1/companies` via ISIN) | 211 | ISIN-matched market capitalization |
| **Priority 6** | Indian Equities Dataset (`screener_market_caps.json`) | 143 | Symbol/scrip-matched capitalization |
| **Priority 7** | India Listed Company Catalog (Ticker match fallback) | 0 | Ticker lookup fallback |
| **Priority 8** | Stale-While-Revalidate Session Cache | 0 | Zero-regression carryover |
| **Total Verified** | **All Institutional Sources** | **5,394** | **99.17% Coverage** |

---

## 3. Verified Ranking Segments Distribution

| Segment Key | Ranking Tier Label | Equities Count | Description |
| :--- | :--- | :---: | :--- |
| `top100` | **Top 100 Verified** | 100 | Top 100 market-cap mainboard equities |
| `rank101_250` | **Rank 101–250 Verified** | 150 | Next 150 large/mid mainboard equities |
| `remainingVerified` | **Remaining Verified** | 4,095 | Remaining verified mainboard equities |
| `smePlatform` | **SME Platform** | 1,060 | NSE Emerge & BSE SME equities |
| `unranked` | **Unranked / Unverified** | 34 | Unpriced, partly paid, or dormant equities |
| **Mathematical Sum** | **Complete Stock Universe** | **5,439** | **Equals 5,439** |

---

## 4. Companies with Missing Market Cap & Financial Reasons

A total of **45** securities out of 5,439 (0.83%) remain `null`:

| Symbol | Company Name | ISIN | Exchange | Segment | Reason |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **AIRLTD** | Avishkar Infrastructure Realty Limited | `INE433O01024` | BSE | Mainboard | Unpriced / Inactive listed equity with zero trading volume |
| **ANIRITPP** | Anirit Ventures Limited | `IN9161F01019` | BSE | Mainboard | Partly-Paid shares (PP series); equity capital represented in ordinary shares |
| **ANTALA** | Antala Industries Limited | `INE15Z101013` | BSE | SME | SME equity without verified reference capitalization |
| **APLABPP** | Aplab Limited | `IN9273A01047` | BSE | Mainboard | Partly-Paid shares (PP series); equity capital represented in ordinary shares |
| **ARTEMISADR** | Artemis Adr Marketplace Limite | `INE0D9X01018` | BSE | SME | SME equity without verified reference capitalization |
| **ATLPP** | Allcargo Terminals Limited | `IN90NN701011` | BSE | Mainboard | Partly-Paid shares (PP series); equity capital represented in ordinary shares |
| **AVENIQUE** | Avenique Limited | `INE089E01033` | BSE | Mainboard | Actively traded Mainboard equity not yet covered in verified market-cap sources |
| **BONLON-RE** | Bonlon Industries Limited | `INE0B9A20018` | NSE, BSE | Mainboard | Rights Entitlement (RE series); temporary trading rights, not equity shares |
| **CENTEXTPP** | Century Extrusions Limited | `IN9281A01016` | BSE | Mainboard | Partly-Paid shares (PP series); equity capital represented in ordinary shares |
| **CISTRO** | Cistro Telelink Limited | `INE365C01031` | BSE | Mainboard | Actively traded Mainboard equity not yet covered in verified market-cap sources |
| **COSENER** | Cosmic Energy & Motors Limited | `INE508R01018` | BSE | Mainboard | Unpriced / Inactive listed equity with zero trading volume |
| **EVONILE-RE** | Evonile Pharma Limited | `INE234A20017` | BSE | Mainboard | Rights Entitlement (RE series); temporary trading rights, not equity shares |
| **FRATELLIPP** | Fratelli Vineyards Limited | `IN9401Z01017` | BSE | Mainboard | Partly-Paid shares (PP series); equity capital represented in ordinary shares |
| **FRONTFN** | Frontline Financial Services L | `INE776R01011` | BSE | Mainboard | Unpriced / Inactive listed equity with zero trading volume |
| **GHUSHINE** | Ghushine Fintrrade Ocean Limit | `INE009U01011` | BSE | SME | SME equity without verified reference capitalization |
| **GSAILPP** | G.S. Auto International Limited | `IN9736H01014` | BSE | Mainboard | Partly-Paid shares (PP series); equity capital represented in ordinary shares |
| **IEML-RE1** | Indian Emulsifiers Limited | `INE0RRU20024` | NSE | SME | Rights Entitlement (RE series); temporary trading rights, not equity shares |
| **INDRAYANIPP** | Indrayani Biotech Limited | `IN9007C01029` | BSE | Mainboard | Partly-Paid shares (PP series); equity capital represented in ordinary shares |
| **IRONWO-RE** | Ironwood Education Limited | `INE791H20011` | BSE | Mainboard | Rights Entitlement (RE series); temporary trading rights, not equity shares |
| **JAYKAYPP** | Jaykay Enterprises Limited | `IN9903A01015` | BSE | Mainboard | Partly-Paid shares (PP series); equity capital represented in ordinary shares |
| **JOHNSONCAB** | Johnsoncab Electricals Limited | `INE1ZSR01011` | BSE | SME | SME equity without verified reference capitalization |
| **JTLDEF-RE** | Jtl Defence Limited | `INE140B20022` | BSE | Mainboard | Rights Entitlement (RE series); temporary trading rights, not equity shares |
| **KGES** | Kuberan Global Edu Solutions L | `INE04CO01018` | BSE | Mainboard | Unpriced / Inactive listed equity with zero trading volume |
| **MIHIKA-RE** | Mihika Industries Limited | `INE779Q20017` | BSE | Mainboard | Rights Entitlement (RE series); temporary trading rights, not equity shares |
| **MPFSL** | Mpf Systems Limited | `INE095E01022` | BSE | Mainboard | Actively traded Mainboard equity not yet covered in verified market-cap sources |
| **NAVIGANT** | Navigant Corporate Advisors Li | `INE364T01012` | BSE | SME | SME equity without verified reference capitalization |
| **OLAPP** | Ola Electric Mobility Limited | `IN90LXG01014` | BSE | Mainboard | Partly-Paid shares (PP series); equity capital represented in ordinary shares |
| **OML-RE** | Om Metallogic Limited | `INE0R8Q20018` | BSE | Mainboard | Rights Entitlement (RE series); temporary trading rights, not equity shares |
| **POLYMAC** | Polymac Thermoformers Limited | `INE826P01018` | BSE | SME | SME equity without verified reference capitalization |
| **PRAXIS-RE3** | Praxis Home Retail Limited | `INE546Y20048` | NSE, BSE | Mainboard | Rights Entitlement (RE series); temporary trading rights, not equity shares |
| **RAFL** | Raghuvansh Agrofarms Limited | `INE865P01016` | BSE | SME | SME equity without verified reference capitalization |
| **RAIDEEPIND** | Raideep Industries Limited | `INE923R01019` | BSE | Mainboard | Unpriced / Inactive listed equity with zero trading volume |
| **RAJPUTANA** | Rajputana Investment And Finan | `INE751R01014` | BSE | Mainboard | Unpriced / Inactive listed equity with zero trading volume |
| **RANJEET** | Ranjeet Mechatronics Limited | `INE01A501027` | BSE | SME | SME equity without verified reference capitalization |
| **RITHWIKFMS** | Rithwik Facility Management Se | `INE819Y01015` | BSE | SME | SME equity without verified reference capitalization |
| **SEL** | Sanathnagar Enterprises Limite | `INE367E01033` | BSE | Mainboard | Actively traded Mainboard equity not yet covered in verified market-cap sources |
| **SHRADDHAPP** | Shraddha Prime Projects Limited | `IN9311M01016` | BSE | Mainboard | Partly-Paid shares (PP series); equity capital represented in ordinary shares |
| **SMLMAH-RE** | Sml Mahindra Limited | `INE294B20019` | NSE, BSE | Mainboard | Rights Entitlement (RE series); temporary trading rights, not equity shares |
| **SURAJINDPP** | Suraj Industries Limited. | `IN9170U01035` | BSE | Mainboard | Partly-Paid shares (PP series); equity capital represented in ordinary shares |
| **VECTRAS** | Vectras Enprocon Limited | `INE1FD201014` | BSE | SME | SME equity without verified reference capitalization |
| **VELLORA-RE** | Vellora Impact Limited | `INE530D20012` | BSE | Mainboard | Rights Entitlement (RE series); temporary trading rights, not equity shares |
| **VERTEXPP** | Vertex Securities Limited | `IN9316D01014` | BSE | Mainboard | Partly-Paid shares (PP series); equity capital represented in ordinary shares |
| **VIKSHEN** | Viksit Engineering Limited | `INE965V01020` | BSE | Mainboard | Unpriced / Inactive listed equity with zero trading volume |
| **WARDHEALTH** | Wardwizard Healthcare Limited | `INE048E01013` | BSE | Mainboard | Unpriced / Inactive listed equity with zero trading volume |
| **ZODJRD-RE1** | Zodiac-Jrd-Mkj Limited | `INE077B20026` | BSE | Mainboard | Rights Entitlement (RE series); temporary trading rights, not equity shares |
