# Multi-SIM GSM API

**An HTTP API for managing and operating multiple GSM modems and SIM cards, with
automatic device discovery, asynchronous command execution and centralized
access across multiple installations.**

Applications can send and receive SMS messages, execute USSD requests and manage
individual SIMs without directly handling serial communication, AT commands,
device discovery or command scheduling.

## Features

1. **SMS Communication**
   - `Send and receive` SMS messages.
   - `PDU-based` SMS processing.
   - `Multipart SMS` parsing and reassembly.
   - Automatic detection and transfer of incoming SMS messages from SIM storage
     to the database.

2. **USSD Communication**
   - Send arbitrary `USSD` requests and retrieve carrier responses.
   - Store and manage `carrier-specific USSD codes`.

3. **Automatic inbox management** Free SIM storage by moving all existing inbox
   messages to the database upon connection or on demand.

4. **Automatic SIM and device detection**
   - Support for `multiple modems and SIMs`.
   - `Automatic discovery` of newly connected devices through parallel serial
     port scanning at configurable baud rates.
   - `Automatic SIM identification` using ICCID and registration of new SIMs,
     including phone number and carrier information.
   - `Automatic retrieval of device` IMEI, manufacturer, model and firmware
     revision.
   - Detection of SIM removals and replacements.
   - Enable or disable scanning anytime without requiring a restart.

5. **Physical SIM tracking**
   - `Automatic association` of SIM cards with modem slots using IMEI.
   - Manual assignment of `physical slot numbers` to help locate individual SIM
     cards on a modem.

6. **Manual SIM handling** Disable automatic discovery and use the API to scan
   for available SIMs, connect or disconnect individual SIMs.

7. **Concurrent Command Processing**
   - Submit commands for individual SIMs using `simId`, without specifying their
     physical location, host machine or serial port.
   - Independent queues per SIM enable `concurrent command execution` across
     multiple SIMs.
   - Scale by limiting the `number of SIMs managed per process`.
   - Queue as many commands as needed while controlling their execution rate.
     Retrieve command status and results using the returned `apiLogId`.
   - Control `throughput` with time-based rate limiting.
   - Control `bursts` by enforcing a minimum delay between selected actions.
   - `Override FIFO ordering` for specific actions using priority.

8. **Monitoring and failure recovery**
   - Periodic `health checks` of idle modem connections.
   - `Automatic reconnection` upon connection loss, with configurable delays and
     attempt limits.
   - `Automatic retries` of failed commands with configurable retry limits and
     fixed or exponential backoff.
   - Auto recovery of failed GSM processes.

9. **Observability and management**
   - Database-backed API request and response logs.
   - Detailed file logging with configurable `rotation` and `archive`
     compression.
   - Monitor pending, active and failed jobs through a standalone Bull Board
     dashboard.
   - API access to `modem`, `modem slot`, `SIM` and `communication` records.
   - Independent `retention policies` for incoming SMS, outgoing SMS and API
     logs.

10. **API Access and Integration**
    - Versioned HTTP API.
    - API key `authentication` and management.
    - Request and response `validation`.
    - Postman collection.
    - Companion PHP client for v1 API, showing an example implementation.

## Deployment Options

The application can operate on a single machine managing locally connected GSM
devices or across multiple installations sharing a common MySQL database and
Redis instance.

SIM-specific processing queues allow applications to submit operations through a
centralized HTTP API endpoint, independently of the physical location of the
corresponding GSM hardware.

A dedicated installation without locally connected modems can also serve as the
central API endpoint.

Direct hardware management and operations involving local application state
remain specific to the respective installation.

## Technology Stack

| Component                | Technologies                                                   |
| ------------------------ | -------------------------------------------------------------- |
| Language and Runtime     | TypeScript, Node.js                                            |
| HTTP API                 | Express                                                        |
| Database and Data Access | MySQL, Prisma                                                  |
| Queues and Coordination  | Redis, BullMQ                                                  |
| Hardware Communication   | SerialPort, customized `serialport-gsm` fork, AT commands, PDU |
| Process Management       | Node.js child processes, IPC, PM2                              |
| Validation               | Zod                                                            |
| Testing                  | Jest, Supertest, NYC                                           |
| Companion Client         | PHP                                                            |

## Testing

- Unit and integration testing.
- End-to-end serial communication testing using virtual serial ports and
  programmable GSM modem responders.
- Integration testing across the application, database, Redis and serial
  communication layers.
- Test coverage collection across the main application and GSM child processes.

## Licensing, Integration and Consulting

The application is available for commercial licensing, deployment and
integration with existing software and infrastructure.

Additional services are available for:

- Custom GSM-based application development.
- Integration with existing business applications and backend services.
- Hardware-specific adaptations.
- Custom dashboards and centralized management interfaces.
- Serial communication and device automation.
- Ongoing maintenance and development.

[Licensing and deployment enquiries](mailto:vworldconsultants@gmail.com?subject=Multi-SIM%20GSM%20API%20-%20Licensing)
·
[Discuss a custom requirement](mailto:vworldconsultants@gmail.com?subject=GSM%20API%20-%20Custom%20Development)
·
[Request a consultation](mailto:vworldconsultants@gmail.com?subject=GSM%20API%20-%20Consultation)

Have a question, an idea or an interesting problem to discuss? Feel free to
reach out, even if it's just to say hello.

[vworldconsultants@gmail.com](mailto:vworldconsultants@gmail.com)

---

[← Back to profile](https://github.com/vworld)
