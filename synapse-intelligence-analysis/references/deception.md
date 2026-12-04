# SYNAPSE DECEPTION — Lie, Scam, and Fraud Assessment in Conversations

Read this when the user asks whether someone in a chat, email, call transcript, or document is lying, bluffing, or trying to scam them ("dia bohong gak?", "ini penipuan?", "curiga nih", "is this legit?"), or when deception is a live hypothesis in any analysis of a conversation.

## Contents
1. What this module can and cannot do
2. Reframe the question
3. Standard hypothesis set
4. Signal families and how much each is worth
5. Common scam patterns (consumer and B2B)
6. The verification ladder
7. Probe questions that discriminate
8. Risk-based action thresholds
9. Biases that hit the user hardest here
10. If money or data has already gone out
11. Output template
12. Boundaries

---

## 1. What this module can and cannot do

The research on lie detection is humbling, and the skill must say so instead of pretending otherwise. In meta-analyses of hundreds of studies, people judging truth vs lie from demeanour score about 54%, barely above chance (Bond & DePaulo, 2006). Individual verbal and nonverbal "tells" (avoiding eye contact, hesitation, too much or too little detail, nervous tone) are weak and inconsistent cues (DePaulo et al., 2003). Text removes even those. No one, human or AI, can reliably read a lie from wording or tone alone.

What *does* work better (Vrij, Granhag, Hartwig and colleagues):
- **Checking claims against verifiable reality.** Lies fail when they contact facts the liar does not control.
- **Consistency across time and channels.** Comparing what was said earlier, elsewhere, and to others.
- **Asking for more information.** Truthful accounts usually grow richer with checkable detail when asked; fabricated ones stay vague, shift, or deflect.
- **Strategic use of evidence.** Holding back what you already know and seeing whether the account contradicts it.
- **Structural analysis of the request.** Most scams are recognisable by what they ask you to *do* (pay, click, share, skip a step, keep it secret, hurry), not by how they sound.

So the honest output is never "dia bohong" or "dia jujur". It is: how likely each explanation is, how confident we are, what would settle it, and what the user should safely do *before* it is settled.

## 2. Reframe the question

"Is this person lying?" mixes three separate questions. Answer them separately:

1. **Is the claim true?** (a fact question, often checkable)
2. **Is the sender who they say they are?** (an identity question; many "lies" are impersonation or a hijacked account)
3. **Does the request create risk for the user if the answer to 1 or 2 is no?** (a decision question, which often matters more than 1 or 2)

Question 3 can usually be acted on even when 1 and 2 stay unresolved. That is the main value of this module.

## 3. Standard hypothesis set

Start from these and drop the ones that clearly don't apply. Keep at least three in play until evidence discriminates.

| # | Hypothesis | Typical shape |
|---|---|---|
| H1 | Honest and accurate | Claims hold up; requests follow normal process |
| H2 | Honest but mistaken | Wrong info passed on in good faith; corrects when shown evidence |
| H3 | Exaggeration / puffery / face-saving | Sales talk, optimistic ETAs, "budget sudah approve" that isn't quite true; self-interested but not fraud |
| H4 | Opportunistic deception | A real counterparty lying about a specific point for advantage (price, stock, deadline, competitor offer) |
| H5 | Deliberate scam / fraud | The whole interaction exists to extract money, goods, data, or access |
| H6 | Impersonation / account takeover | The real person or company exists, but this message is not from them |
| H7 | Relayed deception | The sender is themselves a victim or intermediary passing on someone else's lie |

Base rates matter. In an established business relationship, H1–H4 dominate. From an unknown contact with an unsolicited offer and a payment request, H5–H6 deserve real weight from the start. State the starting point before adjusting.

## 4. Signal families and how much each is worth

Weight signals by **diagnosticity**: how much more likely they are under deception than under the honest hypotheses. Most single signals are weak. Combinations and failed verification are strong.

### A. Request structure (usually the strongest family)
| Signal | Diagnosticity | Why |
|---|---|---|
| Asks to move money or data **outside the normal process** (new bank account, personal account, crypto, gift cards, "transfer dulu baru dikirim") | High | Fraud needs irreversible value transfer; honest parties rarely need to break process |
| **Resists verification** (won't video call, won't let you call the known office number, gets angry at questions) | High | Verification is cheap for honest parties and fatal for fake ones |
| **Secrecy / isolation** ("jangan bilang siapa-siapa", "langsung ke saya saja, jangan lewat finance") | High | Cuts the user off from people who would spot it |
| Changed payment details, especially by email/chat only | High | Classic business email compromise pattern |
| **Urgency or deadline pressure** | Medium-low | Common in scams, but also normal in real business; only meaningful with other signals |
| Too good to be true (price, return, prize, job) | Medium | Lure, but real bargains exist; check the reason given |
| Authority claim (police, bank, tax office, boss, "direktur") | Medium | Authority is borrowed to suppress questions; verify through the institution's official channel |
| Small ask first, bigger asks later (escalation) | Medium | Commitment ladder; also normal in honest deals, so watch the direction of risk |

