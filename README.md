# Homelab Infrastructure Recovery & Knowledge Architecture

A personal infrastructure project focused on restoring selected homelab services, establishing scoped recovery procedures, deploying a private documentation wiki, and organizing engineering knowledge after a workstation failure and network transition.

**Project closeout:** December 8, 2026. Results below describe recorded tests at that time, not a current availability guarantee.

## Results at a glance

| Area | Recorded outcome |
|---|---|
| Encrypted file preservation | 39 selected files, 230,388 bytes; backup integrity checked |
| Sample file recovery | 3/3 restored files matched SHA-256 hashes, 17,732 bytes |
| Infrastructure migration | 61/61 checks passed for one defined document-migration batch |
| Wiki content recovery | 4/4 restored page hashes matched in an isolated test |
| Scheduled VM backups | Both selected guests recorded OK on December 5; services VM job OK on December 7 and reported OK on December 8, after a December 6 storage-offline failure |

## Method

1. Inventory devices, services, dependencies and existing records.
2. Establish recovery boundaries and preserve rollback copies before changes.
3. Make scoped changes rather than rebuilding functioning components.
4. Validate each claim at the appropriate layer: integrity, recoverability or functionality.
5. Record failed tests and unresolved risks alongside successes.

AI assistance supported planning, execution guidance, technical reviews and documentation. Results are attributed to recorded command output, executor receipts or owner observations; assisted completion does not establish independent proficiency in every tool.

## Infrastructure architecture at closeout

```mermaid
flowchart LR
    W[Engineering workstation] -->|Management| P[Proxmox host]
    P --> S[Linux services VM]
    P --> D[AdGuard Home VM]
    P -->|Scheduled VM backup jobs| N[Raspberry Pi NFS storage]
    S --> H[Home Assistant container]
    S --> K[DokuWiki container]
    C[Eligible private-network clients] -->|Private HTTPS| T[Tailscale Serve]
    T -->|Loopback backend| K
    K --> V[Persistent application storage]
    V -->|Scoped encrypted application archive| E[Independent workstation copy]
```

*Sanitized logical relationships from the closeout records. Not a physical network diagram or a proof of continuous availability. The historical standby DNS role and isolated AD lab are omitted because readiness was not established.*

## Encrypted backup and recovery

Created a standard VeraCrypt encrypted container on external SSD storage and used a PowerShell manifest to preserve selected resident files. The 39 files totaled 230,388 bytes. The backup was hash-verified, and three sample files were restored into a separate directory without overwriting originals. All three matched their expected SHA-256 hashes (17,732 bytes); the other 36 were not individually restored.

This exercise validated a small, bounded file-recovery workflow, not a full system image, bare-metal recovery, offsite protection or recovery of the failed original SSD. No screenshot of the three-file restore is presented; the result is from the retained recovery record.

## Proxmox and DNS troubleshooting

Recovered scoped Proxmox management access and selected guest operations following a network transition. AdGuard Home service status was checked; a separate client lookup against the resolver returned public A and AAAA records over TCP.

![Cropped service status output](images/dns-service-status.png)

*December 4: AdGuard Home reported active and running. Service state is not proof of network-wide DNS availability.*

![Cropped explicit TCP lookup](images/dns-tcp-query.png)

*December 5: an explicit TCP DNS query returned A and AAAA answers for a public test domain. The resolver address and shell identity are obscured. This is a client-level test, not proof of container DNS recovery or failover.*

Home Assistant had a separate application-layer issue: DNS resolution worked within its Linux VM but failed inside the container. The recorded diagnosis identified an obsolete resolver override in Docker Compose. The repair preserved the original Compose file, removed only the obsolete DNS block, validated the configuration and recreated only the affected container using its existing image. Post-change container DNS checks and application accessibility were recorded as successful.

A subsequent HomeKit repair corrected stale network binding and advertisement settings while preserving pairing material. The configuration check returned exit code zero. I confirmed selected local smart-home controls and Apple Home lamp/fan operation; a heater was deliberately excluded from Apple Home control.

![Cropped Home Assistant configuration check output](images/home-assistant-config-check.png)

*December 6: successful configuration validation during the HomeKit repair. This screenshot is not the container DNS test and does not establish physical device operation by itself.*

A separate Ethernet connectivity incident improved after a cable replacement; an earlier driver hang was recorded, so a definitive root cause and long-term stability are not claimed.

## Scheduled backups

Reviewed scheduled Proxmox backup jobs targeting NFS storage. The task history retained failed jobs rather than hiding them. Two selected guests had successful jobs on December 5 after earlier errors on December 4. A storage-offline failure on December 6 was followed by a successful services VM job on December 7 and another reported successful job on December 8. Retention and storage capacity remained maintenance considerations.

