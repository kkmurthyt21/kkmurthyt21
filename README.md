# Krishna Kandi

**Senior Software Engineer · Independent Researcher · Published Author**

*Distributed Systems · Event-Driven Architecture · Financial Messaging · Agentic AI*

I have 20+ years of experience building distributed systems, including a previous role as a Software Architect. My work spans financial messaging, regulatory data, and critical infrastructure.

My independent research focuses on agentic AI reliability and failure recovery in multi-agent systems. I study how agents can resume work after a failure, avoid duplicate actions, and keep decisions traceable.

## When AI agents retry

**A payment goes through, but the agent never gets confirmation. What happens if it tries again?**

[Run the Java demo](https://github.com/kkmurthyt21/agent-retry-demo#run-the-packaged-demo) to see how a workflow checks a saved receipt before repeating a payment. The scripted scenario runs locally with Java 17+ and no API key. Two payment proposals produce **one accepted mock payment**.

## More projects

| Project | What you can try |
| --- | --- |
| [Agent Event Contract Gate for AWS](https://github.com/kkmurthyt21/agent-event-contract-gate-aws) | Send the same event twice, then try an incompatible version. See how the gate handles duplicates and quarantines invalid events. |
| [Real-Time Anomaly Detection](https://github.com/kkmurthyt21/rtad-microservices) | Use simulated microservice metrics to explore how an ensemble of three models detects anomalies. |

## Books

- [Hacking AI](https://www.google.com/books/edition/Hacking_AI/WTqZ0QEACAAJ?hl=en)
- [Ultimate Agentic AI for Event-Driven Architecture](https://orangeava.com/products/ultimate-agentic-ai-for-event-driven-architecture)

## Selected writing

- **AWS Builder Center.** [Prevent Silent Failures Between AI Agents with Versioned Event Contracts on AWS](https://builder.aws.com/content/3Ivtw3UhZxxl2vzO4z293iDjLlL/prevent-silent-failures-between-ai-agents-with-versioned-event-contracts-on-aws)
- **DZone.** [Why Low Latency Financial Systems Still Favor Determinism](https://dzone.com/articles/low-latency-financial-systems-favor-determinism)

## Open-source contributions and peer review

- **Documentation** · Setup guides for [Financial Agent Recovery](https://github.com/anjijava16/financial-agent-recovery/pull/1) and [Agent Event Contract Evolution](https://github.com/anjijava16/agent-event-contract-evolution/pull/1)
- **Code and issues** · [gRPC Java pull requests](https://github.com/grpc/grpc-java/pulls?q=is%3Apr+author%3Akkmurthyt21) · [routing-controllers-openapi issue report](https://github.com/epiphone/routing-controllers-openapi/issues/155)
- **Peer review** · [SciPy Proceedings manuscript](https://github.com/scipy-conference/scipy_proceedings/pull/1261#issuecomment-5564731599) · [CommaSuite for JOSS](https://joss.theoj.org/papers/10.21105/joss.09069)
- **Related projects** · [Apache NiFi](https://github.com/apache/nifi) · [Debezium](https://github.com/debezium/debezium)
