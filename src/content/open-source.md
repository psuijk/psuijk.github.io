---
heading: Open Source
---

## Ollama (Go)

I investigated request-queue behavior in Ollama's model scheduler. The investigation reproduced an issue where requests for already-loaded models bypass the queue-depth limit. I documented the root cause and a two-queue diagnosis for the maintainers.

## Kubernetes SIG Node (Go)

I am beginning to attend Kubernetes SIG Node meetings to learn the project's architecture and design-review practices. No contribution has landed yet.

SIG Node is a strong fit because the group works on the systems layer immediately below application code. Kubelet and related components manage pod lifecycle, device allocation, topology, cgroups, and runtime isolation. I want deeper experience with the production use of namespaces, cgroups, and seccomp.

The work connects to problems already present in my personal projects. Golem requires decisions around subprocess lifecycle, session state, and permissions. Ollama scheduler investigation involved queues, admission control, and memory pressure. Kubernetes handles production versions of those concerns, especially when GPU allocation must account for hardware topology.
