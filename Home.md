# Evidence Loop Vercel Web Analytics Connector

<img align="right" width="205" src="https://raw.githubusercontent.com/wiki/NavidBroumandfar/evidence-loop-vercel-web-analytics-connector/images/guide.png" alt="Three page reports feed one site-wide traffic chart.">

**Can an aggregate traffic report tell you which article worked?** First check the level at which the measurements were collected.

## Read the sample exchange document

Open the [example JSON](https://github.com/NavidBroumandfar/evidence-loop-vercel-web-analytics-connector/blob/main/examples/envelope.json). The figures below come from that example.

| Field | What to check |
| --- | --- |
| `observation_window` | The interval runs from midnight on 1 January 2025 to midnight on 2 January, UTC. |
| `grain` | The measurements cover the site as a whole. |
| `measures` | The example records 1,234 pageviews and 567 visitors. |
| `lineage` | The record points to a digest of the provider response. |

You can describe traffic over this window. Attributing the visits to a particular article requires page-level evidence. A claim about improvement would also need a comparable earlier window.

The [project notes](https://github.com/NavidBroumandfar/evidence-loop-vercel-web-analytics-connector/blob/main/README.md) distinguish this example from the limited live check of the provider response and its transfer into Evidence Loop. The published figures are sample data.
