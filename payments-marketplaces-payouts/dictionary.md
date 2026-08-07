# Payments, Marketplaces & Payouts — Dictionary

**1099-K** — A US tax form a payment platform must file (and send to sellers) reporting the gross amount of payments processed for that seller in a year, once IRS thresholds are met. It reports gross volume, not profit — the seller still nets out fees and refunds themselves.

**AML (Anti-Money Laundering)** — The body of laws and internal controls aimed at preventing criminals from disguising illegally obtained money as legitimate funds flowing through the platform. In practice it drives KYC/KYB checks, transaction monitoring, and suspicious-activity reporting.

**account takeover** — Fraud where an attacker gains unauthorized control of a legitimate buyer's or seller's account (via stolen credentials, etc.) and uses it to steal funds, place fraudulent orders, or redirect payouts.

**application fee** — The cut a platform takes from a payment processed through a connected account, collected on top of (or as a portion of) the charge. Functionally the platform's take rate expressed as an actual transaction line item.

**available balance** — The portion of an account's funds that has cleared any hold period and is eligible to be paid out right now, as opposed to funds still pending.

**balance transaction** — A single ledger entry recording one event's effect on a balance — a charge, a fee, a refund, a payout, an adjustment — each with its own amount, currency, and net effect. The balance is the sum of its balance transactions.

**beneficial owner** — An individual who ultimately owns or controls a business entity (typically above a percentage threshold, e.g. 25%), even if not the named legal signer. KYB requires identifying beneficial owners to prevent hiding real ownership behind shell entities.

**buyer** — The party purchasing goods or services on a marketplace; the source of funds in a transaction.

**capabilities** — The specific payment functions (e.g. card charges, transfers, payouts) that a connected account has been approved and enabled for. An account can have a subset of capabilities active while others remain pending or requested.

**charge** — The core transaction event where money is taken from a buyer's payment method. A charge may later be linked to fees, transfers, refunds, and disputes.

**chargeback** — A forced reversal of a card payment initiated by the buyer's card-issuing bank (often after the cardholder disputes the transaction), pulling funds back from the merchant. Distinct from a merchant-initiated refund.

**clawback** — The platform or processor reclaiming funds already paid out to a seller, typically because of a chargeback, refund, or fraud discovered after payout — often resulting in a negative balance if the seller has no available funds to cover it.

**collusion** — Fraud where two or more parties (e.g. a buyer and seller, or multiple fake seller accounts) coordinate to exploit the platform — for example fake transactions to generate payouts, or arranged disputes to extract refunds.

**connected account** — An individual seller's or merchant's account within a platform's payments system (e.g. a Stripe Connect account), through which their transactions, balances, and payouts are tracked, separate from the platform's own account.

**cross-border payout** — Sending payout funds to a seller whose bank account is in a different country than the platform's operating currency, which typically involves FX conversion, additional compliance checks, and sometimes different payout rails or timing.

**destination charge** — A charge model where the buyer's payment is charged to the platform's account, and the platform immediately routes (transfers) the seller's portion to the connected account, letting the platform control checkout and hold primary liability for the charge.

**direct charge** — A charge model where the payment is charged directly to the connected account (the seller), with the platform only taking an application fee on top. The seller, not the platform, is the merchant of record and bears direct liability for that charge.

**dispute** — The formal process triggered by a chargeback, where the merchant can contest the cardholder's claim by submitting evidence; "dispute" is often used interchangeably with "chargeback" though technically it's the resolution process around one.

**dispute window** — The time period during which a buyer can file a dispute/chargeback on a transaction, and separately the time period the merchant has to respond with evidence once one is filed. Windows vary by card network and dispute reason.

**escrow** — Holding funds from a transaction in a neutral, restricted state — not yet released to the seller — until some condition is met (e.g. delivery confirmation, dispute window closing), reducing risk for one or both parties.

