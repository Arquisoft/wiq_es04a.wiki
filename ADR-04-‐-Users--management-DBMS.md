## Status

- [ ] **Proposed**
- [X] **Accepted**
- [ ] **Superseded**

## Context

We need to choose a DBMS.

## Decision

We have decided to implement the database for user management through a relational management system due to the conveniences it offers in terms of ease in querying by relating entities. Although it may not be the fastest option, we believe that this convenience, coupled with protection against concurrency issues thanks to the ACID principles, makes it the best choice for implementing user data persistence.

## Consequences

- **Benefits**:
  - **Relationships**: Efficient management of relationships between users, roles, and permissions using foreign keys for referential integrity.
  - **ACID Properties**: Adherence to ACID properties ensures reliable processing of transactions, crucial for maintaining user data accuracy and reliability.

- **Trade-offs**:
  - **Rigid Schema Evolution**: Evolving the database schema over time, especially in response to changing user management requirements, can be restrictive. Adding or removing fields may require meticulous planning and potential downtime.
  

## Compliance

Once implemented, it won't be an option to switch to something else.

## Notes

- **Original Author**: [Daniel Andina](https://github.com/and1na)
- **Approval date**: 22/02/2024
- **Approved by**: [MM 08](https://github.com/Arquisoft/wiq_es04a/wiki/MM-08-%E2%80%90-Laboratory-Class-04) - Laboratory Class 04
- **Superseded date**: N/A
- **Last modified date**: N/A
- **Modified by**: N/A
- **Last modification**: N/A

