# Radiant Thermal Null Token for Institution-to-Person Authentication via Phone Torch

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Authentication Systems](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=authentication-systems)

---

### Why We Invented This Technology
Every authentication system assumes proof flows one way: the customer must prove who they are to the bank, agency or carrier, while the institution that phones, texts or emails proves nothing back. The only advice is "hang up and call the number on your card". This leaves over a billion phone-banking users unable to verify an inbound contact. US consumers filed more than a million imposter-scam reports for 2025, with $3.5 billion in reported losses, and bank impersonation produced the largest losses in the roughly $1 billion business-impersonation subcategory; victims are often older people who lose life savings to a "move your money to a safe account" call. It stays unsolved because nobody owns the channel between institution and customer: caller ID is spoofable, carrier call-signing attests the number rather than the organisation or the purpose of the call, and banks treat the loss as the customer's mistake rather than an authentication failure of their own.

### The Innovation
## Abstract
A passive, battery-free biopolymer token lets a person test, mid-call, whether the party contacting them is the genuine institution. The token holds thermally isolated thermochromic tiles, each with a secret radiant absorptance and thermal time constant that the issuer measures at enrolment. The institution sends a torch-flicker waveform to the person's own phone, and the torch radiantly heats the tiles. Only a waveform computed from the enrolled thermal model brings every tile to the same temperature at chimed instants, seen as one uniform colour. An impostor without the model produces a mottled token. This equal-temperature (null) test is independent of room temperature and torch brightness.

## Background & Prior Work
Caller-ID attestation (STIR/SHAKEN) and branded calling authenticate numbers, not the purpose of a contact, and do not cover SMS or email. In-app call confirmation needs the institution's app and a trustworthy phone. Patent literature covers shared-key code comparison on a smartphone (US20150063552A1), logged agent-call records (USPTO 12483555) and playback of a customer-recorded voice sample (US9961197B2). Static shared secrets such as SiteKey images and Entrust grid cards can be read aloud to a scammer and replayed.

Thermal security materials include heat-revealed codes with a wrong-temperature lockout (TU Wien), staggered-threshold thermochromic fluorescent materials, and a liquid-metal PUF whose key is exposed only during the heating transient (Nature Communications, 2026). In all of these a reader authenticates the object. None uses the object as a passive verifier of a remote party's waveform, and none uses an isothermal null as the acceptance criterion.

## Competitive Landscape & Strategic Edge
Carriers and branded-calling vendors, banking apps and FIDO-style authenticators all place trust in the handset or network. Their blind spot is that the phone is exactly what scammers manipulate, through spoofing, remote-access tools and overlay malware. Here the phone is only an untrusted lamp. The secret lives in the institution's database and in the physical thermal parameters of a token the person holds. The token has no electronics, pairing, app account or battery, so agencies and utilities whose customers have no app can mail it with a card or bill. The person cannot read the secret aloud because it is never visible, even under plain torchlight.

## Core Concept
**Inversion.** In a conventional physical unclonable function (PUF), a reader challenges a tag to authenticate the tag. Here the tag authenticates the party that holds its enrolled model. The token physically computes K exponentially weighted integrals of the incoming radiant waveform. It "accepts" only when those integrals, weighted by secret per-tile gains, coincide.

**Token construction (design values and estimates, not test results).**
- **Body:** a fob about 30 × 45 × 7 mm in moulded cellulose pulp or PLA, with a white diffusing mixing cavity on the phone side that spreads torch light over the tile field.
- **Tiles:** K = 6 secret tiles plus one shielded reference tile, each 4 × 4 mm.
- **Membrane:** each tile is a melanin-loaded silk fibroin, chitosan or regenerated-cellulose membrane (sepia melanin or polydopamine), opaque to visible light, suspended across a frame cell.
- **Absorptance a_i (0.5–0.95):** set by a rear-face halftone of white reflective dots, inkjet-printed per token over the melanin.
- **Areal heat capacity C_i (about 250–1,800 J/m²K):** set by membrane thickness of 0.15–1.0 mm.
- **Loss coefficient h_i (about 25–40 W/m²K):** set by sealed still-air gaps of 2–4 mm on both faces, and trimmed by rear-face infrared emissivity (partial low-emissivity overprint).
- **Indicator:** the viewer face carries a 30–50 µm coat of cholesteryl-ester thermochromic liquid crystal (TLC) microencapsulated in gelatin–gum arabic. Its red-start is about 36 °C with a colour-play bandwidth of about 10 K, and the melanin membrane is its black backing.
- **Window:** a clear cellulose-acetate window seals the front.
- **Appearance:** all tiles look identical at rest (black).

