# Operation SILKLOOM

**Colby Hinchy · Microsoft Sentinel · LOG(N) Pacific cyber range**

A Flowise compromise became root execution, SSH movement to a database host, a persistent command-and-control path and external retrieval of 55 client documents. The investigation connected Linux telemetry with PostgreSQL and Azure Storage records while separating routine administration from attacker activity.

## The problem

The on-call engineer saw repeated external connections from the application server. The investigation needed to establish how access began, how far it spread, which client data was reached, and which alerts were misleading.

## What I did

I reconstructed the chain from query results, traced process and session identities across sources, counted distinct successful blob reads, and challenged several alert narratives. An HTTP 499 did not imply failed exploitation; an authorized_keys alert named a different file than the underlying event; and two AI-shell alerts had an implant rather than Flowise as the parent.

## Results

**12 findings · 46 saved hunt queries · 45 evidence captures · 5 proposed detection candidates**

The observed cloud downloads are distinct from the database collection claim: service logs establish external blob retrieval, while the retained database/host results do not establish transfer of the CSV off the host. Human operation is assessed with moderate confidence; AI assistance remains unresolved.

[Read the investigation](../investigation/findings.md) · [Impact and response](response-and-recommendations.md) · [Word report](../report/SILKLOOM_Threat_Hunt_Report.docx) · [Evidence manifest](../evidence/MANIFEST.md) · [Repository overview](../README.md)

![Query result identifying 55 unique blobs from client-documents](../evidence/CAP-37_A-39_F8_storage-container-blob-count.webp)

*CAP-37: grouping by object key establishes 55 distinct successful blob retrievals, rather than merely counting requests.*

This page is prepared for repository browsing. No hosted GitHub Pages deployment or public URL is claimed.
