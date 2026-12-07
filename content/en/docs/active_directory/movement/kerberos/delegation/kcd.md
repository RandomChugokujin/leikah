---
title: Constrained Delegation (KCD)
description: The delegating service is only allowed to request service tickets to SPNs the domain explicitly allows it to.
categories: [Active Directory]
tags: [Active Directory, Privilege Escalation, Lateral Movement, Kerberos, Kerberos Delegation]
weight: 2
---

## Theory
In **Constrained Delegation (KCD)**, the service principal's `msDS-AllowedToDelegateTo` attribute explicitly defines what other service principals it is allowed to delegate to. This approach is considerable more restrictive comparing to Unconstrained Delegation, where the service account may access any resources on behalf of the user.

### Protocol Transition
Constrained Delegation may be configured with or without protocol transition. The Protocol transition option enables the service to request service tickets for users who authenticate to it via protocols other than Kerberos. However, the responsibility of initial authentication of users in this case is delegated to the service principal.

The process for constrained delegation with protocol transition goes as follows:
1. service principal requests S4U2self on behalf of a user, receiving a service ticket marked **forwardable** if the represented user's delegation restrictions permits
2. service principal requests S4U2proxy to the target service, submitting the forwardable service ticket as evidence.
3. service principal submits the service ticket it receives from S4U2proxy to the target service.

![](/img/kcd/kcd_proto_trans.png)

If constrained delegation is configured without protocol transition, the service receives a **forwardable** service ticket from an authenticated user, which the service principal submits as an additional ticket in order to request a delegation ticket for its user.

The process for constrained delegation without protocol transition goes as follows:
1. service principal receives a forwardable service ticket from an authenticated domain user.
2. service principal requests S4U2proxy to the target service, submitting the forwardable service ticket as evidence.
3. service principal submits the service ticket it receives from S4U2proxy to the target service.

![](/img/kcd/kcd_no_proto_trans.png)

> NOTE: If the impersonated account is marked sensitive for Kerberos delegation or part of the Protected Users group, the delegation could fail and the service ticket would not be marked forwardable. However, the native Administrator (RID 500) does not benefit from this protection even if it's added to the Protected Users group.

## Abuse
The goal of constrained delegation abuse is to access a target service while impersonating another user, often high-privileged. This requires the attacker to control a service principal that has the SPN of the target service principal inside its `msDS-AllowedToDelegateTo` attribute. The abuse process is different based on whether protocol transition is configured, which is controlled by `TRUSTED_TO_AUTH_FOR_DELEGATION` flag of the service principal's `userAccountControl` attribute.

### With Protocol Transition
If protocol transition is enabled, we can simply request S4U2self as an impersonated user, then forward the resulting ticket in a S4U2proxy request as the impersonated user to the target service. `getST.py` from Impacket automates this process.
```bash
getST.py -spn "$SPN/$TARGET" -impersonate "$IMPERSONATED_USER" -dc-ip "$DC_IP" \
"$DOMAIN_FQDN"/"$SERVICE":"$PASS"
```

From Windows machines, Rubeus can be used to abuse this constrained delegation setup the same way.
```cmd
.\Rubeus.exe s4u /nowrap /msdsspn:"cifs/target" /impersonateuser:"administrator" /domain:"domain" /user:"user" /rc4:"<NT_HASH>"
```

This will result in a service ticket for the impersonated user the target service principal will recognize. We can pass-the-ticket to authenticate.

### Without Protocol Transition
If protocol transition is not enabled, we have to find alternative ways to satisfy the requirement for the evidence ticket in our S4U2proxy to the target service. It's possible to wait for or coerce authentication to the service in order to extract a service ticket, however doing so requires ability to execute code with high privileges on the service host.

An alternative would be to set up or abuse an existing RBCD to our controlled service principal in order to obatin a forwardable service ticket for us to use in our constrained delegation abuse. The abuse chain goes as follows:
- `APP01` is another attacker controlled service principal
- `APP02` is the compromised service principal where KCD w/o protocol transition is configued for `APP03`
- `APP03` is the target service principal `APP02` is allowed to delegate to

![](/img/kcd/rbcd_trick.png)

This attack would work because RBCD can accept a nonforwardable S4U2Self evidence ticket for an eligible user. The resulting forwardable ticket to B can then satisfy the evidence-ticket requirement for B’s classic-KCD request to C.

We first create a computer account as the service principal we control. We call this new account the abuse account, the name of which must end with `$`. Take note of the abuse account's password.
```bash
addcomputer.py -dc-host "$DC_HOST" -computer-name "$ABUSE_ACCNT" \
"$DOMAIN"/"$SERVICE" -hashes :"$NT_HASH"
```
Next, we add the abuse account to the `msDS-AllowedToActOnBehalfOfOtherIdentity` attribute of our controlled service account using `rbcd.py` from Impacket, setting up Resource-Based Constrained Delegation.
```bash
rbcd.py -delegate-from "$ABUSE_ACCNT" -delegate-to "$SERVICE" -dc-host "$DC_HOST" -action write \
"$DOMAIN"/"$SERVICE" -hashes :"$NT_HASH"
```

We abuse the RBCD we just set up by requesting a service ticket for a user we want to impersonate to the controlled service principal with the identity of the abuse account, using `getST.py` from Impacket.
```bash
getST.py -spn "$SERVICE_SPN" -impersonate "$IMPERSONATED" -dc-ip "$DC_IP" \
"$DOMAIN"/"$ABUSE_ACCNT":"$PASS"
```

Now, we select the `.ccache` file generated from the previous request as additional ticket, and submit it in an S4U2proxy request as the controlled service principal. This will give us a forwardable service ticket to the target SPN.
```bash
getST.py -additional-ticket "$CCACHE_FILE" -impersonate "$IMPERSONATED" -spn "$TARGET_SPN" \
-dc-ip "$DC_IP" "$DOMAIN"/"$SERVICE" -hashes :"$NT_HASH"
```

We should now have a service ticket for the impersonated user to the target service. We may use pass-the-ticket to authenticate.

### Modifying Service Class
If the service class portion specified inside `msDS-AllowedToDelegateTo` attribute of our controlled service principal doesn't match the service class we wish to access (e.g. `HTTP` rather than `CIFS` or `HOST`), we can add the `-altservice "$SERVICE_CLASS"` option to the `getST.py` command we use to abuse constrained delegation, and the resulting altered service ticket will still be valid. This is because the `sname` attribute of a service ticket, which indicates what service the ticket is allowed to be used for, is unprotected and can thus be altered to access other classes of services as long as they use the same service account key.
```bash
getST.py -spn "$SPN/$TARGET" -impersonate "$IMPERSONATED_USER" -dc-ip "$DC_IP" \
-altservice "$SERVICE_CLASS" "$DOMAIN_FQDN"/"$SERVICE":"$PASS"
```

## References
- [Presentation: Delegating Kerberos To Bypass Kerberos Delegation Limitation by Charlie Bromberg](https://www.youtube.com/watch?v=byykEId3FUs)
- [Slides for the above talk, where I took the pictures from.](https://docs.google.com/presentation/d/1rAl-XKrkuFjCpExHBGrp5L8ZwtuFFrOygZMapxMp28I/edit)
- [Wagging the Dog: Abusing Resource-Based Constrained Delegation to Attack Active Directory](https://shenaniganslabs.io/2019/01/28/Wagging-the-Dog.html)
