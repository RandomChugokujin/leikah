---
title: Resource-based Constrained Delegation (RBCD)
description: A resource explicitly defines which service identities may delegate users’ identities to it.
categories: [Active Directory]
tags: [Active Directory, Privilege Escalation, Lateral Movement, Kerberos, Kerberos Delegation]
weight: 2
---

## Theory
**Resource-based Constrained Delegation (RBCD)** is similar to constrained delegation, but the trust relationship is defined in reverse. Domain objects define which services are allowed to delegate to it. If an attacker controls an account that can edit this attribute of another object, they would be able to populate it with an account they control, configuring that object for RBCD abuse.

Resource-based contrained delegation authentication flow:
![](/img/rbcd/rbcd.png)

The target service principal’s `msDS-AllowedToActOnBehalfOfOtherIdentity` attribute contains a security descriptor. Its DACL identifies which principals may delegate the objects' identities to services running under that target account. An attacker with sufficient write permissions can add an ACE authorizing a controlled principal’s SID. We call that controlled principal the **abuse account** for the sake of keeping track. The abuse account can be:
- A user account with a **Service Principal Name (SPN)**.
- An account with a trailing `$` in the `sAMAccountName` field (e.g. computer accounts).

A common way to fulfill the abuse account requirement is to create a computer account if the MachineAccountQuota on the domain is not set to 0. By default, AD domains allows regular users to create up to 10 computer accounts. Alternatively, this requirement may also be fulfilled if any accounts with SPNs are compromised through, for instance, Kerberoasting.

To abuse RBCD, the attacker requests a ticket on behalf of an impersonated account, often of high privilege, to the target account as the abuse account. Like in constrained delegation, this is done in two steps:
1. The abuse account requests **S4U2self** on behalf of impersonated account, obtaining a service ticket for the impersonated account to itself.
2. The abuse account requests **S4U2proxy** to the target account's SPN on behalf of the impersonated user, submitting the service ticket obtained through previous S4U2self request as evidence.

> If the impersonated account is marked sensitive for Kerberos delegation or part of the Protected Users group, the delegation could fail. However, the native Administrator (RID 500) does not benefit from this protection even if it's added to the Protected Users group.

If all goes well, the attacker should obtain a service ticket for the impersonated user to the target SPN. This allows the attacker to access the target service on behalf of the impersonated user, gaining unauthorized access.

## Linux Exploitation
To create a computer account from a Linux attacker machine, we may use `addcomputer.py` from Impacket.
> `$ABUSE_ACCNT` must end in `$`.
```bash
addcomputer.py -dc-host "$DC_HOST" -computer-name "$ABUSE_ACCNT" \
"$DOMAIN"/"$WRITER_USER":"$WRITER_PASS"
```
We can use `rbcd.py` from Impacket to edit the `msDS-AllowedToActOnBehalfOfOtherIdentity` attribute of our target service. We must authenticate with the credentials of the account that has the access rights to edit that attribute.
```bash
rbcd.py -delegate-from "$ABUSE_ACCNT" -delegate-to "$TARGET_ACCNT" -dc-host "$DC_HOST" -action write \
"$DOMAIN"/"$WRITER_USER":"$WRITER_PASS"
```
Next, we request the impersonation service ticket as the abuse account using `getST.py` from Impacket. It automates the process of requesting `S4U2self` then `S4U2proxy` tickets, then stores the service for the impersonated account to the target SPN inside a `.ccache` we can import.
> See [Kerberoasting]({{< relref "/docs/active_directory/movement/kerberos/kerberoast">}}) for acceptable values of `$SRVCLASS`.
```bash
getST.py -spn "$SRVCLASS/$TARGET_FQDN" -impersonate "$IMPERSONATED" -dc-ip "$DC_IP" \
"$DOMAIN"/"$ABUSE_ACCNT":"$ABUSE_PASS"
```

Finally, we can perform pass-the-ticket with the service ticket we just obtained and authenticate to the target service.

## References
- [Presentation: Delegating Kerberos To Bypass Kerberos Delegation Limitation by Charlie Bromberg](https://www.youtube.com/watch?v=byykEId3FUs)
- [Slides for the above talk, where I took the pictures from.](https://docs.google.com/presentation/d/1rAl-XKrkuFjCpExHBGrp5L8ZwtuFFrOygZMapxMp28I/edit)
- [The Hacker Recipes - RBCD](https://www.thehacker.recipes/ad/movement/kerberos/delegations/rbcd)
