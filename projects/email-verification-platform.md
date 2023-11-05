# Email Verification Platform

**A distributed email verification platform with integrated customer management,
billing, subscriptions and reporting.**

SMTP verification allows email addresses to be checked without sending an email,
helping businesses identify invalid addresses, reduce bounce rates and protect
sender reputation.

While basic email verification can be implemented using a relatively simple
script, operating at scale introduces considerably different challenges.
Receiving mail servers vary in their behaviour, response handling, connection
limits and willingness to disclose recipient validity.

The platform combines a distributed, provider-aware verification engine with the
application and operational infrastructure required to offer email verification
as a commercial service or operate it in-house.

## Operational History

The platform was previously operated as a commercial SaaS product, serving
paying customers and processing approximately **100 million email records**
across customer workloads and large-scale testing.

## Features

1. **Email Verification**
   - Individual and bulk email verification.
   - Deduplication.
   - Email syntax validation.
   - DNS validation.
   - Disposable email address detection.
   - Role-based email address detection.
   - SMTP verification.
   - Catch-all domain detection.

2. **Results and reporting**
   - Verification results with detailed outcome classification.
   - Aggregate verification statistics.
   - Live processing statistics and progress indicators.
   - Historical results across successive verifications of a dataset.
   - Downloadable CSV reports with verification results appended to the original
     records.

   <details>
    <summary><strong>View all 13 verification result categories</strong></summary>

   | Category            | Description                                                                               |
   | ------------------- | ----------------------------------------------------------------------------------------- |
   | OK                  | The email address passed the applicable verification checks.                              |
   | INVALID_SYNTAX      | The email address does not meet HTML5 syntax requirements or additional validation rules. |
   | DISPOSABLE          | The address belongs to a known disposable email provider.                                 |
   | MX_INVALID          | No valid MX record was found for the domain.                                              |
   | CONNECT_FAIL        | A connection to the receiving mail server could not be established.                       |
   | SMTP_INVALID        | The receiving mail server reported the recipient address as invalid.                      |
   | OVER_QUOTA          | The receiving mail server reported that the recipient's mailbox was full.                 |
   | OVER_QUOTA_TEMP     | The receiving mail server reported a temporary mailbox quota restriction.                 |
   | HIGH_RATE_RECIPIENT | The recipient is receiving email too quickly and delivery has been deferred.              |
   | CATCH_ALL           | The receiving domain accepts arbitrary recipient addresses during verification.           |
   | ROLE_BASED_BLOCKED  | A role-based address that failed SMTP verification.                                       |
   | ROLE_BASED_VALID    | A role-based address that passed SMTP verification.                                       |
   | UNKNOWN             | The available information was insufficient to determine a conclusive result.              |

   </details>

3. **Data Import and Preparation**
   - CSV, TXT and Excel (XLSX) file imports supporting up to one million records
     per file.
   - Multi-sheet Excel workbook support.
   - Direct text input, API submissions and external integrations.
   - Automatic email column and header detection.
   - Preservation of original records and customer-provided attributes.

4. **Customer Dashboard**
   - Dataset and verification job management.
   - Live verification progress and statistics.
   - Customer-initiated prioritization of queued verification jobs.
   - Pause, resume and cancellation of verification jobs.
   - Access to historical results and downloadable reports.
   - Customer-initiated dataset deletion.
   - Credit purchases, subscription management and invoice downloads.

5. **Billing and Subscriptions**
   - Credit-based billing
   - Automatic credit reconciliation upon completion or cancellation.
   - No charges for duplicate or inconclusive verification results.
   - Subscription-based daily reverification of existing datasets.
   - Stripe integration for one-time and recurring payments.
   - Invoice management.

6. **Administration and Operations**
   - Role-based access control for customers and administrators.
   - Basic inbound SMTP server.
   - Administrator-configurable data retention policies.
   - Separate retention periods for datasets with and without verification
     requests.
   - Administrative controls for pausing, resuming and cancelling verification
     jobs.
   - Detailed logging of events and SMTP traffic
   - Live queue explorer

7. **Distributed Processing**
   - Horizontally scalable verification engine supporting multiple processing
     servers.
   - Dynamic addition and removal of worker nodes without cluster restarts.
   - Centralized workload scheduling with distributed execution.
   - Domain-aware workload distribution and batch processing.

8. **Rate Limiting and Concurrency Management**
   - Configurable usage limits per IP address and receiving domain.
   - Configurable concurrent connection limits.
   - Gradual ramp-up of IP usage limits.
   - Configurable limits on concurrently processed datasets per customer, with
     manual prioritization.

9. **Response Handling and Retries**
   - Contextual interpretation of SMTP and ESMTP responses.
   - Adaptive handling of temporary restrictions and processing failures.
   - Configurable retry limits and backoff policies for individual verification
     stages.
   - Configurable connection policies for verification retries.
   - Differentiated handling of temporary and permanent failures.

## Technology Stack

| Component              | Technologies                 |
| ---------------------- | ---------------------------- |
| Verification Engine    | Node.js, TypeScript          |
| Customer Application   | Laravel, PHP, Vue.js         |
| Database               | MySQL                        |
| Distributed Processing | Redis, BullMQ, Redis Streams |
| Payment Processing     | Stripe                       |

## **Testing**

- Integration testing under simulated network failures using Toxiproxy.
- Testing against simulated SMTP responses and failure conditions.
- Approximately 71% code coverage across the verification engine.

## Licensing, Deployment and Consulting

The platform is available for commercial licensing and deployment within
customer-managed infrastructure.

Deployment and configuration can be tailored to existing infrastructure,
verification volumes and operational requirements.

Additional services are available for:

- Integration with existing applications and business workflows.
- Custom development and platform extensions.
- Infrastructure planning and deployment.
- Ongoing maintenance and platform upgrades.
- Technical consulting for existing email verification systems.

[Licensing and deployment enquiries](mailto:vworldconsultants@gmail.com?subject=Email%20Verification%20Platform%20-%20Licensing%20and%20Deployment)
·
[Discuss a custom requirement](mailto:vworldconsultants@gmail.com?subject=Email%20Verification%20-%20Custom%20Development)
·
[Request a consultation](mailto:vworldconsultants@gmail.com?subject=Email%20Verification%20-%20Consultation)

Have a question, an idea or an interesting problem to discuss? Feel free to
reach out, even if it's just to say hello.

[vworldconsultants@gmail.com](mailto:vworldconsultants@gmail.com)

---

[← Back to profile](https://github.com/vworld)
