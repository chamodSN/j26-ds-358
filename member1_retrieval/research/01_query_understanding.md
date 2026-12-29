### Exact Model Queries

These queries identify specific products, often including a brand, model and technical configuration.

| ID  | Original query |
|-----|-----------------------------------|
| Q01 | Samsung Galaxy A55 8GB 256GB |
| Q02 | iPhone 13 128GB |
| Q03 | Lenovo IdeaPad Slim 3 i5 16GB RAM |
| Q04 | HP Pavilion 15 Ryzen 5 7530U 16GB |

### Vague Requirement Queries

These queries primarily describe what the customer wants to accomplish rather than identifying a particular product.

| ID  | Original query |
|-----|--------------------------------------------|
| Q05 | Good phone for gaming |
| Q06 | Laptop for university work |
| Q07 | Phone with really good battery life |
| Q08 | Need a lightweight laptop for everyday use |

### Budget-Constrained Queries

These queries explicitly communicate a financial constraint.

| ID  | Original query |
|-----|----------------------------------|
| Q09 | Best phone under 100k |
| Q10 | Laptop below Rs. 200,000 |
| Q11 | Gaming laptop around 250000 LKR |
| Q12 | Smartphone between 60k and 80k |

### Specification-Based Queries

These queries explicitly communicate technical requirements without necessarily identifying an exact model.

| ID  | Original query |
|-----|---------------------------------------------------|
| Q13 | Android phone with 8GB RAM and 256GB storage |
| Q14 | Laptop with i5 13th gen and 16GB RAM |
| Q15 | Phone with AMOLED display and 120Hz refresh rate |
| Q16 | Laptop with SSD, 16GB RAM and dedicated graphics |

### Mixed-Intent Queries

These queries combine different types of information, such as product purpose, budget, specifications and preferences.

| ID  | Original query |
|-----|-----------------------------------------------------------------------------|
| Q17 | Samsung phone under 120k with good camera and battery |
| Q18 | Best laptop for programming under 200k with 16GB RAM |
| Q19 | Need a gaming phone with 120Hz display and 256GB storage around 100k |
| Q20 | Lightweight Lenovo laptop for university, i5, 16GB RAM and good battery life |

---

## Manual Query Analysis

