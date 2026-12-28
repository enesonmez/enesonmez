# Hi, I'm Enes 👋

I'm a backend developer in Istanbul. Most of my work is in **.NET**, and lately I also write a native Mac app in **Swift**.

<a href="https://www.linkedin.com/in/enesonmez"><img src="assets/linkedin.svg" height="40" alt="LinkedIn"></a>

## What I focus on

- Microservices that talk through events and don't lose messages
- Monoliths with clear layers, for when one app is enough
- Software where regular code, LLMs and agents work together, and keep working when a provider goes down
- Getting faster with coding agents like Claude Code, Codex and Antigravity, and finding out where they help most
- Code backed by tests: unit, integration, architecture and performance
- Productivity tools I'd use every day myself, like Condu

## What I'm working on

### [Condu](https://github.com/enesonmez/condu)

A Dynamic Island for the Mac's notch, with fifteen tabs for things like calendar, notes, clipboard and search. Native Swift and AppKit, about 2.9 MB, no third-party dependencies. It is free and still early. [Download the latest version](https://github.com/enesonmez/condu/releases/latest) (Apple silicon, macOS 11 or later).

<a href="https://github.com/enesonmez/condu"><img src="https://raw.githubusercontent.com/enesonmez/condu/HEAD/docs/pictures/calendar.png" width="420" alt="Condu open at the top of a Mac screen, showing the Calendar tab"></a>

### [ShuffleSeries](https://github.com/enesonmez/shuffleseries_microservices)

A microservices platform that picks your next movie, series or episode. Five services and a gateway are in place so far (catalog, identity, shuffle engine, user library, economy), built on .NET 10 with DDD, CQRS, gRPC and a transactional outbox over RabbitMQ. Integration tests run against real PostgreSQL, Redis and RabbitMQ in containers.

<a href="https://github.com/enesonmez/shuffleseries_microservices#readme"><img src="assets/shuffleseries.svg" width="420" alt="ShuffleSeries architecture: web and mobile apps go through a YARP gateway to the identity, shuffle, catalog, library and economy services, which share events over RabbitMQ and use PostgreSQL and Redis"></a>

## Smaller projects

| Project | What it shows |
| --- | --- |
| [fallback-llm-resilience](https://github.com/enesonmez/fallback-llm-resilience) | Failing over from OpenAI to a local Ollama model, even in the middle of a stream |
| [dotnet-openai-cost-optimizer](https://github.com/enesonmez/dotnet-openai-cost-optimizer) | A Redis cache in front of OpenAI, so a repeated prompt isn't paid for twice |
| [paper-portfolio-ink](https://github.com/enesonmez/paper-portfolio-ink) | A portfolio and blog with an admin dashboard, on React Router v7 and Cloudflare D1 |
| [rabbitmq-pub-sub-with-net-core](https://github.com/enesonmez/rabbitmq-pub-sub-with-net-core) | Fully async RabbitMQ messaging, with manual acknowledgements and fair dispatch |

## Tools I use

<img src="assets/tools.svg" alt="C#, .NET, PostgreSQL, Redis, RabbitMQ, Docker, Swift, TypeScript, React, Python">
