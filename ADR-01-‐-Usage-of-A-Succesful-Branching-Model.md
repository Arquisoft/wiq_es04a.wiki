## Status

- [ ] **Proposed**
- [ ] **Accepted**
- [X] **Superseded** - by [ADR 07](https://github.com/Arquisoft/wiq_es04a/wiki/ADR-07-‐-Usage-of-Trunk-Based-Development)

## Context

As a development team we want our code to be always correct and deployable before a release, so we need to be capable of mixing correctly every change each one of us makes on the code without losing them.

Having been told about this branch work methodology and [Trunk Based Development](https://trunkbaseddevelopment.com/), and given that our team is made up of a large number of members, we believe that applying a model in which more modularization takes place is a great advantage in order to ensure traceability all over the project.

## Decision

We have decided to use [A Succesful Branching Model](https://nvie.com/posts/a-successful-git-branching-model/).

## Consequences
 
We applied this so we can achieve consitency between all team members in the git use methodology. Besides, this working method will ensure that deployments for releases flow without any problem.

## Compliance

While working on the project, we are requiring at least two revisors for each PR. One of the mandatory tasks for them will be ensuring that this methodology is being applied correctly.

## Notes

- **Original Author**: [Alberto Lago](https://github.com/uo288245)
- **Approval date**: 30/01/2024
- **Approved by**: [MM 01](https://github.com/Arquisoft/wiq_es04a/wiki/MM-01-%E2%80%90-Laboratory-Class-01)
- **Superseded date**: 09/03/2024
- **Last modified date**: 09/03/2024
- **Modified by**: [@PabloGOP](https://github.com/PabloGOP)
- **Last modification**:
  - **09/03/2024** - Superseded 
  - **08/02/2024** - Alternative analysis against Trunk Based Development