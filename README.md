# Dynamic product listing pages

Builds product pages around the specific, long-tail phrases shoppers search for.

> **Tata Consultancy Services (TCS) project.** I worked on this as a TCS employee for a client.
>
> **Confidentiality:** the source code, data, client name and internal details belong to TCS and its client, so they are not shared here. This page is a high-level summary of the problem, my role and the results, with a simplified diagram.

**Role:** AI/ML Engineer, Tata Consultancy Services  
**Dates:** Jan – Jun 2024

## Results

| Measure | Result |
|---|---|
| Product visibility | **+35%** |
| Conversions | **+20%** |

## The problem

Products were hard to find for shoppers who searched with specific, long-tail phrases.

## What I built

- **Catalogue enrichment:** NLP, clustering and metadata optimisation improve the product data.
- **Matching:** semantic search and keyword ranking connect search phrases to products.
- **Pages:** listing pages are created around those phrases.

## How it works

```mermaid
flowchart LR
  K[Long-tail keywords] --> R[Keyword ranking]
  C[Product catalogue] --> N[NLP, clustering<br/>and metadata]
  R --> S[Semantic search]
  N --> S
  S --> P[Dynamic listing pages]
```

## Trade-off

More pages are only useful if each one matches what the shopper meant. That is why ranking and semantic matching come before page creation.

## Built with

Python, NLP, semantic search, clustering, keyword ranking

## More

[Portfolio](https://www.jayeetra-bhattacharjee.co.uk) · [LinkedIn](https://www.linkedin.com/in/jayeetrabhattacharjee) · [Other projects](https://github.com/jayeetrab)