![Cropped Proxmox backup job history showing errors and successful jobs](images/backup-job-history.png)

*December 4–5 task history: two earlier errors, two subsequent successful jobs on December 4, and both scheduled jobs on December 5. Task identifiers and account details removed. Later outcomes are from the closeout record, not this screenshot. No full VM restore was performed in this project.*

## Private documentation wiki

Deployed DokuWiki using Docker Compose on the existing Linux services VM. The deployment used a digest-pinned container image, persistent storage, a loopback backend and private HTTPS through Tailscale Serve. Authentication and application access controls were configured. The installer endpoint was protected; the operational receipt recorded HTTP 403 for installer GET and empty POST requests and HTTP 200 for the login page.

![Cropped DokuWiki container health result](images/wiki-container-health.png)

*December 6: the initial container health inspection returned healthy. This is a container status check, not a complete application or security test.*

![Cropped DokuWiki login notice](images/wiki-login-notice.png)

*December 6: the local wiki displayed a login requirement. This early screenshot does not establish successful authentication or the final read-only access policy.*

An encrypted off-host application archive was preserved. An isolated restore used a hash-equivalent archive and independent storage; restored login, installer protection and sitemap were validated. Later, an isolated content recovery matched all four expected page hashes. An isolated reader account could log in, read and search, but could not edit; a controlled revision revert restored the expected content hash. Two initial test-harness attempts failed before the corrected test passed.

The final wiki contained a homepage, infrastructure service directory, Home Assistant guide and container DNS runbook. The restart policy was verified in Compose and the live container without recreating it; actual VM reboot behavior was not tested. The encrypted off-host archive predates the final content additions. The later content test is not proof of a new independent offsite archive.

## Knowledge organization and migration

Selected project records were reorganized using stable document identities and a project index. Recovery archives and integrity manifests preceded bounded moves. One infrastructure migration batch passed 61 recorded checks covering file/folder identity, selected content comparisons, permission metadata and accessible revision metadata. Native-document visual formatting and effective access from other accounts were not independently verified. This was a scoped migration, not a complete audit of every document.

The resulting knowledge model separates authoritative records from reusable notes and reviewed operational documentation.

### Target knowledge architecture

```mermaid
flowchart TD
    O[Owner] --> C[Project coordinator]
    C --> E[Qualified executor or reviewer]
    C --> D[Drive: decisions and evidence]
    E --> D
    E --> V[Obsidian: canonical private notes]
    E -.->|When lineage is established| G[Git: code and releases]
    V --> R[Manual content review]
    R --> W[Private wiki: reviewed derivative]
    D -.-> B[Independent recovery copies: broader coverage planned]
    V -.-> B
    G -.-> B
    R -.->|Separate review and approval| P[Public portfolio: separate work]
```

*Target operating model, simplified from the project design and accepted closeout. Dashed edges represent conditional or planned relationships; they do not assert deployed synchronization, comprehensive backups or automatic publication.*

## AI-assisted workflow experiment

A small synthetic experiment compared inline and reference-based task handoffs. Both variants passed 8/8 content checks, and 9/9 textual safety scenarios produced the expected responses. Two fixture revision-selection checks passed. Direct delivery failed in all three attempts; verified manual delivery succeeded in all three. One result was reconstructed from an owner relay. These findings support a manual coordination workflow, not autonomous orchestration, recovery of live mutable state or generalized time/token savings.

## Results and open items

- Full workstation recovery and full VM restore were not demonstrated.
- Network-wide DNS failover readiness and long-term Ethernet stability were not established.
- The isolated Active Directory lab was not promoted or fully validated.
- Actual wiki startup after a VM reboot and production reader-account provisioning were not tested.
- Wiki access was configured for a private network, not public hosting. The scoped access tests do not establish comprehensive security or absence of every possible exposure.
- Broader vault protection, independent post-content application backup, and offsite recovery remain open.
- No end-to-end time or token savings are claimed for the AI workflow.

## Lessons

- Hash comparisons establish integrity; restore tests establish scoped recoverability; functional tests establish scoped functionality. None substitutes for another.
- Troubleshoot the host, guest and container layers separately.
- A successful scheduled backup is not a successful restore.
- Preserve rollback material and failed tests; do not force a conclusion when a test is inconclusive.
- Separate canonical knowledge from reviewed derivatives.

**Technologies used:** Proxmox VE, Linux, SSH, Docker and Docker Compose, Raspberry Pi, NFS, AdGuard Home, Home Assistant, Tailscale, DokuWiki, VeraCrypt, PowerShell, SHA-256, Obsidian and Google Drive. Git is part of the knowledge architecture where source lineage is established.
