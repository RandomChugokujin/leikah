---
title: Kerberos Delegation
description: Abuse Kerberos Delegation to achieve lateral movement
categories: [Active Directory]
tags: [Active Directory, Privilege Escalation, Lateral Movement, Kerberos, Kerberos Delegation]
weight: 2
---

## Theory
**Kerberos Delegation** allows service principals to access other services and resources on the AD domain on behalf of users. It achieves this by requesting a service ticket on its users behalf.

There are three types of Kerebros Delegation in Active Directory:
- **Unconstrained Delegation (KUD)**: The delegating service is allowed to request service tickets to **ANY** service principals on the domain on behalf of their users.
- **Constrained Delegation (KCD)**: The delegating service is only allowed to request service tickets to SPNs the domain explicitly allows it to.
- **Resource-based Constrained Delegation (RBCD)**:A resource explicitly defines which service identities may delegate users’ identities to it.

Abuse of Kerberos Delegation allows attackers to impersonate high-privileged users to specific services and expand their unauthorized access to delegated service.

### S4U Extensions
Microsoft introduced the **Service for User (S4U)** extensions to the Kerberos protocol on Active Directory that serves as the backbone of constrained delegation and resource-based constrained delegation. There are two types of S4U extensions:
- **Service for User to Self (S4U2self)**: Allows a service to obtain a service ticket on behalf of another user to itself. The resulting ticket is **forwardable** (i.e. can be used with S4U2proxy to access another service) if and only-if:
    - The service principal is configured for constrained delegation with protocol transition.
    - The principal is not marked sensitive or part of the Protected Users group.
- **Service for User to Proxy (S4U2proxy)**: Allows a service to obtain a service ticket on behalf of another user to another service. This requires the service to submit another Service Ticket as evidence that the service has the authority to delegate. That evidence ticket can be:
    - A service ticket from the same user with forwardable flag set.
    - A service ticket generated from a TGS-REQ with padata value with the resource-based constrained delegation bit set inside the `PA-PAC-OPTIONS` structure if and only if RBCD is configured.

## Enumeration
With valid domain credentials, we should be able to enumerate the configuration of Kerberos delegation for all service principals on the domain.

Account properties related to Kerberos Delegation:
| Property | Delegation Type |
| ---------------------- | ------------------------ |
| `TrustedForDelegation` | Unconstrained Delegation |
| `TrustedToAuthForDelegation` | Constrained Delegation with Protocol Transition|
| `AllowedToDelegateTo` | Constrained Delegation, and list of principals allowed to delegate to |
| `PrincipalsAllowedToDelegateToAccount` | Resource-based constrained delegation, and list of principals that can delegate to the account |


### Linux
From a Linux attacker machine, `findDelegation.py` may be used to find accounts with Kerberos delegation configured, account type and delegation type, as well as the target principal for traditional constrained and resource-based constrained delegation.
```bash
findDelegation.py -dc-host "$DC_HOST" -target-domain "$TARGET_DOMAIN" "$DOMAIN"/"$USER":"$PASS"
```

### Windows
We may use the following PowerShell command to find if a particular account is configured for what type of Kerberos delegation.
```PowerShell
Get-ADComputer "Account" -Properties TrustedForDelegation, TrustedToAuthForDelegation,msDS-AllowedToDelegateTo,PrincipalsAllowedToDelegateToAccount
```

### BloodHound CE
If we have already collected domain data for BloodHound, we may use the following Cypher queries:
```sql
-- Unconstrained Delegation
MATCH (c {unconstraineddelegation:true}) return c

-- Constrained Delegation (with Protocol Transition)
MATCH (c) WHERE NOT c.allowedtodelegate IS NULL AND c.trustedtoauth=true return c

-- Constrained Delegation (without Protocol Transition)
MATCH (c) WHERE NOT c.allowedtodelegate IS NULL AND c.trustedtoauth=false return c

-- Resource-Based Constrained Delegation
MATCH p=(u)-[:AllowedToAct]->(c) RETURN p
```

## References
- [The Hacker Recipes - Kerberos](https://www.thehacker.recipes/ad/movement/kerberos)
- [The Hacker Recipes - Delegation](https://www.thehacker.recipes/ad/movement/kerberos/delegations/)
- [MS-FSU PA-PAC-OPTIONS](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-sfu/aeecfd82-a5e4-474c-92ab-8df9022cf955)