### B. Identity and channel
| Signal | Diagnosticity |
|---|---|
| New number / account for a known person ("ganti nomor") | Medium-high |
| Look-alike domain or display name; reply-to differs from sender | High |
| Can't be found where a real entity would be (registry, website, office, past transactions) | Medium-high; but absence only counts if a real one would be findable |
| Sends files to install (APK, .exe, "undangan.apk", "resi.apk") or links to log in | High (malware / credential theft) |

### C. Content and consistency
| Signal | Diagnosticity |
|---|---|
| Contradicts something checkable (date, document, earlier message, public record) | High, *if* honest error (H2) is ruled out |
| Story changes when a question is asked; new details conveniently fill each gap | Medium |
| Stays vague when asked for checkable specifics (names, addresses, PO numbers, references) | Medium |
| Documents with inconsistencies (fonts, numbering, stamps, bank name vs company name) | Medium-high; screenshots are trivially edited, so a document alone verifies nothing |
| Grammar, tone, emotional language | Low. Don't lean on these; honest people write badly and scammers write well, increasingly with AI |

### D. Behaviour over time
| Signal | Diagnosticity |
|---|---|
| Avoids one specific question repeatedly while answering others | Medium |
| Pressure rises when the user hesitates | Medium |
| Emotional leverage: flattery, pity, romance, fear, guilt | Medium; legitimate counterparts rarely need it to close |

**Absence of red flags is not proof of honesty.** Skilled fraud is designed to look clean. A clean conversation lowers H5 only modestly; passed verification lowers it a lot.

## 5. Common scam patterns (consumer and B2B)

Use these as templates for H5/H6, not as a checklist to force-fit. Match on structure, not surface words.

**Consumer / personal**
- **Impersonation of family or friend:** "ganti nomor", urgent need, transfer request.
- **Courier / invitation / bill files:** APK or link disguised as a parcel receipt, wedding invitation, tax or utility bill; aims to steal OTP and drain accounts.
- **Fake authority:** bank, police, tax office, telco; asks for OTP, PIN, remote-access app, or "verification" transfer.
- **Wrong transfer refund:** money "accidentally" sent to you, then pressure to return it to a different account (often linked to illegal lending or laundering).
- **Prize / lottery / giveaway:** pay a fee or tax to claim.
- **Investment / trading / "pig butchering":** relationship built over weeks, then a platform showing fake profits; withdrawal blocked until more is paid.
- **Job / task scams:** easy paid tasks (likes, reviews), then deposits required to "unlock" earnings.
- **Online marketplace:** pay outside the platform; fake proof of payment; overpayment and refund requests.

**B2B / sales / procurement**
- **Business email compromise (BEC):** a supplier or customer "updates" bank details, often by a real-looking email thread from a compromised or look-alike account.
- **Fake purchase order / fake buyer:** large order from an unknown or impersonated company; asks for goods on credit, samples shipped free, or an upfront "registration" or "vendor fee".
- **Fake supplier / below-market offer:** stock "available now" at an unusual discount, full prepayment demanded, company barely traceable.
- **Tender / project fee:** "pay a commitment fee to secure the project / be shortlisted".
- **CEO / director fraud:** a message from "the boss" asking finance to transfer urgently and quietly.
- **Insider facilitation:** someone inside the target or the user's own company is part of it; when legitimacy rests entirely on one contact's word, consider this.

## 6. The verification ladder

Recommend the cheapest checks that would discriminate between H1 and H5/H6. Order by information value per cost, and say what each result would mean.

1. **Out-of-band confirmation.** Contact the person or company through a channel *you* already have or find independently (known phone number, official website, existing email thread, in person). Never use the contact details in the suspicious message itself.
2. **Check the payment destination.** Account name must match the legal entity; a company asking payment into a personal name is a major flag. Where available, check the account or number in official public reporting services (in Indonesia, for example, the government's account-checking service and OJK's channels; verify the current official site rather than trusting a link).
3. **Check the entity.** Registry, licensing, physical address, website age, references from people who actually transacted, past invoices.
4. **Ask a probe question** (§7) whose answer a genuine party knows and a fake one doesn't.
5. **Use the normal process.** Insist on the standard route (official invoice, PO through procurement, escrow, letter of credit, platform payment, cash-on-delivery, staged payment). Watch how they react.
6. **Small, reversible test** only if the downside is genuinely affordable, and never as a substitute for 1–3.

Report each check as: what it tests, which hypotheses it would eliminate, and what to do on pass vs fail.

## 7. Probe questions that discriminate

Good probes are cheap and polite for an honest party and hard for a fake one. Design them from the user's actual relationship:

