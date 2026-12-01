# Robert McConnell

`SYSTEMS RESEARCH` · `OPEN INFRASTRUCTURE` · `ACCESSIBILITY`

[Website](https://mcc0nnell.org) / [WindAnvil](https://windanvil.com) / [Source repositories](https://github.com/mcc0nnell?tab=repositories)

---

### 01 — Research agenda

**How do we make critical infrastructure independently verifiable?**

My work spans communications protocols, software assurance, and distributed execution. I am particularly interested in systems whose behavior can be reproduced, measured, and challenged by an independent implementation.

| Research area | Problem |
| :--- | :--- |
| **Communications** | Prove accessible behavior across independently implemented endpoints. |
| **Assurance** | Bind a release to its source, dependencies, and verification evidence. |
| **Execution** | Preserve correctness across process, network, and replica boundaries. |

### 02 — Experimental systems

| Project | Technical focus |
| :--- | :--- |
| [**WindAnvil**](https://windanvil.com) | Independent assurance; reproducibility, provenance, accessibility |
| [**Baudot**](https://github.com/mcc0nnell/baudot) | Real-time text; T.140, SIP, WebRTC, behavioral interoperability |
| [**Tilden**](https://github.com/mcc0nnell/tilden) | Federated identity, endpoint discovery, capability resolution |
| [**HORN**](https://github.com/mcc0nnell/horn) | Spatial reasoning and explorable information structures |
| [**RUSTBELT**](https://github.com/mcc0nnell/scumm3) | Experimental runtimes, executable narrative, historical interfaces |
| [**Yeet**](https://github.com/mcc0nnell/yeet) | Agent delivery contracts and remote-state verification |

### 03 — Upstream record

Selected merged changes. Links lead to the original engineering record.

| System | Boundary | Change |
| :--- | :--- | :--- |
| OpenThread | Network integrity | [6LoWPAN fragment-source binding · #13624](https://github.com/openthread/openthread/pull/13624) |
| OpenThread | Radio coprocessor | [Multi-PAN RCP test coverage · #13759](https://github.com/openthread/openthread/pull/13759) |
| Apache Celix | Memory safety | [PushStream use-after-free · #847](https://github.com/apache/celix/pull/847) |
| Apache Celix | Supply chain | [Conan / CycloneDX SBOM · #845](https://github.com/apache/celix/pull/845) |
| Sandia Atlas | Distributed state | [Cross-replica Agent Runs consistency · #1247](https://github.com/sandialabs/atlas-ui-3/pull/1247) |
| Sandia Atlas | Accounting | [Streaming usage accounting · #1174](https://github.com/sandialabs/atlas-ui-3/pull/1174) |
| FireCrab | Package lifecycle | [Staged host-local package deletion · #429](https://github.com/SteelCrab/firecrab/pull/429) |

<details>
<summary>Additional upstream work</summary>

- [Apache Camel K — artifact-bound release evidence](https://github.com/apache/camel-k/pull/6777)
- [Apache Maven Parent — inherited release policy](https://github.com/apache/maven-apache-parent/pull/597)
- [Apache Iceberg Terraform — release identity](https://github.com/apache/terraform-provider-iceberg/pull/105)
- [FireCrab — fail-closed release evidence](https://github.com/SteelCrab/firecrab/pull/190)
- [Cloudflare CI](https://github.com/cloudflare/ci/pull/5)
- [NIST Metaschema](https://github.com/usnistgov/metaschema-java/pull/428)

</details>

### 04 — Technical notes

| Date | Publication |
| :--- | :--- |
| 2026-09-25 | [ChatGPT Has a Mini-App Runtime](https://mcc0nnell.org/blog/chatgpt-has-a-mini-app-runtime/) |
| 2026-09-24 | [Support and Care](https://mcc0nnell.org/support-and-care/) |
| 2026-09-03 | [The Posters in the Hallway](https://mcc0nnell.org/horn/story/) |
| 2026-08-27 | [Why Apache Matters: The Infrastructure Beneath the Infrastructure](https://mcc0nnell.org/apache/) |
| 2026-08-24 | [I Picked Up a FireCrab License Issue. It Turned Into a Release Compliance System.](https://mcc0nnell.org/blog/firecrab-176-release-compliance/) |
| 2026-08-24 | [Cloudflare. Sandia. Sandia Again. NIST.](https://mcc0nnell.org/blog/one-day-three-upstreams/) |
| 2026-08-17 | [I Posted “Headless Salesforce” on Reddit. 50 Days Later, Salesforce Launched Headless 360.](https://mcc0nnell.org/blog/i-posted-headless-salesforce-on-reddit/) |
| 2026-08-11 | [Cognition Is Replaceable. The World Remains Coherent.](https://mcc0nnell.org/blog/cognition-is-replaceable/) |
| 2026-08-10 | [The Future Was Sitting in My Inbox](https://mcc0nnell.org/blog/the-future-was-sitting-in-my-inbox/) |
| 2026-07-06 | [How We Built a Deaf Conference Broadcast Layer](https://mcc0nnell.org/blog/how-we-built-a-deaf-conference-broadcast-layer/) |

[Full journal archive](https://mcc0nnell.org/blog/) · [awesome-federal-tech](https://github.com/mcc0nnell/awesome-federal-tech) — public infrastructure, OSCAL, SBOMs, ATO and assurance tooling.

---

> Make the machine path boring. Make the evidence undeniable.
