# How to Detect Job Offer Scams

A field guide for developers, especially if you're new to the software field and getting your first unsolicited "opportunities."

Once you have a public code profile, a portfolio, or a résumé online, scammers will find you. Many of these offers sound professional, and some target developers specifically: they need your identity, your machine, or your trust in running code.

> Privacy note: every example here is anonymized. No real names of people or companies are used, and none should be added.

---

## The 30-second test

A real job or client **pays you for your work**. Stop reading the offer if it asks for any of the following:

- [ ] **Your identity:** applying, interviewing, or holding accounts in *your* name while someone else does the work
- [ ] **Your accounts:** creating a new email, freelance, or platform account and handing over the login
- [ ] **Your hardware:** setting up a laptop or computer they can control remotely
- [ ] **Your bank account:** receiving payments and forwarding money, gift cards, or crypto to them
- [ ] **Your money first:** fees for training, equipment, certification, background checks, or "unlocking" earnings
- [ ] **Your trust in their code:** running their repo, installer, or "meeting app" on your main machine
- [ ] **Your sensitive data before a written offer:** government ID number, bank details, ID photos

One checked box is enough to walk away.

---

## Seen in the wild (real case studies, anonymized)

### Case A: The "collaborator" who wants to rent your identity

**How it started:** A cold email: *"I came across your work on [code-hosting site]. I'm a developer who usually works solo. Would you be open to working together? No pressure, just a chat first."*

**The pivot:** When the target mentioned they were between gigs, the sender replied with a link to a "collaboration agreement." The link text showed a document-sharing URL, but the link actually pointed to an unrelated redirect/tracking domain. The emails also had a hidden read-tracking pixel.

**What the agreement asked for:**

| Option                   | You do                                                                                                            | They do                                                                                             | Split             |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ----------------- |
| 1. AI training platforms | Create a new email account and hand it over. Prepare a new laptop they can access remotely. Receive all payments. | Create profiles on AI data-labeling and evaluation platforms, pass the assessments, and do the work | You 40%, them 60% |
| 2. Remote jobs           | Attend interviews and daily calls                                                                                 | Find jobs, write your résumés and applications, and do the actual technical work                    | 50/50             |

**Why it's a scam, and a legal risk for you:** This is an **identity-rental / "laptop farm" scheme**. The U.S. FBI has publicly warned that overseas operatives, including ones working for sanctioned states, recruit people in other countries to front for them this way. You would be the one committing fraud against the employer or platform, with your name on every contract, tax form, and payment. People who hosted laptops and handled payments for these schemes have been **criminally prosecuted and imprisoned**.

**Tells:**

