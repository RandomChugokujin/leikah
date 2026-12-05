---
title: Kerberos Delegation
description: Abuse Kerberos Delegation to achieve lateral movement
categories: [Active Directory]
tags: [Active Directory, Privilege Escalation, Lateral Movement, Kerberos, Kerberos Delegation]
weight: 2
---

**Kerberos Delegation** allows service principals to access other services and resources on the AD domain on behalf of users. It achieves this by requesting a service ticket on its users behalf.

There are three types of Kerebros Delegation in Active Directory:
- **Unconstrained Delegation (KUD)**: The delegating service is allowed to request service tickets to **ANY** service principals on the domain on behalf of their users.
- **Constrained Delegation (KCD)**: The delegating service is only allowed to request service tickets to SPNs the domain explicitly allows it to.
- **Resource-based Constrained Delegation (RBCD)**: Services explicitly defines which services are allowed to delegate to it.

Abuse of Kerberos Delegation allows attackers to impersonate high-privileged users to specific services and expand their unauthorized access to delegated service.
