# How UCAN and DIDs Support a Trustless System

## Decentralized Identifiers (DIDs)

- **Self-sovereignty**: DIDs are managed by the user and are not reliant on a central authority. Each user can generate and manage their own identifiers.
- **Verification without Trust**: Interactions and transactions can be verified cryptographically without needing a trusted third party.

## UCAN (User Controlled Authorization Networks)

- **Capability-based Authorization**: UCANs use capabilities, which are a combination of actions and resources, to control access. This means access can be precisely controlled and delegated without trusting a central authority.
- **Delegation and Revocation**: Capabilities can be delegated from one entity to another, and this delegation can be cryptographically verified. If needed, these capabilities can also be revoked.
- **Proofs and Cryptographic Assurance**: UCANs rely on cryptographic proofs to ensure that a user has the right to perform a specific action. This removes the need to trust an intermediary to enforce permissions.

## Benefits of a Trustless System

- **Security**: Without a central authority, there is no single point of failure. The system is resilient against attacks targeting a central entity.
- **Privacy**: Users have control over their own data and identifiers, enhancing privacy.
- **Transparency**: Actions and permissions can be transparently verified by anyone, improving accountability and reducing the risk of fraud.

## Practical Implementation

A trustless nature is achieved through:

- **DID Generation**: Each user or device can generate a unique DID, ensuring decentralized identity management.
- **UCAN-based Authorization**: Permissions and access controls are managed using UCANs, which can be delegated and verified cryptographically.

By following the steps to set up UCAN and DIDs, as described in the integration section, Sim Siddhi leverages these trustless principles to provide a secure and decentralized data storage solution.

For further details on UCAN and DIDs, you can refer to the web3.storage documentation and W3C specifications.