- Ask for something verifiable through an independent channel ("Boleh saya telepon ke kantor pusat di nomor yang ada di website?").
- Ask about shared history the real person would know and a hijacker wouldn't (last meeting, previous order detail), without leaking the answer in the question.
- Ask for detail that would exist if the story were true (PO number, project location, name of the procurement officer, delivery address) and check it.
- Propose the normal process and see whether they accept it.

Keep probes non-accusatory. If H1–H3 is true, an accusation damages a real relationship; a neutral verification request costs almost nothing. Phrase it as standard procedure ("SOP kami untuk perubahan rekening wajib konfirmasi telepon").

## 8. Risk-based action thresholds

Whether to act protectively depends on the **cost asymmetry**, not only the probability. A 15% chance of losing a large irreversible payment calls for verification; a 60% chance someone is exaggerating a delivery date may call for nothing more than a buffer.

| Situation | Default advice |
|---|---|
| Irreversible money, credentials, OTP, remote access, or goods released on unverified identity | **Stop until verified**, regardless of how honest it seems. Out-of-band check first |
| Changed bank details / new account | Verify by phone to a known number before any payment, every time |
| Reversible or low-value exposure | Proceed with normal safeguards; note the open question |
| Suspected exaggeration/puffery (H3) in a real relationship | Plan around it (buffers, written commitments, conditions); no confrontation needed |
| Strong evidence of H5/H6 | Disengage; don't argue or reveal what tipped you off; preserve evidence; warn the impersonated party through their known channel |

Mark clearly where a human must decide and what they must verify before deciding.

## 9. Biases that hit the user hardest here

Check the ones that plausibly apply and say how you corrected for them:

- **Truth bias:** people default to believing, especially in friendly or familiar contexts. Counter: ask what would be visible if it *were* a scam.
- **Desire to believe:** a big order, a profit, a job, a romantic interest. The more the user wants it, the more verification it deserves.
- **Authority and urgency:** both suppress checking by design. Slow down exactly when pressed.
- **Sunk cost / commitment:** "I've already paid once, paying again will unlock it." Prior payments are never a reason to pay more.
- **Liking and reciprocity:** rapport built before the ask.
- **The opposite error — suspicion bias:** once primed to look for lies, everything looks like a tell. Keep H1–H3 genuinely in play, and treat style cues as weak.
- **Confirmation by the suspect:** the person's reassurance ("tenang, ini aman") is evidence about nothing.

## 10. If money or data has already gone out

Shift from analysis to damage control; time matters.
- Contact the user's bank immediately through its official number to report and request a block or recall; ask what reports they need.
- Change passwords and revoke sessions; if an APK or remote-access app was installed, disconnect the device from the internet and get it checked; contact the bank about any linked accounts.
- Preserve evidence: screenshots, chat exports, transfer receipts, account numbers, phone numbers, emails with headers.
- Report through official channels (bank, police, the national anti-scam or consumer-protection channel, the platform where it happened). Verify the official contact on the institution's own site.
- Warn people or companies who were impersonated, through their known contact.
- Watch for **recovery scams**: anyone offering to get the money back for a fee is very likely a second scam.

Don't promise the money will come back.

## 11. Output template

Write in the user's language. For a single chat with modest stakes, a Quick answer is enough:

```
**Kesimpulan sementara:** [likelihood band for the leading concern, e.g. "kemungkinan besar (55–80%) penipuan dengan modus X"], keyakinan [rendah/sedang/tinggi] karena [main reason]. Satu hal yang paling menentukan: [key unknown].

**Yang terlihat di percakapan:** [tagged observations: quotes, requests, changes]
**Penjelasan yang mungkin:** [2–4 of H1–H7 with one line each]
**Sinyal yang paling membedakan:** [the 2–4 diagnostic signals and which way they point; note weak signals as weak]
**Yang menenangkan / mendukung versi jujur:** [always include; keeps suspicion bias in check]
**Cek berikutnya:** [verification ladder steps with pass/fail meaning]
**Langkah aman sekarang:** [what to do or not do before verification]
```

For high stakes or multiple actors, use the full Standard/Deep format from SKILL.md §7 with an ACH matrix over H1–H7.

Never write "dia pasti bohong" or "dia pasti jujur". Never present a style cue as proof.

## 12. Boundaries

- Analysing someone's messages in a situation the user is part of is fine. Helping the user protect themselves, verify, and decide is the purpose.
- Don't help the user deceive, entrap, threaten, or retaliate against the other party, and don't help build a profile or dossier on a private individual beyond what the user's own interaction needs.
- Don't write "scam-bait" scripts meant to waste or manipulate the other party, or impersonation of police, banks, or other authorities.
- For legal action, fraud reporting, or large losses, point to the bank, police, or a lawyer as the decision-makers; the analysis supports them, it doesn't replace them.