**evidence** — The documentation (receipts, tracking numbers, communication logs, signed agreements) a merchant submits during representment to prove a disputed charge was legitimate.

**friendly fraud** — A chargeback filed by a genuine buyer who did receive the goods/services but disputes the charge anyway (falsely claiming non-receipt, unauthorized use, or dissatisfaction) to get a refund outside the merchant's normal process.

**funds flow** — The end-to-end path money takes through a system: from buyer's payment method, through the platform/processor, split among fees and seller shares, into holds/balances, and out via payout — the overall map of who gets what, when.

**FX / foreign exchange** — The conversion of money from one currency to another, which happens whenever a buyer pays in one currency but the seller is paid out in another, typically at a rate that includes a margin/spread.

**gross vs net** — Gross is the total transaction amount before any deductions; net is what remains after subtracting fees, refunds, and other deductions. A seller's payout is a net figure derived from gross sales.

**hold** — A temporary restriction preventing funds from being included in the available balance or paid out, imposed for reasons like new-account risk, high dispute rates, or large/unusual transactions.

**hosted checkout** — A payment page hosted and secured by the processor/platform rather than the merchant's own servers, so sensitive card data never touches the merchant's infrastructure — reducing PCI scope for the merchant.

**hosted onboarding** — A pre-built, processor-hosted flow that collects a seller's identity, business, and bank details (for KYC/KYB and payout setup) without the platform having to build or store that sensitive data itself.

**identity verification** — The process of confirming a person is who they claim to be, typically via government ID, selfie match, or database checks, as part of KYC.

**intermediary** — A party sitting between the buyer and the ultimate seller in a funds flow — most commonly the platform/marketplace itself, which processes payment before routing it onward.

**KYB (Know Your Business)** — Verification of a business entity's legitimacy — registration, ownership structure, beneficial owners, address — before onboarding it as a connected account/merchant.

**KYC (Know Your Customer)** — Verification of an individual's identity before letting them transact meaningfully on the platform, typically required by regulation for anyone receiving payouts.

**ledger** — The authoritative record of every financial event (charges, fees, transfers, refunds, payouts) and their running effect on balances, used for accounting and reconciliation.

**liability map** — A reference showing, for a given charge type or flow (direct charge, destination charge, etc.), which party — platform or seller — is legally and financially responsible for chargebacks, refunds, and compliance on that transaction.

**marketplace** — A platform that connects multiple independent buyers and sellers and facilitates transactions between them, typically taking a fee, without itself owning the goods/services being sold.

**merchant of record** — The legal entity that appears on the buyer's statement, is responsible for the transaction to the card networks, and bears primary liability for chargebacks and refunds on that charge — may be the platform or the individual seller depending on the charge model.

**merchant / seller** — See seller / merchant.

**multi-currency** — The ability of a payment system to accept, process, or pay out in more than one currency, requiring handling of FX conversion and per-currency balances.

**multi-seller cart** — A single checkout containing items from more than one seller, requiring the payment to be split (via split payments/transfers) among multiple connected accounts after a single buyer charge.

**negative balance** — When a connected account's balance goes below zero, usually because refunds, chargebacks, or clawbacks exceeded the account's available funds — the platform typically recovers this from future sales or a reserve.

**on-behalf-of** — A parameter/setting where a platform processes a charge but designates a connected account as the effective party for purposes like statement descriptor, payout timing rules, or country-specific requirements, without that account being the direct charge target.

**partial refund** — A refund of less than the full charge amount, leaving the buyer charged (and the seller credited) for the remainder.

**payout** — The transfer of a seller's or merchant's available balance from the platform/processor out to their external bank account.

**payout schedule** — The cadence (e.g. daily, weekly, manual) on which a connected account's available balance is automatically paid out.

**PCI DSS (Payment Card Industry Data Security Standard)** — The security standard that any entity storing, processing, or transmitting cardholder data must comply with, covering encryption, access control, and network security.