| ID | Category | Brand | Model | Budget | Specifications | User preferences | Query detail | Expansion required | Preferred retrieval | Reason |
|---|---|---|---|---|---|---|---|---|---|---|
| Q01 | Phone | Samsung | Galaxy A55 | Unknown | 8GB RAM, 256GB storage | None | Detailed | No | Keyword-dominant hybrid | Exact model and specifications make lexical matching important. |
| Q02 | Phone | Apple | iPhone 13 | Unknown | 128GB storage | None | Detailed | No | Keyword | Strong product identity and storage requirement. |
| Q03 | Laptop | Lenovo | IdeaPad Slim 3 | Unknown | Intel i5, 16GB RAM | None | Detailed | No | Keyword-dominant hybrid | Specific product family and configuration. |
| Q04 | Laptop | HP | Pavilion 15 | Unknown | Ryzen 5 7530U, 16GB RAM | None | Detailed | No | Keyword-dominant hybrid | Exact product family and processor configuration. |
| Q05 | Phone | Unknown | Unknown | Unknown | None | Gaming | Vague | Yes | Dense-dominant hybrid | Gaming capability must be inferred from hardware characteristics. |
| Q06 | Laptop | Unknown | Unknown | Unknown | None | University work | Vague | Yes | Hybrid | University work can mean programming, document editing or general productivity. |
| Q07 | Phone | Unknown | Unknown | Unknown | None | Long battery life | Vague | Yes | Dense-dominant hybrid | Battery endurance may be expressed using different technical terms. |
| Q08 | Laptop | Unknown | Unknown | Unknown | None | Lightweight, everyday use | Vague | Yes | Dense-dominant hybrid | Portability and everyday suitability require semantic interpretation. |
| Q09 | Phone | Unknown | Unknown | Price < 100,000 | None | Best overall value | Uncertain | Yes | Hybrid | The budget is explicit, but product preferences are not. |
| Q10 | Laptop | Unknown | Unknown | Price < 200,000 | None | None | Uncertain | Undetermined | Hybrid | The price constraint is clear, but the intended use is missing. |
| Q11 | Laptop | Unknown | Unknown | Around LKR 250,000 | None | Gaming | Uncertain | Yes | Hybrid, dense-supported | Gaming is a semantic requirement and the budget is approximate. |
| Q12 | Phone | Unknown | Unknown | LKR 60,000–80,000 | None | None | Uncertain  | Undetermined | Hybrid | A price range narrows the search but does not identify technical preferences. |
| Q13 | Phone | Unknown | Unknown | Unknown | Android, 8GB RAM, 256GB storage | None | Detailed | No | Keyword-dominant hybrid | Explicit technical attributes can be matched directly. |
| Q14 | Laptop | Unknown | Unknown | Unknown | Intel i5, 13th generation, 16GB RAM | None | Detailed | No | Keyword-dominant hybrid | Processor generation and RAM are explicit constraints. |
| Q15 | Phone | Unknown | Unknown | Unknown | AMOLED, 120Hz refresh rate | Display quality | Detailed | No | Hybrid | Specifications are explicit, but product descriptions may use related display terminology. |
| Q16 | Laptop | Unknown | Unknown | Unknown | SSD, 16GB RAM, dedicated graphics | Performance | Detailed | Yes | Hybrid | Dedicated graphics may appear under GPU model names rather than that exact phrase. |
| Q17 | Phone | Samsung | Unknown | Price < 120,000 | None | Good camera, good battery | Detailed | Yes | Hybrid | Brand and budget are explicit, while preferences require interpretation. |
| Q18 | Laptop | Unknown | Unknown | Price < 200,000 | 16GB RAM | Programming | Detailed | Yes | Hybrid | Programming suitability requires interpreting CPU, memory and other hardware capabilities. |
| Q19 | Phone | Unknown | Unknown | Around LKR 100,000 | 120Hz display, 256GB storage | Gaming | Detailed | Yes | Hybrid | Combines a purpose, technical requirements and an approximate budget. |
| Q20 | Laptop | Lenovo | Unknown | Unknown | Intel i5, 16GB RAM | University use, lightweight, good battery | Detailed | Yes | Hybrid | Several requirements must be interpreted together and balanced. |

### 3.2 Important annotation observations

**Observation 1 — Exact model identification**

Q01–Q04 contain relatively strong lexical identifiers. BM25 should be a useful baseline because exact product names and configurations are important.

**Observation 2 — Semantic requirements**

Q05–Q08 describe desired outcomes rather than exact specifications.

For example, gaming capability may be associated with:

- CPU performance.
- GPU performance.
- RAM capacity.
- Display refresh rate.
- Thermal performance.

The system needs to understand relationships between the customer's intention and the technical attributes in product listings.

**Observation 3 — Budget does not determine product suitability**

Q09–Q12 demonstrate that financial constraints do not necessarily communicate the intended product requirements.

A laptop under LKR 200,000 could be intended for programming, office work, university assignments or gaming.

**Observation 4 — Explicit specifications are not always sufficient**

Q16 specifies dedicated graphics, but the product catalogue might describe the actual GPU as NVIDIA GeForce RTX or another GPU model.

Exact lexical matching alone may miss relevant products.

**Observation 5 — Mixed-intent queries require multiple signals**

Q17–Q20 demonstrate that a query can contain exact attributes, semantic preferences and numerical constraints simultaneously.

A single retrieval strategy may not perform equally well for every requirement.

---

## 4. Task C — Research Questions

### Question 1: Can a long query still be vague? Give an example.

Yes.

Consider:

"I need a really good laptop for my university studies, something reliable that can handle everything I need, preferably with good performance and long battery life."

Although this query contains many words, it does not specify:

- Processor model.
- RAM capacity.
- Storage capacity.
- Intended software.
- Maximum budget.
- Display requirements.

The query is linguistically long but technically underspecified.

**Research implication:**

Query length should not be treated as a reliable indicator of query specificity.

