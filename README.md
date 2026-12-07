# AI Production Atlas

Public hub for the **AI Production Atlas** program: one production-grade AI project per month on AWS, built in public.

Each project goes all the way from problem framing to a running, observable, evaluated system, and is then torn down so it costs close to nothing at rest.

## Principles

- **Spec-driven development**: problem, PRD, NFRs and evals are written before code.
- **Shared platform**: a Month 0 platform reused by every project.
- **Ephemeral infrastructure**: layered Terraform stacks, deploy → test → destroy, near-zero idle cost.
- **No long-lived credentials**: GitHub OIDC, IAM roles, Secrets Manager, IAM Identity Center.
- **Production readiness**: every project has a `00-start-here/`, evals as specs, OpenTelemetry observability and a PRR scorecard before it is called done.

## Status

Month 0 (platform and foundations) is in progress. Projects will be listed here as they ship.

## License

[MIT](LICENSE)
