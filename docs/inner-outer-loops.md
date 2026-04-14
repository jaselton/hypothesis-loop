# Inner vs Outer Loops
## When to pivot hypotheses vs when to pivot data sources

The Universal Hypothesis Loop has **two feedback mechanisms** that determine where you go after a test fails.

---

## The Inner Loop: Hypothesis Rejected

```
HYPOTHESIZE → ACT → hypothesis rejected → back to HYPOTHESIZE
```

**When it triggers:**
- You tested a hypothesis
- Evidence falsified it
- **You still have other hypotheses to test in the same data tier**

**What you do:**
- Log the rejected hypothesis
- Move to the next hypothesis in your list
- Test it using the same data sources you already have access to

**Example (vendor selection):**

You have three hypotheses about Vendor X:
1. Vendor X cannot meet our technical requirements
2. Vendor X can meet requirements but will be too expensive
3. Vendor X is a good fit but has poor support/reliability

You test Hypothesis 1:
- Review technical specs: all requirements met
- Check case studies: similar deployments successful
- **Hypothesis 1 FALSIFIED** (Vendor X can meet technical requirements)

**Inner loop:** Go back to HYPOTHESIZE, test Hypothesis 2 next.

You don't need new data — you still have their website, spec sheets, case studies. You just need a different theory about why Vendor X might not be the right choice.

---

## The Outer Loop: All Hypotheses Rejected

```
All hypotheses rejected → pivot to new data source → back to OBSERVE
```

**When it triggers:**
- You tested all your hypotheses
- All were falsified
- **The data you have is insufficient to answer your question**

**What you do:**
- Acknowledge that your current data tier can't solve this
- Identify new data sources you don't have access to yet
- Go back to OBSERVE with new inputs
- Generate new hypotheses based on the new data

**Example (vendor selection, continued):**

You tested all three hypotheses:
1. Cannot meet technical requirements → FALSIFIED (specs match)
2. Too expensive → FALSIFIED (pricing within budget)
3. Poor support/reliability → FALSIFIED (case studies show 99.9% uptime, excellent support ratings)

**You're stuck.** Vendor X meets technical requirements, is affordable, and has good support. Why are you hesitating?

**Outer loop:** Pivot to new data sources.

New data sources to try:
- Customer references (direct calls to existing clients)
- Contract terms (hidden fees, lock-in clauses)
- Integration complexity (talk to your engineering team)
- Competitor comparison (what are we missing?)
- Industry analyst reports (Gartner, Forrester)

**Back to OBSERVE:** Collect this new data.

**New hypothesis (based on new data):**
- Hypothesis 4: Vendor X has hidden lock-in mechanisms (2-year minimum, expensive migration)

**Test it:** Review contract terms and talk to customers who tried to leave.

---

## How to Know Which Loop You're In

### Decision Tree:

**Question 1: Did your hypothesis get falsified?**
- YES → Go to Question 2
- NO → Hypothesis survived, proceed to CONCLUDE

**Question 2: Do you have other hypotheses to test?**
- YES → **INNER LOOP** (go back to HYPOTHESIZE, test next hypothesis)
- NO → Go to Question 3

**Question 3: Do you have access to data sources you haven't used yet?**
- YES → **INNER LOOP** (go back to HYPOTHESIZE, generate new hypothesis using existing data)
- NO → **OUTER LOOP** (go back to OBSERVE, get new data sources)

---

## Inner Loop Example (Fundraising)

**Question:** Is VC Fund X a qualified lead for Warfighter Genetics seed round?

**Hypothesis 1:** Fund X invests in defense biotech  
**Test:** Check portfolio for biotech companies  
**Result:** Portfolio is 100% cyber/ISR, zero biotech → **FALSIFIED**

**Inner loop:** Test Hypothesis 2 (Fund X would invest in biotech if it has defense applications)

**Hypothesis 2:** Fund X would consider biotech if it's defense-adjacent  
**Test:** Check fund thesis, partner backgrounds  
**Result:** Fund thesis says "software only, no hardware or life sciences" → **FALSIFIED**

**Inner loop:** Test Hypothesis 3 (Fund X is interested but not actively deploying)

**Hypothesis 3:** Fund X is interested but not deploying right now  
**Test:** Check Crunchbase for recent investments  
**Result:** Last investment was 8 months ago, no new fund announced → **CONFIRMED**

**Conclusion:** Fund X is not a qualified lead right now. Revisit in 6 months when they announce a new fund.

**Why this was inner loop:** You stayed in the same data tier (Crunchbase, fund website, LinkedIn). You didn't need new data sources — you just needed different theories about why Fund X wasn't a fit.

