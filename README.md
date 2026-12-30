# Delhivery network analysis

Where do delays build up in a delivery network, and does knowing the network help predict delivery time? We studied both questions on about 145,000 Delhivery scan records, modelled as a directed graph of 1,657 facilities and 2,783 corridors.

**Interactive maps:** [bottleneck hubs](https://crazyminds-123.github.io/delhivery-network-intelligence/visualisations/bottlenecks_pro.html) · [full network](https://crazyminds-123.github.io/delhivery-network-intelligence/visualisations/network.html)

![Network preview](network_preview.png)

## Delivery-time prediction

All three use the same gradient-boosting model. Only the features change.

| Features | Test MAE (min) | Within 15% of actual time |
|---|---|---|
| Trip features only | 50.5 | 27.9% |
| + node2vec embeddings | **37.1** | 36.8% |
| + GraphSAGE embeddings | 37.9 | **36.9%** |

Adding facility embeddings cut the error by about 25%.

## Bottlenecks

| Hub | Share of all delay minutes | Median waiting time |
|---|---|---|
| Gurgaon (Bilaspur) | 14.7% | 155 min |
| Bhiwandi (Mankoli) | 6.3% | 142 min |
| Bangalore (Nelamangala) | 5.5% | 140 min |

These three hubs account for about 26.5% of delay minutes. In the largest connected part of the network, about a third of shortest paths pass through Gurgaon.

## Method

1. Merge raw scan segments into 26,369 trip legs, separating driving time from waiting time.
2. Build the facility graph, then compute centrality and clustering.
3. Learn 16-dimensional facility embeddings with node2vec and a two-layer GraphSAGE model.
4. Train on the 18,948 training legs and score on the 7,421 test legs.

We also switched the route type (full truck or carting) in the model to see which corridors might gain from full trucks. It suggested 220 of 2,783.

## Limitations

- **The graph was built from all legs, including test ones.** Test delivery times aren't direct inputs to the model, but the embeddings have seen test routes. The gain should be checked again with a graph built only from training data.
- The embeddings may partly act as location labels, so the gain doesn't prove that graph structure is the reason.
- The route-type comparison shows what the model predicts, not a proven causal effect.

## Files

- `notebooks/final_project_4.ipynb`: full analysis
- `reports/memo_IITG_project.pdf`: two-page summary
- `data/`: processed legs, corridors and hub metrics
- `visualisations/`: interactive maps

The raw `delivery_data.csv` isn't included, so the first step can't be rerun from this repository.

## Team

Kapil Paroda, Pallav Pratibh and Sanchit Singla, IIT Kanpur. Made for a case study by CAC, IIT Guwahati.
