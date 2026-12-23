<a href="https://portfolio-mauve-two-o77v1s9l4d.vercel.app"><img src="banner.svg" alt="Pradeep G, DevOps engineer in Chennai. I build it, ship it, keep it running." width="100%"></a>

Most recently I ran the production Kubernetes platform behind an AI product, along with its databases, pipelines, monitoring and security. I also hosted about 140 company and client websites.

**I can join immediately.** I'm looking for DevOps, SRE or platform engineering work, in Chennai or elsewhere.

[Portfolio](https://portfolio-mauve-two-o77v1s9l4d.vercel.app) · [LinkedIn](https://linkedin.com/in/prdp18) · [zuzupradeep@gmail.com](mailto:zuzupradeep@gmail.com) · [Live status](https://status-page-fawn-gamma.vercel.app)

### Projects that test themselves

Each one breaks something on purpose in GitHub Actions, then checks what happens. The badges are live.

| Project | What the test proved | Now |
|---|---|---|
| [High-availability PostgreSQL](https://github.com/zuzu-18/HA-Postgres) | Primary killed during writes: back in 5.1 seconds, no confirmed write lost | [![Test](https://github.com/zuzu-18/HA-Postgres/actions/workflows/failover-test.yml/badge.svg?branch=main)](https://github.com/zuzu-18/HA-Postgres/actions/workflows/failover-test.yml) |
| [Autoscaling with safe releases](https://github.com/zuzu-18/k8s-autoscaling-app) | 2 to 8 pods with no failed requests; a bad release stopped itself in 51 seconds | [![Test](https://github.com/zuzu-18/k8s-autoscaling-app/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/zuzu-18/k8s-autoscaling-app/actions/workflows/test.yml) |
| [Signed container images](https://github.com/zuzu-18/secure-image-pipeline) | The cluster allowed the signed image and refused three that broke the rules | [![Pipeline](https://github.com/zuzu-18/secure-image-pipeline/actions/workflows/pipeline.yml/badge.svg?branch=main)](https://github.com/zuzu-18/secure-image-pipeline/actions/workflows/pipeline.yml) |
| [PostgreSQL restore drill](https://github.com/zuzu-18/postgres-restore-drill) | Database destroyed, then all 55,000 rows restored and identical | [![Drill](https://github.com/zuzu-18/postgres-restore-drill/actions/workflows/drill.yml/badge.svg?branch=main)](https://github.com/zuzu-18/postgres-restore-drill/actions/workflows/drill.yml) |

### Also here

- [Resume site](https://serverless-resume.vercel.app): live on Vercel, with a tested Google Cloud version in Terraform ([code](https://github.com/zuzu-18/serverless-resume))
- [Chatbot over my notes](https://docs-chatbot-woad.vercel.app): live, with PostgreSQL vector search, Gemini and daily limits ([code](https://github.com/zuzu-18/docs-chatbot))
- [Blue/green on Kubernetes](https://github.com/zuzu-18/fluid-devops-challenge): deploys to the idle side, tests it, then switches traffic
- [Status page](https://github.com/zuzu-18/status-page): checks my sites and the tests above

### From production

- Vector search went from 6.6 seconds to 79 ms after I traced one filter that forced a full scan
- A full database restore from the production archive matched on all 12 checks
- 14 load balancers became one ingress, saving about ₹22,500 a month

<sub>Mostly Kubernetes, Google Cloud, AWS, Terraform, PostgreSQL, Docker, GitHub Actions, Argo and Prometheus.</sub>
