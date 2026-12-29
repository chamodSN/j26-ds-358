### Adaptive Selection Between Direct Retrieval, Query Expansion, and Clarification

Suppose a customer enters:

> I need a good laptop for university.

There are several possible interpretations:

-   General academic work.
-   Software engineering.
-   Graphic design.
-   Engineering simulations.
-   Gaming alongside university work.

Instead of always generating three product profiles, our system could
estimate whether asking one question would produce a better result.

For example:

> What will you mainly use your laptop for?

The system could provide selectable answers and a skip option.

## How Information Gain Works

Imagine that hypothetical analysis produces the following distribution:

  Possible intention        Estimated probability
  ----------------------- -----------------------
  General academic work                       35%
  Programming                                 30%
  Graphic design                              15%
  Engineering                                 10%
  Gaming                                      10%

We can measure the uncertainty using entropy:

\[ H(X)=-`\sum`{=tex}\_{i=1}\^{n}p_i`\log`{=tex}\_2p_i \]

Expected information gain estimates how much a question would reduce
that uncertainty:

\[ IG(X;Q)=H(X)-`\sum`{=tex}\_a P(a)H(X`\mid `{=tex}a) \]

Here, (a) represents a possible answer.

A useful question should reduce uncertainty about which products would
satisfy the customer.

## The Additional Research Opportunity

A question with high information gain might still be unnecessary if all
reasonable interpretations lead to approximately the same recommended
products.

For example, suppose five different interpretations all retrieve the
same three laptops.

Asking the customer another question might provide little practical
benefit.

We could investigate three signals together:

1.  Uncertainty about the customer's intention.
2.  Disagreement between retrieved product lists for different
    interpretations.
3.  The expected improvement in retrieval quality relative to the cost
    of asking a question.

That gives us a more focused research question:

> Can combining intent uncertainty with retrieval-result disagreement
> determine when an e-commerce search system should clarify, expand, or
> directly retrieve a query?

## Updated Experimental Workflow

``` mermaid
flowchart TD
    A[User query] --> B[Extract explicit requirements]
    B --> C[Estimate specificity and ambiguity]
    C --> D{Sufficient information?}
    D -->|Yes| E[Direct retrieval]
    D -->|No| F[Generate supported profiles]
    F --> G[Estimate information gain]
    G --> H[Compare preliminary retrieval results]
    H --> I{Would clarification help?}
    I -->|Yes| J[Ask one optional question]
    I -->|No| K[Use multiple profiles]
    J --> L[Update query representation]
    K --> M[Adaptive hybrid retrieval]
    L --> M
    E --> M
```

The preliminary retrieval in this design would use a small routed sample
or cached catalogue representation. We must include its computational
cost in the evaluation.

## Experiments Perform Later

  Experiment   Method
  ------------ -------------------------------------------------------------
  E1           Direct retrieval
  E2           Single-profile expansion
  E3           Multiple-profile expansion
  E4           Always ask a clarification question for vague queries
  E5           Information gain-based clarification
  E6           Information gain and retrieval disagreement-based selection

### Evaluation Metrics

We would evaluate:

-   nDCG@10.
-   Recall@K.
-   MRR@10.
-   Number of clarification questions.
-   Unnecessary clarification rate.
-   Retrieval latency.
-   Additional computational cost.