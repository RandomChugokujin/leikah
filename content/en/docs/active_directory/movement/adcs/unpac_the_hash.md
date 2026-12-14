---
title: UnPAC-the-Hash
description: Obtain NT hash from a TGT issued from PKINIT
categories: [Active Directory, AD CS]
tags: [Active Directory, Privilege Escalation, Lateral Movement, AD CS]
weight: 2
---

## Theory
Active Directory supports PKINIT, a pre-authentication mechanism in Kerberos that uses X.509 certificates to authenticate to the KDC. In Microsoft's implementation, TGTs issued through PKINIT include a `PAC_CREDENTIAL_INFO` structure inside their **Privilege Attribute Certificates (PAC)**. This structure contains the **NT hash** for the account the TGT is issued. However, since the PAC is inside the portion of the TGT encrypted with the key belonging to `krbtgt`, we cannot obtain the hash directly from the TGT.

Kerberos **User-to-User (U2U)** extension provides an abuse vector for attackers who requested the TGT through PKINIT to decrypt the ticket body and gain access to the PAC, where the `PAC_CREDENTIAL_INFO` structure is copied over from the TGT. The attacker may request a U2U where the target user is both the requester and recipient, with the TGT passed for authentication as well as the additional ticket.
The resulting ticket body is encrypted with the TGT session key, and the PAC portion the service ticket is encrypted with the key KDC used to encrypt the encrypted portion of the AS-REP for the original TGT.
```txt
PKINIT TGT:
    Encrypt(K_krbtgt, PAC containing Encrypt(K_as, NT hash))
            unknown                         known

After U2U:
    Encrypt(K_tgt,   PAC containing Encrypt(K_as, NT hash))
            known                           known
```

**Both keys are known to the attacker.** This allows for the decryption of the PAC and extraction of the NT hash stored within.

![](/img/unpac-the-hash/unpac-the-hash.png)

## Abuse

### Linux Perspective
From a Linux attacker machine, this attack can be conducted using [PKINITtools](https://github.com/dirkjanm/PKINITtools).

First, we pass-the-certificate in order to obtain a TGT through PKINIT using `gettgtpkinit.py`. The `$USER` must be the one which the certificate is issued for. `$TGT_FILEPATH` is the path where the TGT will be saved. Take note of the **AS-REP encryption key** printed on the screen.
```bash
gettgtpkinit.py -cert-pfx $CERT_FILEPATH $DOMAIN_FQDN/$USER $TGT_FILEPATH
```

We import the TGT into our current session, then we use `getnthash.py` to conduct UnPAC the Hash. This script automates the process of abusing U2U to re-encrypt the ticket body with the TGT session key, allowing us to decrypt the PAC with the AS-REP encryption key provided by `gettgtpkinit.py` earlier and obtain the hash.
```bash
export KRB5CCNAME=$PWD/$TGT_FILEPATH
getnthash.py -key $ASREP_KEY $DOMAIN_FQDN/$USER
```

Alternatively, we may use `certipy auth` to automate the process of requesting TGT via PKINIT and extracting the NT hash through UnPAC the Hash.
```bash
certipy auth -pfx $CERT_FILEPATH -dc-ip $DC_IP
```

### Windows Perspective
From a Windows system, Rubeus may be used to request a TGT . The `/getcredentials` flag tells Rubeus to retrieve the hash inside the PAC using UnPAC-the-Hash.
```PowerShell
.\Rubeus.exe asktgt /getcredentials /user:"TARGET_SAMNAME" /certificate:"BASE64_CERTIFICATE" `
/password:"CERTIFICATE_PASSWORD" /domain:"FQDN_DOMAIN" /dc:"DOMAIN_CONTROLLER" /show
```