**Thermal model.** Each tile's rise above ambient, θ_i, follows

C_i dθ_i/dt = a_i·s·u(t) − h_i·θ_i

where u(t) ∈ [0,1] is the torch duty and s is the unknown full-torch irradiance at the tiles. With gain g_i = a_i/h_i and time constant τ_i = C_i/h_i:

θ_i(t) = g_i·s ∫₀ᵗ u(t′)·e^(−(t−t′)/τ_i) dt′/τ_i

The acceptance condition is θ_i(t_r) = θ_j(t_r) for all tiles. The factor s cancels from this condition, and ambient temperature never enters it. Unknown phone model and room temperature therefore shift only the common colour, not the match.

**Manufacture and enrolment.**
1. The issuer draws a random key waveform u* (bang-bang, segments ≥ 3 s, 60–90 s long).
2. It picks τ_i log-spaced over about 8–50 s.
3. It prints g_i ∝ 1/φ_{u*}(τ_i), where φ is the integral above. This guarantees that a nulling waveform exists.
4. A long-wave infrared camera records each token's step response to a calibrated lamp, about 30 s per tray of tokens.
5. The as-built (g_i, τ_i) are fitted, with a two-pole model if needed, and stored against the token ID. Nothing secret is stored on the token.

**Waveform synthesis.** For each session the server solves a linear programme over duty slots d_n ∈ [0,1] of 100 ms each. With A_in = g_i(e^(−(t_r−t_{n+1})/τ_i) − e^(−(t_r−t_n)/τ_i)), the constraint is |Σ_n A_in·d_n − θ*| ≤ δ/2 for every tile. It is imposed at each second of a ≥ 4 s dwell after each readout instant.

Three readout instants form a "null ladder", with common rises in the ratio 1 : 1.6 : 2.5. For any s and ambient in range, at least one null then falls inside the TLC colour band without calibration or feedback. A randomised objective yields a different waveform each session. Tokens whose as-built parameters fail the dwell or ladder feasibility test are rejected at issuance.

**Session.**
1. The caller, or a link in the SMS or email, opens a page that drives the torch through the browser torch constraint or a native app.
2. The person lays the phone face-down, sets the token over the torch and watches.
3. At each of three chimes they apply one rule, printed on the token: *genuine only if all six tiles show one colour while the reference tile stays black*.
4. A black reference tile proves the tiles were driven and that ambient is below the colour band.

Under a blind waveform the tile temperatures spread by roughly ±30–40% of the rise, which shows as mixed red, green, blue and black.

**Security estimate.** Relaxation kernels are poorly conditioned, so the K tiles provide roughly r ≈ 4 independent constraints, not K − 1. The blind-acceptance probability is p ≈ Π_{m=1..r}(2δ/σ_m), where σ_m is the blind-outcome spread along mode m. With δ ≈ 1.5 K and σ ≈ 12 K, and allowing for three looks, p is of order 10⁻³–10⁻² per attempt. This is an estimate to be confirmed by Monte Carlo simulation. Each attempt costs about 90 s of victim cooperation and fails visibly.

**Optional embodiments.**
- **Second tile zone:** an independent zone over a second inlet roughly squares the bound.
- **Wick odometer:** a dyed bio-wax (fatty acid or ester melting at about 40–45 °C) on a cellulose wick beside a dedicated absorber advances only while molten. It gives a monotonic use gauge that the institution can quote ("your gauge should read about 3") to expose covert harvesting sessions. The advance per session needs empirical calibration.

## Physics & Logical Feasibility
- **Energy balance:** phone torches emit roughly 0.1–0.3 W optical (estimate). At about 50% cavity coupling onto about 1.1 cm² of tiles, s ≈ 400–1,200 W/m². The steady-state rise a·s/h is then about 6–33 K, which covers target rises of 8–20 K. Weak torches in cold rooms give no colour and fail safe.
- **Loss terms:** a 3 mm air gap conducts 0.026/0.003 ≈ 8.7 W/m²K. Linearised radiation, 4εσT³, is about 5.8 W/m²K at ε = 0.9 and 305 K. Emissivity is therefore a real tuning term.
- **No convection:** the gap Rayleigh number is about 50, far below the 1,708 onset, so losses do not depend on orientation.
- **Lumped behaviour:** the Biot number is at most about 0.06 per face.
- **Timing:** τ = C/h gives 7–50 s, and 100 ms slots leave about 1% ripple.
- **Linearity:** radiative nonlinearity perturbs total loss by a few percent over a 20 K rise, which is inside δ.

