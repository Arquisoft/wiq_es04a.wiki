## Status

- [ ] **Proposed**
- [X] **Accepted** - Superseeds [ADR 01](https://github.com/Arquisoft/wiq_es04a/wiki/ADR-01-‐-Usage-of-A-Succesful-Branching-Model)
- [ ] **Superseded**

## Context

As we have encountered some problems using "A Succesful Git Branching Model" because of the branch division by functionality, due to the need of having the latest version of all the features of the system to be able to test one of them, we need to use a work methodology that enables us to work without major problems with all the latest functional versions of the modules altogether.

## Decision

From now on, we will be using [Trunk Based Development](https://trunkbaseddevelopment.com/), being all of us able to work on a single branch that can be always merged with develop in case last updates are needed.

## Consequences

- **Benefits**:
  - **All features available**: All the services hosting the differents features will be ready to use in their lastest functional version.
  - **Merges into develop more gradually**: Develop branch will be iteratively increasing as the everyday work will be pushed to it as soon as there is a functional and lightly tested version of the feature being implemented.

- **Trade-offs**:
  - **Tracking difficulties**: Tracking the evolution and history of single features will be more problematic as all the work related may be in different branches and mixed with other features.
  - **Increased need of testing and code quality**: Due to the develop branch being merged more times and from different branches, it will be mandatory to improve significantly the quality of the code and to ensure the features being merged are acuatlly working as expected.

## Compliance

- Merges into develop must be done, unless justified, by a PR in which other team members assigned or knowing the feature involved are mandatory supervisors.
- Code being pushed to develop while not working properly or not complying enough with quality constraints must be paired with the creation of an Issue explaining clearly the lacking stuff.

## Notes

- **Original Author**: [@PabloGOP](https://www.github.com/PabloGOP)
- **Approval date**: 09/03/2024
- **Approved by**: [MM 12](https://github.com/Arquisoft/wiq_es04a/wiki/MM-12-‐-Remote-06)
- **Superseded date**: *N/A*
- **Last modified date**: *N/A*
- **Modified by**: *N/A*
- **Last modification**: *N/A*

