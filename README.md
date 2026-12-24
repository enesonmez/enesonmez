<img src="assets/header.svg" width="100%" alt="Enes Sönmez, backend developer: .NET, and lately Swift">

# Hi, I'm Enes 👋

I build backend systems with **.NET**: microservices, event-driven architecture and LLM integrations that keep working when a provider doesn't. Lately I also write a native Mac app in **Swift**. Based in Istanbul.

<a href="https://www.linkedin.com/in/enesonmez"><img src="assets/linkedin.svg" height="40" alt="LinkedIn"></a>

## What I'm working on

### [Condu](https://github.com/enesonmez/condu)

A Dynamic Island for the Mac's notch, with fifteen tabs for things like calendar, notes, clipboard and search. Native Swift and AppKit, about 2.9 MB, no third-party dependencies. It is early: you can build it from source, there is no release yet.

<a href="https://github.com/enesonmez/condu"><img src="https://raw.githubusercontent.com/enesonmez/condu/HEAD/docs/pictures/calendar.png" width="520" alt="Condu open at the top of a Mac screen, showing the Calendar tab"></a>

### [ShuffleSeries](https://github.com/enesonmez/shuffleseries_microservices)

A microservices platform that picks your next movie, series or episode. Four services and a gateway are in place so far (catalog, identity, shuffle engine, user library), built on .NET 10 with DDD, CQRS, gRPC and a transactional outbox over RabbitMQ. Integration tests run against real PostgreSQL, Redis and RabbitMQ in containers.

## Smaller projects

| Project | What it shows |
| --- | --- |
| [fallback-llm-resilience](https://github.com/enesonmez/fallback-llm-resilience) | Failing over from OpenAI to a local Ollama model, even in the middle of a stream |
| [dotnet-openai-cost-optimizer](https://github.com/enesonmez/dotnet-openai-cost-optimizer) | A Redis cache in front of OpenAI, so a repeated prompt isn't paid for twice |
| [paper-portfolio-ink](https://github.com/enesonmez/paper-portfolio-ink) | A portfolio and blog with an admin dashboard, on React Router v7 and Cloudflare D1 |
| [rabbitmq-pub-sub-with-net-core](https://github.com/enesonmez/rabbitmq-pub-sub-with-net-core) | Fully async RabbitMQ messaging, with manual acknowledgements and fair dispatch |

## Tools I use

<img src="assets/tools.svg" alt="C#, .NET, PostgreSQL, Redis, RabbitMQ, Docker, Swift, TypeScript, React, Python">
