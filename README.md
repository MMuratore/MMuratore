<img src="assets/ridgeline.svg" width="100%" alt="Matthieu Muratore · Software Engineer">

I design **.NET backends** and the **platforms** teams use to ship them. My work spans software architecture and engineering governance. Lately, I’ve been exploring how those same design decisions shape what we can delegate to coding agents.

## Engineering practice

**Software architecture** · I use domain boundaries to decide what belongs in a module and when a service needs its own deployment. For event-driven systems, I use the outbox pattern to keep data changes and outgoing messages together.

**Platform engineering** · I build CI/CD pipelines and Kubernetes deployments, then connect traces, metrics and logs so teams can follow a request across services.

**Engineering governance** · I turn shared conventions into automated checks, from commit formats to release versioning, so reviewers can focus on design decisions.

### Selected technologies

**Applications**　C# · ASP.NET Core · EF Core · TypeScript · Next.js

**Data**　PostgreSQL · SQL Server · MongoDB · Redis · Elasticsearch

**Delivery**　Docker · Kubernetes · Helm · GitHub Actions · Azure DevOps

**Identity**　Keycloak · OAuth 2.0 · OpenID Connect · Vault

**Observability**　OpenTelemetry · Prometheus · Grafana · Tempo

## Exploring agentic engineering

**Which decisions can a coding agent make on its own, and which deserve human review?**

Through [GoRil](https://goril.earth), I’m exploring how written specifications guide agents, how policy as code limits their actions and how to trace a change back to the decision behind it.
