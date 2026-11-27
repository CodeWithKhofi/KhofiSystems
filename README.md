# KhofiSystems

A hands-on engineering lab for developing the problem-solving, system-design, and hardware skills needed to build reliable software-connected systems.

This repository brings together three areas that complement my Python/Django backend work:

- **Data Structures & Algorithms:** learn recurring problem-solving patterns, analyse time and space complexity, and practise implementing core structures.
- **System Design:** explore practical architecture decisions around rate limiting, multi-tenancy, idempotency, queues, and reliability.
- **Embedded Systems & IoT:** document ESP32 firmware, NFC communication, device security, PCB design, and hardware debugging.

The goal is not to collect code snippets. Each lab should explain the problem, show the implementation, test the important behavior, and document the trade-offs.

## Repository structure

```text
KhofiSystems/
├── 00-README/
├── 01-DSA-Patterns/
│   ├── arrays-hashing/
│   ├── trees-graphs/
│   ├── dynamic-programming/
│   └── notes/
├── 02-System-Design/
│   ├── rate-limiting/
│   ├── multi-tenancy/
│   ├── idempotency-queues/
│   └── diagrams/
├── 03-Embedded-And-IoT/
│   ├── esp32-firmware/
│   ├── device-security/
│   └── pcb-hardware/
└── README.md
```

## What belongs here?

### 1. DSA patterns
- Array and hashing techniques
- Tree and graph traversal
- Dynamic programming fundamentals
- Complexity analysis and reusable pattern notes

### 2. System design
- Token bucket and sliding-window rate limiters
- Redis-backed rate limiting experiments
- Shared-schema and isolated-schema multi-tenancy
- Idempotent processing, queue reliability, and retry behavior
- Architecture diagrams with explicit trade-offs

### 3. Embedded systems & IoT
- ESP32 firmware experiments in C++ and, where useful, MicroPython
- Peripheral communication, including I²C and NFC/PN532
- Device identity, HMAC request signing, replay protection, and key provisioning
- KiCad design notes, power budgeting, PCB assembly, and debugging logs

## Lab workflow

For each meaningful experiment:

1. State the problem and what the experiment should demonstrate.
2. Explain the core concepts before presenting the implementation.
3. Build a small, reproducible example.
4. Test normal behavior, edge cases, and failure scenarios.
5. Measure performance or resource use where it matters.
6. Document observations, limitations, and design trade-offs.

## Accuracy and safety

This is an evolving engineering notebook. A directory or planned topic is not evidence that the work is complete. I will distinguish planned work from implemented and tested experiments.

Security experiments should be conducted only on systems and devices I own or have explicit permission to test. Never commit credentials, private keys, device secrets, or sensitive production data.

## Guiding principle

**Understand the problem. Design the system. Build the solution. Test the assumptions. Document the trade-offs.**

---

Maintained by [CodeWithKhofi](https://github.com/CodeWithKhofi).
