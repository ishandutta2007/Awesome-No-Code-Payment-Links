![Awesome No-Code Payment Links](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔗 Awesome-No-Code-Payment-Links

## 🚀 Top No-Code Payment Links Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Hosted Checkout Links, Shareable Payment Pages & Self-Hosted Link Generators*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **No-Code Payment Links**. These tools let anyone create a shareable URL, button, or QR code that opens a hosted checkout page—accepting payments without a website, app, or integration. They are the fastest path from "I have something to sell" to "someone paid me."



**Examples** include Stripe Payment Links, PayPal.Me, Square Payment Links, Gumroad, Lemon Squeezy (acquired by Stripe, sunsetting March 2027), Paystack Payment Pages, Razorpay Payment Links, Mollie Payment Links, GoCardless, ThriveCart, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **genuine but narrow open-source presence**, concentrated in **self-hosted link generators for specific rails** rather than full payment platforms. **Zoneless** is the most complete open-source artifact surfaced—a Stripe-compatible API for stablecoin payments with **Payment Links**, hosted checkout, subscriptions, and marketplace payouts, running on infrastructure you control . **Bitsopay** takes a different approach for India's UPI rail—generating dynamic QR codes and tamper-proof payment links **without a payment gateway**, with no API keys, no fees, and no KYC . The gap versus SaaS is **card network connectivity and tax compliance**—Stripe, Square, and PayPal bundle processing, fraud, and tax handling; open-source gives you the link generator, not the rails.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [💳 SaaS/Hosted Platforms](#-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global **payment links** market is estimated at **~$8.4 billion** (2025, ~12.8% CAGR), sitting within the broader **$29B–$48B+ payment gateway & hosted checkout** ecosystem where hosted solutions capture over **50%** of market share. The sector is **moderately concentrated with winner-take-most dynamics** at the top—led by global card/wallet giants like Stripe, PayPal, and Square—while remaining **regionally fragmented** across local rails (e.g., Razorpay/UPI in India, Paystack in Africa, Mollie in Europe) and specialized Merchant-of-Record (MoR) platforms.

## 💳 SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Payment Links](https://stripe.com/payment-links)** | No-code payment URLs, buttons, or QR codes opening a Stripe-hosted checkout with 20+ payment methods and 30+ languages. | $0/mo + **2.9% + $0.30** per domestic card transaction | **Free forever** to create links; no monthly fee, pay-per-transaction; $10,000 cap on basic pay-what-you-want links. | **~$159B valuation** (Feb 2026 tender offer); ~$6.8B revenue (2025) |
| **[PayPal.Me](https://www.paypal.com/paypalme)** | Shareable `PayPal.Me/yourname` link for instant payments without sharing email or installing an app. | $0/mo + **2.9% + fixed fee** (Goods & Services); free for domestic Friends & Family via balance/bank | **Free forever** to create 1 link per account (max 20 chars, permanent/non-editable); unverified accounts have send/withdraw caps. | **~$45B–$49B market cap** (2026); ~$33.17B revenue (2025) |
| **[Square Payment Links](https://squareup.com/)** | Links, buy buttons, or QR codes for items, donations, tips, and subscriptions with no website required. | $0/mo + **3.3% + $0.30** per transaction (drops to **2.9% + $0.30** on Square Plus at $49/mo) | **Free forever** on Square Free ($0/mo); unlimited links & volume (custom rates above $250k/yr). | **~$12.6B gross profit outlook** (Block, Inc., Square parent) |
| **[Mollie Payment Links](https://www.mollie.com/)** | Shareable URLs for one-off or reusable checkouts with European local payment methods (iDEAL, SEPA, Klarna). | $0/mo + **1.80% + €0.25** (EU consumer cards); €20/mo+ only for POS hardware tiers | **Free forever** pay-as-you-go online tier; unlimited payment links, pay only per successful transaction. | **$6.5B valuation** (Series C); ~$110M–$210M+ est. annual revenue |
| **[Razorpay Payment Links](https://razorpay.com/)** | Dashboard/API payment links for India & SEA supporting UPI, cards, NetBanking, partial payments, and SMS reminders. | ₹0/mo + **2% + 18% GST** per domestic transaction | **Free forever** setup & ₹0 AMC; new merchants get **90-day 0% platform fee** promo up to **₹5,00,000** cumulative volume. | **~$5B–$6B IPO target valuation** ($7.5B peak); ~₹3,783 Cr (~$440M) FY25 revenue |
| **[GoCardless](https://gocardless.com/)** | Bank-to-bank Direct Debit and Pay by Bank (UK Faster Payments, SEPA Instant) via Hosted Payment Pages. | Pay-per-transaction on Standard tier (e.g., **0.15% + £0.05** or **£0.85** fixed on enterprise frameworks) | **No permanent free tier** for live payments; **free developer sandbox** for testing, live transactions require a paid tier. | **~$1.1B–$1.2B** (€1.05B acquisition by Mollie, Dec 2025); ~$201M (£160.9M) FY25 revenue |
| **[Paystack Payment Pages](https://paystack.com/)** | Shareable one-time, subscription, and product payment pages for Africa (Nigeria, Ghana, Kenya, South Africa). | $0/mo + **1.5% + ₦100** local in Nigeria (₦100 waived under ₦2,500; capped at ₦2,000) | **Free forever** setup & dashboard; Starter (unregistered) businesses have lifetime/single-transaction caps until KYC upgrade. | **$200M+** (acquired by Stripe, Oct 2020) |
| **[Gumroad](https://gumroad.com/)** | Creator storefront & checkout links acting as Merchant of Record (MoR) for digital products and memberships. | $0/mo + **10% + $0.50** per direct sale (+ card processing); **30%** on Discover marketplace | **Free forever** to list & sell ($0/mo); fee drops to 5% + $0.50 after $20k/mo in sales; $10–$100 minimum payout threshold. | **~$100M** historical private valuation; ~$17.8M revenue (2025) |
| **[ThriveCart](https://thrivecart.com/)** | Checkout & funnel platform for course creators with upsells, order bumps, A/B testing, and 0% platform transaction fees. | **$47/mo** (or $37/mo billed annually at $444/yr); legacy **$495 lifetime** license | **No permanent free tier**; **30-day free trial** with full access to checkout builder and Academy Starter (100 GB storage). | **$35M Series A raised**; est. $10M+ ARR ($2B–$8B+ cumulative GMV) |
| **[Lemon Squeezy](https://www.lemonsqueezy.com/)** | Merchant of Record platform (acquired by Stripe; **sunsetting March 31, 2027**—migration only). | $0/mo + **5% + $0.50** per transaction (+ international/payout surcharges) | **Free forever** to set up ($0/mo); **new sign-ups closed Nov 16, 2026**, existing stores must migrate before March 31, 2027. | **Undisclosed** (acquired by Stripe, 2024) |



## 🛠️ Open-Source GitHub Projects

- **[Hyperswitch](https://github.com/juspay/hyperswitch)** [![GitHub_Stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=social&color=white)](https://github.com/juspay/hyperswitch/stargazers)  
  **Open-source payments switch & composable checkout** (Rust, Apache 2.0)—orchestrates multiple payment processors (Stripe, Adyen, PayPal, etc.) with APIs and **hosted checkout experiences** on your own infrastructure.

- **[Polar](https://github.com/polarsource/polar)** [![GitHub_Stars](https://img.shields.io/github/stars/polarsource/polar?style=social&color=white)](https://github.com/polarsource/polar/stargazers)  
  **Open-source Merchant of Record & billing platform** (Python/TypeScript, Apache 2.0)—built for developers and creators with **hosted checkout links**, product pages, subscriptions, and customer portals.

- **[BTCPay Server](https://github.com/btcpayserver/btcpayserver)** [![GitHub_Stars](https://img.shields.io/github/stars/btcpayserver/btcpayserver?style=social&color=white)](https://github.com/btcpayserver/btcpayserver/stargazers)  
  **Self-hosted Bitcoin & Lightning payment processor** (C#/.NET, MIT)—natively includes **hosted payment pages, payment links, invoicing, crowdfunding, and POS apps** with zero intermediary fees.

- **[FOSSBilling](https://github.com/FOSSBilling/FOSSBilling)** [![GitHub_Stars](https://img.shields.io/github/stars/FOSSBilling/FOSSBilling?style=social&color=white)](https://github.com/FOSSBilling/FOSSBilling/stargazers)  
  **Free & open-source billing and client management** (PHP, Apache 2.0)—supports **hosted invoice/payment links** and multiple payment gateways for hosting, SaaS, and digital services.

- **[Bitcart](https://github.com/bitcart/bitcart)** [![GitHub_Stars](https://img.shields.io/github/stars/bitcart/bitcart?style=social&color=white)](https://github.com/bitcart/bitcart/stargazers)  
  **Self-hosted multi-crypto payment processor** (Python/FastAPI, MIT)—generates automated invoices and **hosted checkout links** for BTC, ETH, USDT, and more.

- **[Zoneless](https://github.com/zonelessdev/zoneless)** [![GitHub_Stars](https://img.shields.io/github/stars/zonelessdev/zoneless?style=social&color=white)](https://github.com/zonelessdev/zoneless/stargazers)  
  **Open-source Stripe alternative for stablecoins** (Apache 2.0)—**Payment Links**, hosted checkout, subscriptions, marketplace accounts, and payouts in **USDC** from infrastructure you control. **Stripe-compatible API** with Node, Python, and PHP SDKs; production-proven for PromptBase (500,000+ users).

- **[Bitsopay](https://pypi.org/project/bitsopay/)** *(PyPI)*  
  **Open-source UPI payment link and QR code generator** (Python 3.11+)—turns a UPI ID and amount into a **tamper-proof payment link** or QR code **without a payment gateway**. **Critical caveat**: **never sees or moves money** and **cannot detect payment**—you confirm in your bank/UPI app and record with `mark_paid`. **Zero fees, no API keys, no KYC**.



### Additional Strong Open-Source Options



- **None identified beyond Zoneless and Bitsopay for no-code payment links.** The search results do not surface other open-source projects with hosted checkout link generation, shareable payment pages, or QR code payment links.



**Frameworks for building custom systems**: For a **Stripe-compatible payment link API for stablecoins**, **Zoneless** provides Checkout Sessions, Payment Links, subscriptions, and marketplace payouts with Node/Python/PHP SDKs . For **zero-fee UPI payment links in India**, **Bitsopay** generates tamper-proof links and QR codes without a gateway—but requires manual payment confirmation . **No open-source project provides card network connectivity**—Stripe, Square, PayPal, and Razorpay bundle card processing, fraud, and tax handling; open-source gives you the link generator, not the rails.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Payment links vs. checkout platforms vs. MoR are distinct**: Stripe Payment Links, Square Payment Links, and Mollie Payment Links are **hosted checkout link generators**—they create a URL that opens a payment page . ThriveCart is a **checkout/funnel platform**—it builds high-converting checkouts with upsells, not just a bare link . Gumroad and Lemon Squeezy are **Merchant of Record platforms**—they handle tax collection and remittance worldwide . These solve different problems and are not interchangeable.

- **Lemon Squeezy is sunsetting**: **Stops processing payments on March 31, 2027**—do not adopt for new deployments . Existing users must migrate.

- **PayPal.Me links are permanent and non-editable**: **One link per account**, **cannot be changed after creation**, and **cannot be deleted**—only deactivated . Choose your link name carefully.

- **Bitsopay never touches money**: It generates UPI links and QR codes but **cannot detect payment**—you must manually confirm in your bank/UPI app and record with `mark_paid` . It is a link generator, not a payment processor.

- **Zoneless is stablecoin-only**: It processes **USDC**, not cards or bank transfers . It is a Stripe-compatible API for crypto rails, not a general-purpose payment processor.



## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-No-Code-Payment-Links&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-No-Code-Payment-Links&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-No-Code-Payment-Links**! 🙏 If you found this curated list helpful, please consider **starring** ⭐, **forking** 🍴, and **sharing** 📢 this repository with others.

If you'd like to support ongoing curation and maintenance, you can [☕ Buy Me a Coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007).

---

**Made for freelancers, small business owners, and developers evaluating no-code payment link and hosted checkout infrastructure.**  

Let's make payment link choices more open, rail-aware, and honestly scoped.