Critical assumption: s stays constant during a session. LED thermal droop violates this and must be bounded.

## Implementation Readiness & Key Constraints
- **Months 0–6:** bench tokens, an infrared enrolment rig, the LP solver, and torch-timing characterisation across about 30 phone models.
- **Months 6–12:** human-factors trials of colour-match judgement, including older adults and colour-vision deficiency, plus Monte Carlo and red-team measurement of blind acceptance.
- **Months 12–24:** a pilot with one bank or utility.

All materials are commercially available: silk, chitosan, melanin and polydopamine inks, cholesteryl-ester TLC slurries and microbolometer cameras. Estimated development cost is under $15M, well below the ceiling.

Key constraints:
- TLC hue drift and membrane moisture uptake (hermetic sealing, re-enrolment life).
- Browser torch access varies by platform, with a native-app fallback.
- Torch droop needs a duty ceiling of about 70% and per-model tables.
- A 3-minute rest between sessions is needed for a cold start.

## Utility & Purpose
Impostor scams succeed because the contacted person has nothing to test the caller against. The token gives them a physical, binary test usable during the conversation on the phone they already own, with no app, account, typing or secret to remember. Beneficiaries include bank customers, benefit and tax recipients, utility customers and especially older adults targeted by "bank security" and "government agent" calls. Institutions gain a way to make outbound fraud-alert calls believable. The printed rule, "no uniform colour, hang up", gives call-centre scripts and public-awareness campaigns a concrete, verifiable instruction in place of generic vigilance advice.

## Potential Applications & Impact
- **Near-term:** fraud-desk callbacks, collections and benefits outreach, utility disconnection notices, courier and tax-authority contacts, and enterprise help-desk calls to employees (an anti-vishing control).
- **Multi-issuer:** one fob can carry tile zones for several institutions.
- **Email and SMS:** the same page works from a link, since a failing token exposes a phishing page.

More broadly, the concept offers analogue matched-filter verification in passive matter as an alternative to on-token cryptography. It also provides a calibration-free null readout that could transfer to other human-read physical indicators, such as cold-chain or sterilisation tags. Publishing the enrolment and synthesis methods openly lets small banks, credit unions and public agencies in low-resource settings deploy institution-to-person authentication without licensing.

## Market/Adoption Feasibility (If Applicable)
Token materials are low-cost biopolymers and printed coatings. A plausible volume cost is $1–2 per token (estimate), comparable to card-mailing costs. Enrolment is camera-parallel across trays. Server cost per session is one small LP. Adoption barriers are distribution logistics, user education, the form factor (a 7 mm fob, not a wallet card) and platform torch APIs. Enablers are universal phone torches, existing card-mailing channels, and regulatory pressure on banks to reimburse impostor-fraud losses, which creates a direct return on investment. Issuers can start with high-risk customer segments and extend the same server infrastructure to further tokens.

## Risk & Counterarguments
- **Modest per-attempt security:** the estimate of about 10⁻³ is limited by ill-conditioned thermal kernels and may prove worse in tests.
- **Parameter harvesting:** a scammer could coach a victim through chosen waveforms and learn the parameters from described colours. The printed rule "the caller never asks what you see" and the odometer mitigate this but do not eliminate it.
- **Replay:** the token is stateless, so a valid waveform captured by phone malware is replayable until reissue.
- **Relay:** real-time relay is possible if the institution serves waveforms on demand, so issuance policy must bind them to institution-originated sessions.
- **Human and environmental limits:** colour-match judgement varies with lighting and colour vision, and ambient outside about 15–32 °C fails safe.
- **Social engineering:** scammers may claim "the token is broken".
- **Standards:** consumer-product and accessibility standards apply.

