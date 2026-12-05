---
title: Domain Enumeration with BloodHound CE
description: Collect and analyze domain data with BloodHound CE
categories: [Active Directory, Enumeration]
tags: [Active Directory, Enumeration, BloodHound]
---

BloodHound allows information about domain accounts and their relationships to be collected automatically and then analyzed and presented in a graph format. It is useful for discovering hidden and often unintended access rights and privileges possessed by principals. It also gives suggestions on how attackers may abuse those rights to achieve lateral movement or privilege escalation.

Please consult this [quick start guide](https://bloodhound.specterops.io/get-started/quickstart/community-edition-quickstart) on how to install and set up the newest version of BloodHound Community Edition.

> Docker needs to be running for BlododHound Community Edition to work.

## Collecting Domain Data
After installing BloodHound CE, we may start its containers with `./bloodhound-cli containers up`. We can then go to `http://localhost:8080` with a web browser and log in with the credentials provided during setup.

We need to collect data on the target domain in order for BloodHound to analyze it. This can be done using collectors from both Windows and Linux. Collection requires working domain DNS resolution and network access to the relevant services; Kerberos authentication also requires synchronized clocks. Host-level data such as sessions and local group membership may require additional privileges and may be incomplete.

{{% alert title="Note" %}}
We need to use collectors specifically made for **BloodHound CE**, not BloodHound Legacy, in order for BloodHound CE to read the data successfully.
{{% /alert %}}

### SharpHound (Windows)

SharpHound helps us to collect domain information from the perspective of a domain Windows computer. We may navigate to the `Download Collectors` tab from the left-side menu, and download the latest **SharpHound** release.

![](/img/bloodhound/collector_download.png)

Use the current SharpHound CE executable (`.exe`) from that download. Older `SharpHound.ps1`/`Invoke-BloodHound` examples refer to legacy collectors and should not be substituted for the CE collector.

C# executable:
```cmd
.\SharpHound.exe -c All
```

SharpHound may take a while to collect the data. Once done, the domain data is stored inside a Zip archive. We want to transfer the files to our machine and feed them into BloodHound.
```shell-session
[...]
2026-04-10T11:21:53.4090266-07:00|INFORMATION|SharpHound Enumeration Completed at 11:21 AM on 4/10/2026! Happy Graphing!
PS C:\temp> ls


    Directory: C:\temp


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         4/10/2026  11:21 AM          42836 20260410112007_BloodHound.zip
-a----         4/10/2026  11:21 AM           2038 NDJlZTM5N2ItODYwNy00N2VkLThkMjEtYzI4MGJiMWU2ZGRk.bin
-a----        11/25/2025   5:13 PM        1316352 SharpHound.exe
```

### BloodHound Python (Linux)
If we don't have the ability to execute code as a domain user or SYSTEM on a domain computer, but we have access to the credentials of a domain user, we may use [bloodhound.py](https://github.com/dirkjanm/BloodHound.py/tree/bloodhound-ce) to collect data from the perspective of a Linux machine. This version is only intended for BloodHound CE.

```bash
bloodhound-ce-python -c all -d <domain_fqdn> -u <username> -p <password> -dc <dc_hostname> -ns <dc_ip>
```
By default, bloodhound-ce-python stores the collected data in JSON files without archiving them, but they can still be imported into BloodHound.
```shell-session
╭─brian@rx-93-nu /tmp/bloodhound
╰─$ bloodhound-ce-python -c all -d gundam.local -u amuro.ray -p "Password1" -dc ra-cailum.gundam.local -ns 10.10.0.3
INFO: BloodHound.py for BloodHound Community Edition
INFO: Found AD domain: gundam.local
INFO: Getting TGT for user
INFO: Connecting to LDAP server: ra-cailum.gundam.local
WARNING: LDAP Authentication is refused because LDAP signing is enabled. Trying to connect over LDAPS instead...
INFO: Found 1 domains
INFO: Found 1 domains in the forest
INFO: Found 5 computers
INFO: Connecting to LDAP server: ra-cailum.gundam.local
WARNING: LDAP Authentication is refused because LDAP signing is enabled. Trying to connect over LDAPS instead...
INFO: Found 9 users
INFO: Found 57 groups
INFO: Found 2 gpos
INFO: Found 2 ous
INFO: Found 19 containers
INFO: Found 0 trusts
INFO: Starting computer enumeration with 10 workers
INFO: Querying computer: msz-006-zeta.gundam.local
INFO: Querying computer: SINANJU.GUNDAM.local
INFO: Querying computer: MSN-04-SAZABI.GUNDAM.local
INFO: Querying computer: RX-0-UNICORN.GUNDAM.local
INFO: Querying computer: RA-CAILUM.GUNDAM.local
INFO: Done in 00M 02S
╭─brian@rx-93-nu /tmp/bloodhound
╰─$ ls
20260410132613_computers.json   20260410132613_domains.json  20260410132613_groups.json  20260410132613_users.json
20260410132613_containers.json  20260410132613_gpos.json     20260410132613_ous.json
```

## Importing Data
Back on BloodHound, we click on the `Quick Upload` tab on the left-side menu, which presents this upload pop-up. We click on the upload box and choose the domain data files (`.zip` or `.json`) we gathered using collectors.

![](/img/bloodhound/data_upload.png)

We may close out the pop-up once all files have been successfully uploaded, or check on the progress of data processing by clicking on `View File Ingest History`, which may take a while depending on the size of the target domain.

![](/img/bloodhound/ingestion_history.png)

## Domain Analysis
The first step we should do is to search for users and other objects we control, then right click on them and select `Add to Owned`. A small skull symbol will appear at the bottom right corner of the object.

![](/img/bloodhound/owned_user.png)

Next, we left-click on the user and the `Object Information` table will pop up on the right, allowing us to view user attributes as well as relationships such as:
- Sessions on domain machines
- Group Memberships
- Local Admin Privileges
- Execution Privileges (RDP, WinRM, MSSQL)
- OutBound Object Control (What this user object controls)
- InBound Object Control (What objects control this user)

All such information reveals possible lateral movement paths we may take inside the domain to expand our access.

### Edge Analysis
BloodHound represents the domain as a graph. Objects (users, computers, groups, domains, etc.) are nodes and relationships (group memberships, privileges, access rights, etc.) are edges connecting the nodes. For example, the `hathaway.noa` user inside the `gundam.local` demo domain is found with `GenericAll` access rights over the `svc_sql` service account.

![](/img/bloodhound/genericall.png)

We can click on the edge, and BloodHound presents us with information about the `GenericAll` access right, as well as methods for abusing it from Windows or Linux.

![](/img/bloodhound/acl_abuse_info.png)

We can also utilize BloodHound to discover multi-step attack paths. We want to right-click on our owned user and select set as starting node. The `Pathfinding` tab will open up on the left, allowing us to enter our destination node.

![](/img/bloodhound/pathfinding.png)

Here, we enter and select `ra-cailum.gundam.local`, the domain controller of the `gundam.local` domain. BloodHound presents us with a clear path to the domain controller.

![](/img/bloodhound/path_to_dc.png)

As `svc_sql` is a member of the **Domain Admins** group, it normally has administrative control over the DC. This means that if we compromise `svc_sql` through the `GenericAll` access right `hathaway.noa` possesses over the service account, we can leverage our control over `svc_sql` to fully compromise the domain.

## Cypher
Cypher is a query language for graph databases that BloodHound supports. It allows us to discover objects that match certain criteria (e.g. all Kerberoastable users), or relationships between objects that match our criteria (e.g. find all users with PSRemote access and the machines they have access to).

### Saved Queries

On the `CYPHER` tab on the left side, we can click on `Saved Queries` to find queries that come with each BloodHound installation.
![](/img/bloodhound/saved_queries.png)

There are many saved queries that may be particularly helpful. We can search for particular queries like `All Kerberoastable Users` or filter by Platform, Categories, or Source.

### Custom Queries
We may also write custom Cypher queries. To run a custom query, we may write it directly into the query box below `Saved Query` or paste into it.

Below are a couple of custom queries that can be helpful:

Find users with collected WinRM access edges, directly or through group membership, and the associated machines. These edges do not guarantee privileged execution or that a connection will succeed.
```txt
MATCH p=(u:User)-[:MemberOf*0..]->(n)-[:CanPSRemote]->(c:Computer) RETURN p
```

Find users with collected SQLAdmin edges, directly or through group membership, and the associated machines. Validate the SQL Server service account and its actual SQL privileges.
```txt
MATCH p=(u:User)-[:MemberOf*0..]->(n)-[:SQLAdmin]->(c:Computer) RETURN p
```

## Reference and Further Reading
- [SpecterOps BloodHound Documentation](https://bloodhound.specterops.io/home)

