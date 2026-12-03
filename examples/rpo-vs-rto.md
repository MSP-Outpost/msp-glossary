# RPO vs RTO worked example for an MSP restore test

A restore test can meet the client's downtime target and still lose too much recent work. Use the last verified transaction to measure the data gap, and a timed business task to measure service recovery. Agree the workload, clock and finish condition with the client before the test.

## What a real recovery plan records

In its sample business impact analysis, NIST gives the process of paying a vendor invoice three separate targets. It allows 12 hours of data loss (RPO), 48 hours for recovery (RTO), and 72 hours of maximum tolerable downtime. The worksheet asks the owner to explain what drives those numbers. They are sample figures for that process. A client with a same-day payment deadline needs its own assessment. [NIST SP 800-34 Rev. 1, Appendix B, printed page B-3](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-34r1.pdf#page=121)

## Worked restore test for a client order desk

In this fictional exercise, the sales manager approves a **15-minute RPO** because staff can reconstruct about 15 minutes of orders from a separate order log. The **two-hour RTO** runs from loss of service until a clerk signs in and saves a test order. The technician and sales manager review the log and the application together. All times below use the same time zone.

| Evidence | What happened |
|---|---|
| 08:37 · restored transaction | The latest order present in the recovered application matches the 08:37 entry in the independent order log. Later orders in the log are missing from the recovered copy. |
| 09:00 · service interruption | The order desk can no longer use the application. The recovery clock starts. |
| 10:15 · database available | The database accepts connections. The clerk is still waiting for application sign-in. |
| 10:35 · service accepted | The clerk signs in, saves a test order and reads it back. The sales manager records the result. |

**The data gap is 23 minutes.** From 08:37 to 09:00, the client lost eight minutes more than the agreed RPO allows. The sales manager reconciles orders in that interval against the independent log and records any that cannot be reconstructed.

**Service recovery took 95 minutes.** From 09:00 to 10:35, the desk recovered with 25 minutes to spare against the 120-minute RTO. Using 10:15 would understate the interruption by 20 minutes. The team records the remaining order-entry backlog separately.

**The desk can resume taking orders.** The MSP backup lead owns the RPO miss. Before the next test, the lead checks capture and replication history to identify why the recoverable copy was older than the target. The client closes the exception after seeing a repeat test that meets the agreed data gap.

## Use this with a client

Record the workload and owner, the tolerated data gap, the recovery clock's start and finish, the evidence for each timestamp, and who accepts the result. If a vendor supplies a recovery figure, identify the component and recovery method it covers. For example, Microsoft lists different recovery characteristics for Azure SQL geo-replication and geo-restore. A database result still leaves the MSP and client to verify sign-in and their agreed business task. [Microsoft's Azure SQL recovery comparison](https://learn.microsoft.com/en-us/azure/azure-sql/database/business-continuity-high-availability-disaster-recover-hadr-overview?view=azuresql#rto-and-rpo)

Use the client questions and recovery-agreement fields when the process owner has yet to set the targets. [MSP Outpost's guide to agreeing RPO and RTO](https://mspoutpost.com/articles/rpo-vs-rto-agree-what-the-client-needs-to-recover#write-a-recovery-agreement-someone-can-use) · [RPO definition](https://mspoutpost.com/glossary/rpo) · [RTO definition](https://mspoutpost.com/glossary/rto)