## Open Questions & Future Research Directions
- What effective rank and blind-acceptance rate result across manufactured parameter distributions?
- Can non-diffusive or nonlinear passive elements (hysteretic thermochromics, phase-change plateaus) raise entropy without losing the invariance to ambient and source power?
- What tolerance δ do untrained users achieve, and do luminance-contrast indicators serve colour-deficient users?
- How stable are the as-built parameters over years of humidity and thermal cycling?
- Can per-session announced pairings (tiles nulling in declared pairs) bind the response to the transaction context?
- Can a wallet-card thickness be reached with aerogel isolation?
- Can a cumulative-dose element make the token stateful enough to resist replay?

## Novelty Threshold Justification
**Medium Novelty** (cross-domain synthesis with a new acceptance principle). This rests on recall and three searches, not an exhaustive clearance.

The closest prior art found is the liquid-metal transient-thermal PUF (https://www.nature.com/articles/s41467-026-78973-0), heat-revealed codes with lockout (https://euro-security.de/en/secret-code-only-visible-when-heated/), and bank-to-customer call authentication patents (https://patents.google.com/patent/US20150063552). Relative to these, the new elements are:
1. Reversing the PUF direction, so a passive token verifies the model-holder's radiant waveform.
2. Acceptance by an isothermal null across tiles of differing gain and time constant, invariant to ambient temperature and source power.
3. Gain-encoded manufacture from a key waveform, with LP synthesis from as-built thermography.
4. An untrusted phone torch as the only hardware, with the human eye as null detector.

## References & Prior Art Checks
From recall (no URL retrieved):
- STIR/SHAKEN (IETF RFC 8224).
- Bank of America SiteKey.
- Entrust IdentityGuard grid cards.
- Cholesteryl-ester thermochromic liquid crystals with gelatin–gum arabic microencapsulation.
- 3M MonitorMark wicking time–temperature indicators.

Found by search:
- [Liquid-metal PUF, Nature Communications](https://www.nature.com/articles/s41467-026-78973-0)
- [TU Wien heat-revealed code](https://euro-security.de/en/secret-code-only-visible-when-heated/)
- [Thermochromic fluorescent materials, Nanowerk](https://www.nanowerk.com/spotlight/spotid=63714.php)
- [US20150063552A1](https://patents.google.com/patent/US20150063552)
- [US9961197B2](https://patents.google.com/patent/US9961197B2/en)
- [USPTO 12483555](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12483555)

**Prior art searched:**
1. "thermochromic security feature authentication smartphone flashlight photothermal heating reveal hidden code temporal pattern". Used the Nanowerk and TU Wien results; no result combined torch heating with a keyed temporal waveform.
2. "thermal physical unclonable function transient thermal response time constant challenge response authentication tag thermography". Used the liquid-metal PUF result.
3. "bank proves identity to customer during phone call verification code card "reverse authentication" OR "mutual authentication" caller verification impersonation scam patent". Used US20150063552A1, US9961197B2 and USPTO 12483555; no physical-token result appeared.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/radiant-thermal-null-token-for-institution-to-person-authentication-via-phone-torch)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-radiant-thermal-null-token-for-institution-to-person-authentication-via-phone-torch)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-radiant-thermal-null-token-for-institution-to-person-authentication-via-phone-torch)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Radiant-Thermal-Null-Token-for-Institution-to-Person-Authentication-via-Phone-Torch.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Radiant-Thermal-Null-Token-for-Institution-to-Person-Authentication-vi.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Radiant-Thermal-Null-Token-for-Institution-to-Person-Authentication-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/zVddtmivXlt64FdetjxDAlofVOLXiQP4PwdQ_rw9sLg)
- [View Implementation Guide on Arweave](https://arweave.net/oAL3b2DE4MLvipBScK3upAOQalUUBWSfVYTfqWUstbg)

**Suggested Citation:**
> Unpatentable.org (2026). *Radiant Thermal Null Token for Institution-to-Person Authentication via Phone Torch.* Defensive Publication Series.
> https://unpatentable.org/innovation/radiant-thermal-null-token-for-institution-to-person-authentication-via-phone-torch

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Authentication Systems",
  "published": "2026-12-09",
  "arweave_main_tx": "zVddtmivXlt64FdetjxDAlofVOLXiQP4PwdQ_rw9sLg",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "oAL3b2DE4MLvipBScK3upAOQalUUBWSfVYTfqWUstbg",
  "value_unlocked": "$23B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
