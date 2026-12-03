# PQ outreach: DAOs (governance & treasuries)

**Stakeholder group:** Governance, policy & research  
**Outreach phase:** 1 Scheme selection  
**Outreach org:** EF AL

**Before you start:** record the call (ask permission first) and keep it conversational. Skip anything that doesn't fit.

## Opening

Thanks for the time. [personal intro] I'm reaching out as part of an ecosystem-wide effort on the post-quantum, post-AI (PQAI) migration. We're working with the Ethereum Foundation, EthLabs, Project11 and others to understand where parties like you are, what constraints you have, and how best to involve you in the different phases, such as giving feedback on PQ schemes. This is an intro: about 30 minutes, no prep needed. Is it OK to record and transcribe this, and to share the transcript with the organisations running this outreach? Can we name you, or should your answers stay anonymous?

**Context (if they need it).** The EF's PQAI series (post-quantum, post-AI) proposes hash-based signatures over Keccak for L1, with December 2028 floated as a target and 2029 as the EF's internal deadline, pending a timeline review in January. On 30 Nov the CIRG said a new quantum lattice attack doesn't practically threaten ML-DSA/ML-KEM, but recommended hybrids and crypto-agility. AI is speeding up both bug-finding and cryptanalysis, which is why timelines are tightening.

## Questions

1. Where are you today on post-quantum? Who owns it, and what have you looked at so far? <!-- code: Master Q1 -->
2. Walk me through where your product relies on elliptic-curve cryptography today (signing, permits, passkeys, encryption, proofs), and roughly how much value or how many users sit behind it. <!-- code: Master Q2 -->
3. If you had to move to a new signature scheme, what would it take, what's in the way, and what timeline is realistic once the protocol supports it? Any leaning between hash-based, lattice or hybrid schemes? <!-- code: Master Q3 -->
4. Has AI-assisted auditing or cryptanalysis changed how you think about your security or timelines? **[TO REVIEW] TODO: recommended AI auditing and cryptanalysis tools, once benchmarked.** <!-- code: Master Q4 -->
5. Who do you depend on to move, who depends on you, and how would you like to be involved from here? <!-- code: Master Q5 -->

**PQ only or PQ + Frames.** Read both pitches, alternating which comes first from call to call.

**[TO REVIEW] Proposition A, PQ only.** Your accounts get a post-quantum signer and a migration path, and nothing else changes. Same transaction format, same integrations, same UX. It's a security upgrade you do once, ideally before you need it.

**[TO REVIEW] Proposition B, PQ + Frames.** You move accounts to frame transactions (EIP-8141) and get the post-quantum signer in the same migration. Frames let an account define its own validation, so you also get native gas sponsorship, batching, session keys and spending policies without bundlers. It's a bigger change, but one migration covers both security and account features.

6. How would each of these land for you? Which would you realistically do in the next year or two, and why? <!-- code: Master Q6 -->
7. What would need to be true for you to start, and who would need to sign off? <!-- code: Master Q7 -->

**About your organisation** (mixed group: ask what fits the organisation and skip the rest.)

8. Which privileged keys or signers does your organisation or community rely on, and how quickly could governance rotate them? <!-- code: Governance, policy & research Q1 -->
9. How should a deadline for un-migrated or dormant accounts work for the community to see it as legitimate? <!-- code: Governance, policy & research Q2 -->
10. Are clients or regulators pushing on post-quantum, and where would liability sit if migration lags? <!-- code: Governance, policy & research Q3 -->
11. How do you see the hash-based scheme choice, and where would you look for weaknesses first? <!-- code: Governance, policy & research Q4 -->

## Close

What should we have asked that we didn't? We'll share a short summary of what we hear across groups, and invite you to the feedback rounds before scheme decisions are frozen. Who should be our contact for those feedback rounds?

## After the call

1. Export the transcript as a .txt file named "<Organisation> <YYYY-MM-DD>.txt".
2. Send it to the outreach coordinator over Signal. Don't upload or link it anywhere else.
3. Submit the post-call form, with the file name.