- A vague, flattering opener ("came across your work") with no specific project mentioned
- The real pitch arrives only after you reveal you need money
- "You'll manage the payments and share the profit"
- Asking for a *new* account or a *new* laptop. They need a clean identity they control.
- Disguised links (the displayed URL doesn't match the real destination)

### Case B: "You're the face, our team does the work"

**The pitch:** A "partnership" in which you find clients, run sales calls, lead standups and demos, and act as the main point of contact. Their unnamed "engineering team" handles all architecture, code, and deployment. Revenue split is "set per project." Next step: book a call.

**Why it's suspicious:** Some legitimate agencies use white-label partners, but this structure is also exactly how hidden or sanctioned dev teams get work. Clients believe they're working with *you*. If the team behind you is fraudulent, sanctioned, or simply delivers garbage, *you* are the one exposed.

**Tells:**

- The sender's display name didn't match the email signature. The account name was a random-looking string, and the signature used a different, professional-sounding name.
- It was sent from a free webmail account, not the company's own domain, even though the company had a domain
- The company domain was less than 8 months old and on a cheap top-level domain (check this yourself; see [Verifying an offer](#verifying-an-offer))
- A chat app handle was listed as a primary contact method
- No company address, legal entity, portfolio, team names, or example numbers
- Read-tracking pixels in the emails

**If you engage anyway:** Ask who the engineers are, where they're based, and for the registered business entity and verifiable references. Walk away if they ask for client-facing accounts in your name, for payments to flow through your bank, or for you to present their code as your own.

### Case C: The "recruiter" who only wants your résumé

**How it started:** A cold email from a personal webmail account, signed "Talent Acquisition Partner" with no company named. It said the sender had noticed the target was "open to work" and listed possible roles from junior developer to IT support, a poor fit for an experienced engineer. The job description was offered only if the target replied.

**The pivot:** The next morning a follow-up arrived, styled as a "Re:" reply in the same thread even though the target had never answered. It opened with a generic "Hello," and asked about the target's "priorities," still with no role or company. The target replied asking for the role title, full job description, hiring company, salary range, and the agency's website. The sender then admitted to being an independent recruiter with no agency, website, or company profile. They sent a senior engineering posting at a well-known company, said they were "not claiming to represent" that company, and confirmed that applications go through the company's own careers site. The next step: send your résumé.

**When the résumé was refused:** The target asked twice for the email of the employer's hiring contact so they could talk to the company directly. The recruiter never gave it. Instead the story changed. The recruiter who wasn't representing the company was now "coordinating the initial recruitment process," and the résumé had to be reviewed "before moving forward with an introduction." The target refused again and linked a write-up of this exact pattern. The recruiter then dropped the résumé ask completely, praised "trust and transparency," and asked for a call. When the target mentioned they'd been getting scam emails, the recruiter echoed it back ("fraudulent recruitment approaches circulating these days") and booked a video call.

**Why it's suspicious (not a proven scam):** Nothing confirmed fraud, and nothing suggested the named company was involved. But the recruiter added nothing. The application goes through the employer's own site anyway, so their only role is to get your résumé first. A résumé holds your name, contact details, location, and work history: enough to build a mailing list, resell your data, or seed identity fraud. A middleman holding your résumé may also claim to have "submitted" you, which can complicate your own direct application. A search also failed to find that exact posting (title and salary) on the company's pages or common job boards, though similar roles were listed. Treat a posting like this as unverified until you find it on the employer's site yourself.

The follow-ups made it worse. Two claims can't both be true: either they have no part in hiring, or they control the introduction. The process reshaped itself after every "no": résumé first, then no résumé needed, then a call. A real recruiter's process doesn't bend to whatever you'll accept. The one thing that would settle it, a direct contact at the employer, never arrived. And moving from email to a live call raises the stakes: a call is where pressure, "verification" requests, and links to install software tend to show up.

**Tells:**

- A claim to have spotted your "open to work" status, plus a templated role list that doesn't fit you. A specific, well-paid role appears only after you say what you want.
- The job description held back until you reply
- A follow-up sent before you replied, dressed up as a "Re:" with a generic greeting. That's an automated drip sequence.
- Personal webmail, and no company, agency website, or company profile
- Hedged, legal-sounding wording about their role ("not claiming to represent" the employer) that shifts from one email to the next
- A résumé as the first ask, before you've seen anything you can verify
- No answer when you ask for a direct contact at the employer
- A process that changes every time you say no, ending in a push to a live call
- Your own worries echoed back to you ("trust," "transparency," "so many scams out there")
- Read-tracking pixels in the emails

**What to do:** Don't send the résumé. If the role is on the employer's official careers page, apply there yourself. A short "thanks, I'll apply directly" is all the reply it needs.

If you take the call anyway: send nothing beforehand, join only through a meeting link you create or type in yourself, and install nothing they send. Open by asking for the employer contact's name and email and the posting's link on the official careers page. End the call if they dodge. Never share ID numbers or bank details, never pay for anything, and don't share your screen.

---

## Other common scams

### Obvious once you know them

#### Fake check / equipment scam

You're "hired" fast and sent a check to buy home-office equipment from their "approved vendor." You deposit it and pay the vendor (the scammer), and days later the check bounces. You're out the money.

*Tell:* Any employer that sends you money so you can send money to someone else.

#### Pay-to-play

You have to pay for training, certification, software licenses, a "starter kit," or a background check before you start.

*Tell:* Real employers pay these costs themselves.

#### Task / "optimization" jobs

Easy online tasks like rating apps or "boosting" products, with earnings shown in a dashboard. Soon you have to *deposit* money (usually crypto) to "unlock" a task tier or withdraw your earnings.

*Tell:* Any job where you pay to get paid.

#### Payment processing / reshipping

"Receive payments for our clients and forward them," or "receive packages and reship them." You're laundering stolen money or goods, and you're the one police will find.

*Tell:* Your bank account or home address *is* the job.

#### Offers without a real interview

A job offer after a short text-only chat, often on a messaging app, followed immediately by requests for your ID number, bank details, or ID photos.

*Tell:* Legitimate hiring has real interviews with identifiable people. Tax and payroll paperwork comes *after* a written offer, through an HR system.

### Not obvious (these catch experienced developers too)

#### The malicious take-home assessment

A recruiter, often impersonating a real company, sends a repo: "clone it, run it, fix this bug." The code hides malware in a dependency, an install/`postinstall` script, a config file, an obfuscated line far off-screen, or a test file. Running it steals browser passwords, session cookies, SSH keys, API tokens, and crypto wallets.

*Variant:* "Our interview uses a custom video-call app," or "your meeting software needs an update. Download it here."

*Variant:* A video-assessment site says it can't reach your camera or microphone and gives you a "fix" command to paste into your terminal. The command installs malware.

*Defense:* Never run interview code on your main machine. Read the install scripts and dependency manifest first. Use a throwaway VM or container with no credentials, no wallets, and no logged-in browser. Only join calls through software you installed yourself from the official source. No real hiring process asks you to paste a command into your terminal.

#### "Test our dApp" / web3 gigs

"Help us test our app: connect your wallet and sign this transaction," or "run this node/bot for us." The signature approves a drain of your wallet.

*Defense:* Never connect a real wallet or sign anything for a "job."

#### Lookalike recruiters

A real company's name and logo, but the email domain is slightly off (an extra hyphen, `-careers`, `-hr`, `-jobs`, or a different top-level domain), or the recruiter's profile is brand new with few connections. Watch the profile photo too: none at all, a stock image, or an AI-generated face (too smooth, warped background, mismatched earrings). A missing photo alone proves nothing, since plenty of real people skip it. It matters when it shows up alongside the other signs.

*Defense:* Find the company's careers page yourself (don't follow the email's link), confirm the role is listed there, and contact them through the official site. Reverse-image-search the recruiter's photo: if it turns up under another name, walk away.

#### Moving off-platform

A freelance client asks to move off the marketplace "to avoid fees," then pays with a reversible method or a fake escrow site, or just disappears after delivery. Off-platform, you lose all payment protection.

*Defense:* Keep work and payment on-platform, or require milestone payments that clear before you deliver.

#### Fake payment proof / chargebacks

The client sends a "payment sent" screenshot or pays with a method they can reverse, takes the code, then disputes the payment.

*Defense:* Wait until the funds have actually cleared in your account. A screenshot isn't payment.

#### Unpaid "trial work"

The take-home is suspiciously large and specific, like a full feature, an integration, or a working MVP. It may be free labor for their actual product.

*Defense:* Reasonable assessments take a few hours and are clearly toy problems. If it's real work, ask to be paid for it.

#### The slow-burn "mentor"

A friendly industry contact who chats for weeks, then introduces an "investment opportunity" or a trading platform.

*Defense:* Career contacts don't pitch investments.

---

## Verifying an offer

1. **Check the sender's address.** Real recruiters use the company's own domain, not free webmail. Make sure the display name matches the signature. Passing email authentication (SPF, DKIM, DMARC) only proves the mail really came from that account. Any free webmail account passes, so it says nothing about whether the sender is trustworthy.
2. **Look up the domain's age.** Search for an RDAP or WHOIS lookup tool and enter the domain. A "company" with years of claimed experience on a domain registered a few months ago is a red flag.
3. **Hover before you click.** Check whether a link's real destination matches the text shown. Redirectors and URL shorteners in a recruiting email are a bad sign.
4. **Go around them.** Find the company's official site yourself and confirm the person and role through it.
5. **Ask boring questions.** Ask for the legal entity name, business address, who you'd report to, how you'd be paid, and a written contract. Scammers go vague or push urgency.
6. **Pin down recruiters before sending anything.** Which company is the client, and which agency are you with (website, company profile)? Can I see the full job description, location, and salary range first? Can I talk to the employer's hiring contact directly? Do you have a signed agreement with the employer, and will the employer confirm it? Can I apply directly, and will you claim to represent me if I do?
7. **Notice the timing.** Watch for an offer that gets more specific right after you mention you need money.
8. **Sandbox all their code.** Use a VM or container, read the scripts first, and keep no secrets on the box.

---

## If you already engaged

- **Stop replying.** Don't announce that you're reporting them.
- **Sent money?** Contact your bank or payment provider immediately. Some transfers can be stopped if you act fast.
- **Shared ID numbers or ID photos?** Consider a credit freeze or fraud alert with your country's credit bureaus. In the U.S., IdentityTheft.gov walks you through a recovery plan.
- **Ran their code?** Assume the machine is compromised. Disconnect it from the network, then from a *different, clean* device change your passwords, revoke API tokens and SSH keys, sign out all sessions, and move any crypto to a new wallet. Then wipe the machine.
- **Created accounts or set up a laptop for them?** Revoke their access, change the credentials, and report it (below). Keep records showing when you cut contact.
- **Watch for a second scam.** Anyone who contacts you offering to recover your money for a fee is running one, including people who claim to be from the FBI or another agency.

## Reporting

Save the original emails (with full headers), messages, and any documents as evidence.

- **United States:** the FBI's Internet Crime Complaint Center (IC3) at ic3.gov, and the Federal Trade Commission at reportfraud.ftc.gov. You don't need to have lost money to file. Type these addresses yourself instead of searching for them: impostors buy look-alike search ads and pose as complaint-center staff. The real IC3 never asks for payment to recover lost funds.
- **Elsewhere:** your national fraud or cybercrime reporting agency.
- **The platform:** use your email provider's "report phishing" option, and report the account on the job board, freelance marketplace, or code-hosting site where they contacted you.

---

## Better ways to find work

Most unsolicited offers aren't worth your time. You'll do better going out and looking:

- **Past clients, colleagues, and classmates.** Referrals are the highest-signal, lowest-risk source.
- **Job boards and freelance marketplaces where you apply.** You start the contact and keep platform protections.
- **Established IT staffing and contract agencies.** Verify the recruiter is on the agency's official site.
- **AI training and evaluation platforms, under your own name.** These are legitimate ways to earn when you sign up directly. Never through a middleman who wants your account.
- **Your own projects.** Sponsorships, paid hosting, or consulting around something you've built.

---

## Contributing

Seen a scam that's not covered here, or anything that needs touching up? Open an issue or pull request describing the pattern and its tells. **Strip all names of people and companies, email addresses, domains, and links** before submitting. The goal is to teach the pattern, not to name anyone.

*This guide is general information, not legal advice.*