A future classifier should investigate the information content of a query rather than simply counting its words.

### Question 2: Can a short query be highly detailed? Give an example.

Yes.

Consider:

"Galaxy A55 8GB 256GB."

This query contains only a few words, but it communicates:

- Brand: Samsung.
- Model: Galaxy A55.
- RAM: 8GB.
- Storage: 256GB.

It is significantly more specific than many longer natural-language queries.

**Research implication:**

The number of explicitly identifiable product attributes may be more informative than query length.

### Question 3: Should a budget constraint make a query detailed automatically?

No.

Consider:

"Laptop under LKR 200,000."

This query provides a numerical constraint but does not specify:

- Intended purpose.
- Brand.
- Processor.
- RAM.
- Storage.
- Display.
- Portability.

A budget constraint reduces the eligible product space, but it does not necessarily reduce uncertainty about the customer's intended product.

Compare:

1. Laptop under LKR 200,000.
2. Lenovo IdeaPad, i5, 16GB RAM, under LKR 200,000.

The second query communicates substantially more product information.

**Research implication:**

Budget specificity and product specificity should be treated as separate dimensions.

### Question 4: What could happen if we generate only one hypothetical product specification for a vague query?

Consider the query:

"Good phone for gaming."

Suppose we expand it into one hypothetical specification:

- Snapdragon processor.
- 12GB RAM.
- 120Hz display.
- 256GB storage.

This creates several potential problems.

**Problem 1 — Incorrect assumptions**

The customer may prefer a lower-cost phone that can run their games adequately.

**Problem 2 — Preference distortion**

The system might prioritize high RAM and refresh rate while overlooking processor performance, thermal management or battery endurance.

**Problem 3 — Retrieval bias**

The generated specification may favour a narrow subset of products and exclude other relevant alternatives.

**Problem 4 — Hallucinated requirements**

The customer never requested 12GB RAM or 256GB storage. Treating these as mandatory constraints would incorrectly narrow the search.

**Problem 5 — Reduced retrieval coverage**

Relevant products could be excluded simply because they do not match the hypothetical specification.

**Research implication:**

Query expansion should distinguish between:

- Explicit requirements: Must be respected.
- Inferred preferences: May guide ranking.
- Hypothetical assumptions: Must not automatically become hard constraints.

A possible future investigation is whether multiple alternative interpretations or uncertainty-aware expansion can improve retrieval compared with a single deterministic expansion.

This is a research hypothesis, not an established novelty claim.

### Question 5: Why might the classifier's confidence that a query is exact differ from the optimal keyword retrieval percentage?

This is an important distinction.

Consider:

"Samsung Galaxy A55 8GB 256GB."

A classifier might assign a high probability that this is an exact-model query.

However, that does not mean the optimal keyword contribution must be 90%.

There are several reasons.

**1. Classification and retrieval optimization are different problems.**

The classifier predicts characteristics of the query.

The retrieval system attempts to maximize the relevance of retrieved products.

The best-performing retrieval strategy is determined by retrieval evaluation, not classification confidence alone.

**2. Retrieval scores have different characteristics.**

BM25 and dense retrieval scores may have different distributions and scales.

Even a query containing exact product identifiers may benefit from semantic matching when catalogue descriptions use alternative terminology.

**3. Product catalogue quality matters.**

If product titles are inconsistent, sparse retrieval may perform poorly even for exact-model queries.

For example, one seller might list:

"Samsung Galaxy A55 5G 8/256."

Another might list:

"Samsung A55 256GB 8GB RAM Smartphone."

Both describe essentially the same configuration, but their wording differs.

**4. Query characteristics can overlap.**

A query can be highly specific while also containing semantic requirements.

For example:

"Samsung phone under 120k with excellent night photography."

The brand and budget provide explicit constraints, but night photography requires semantic interpretation.

**5. The optimal weight is empirical.**

The retrieval weight should be investigated using relevance judgments and evaluation metrics such as:

- Precision@K.
- Recall@K.
- MRR.
- nDCG@K.

The classification confidence and optimal retrieval weight should therefore be treated as separate variables.