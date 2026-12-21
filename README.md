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

---

## About the mentor

**Sanjay Negi** brings 22+ years of industry experience and helps experienced software engineers and technology leaders transition into high-value AI roles, including **AI Engineer**, **Forward Deployed Engineer** and **GenAI Architect**. He has trained more than 1,100 experienced engineers.

<p align="center">
  <img src="https://raw.githubusercontent.com/deep-skills-network/course-hub/main/assets/brand/skillupwithsanjay.png" alt="SkillUp with Sanjay logo" width="60">
</p>

<p align="center"><strong>#SkillUpWithSanjay</strong></p>

<p align="center">
  <a href="https://sanjaynegi.in/programs/" target="_blank" rel="noopener noreferrer"><strong>Join the program</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.sanjaynegi.in" target="_blank" rel="noopener noreferrer">Website</a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.linkedin.com/in/sanjay-negi-ai/" target="_blank" rel="noopener noreferrer">LinkedIn</a>
</p>
