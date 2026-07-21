# Chain-of-Thought + Persona Prompting: Before/After Comparison

**Task:** Compare a plain/direct prompt vs. a Chain-of-Thought (CoT) + persona prompt on the same reasoning problem, and analyze why the results differ.

---

## The Problem (Business Decision Scenario)

> A company has a **$50,000 marketing budget** to spend on **one** of two campaigns:
> - **Campaign A:** costs **$20/lead**, converts leads to customers at **5%**, and each customer is worth **$1,000**.
> - **Campaign B:** costs **$15/lead**, converts leads to customers at **3%**, and each customer is also worth **$1,000**.
>
> Which campaign should the company fund with the full budget, and what is the expected profit?

This scenario was chosen deliberately: the "cheap cost-per-lead" campaign (B) *looks* like the better deal on the surface, but once you run the full funnel math, it isn't. That gap between the intuitive answer and the correct answer is exactly where prompting technique matters most.

---

## Run 1 — Plain, Direct Prompt

**Prompt used:**
> "A company has a $50,000 marketing budget to spend on one of two campaigns. Campaign A costs $20/lead, converts at 5%, customer value $1,000. Campaign B costs $15/lead, converts at 3%, customer value $1,000. Which campaign should they fund, and what's the profit?"

**Response:**
> Campaign B is the better choice because it has a lower cost per lead ($15 vs. $20), so the company can generate more leads for the same budget. With more leads generated, Campaign B is more cost-efficient and should produce a solid return. Estimated profit is positive for both campaigns, but Campaign B offers better value per dollar spent.

**Problems with this answer:**
- It never actually computes lead volume, customer counts, revenue, or profit for either campaign — it reasons only from "cost per lead," which is an incomplete metric.
- The conclusion (Campaign B) is **wrong**, and it's wrong with confidence.
- No numbers are shown, so there's nothing to check or dispute.

---

## Run 2 — Chain-of-Thought + Persona Prompt

**Prompt used:**
> "You are a senior data analyst who evaluates marketing spend for a living. Think step-by-step before answering. A company has a $50,000 marketing budget to spend on one of two campaigns. Campaign A costs $20/lead, converts at 5%, customer value $1,000. Campaign B costs $15/lead, converts at 3%, customer value $1,000. Which campaign should they fund, and what's the profit?"

**Response:**
> As a senior data analyst, I'll work through the full funnel for each campaign before recommending anything — cost-per-lead alone can be misleading.
>
> **Step 1: Leads generated per $50,000**
> - Campaign A: $50,000 ÷ $20/lead = **2,500 leads**
> - Campaign B: $50,000 ÷ $15/lead = **3,333 leads**
>
> **Step 2: Customers acquired (leads × conversion rate)**
> - Campaign A: 2,500 × 5% = **125 customers**
> - Campaign B: 3,333 × 3% = **100 customers**
>
> **Step 3: Revenue generated (customers × $1,000 value)**
> - Campaign A: 125 × $1,000 = **$125,000**
> - Campaign B: 100 × $1,000 = **$100,000**
>
> **Step 4: Profit (revenue − $50,000 spend)**
> - Campaign A: $125,000 − $50,000 = **$75,000 profit**
> - Campaign B: $100,000 − $50,000 = **$50,000 profit**
>
> **Recommendation:** Fund **Campaign A**. Even though its cost-per-lead is higher, its stronger conversion rate (5% vs. 3%) more than makes up for it — it produces 25 more customers and **$25,000 more profit** than Campaign B for the same budget. Cost-per-lead alone is a misleading metric here; conversion rate and customer value matter just as much. If lead volume/conversion estimates are uncertain, I'd recommend a small test split (e.g. 80/20) before committing the full budget to confirm these assumptions hold at scale.

**Why this answer is better:**
- Shows every calculation, so it's fully verifiable.
- Reaches the **correct** conclusion (Campaign A), reversing the plain prompt's answer.
- Explains *why* the intuitive metric (cost-per-lead) was misleading.
- Adds a practical, analyst-style caveat (test before committing full budget) — the kind of judgment a "senior data analyst" persona would realistically bring.

---

## Comparison Summary

| | Run 1: Plain Prompt | Run 2: CoT + Persona |
|---|---|---|
| **Correctness** | ❌ Wrong (recommends B) | ✅ Correct (recommends A) |
| **Shows work** | No | Yes, step-by-step |
| **Verifiable** | No numbers to check | Every number computed and checkable |
| **Structure/clarity** | One vague paragraph | Clear step-by-step breakdown + recommendation |
| **Practical judgment** | None | Includes a hedge/next-step suggestion |

---

## Why CoT + Persona Changed the Result

Chain-of-Thought prompting forces the model to externalize intermediate steps instead of jumping straight to a plausible-sounding conclusion — and since each step depends on the correct value from the step before it, arithmetic and logical errors that hide inside a "one-shot" answer become visible and self-correcting. The persona instruction ("senior data analyst") shifts the model's implicit standard for what a "good" answer looks like: an analyst is expected to show data, quantify trade-offs, and flag uncertainty, so the model naturally reaches for a more rigorous, structured response style rather than a quick summary. Together, the two techniques compound: CoT supplies the *reasoning discipline*, while the persona supplies the *quality bar and communication style* the reasoning gets delivered in. This matters most exactly in cases like this one, where a surface-level heuristic (lowest cost-per-lead) produces a confident but wrong answer, and only full step-by-step calculation exposes that conversion rate and customer value matter more than acquisition cost alone.
