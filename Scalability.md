# Instrumentation

## Core Platform
* VIP router - how many messages per second can the router pass
  - A single agent can connect and send messages to itself as quickly as possible
  - Repeat but with multiple agents
  - Maybe just increase the number of connected but inactive agents to test lookup times
  - Inject faults to test impact of error handling

* Agents
  - How many can be started on a single platform?
  - How does it affect memory?
  - How is CPU affected?

## Socket types
* inproc - lockless, copy-free, fast
* ipc - local, reliable, fast
* tcp - remote, less reliable, possibly much slower
  - test with different
    + latency
    + throughput
    + jitter (packet delay variation)
    + error rate

## Subsystems
* ping - simple protocol which can provide baseline for other subsystems
* RPC - requests per second
* Pub/Sub - messages per second
  - How does it scale as subscribers are added

## Core Services
* historian
  - How many records can be processed per second?
* drivers
  - How many BACnet devices can we support?
  - ModBUS?

## Tweaking tests
* Configure message size
* Perform with/without encryption
* Perform with/without authentication