---

## Outer Loop Example (Product Strategy)

**Question:** Why is Feature Y not getting adoption?

**Hypothesis 1:** Users don't know the feature exists  
**Test:** Check analytics, onboarding flow  
**Result:** Feature is prominently displayed, 95% of users see it → **FALSIFIED**

**Hypothesis 2:** Feature is too complex to use  
**Test:** Review UI, check support tickets  
**Result:** UI is simple (2 clicks), zero support tickets about complexity → **FALSIFIED**

**Hypothesis 3:** Feature doesn't solve a real problem  
**Test:** Check user interviews, feature request history  
**Result:** Feature was highly requested (50+ votes), users said they wanted it → **FALSIFIED**

**All hypotheses rejected. You're stuck.**

**Outer loop trigger:** The data you have (analytics, support tickets, old interviews) can't answer "Why won't users adopt this?"

**Pivot to new data sources:**
- Live user testing (watch people try to use it)
- Competitive analysis (how do competitors implement this?)
- Sales team feedback (what do they hear?)
- Power user interviews (talk to people who DO use it)

**Back to OBSERVE:** Collect these new data sources.

**New hypothesis (based on new data):**
- Hypothesis 4: Feature Y solves the wrong version of the problem (users wanted X but we built Y)

**Test:** Watch 10 users attempt their actual workflow with Feature Y.

**Why this was outer loop:** You exhausted your current data tier. You needed *new* inputs (live observation, competitive analysis) that you didn't have before.

---

## Common Mistakes

### Mistake 1: Staying in inner loop too long

**Problem:** You keep generating new hypotheses from the same data even though it's clear the data can't answer your question.

**Symptom:** You're on Hypothesis 7 and still haven't reached a conclusion. Each new hypothesis is just a variation of the previous ones.

**Fix:** If you're past Hypothesis 5 and still stuck, **trigger outer loop**. Go get new data.

---

### Mistake 2: Jumping to outer loop too early

**Problem:** Your first hypothesis gets falsified and you immediately pivot to new data sources, even though you have other viable hypotheses to test.

**Symptom:** You're constantly collecting new data but never reaching conclusions. Your OBSERVE stage is bloated with dozens of sources but you haven't systematically tested any of them.

**Fix:** Exhaust your current hypotheses first. Don't pivot to new data until you've tested all reasonable theories using the data you already have.

---

### Mistake 3: Infinite outer loop (data hoarding)

**Problem:** You keep collecting new data sources but never stop to HYPOTHESIZE and test them.

**Symptom:** You have 50 PDFs, 10 databases, 100 bookmarks — but no conclusions. You're stuck in permanent OBSERVE mode.

**Fix:** Set a hard limit. **3 data sources maximum per OBSERVE cycle.** Force yourself to HYPOTHESIZE and test before you go get more data.

---

## Loop Metrics (How to Track Your Progress)

**Inner loop count:** How many times did you pivot to a new hypothesis within the same data tier?

**Outer loop count:** How many times did you have to get new data sources?

**Ideal ratio:** 3-5 inner loops per 1 outer loop.

If your ratio is:
- **10+ inner loops per outer loop:** You're probably stuck in analysis paralysis. Trigger outer loop earlier.
- **1 inner loop per outer loop:** You're jumping to new data too quickly. Test more hypotheses before pivoting.

---

## Decision Matrix

| Situation | Loop Type | Action |
|-----------|-----------|--------|
| Hypothesis falsified, 2+ other hypotheses remain | Inner | Go to HYPOTHESIZE, test next hypothesis |
| Hypothesis falsified, 0 other hypotheses remain, data sources unexplored | Inner | Go to HYPOTHESIZE, generate new hypothesis from existing data |
| All hypotheses falsified, all data sources exhausted | Outer | Go to OBSERVE, get new data sources |
| Hypothesis confirmed | Neither | Go to CONCLUDE |
| Test inconclusive, can design better test with same data | Inner | Go to HYPOTHESIZE, refine hypothesis |
| Test inconclusive, need different data to clarify | Outer | Go to OBSERVE, get targeted data source |

---

## Summary

**Inner loop = stay in your data tier, test new hypothesis**
- Faster
- Cheaper
- Preferred when you have multiple theories to test

**Outer loop = get new data, restart with OBSERVE**
- Slower
- More expensive (data access, FOIA requests, subscriptions)
- Required when current data can't answer your question

**The goal:** Minimize outer loops, maximize inner loops. Get the most conclusions from the least data.