**PCI scope** — The subset of a merchant's systems that fall under PCI DSS requirements because they touch raw card data; using hosted checkout or tokenization shrinks this scope significantly.

**pending balance** — The portion of an account's funds from recent transactions that have not yet cleared their hold period and so are not yet available for payout.

**platform account** — The marketplace's own top-level account within the payments system, under which all connected (seller) accounts sit, and through which platform-level fees and settings flow.

**presentment currency** — The currency the buyer sees and is charged in at checkout, which may differ from the currency the seller is ultimately settled/paid out in.

**reconciliation** — The process of matching a platform's internal ledger against external records (processor reports, bank statements) to confirm every transaction, fee, and payout is accounted for and balances agree.

**refund** — Returning some or all of a charge's funds back to the buyer, initiated by the merchant or platform (as opposed to a chargeback, which the buyer's bank forces).

**representment** — The merchant's formal act of contesting a dispute by submitting evidence back to the card network/issuer, attempting to overturn the chargeback and reclaim the funds.

**reserve** — Funds a platform withholds from a seller's balance (a fixed amount or percentage) as a buffer against future refunds, chargebacks, or losses, rather than paying out the full available balance.

**risk hold** — A hold placed specifically because a transaction, account, or pattern of activity was flagged as elevated-risk (unusual volume, high dispute rate, new account, etc.).

**rolling reserve** — A reserve structure where a percentage of each transaction is held back for a fixed period (e.g. 90 days) on a rolling basis, so at any time some recent slice of revenue is withheld while older slices release.

**sales tax / VAT** — Consumption taxes collected on a sale — sales tax (US, collected at point of sale by jurisdiction) or VAT (value-added tax, common outside the US, collected at each stage of production/sale) — that a marketplace may need to calculate, collect, and remit depending on where it operates and who is legally responsible.

**sanctions screening** — Checking buyers, sellers, and transactions against government sanctions/watchlists (e.g. OFAC) to ensure the platform isn't transacting with prohibited individuals, entities, or countries.

**seller / merchant** — The party providing goods or services and receiving payment (net of fees) on a marketplace; the destination of funds in a transaction.

**separate charges and transfers** — A funds-flow pattern where the charge to the buyer and the transfer of funds to the seller's connected account are two distinct, independently-timed operations, rather than being bundled into one destination charge — giving the platform more control over timing and splitting.

**settlement** — The point at which a transaction's funds are actually finalized and moved between the parties' financial institutions, as opposed to authorization, which just reserves the funds.

**settlement currency** — The currency in which a seller's balance is actually held and paid out, which the platform converts to via FX if it differs from the presentment currency.

**split payment** — Dividing a single transaction's proceeds among multiple recipients (e.g. platform fee + one or more sellers) according to defined shares.

**take rate** — The percentage (or flat fee) of a transaction's value that the platform keeps as its own revenue.

**TIN / tax ID** — Taxpayer Identification Number — a government-issued identifier (SSN, EIN, etc.) collected from sellers for tax reporting purposes, such as issuing a 1099-K.

**tax reporting** — A platform's obligation to track and report sellers' transaction volumes to tax authorities and to the sellers themselves, most commonly via forms like the 1099-K.

**tokenization** — Replacing sensitive card data with a non-sensitive substitute token that can be used to reference the original data for future transactions, without the merchant ever storing the real card number — a key tool for reducing PCI scope.

**transaction laundering** — A fraud scheme where a bad actor processes payments for an illegal or undisclosed business by routing them through a legitimate-looking merchant account, hiding the true nature of the transactions from the processor.

**transfer** — Moving funds from the platform's balance to a connected account's balance (or between accounts), distinct from a charge (which pulls funds from a buyer) or a payout (which sends funds to an external bank).

**transfer group** — An identifier used to tag a charge and its related transfers together, so a platform can track and reconcile which transfers correspond to which original charge, especially useful in multi-seller cart splits.

**VAT** — See sales tax / VAT.
