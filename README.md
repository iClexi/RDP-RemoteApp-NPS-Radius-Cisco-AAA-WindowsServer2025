<p align="right"><a href="README.es.md">Español</a></p>

<h1 align="center">RemoteApp, IIS, NPS/RADIUS and Cisco AAA with Windows Server 2025</h1>

[Video](https://youtu.be/Ss2mVlgVoF8) · [Technical report (PDF)](docs/technical-report.en.pdf) · [Device configurations](configs/)

> The screenshots come from the original lab. Identifying details have been masked in this edition. The configuration files use placeholders for private fields. Use them as references.

Windows Server 2025 publishes an IIS site through RemoteApp. The same environment uses NPS as a RADIUS server for R1. The two SSH sessions show how Active Directory group membership determines the Cisco privilege level.

## Contents

1. [Objective](#objective)
2. [Topology and Addressing](#topology-and-addressing)
3. [Repository structure](#repository-structure)
4. [Configured services](#configured-services)
5. [IIS and custom page](#iis-and-custom-page)
6. [Classic RD Web Access](#classic-rd-web-access)
7. [RemoteApp Test with xfreerdp3](#remoteapp-test-with-xfreerdp3)
8. [RD Web Client HTML5](#rd-web-client-html5)
9. [NPS/RADIUS on Windows Server](#npsradius-on-windows-server)
10. [NPS Policies for Cisco Privilege](#nps-policies-for-cisco-privilege)
11. [AAA/RADIUS on R1](#aaaradius-on-r1)
12. [Main AAA configuration on R1](#main-aaa-configuration-on-r1)
13. [SSH configuration and VTY lines](#ssh-configuration-and-vty-lines)
14. [Local backup user](#local-backup-user)
15. [Local user validation](#local-user-validation)
16. [SSH validation via RADIUS from Kali](#ssh-validation-via-radius-from-kali)
17. [Verification of assigned privileges](#verification-of-assigned-privileges)
18. [Verification of RADIUS servers on R1](#verification-of-radius-servers-on-r1)
19. [Verification of AAA sessions](#verification-of-aaa-sessions)
20. [Debug AAA and RADIUS](#debug-aaa-and-radius)
21. [Useful Commands](#useful-commands)
22. [Validation summary](#validation-summary)
23. [Result](#result)
24. [Conclusion](#conclusion)

## Objective

This lab implements remote access with Windows Server 2025, Remote Desktop Services, RemoteApp, IIS, classic RD Web Access, RD Web Client HTML5 and RD Gateway.

I also configured NPS as the RADIUS server for a Cisco IOSv router. When an SSH session starts, R1 queries NPS. The policy that matches the Active Directory group determines the session privilege.

The lab has two main tests.

1. Publish a custom IIS page through RemoteApp.
2. Authenticate SSH sessions on router R1 using RADIUS/NPS at privilege levels 15 and 1.

## Topology and Addressing

The topology was designed with a central router R1, two switches, a Kali Linux client, and a Windows Server 2025. R1 functions as a routing point between the client network and the server network.

On the left side is Kali Linux, which is used to test web access, RemoteApp, and SSH to the router. On the right side is the Windows Server, where IIS, RDS, RD Web Access, RD Web Client HTML5, RD Gateway, Active Directory, DNS, and NPS/RADIUS were configured.

![Network diagram](images/01-topologia.png)

| Device | Interface | IP address | Description |
|---|---|---:|---|
| R1 | Gi0/0 | `10.8.45.1/25` | Client network to SW1/Kali |
| R1 | Gi0/1 | `10.8.45.129/25` | Server network to SW2/Windows |
| SW1 | VLAN 20 | `10.8.45.2/25` | SW1 administration |
| SW2 | VLAN 10 | `10.8.45.131/25` | SW2 administration |
| Kali Linux | eth0 | `10.8.45.10/25` | Test client |
| Windows Server | Ethernet0 2 | `10.8.45.130/25` | IIS, RDS, RD Gateway, and NPS |

The network `10.8.45.0/25` corresponds to the Kali client segment. The network `10.8.45.128/25` corresponds to the Windows Server segment. R1 allows communication between both segments and also acts as a RADIUS client in front of the NPS server.

## Repository structure

| Folder | Lab material |
| --- | --- |
| [`configs/`](configs/) | AAA and RADIUS settings on R1 and configuration files for both switches. |
| [`images/`](images/) | Topology and lab evidence. The guide includes 23 images alongside the steps they illustrate. |
| `docs/` | Technical report linked at the top of the guide and a Spanish translation of the license. |

### Files by device

- **R1** · [`R1.cfg`](configs/R1.cfg)
- **SW1** · [`SW1.cfg`](configs/SW1.cfg)
- **SW2** · [`SW2.cfg`](configs/SW2.cfg)

## Configured services

The following services were configured in Windows Server 2025:

- Active Directory Domain Services.
- DNS.
- IIS with a custom page.
- Remote Desktop Services.
- RemoteApp.
- Classic RD Web Access.
- RD Web Client HTML5.
- RD Gateway.
- NPS as RADIUS server.

On router R1 the following was configured:

- Backup local user.
- SSH for remote administration.
- AAA.
- Authentication via RADIUS.
- Authorization via RADIUS.
- Accounting to RADIUS.
- Verification with `show aaa servers`.
- Verification with `show aaa sessions`.
- Debugging of AAA and RADIUS.

## IIS and custom page

IIS functions as the lab's web server. The custom page identifies the network security environment and contains links to the published RDP services.

![Custom IIS Page](images/02-iis-pagina-personalizada.png)

The page shows lab information and links to RemoteApp and RD Web Client HTML5 access.

The IIS page is published at:

```text
http://10.8.45.130/
```

## Classic RD Web Access

Classic RD Web Access is the traditional portal for Remote Desktop Services. From this portal, the user logs in and views the resources published in the RemoteApps collection.

![Login to Classic RD Web Access](images/03-rdweb-access-login.png)

In this screenshot, login to the classic portal is shown using the user `LAB\admin15`. This user belongs to the lab domain and has permission to open the published resources.

![Published Resource in RD Web Access](images/04-rdweb-access-work-resources.png)

Here, the resource **Laboratorio IIS RDS NPS AAA** is observed. The RemoteApp runs Microsoft Edge and opens the custom IIS page. The user sees only the application window.

## RemoteApp Test with xfreerdp3

From Kali Linux, `xfreerdp3` was used to open the file `.rdp` generated from classic RD Web Access.

![Execution of the RDP File with xfreerdp3](images/remoteapp-client.png)

Tap the screenshot to enlarge the original line. This example uses several lines for a narrow screen. The backslash continues the command in Bash.

```bash
xfreerdp3 \
  cpub-LabIIS-LabRemoteApps-CmsRdsh.rdp \
  /u:admin15 /d:LAB \
  /size:1366x768 \
  /log-level:ERROR
```

I opened the published resource from Kali with the lab administrator account. The historical screenshot shows a certificate exception. The example above omits the exception and the password. Verify the server certificate before connecting and replace the sample domain `LAB` with your own.

![RDP Login](images/06-rdp-sesion-iniciando.png)

This image shows the remote session starting. The RDP client authenticates the user against the Windows Server environment and loads the published RemoteApp.

![Open IIS Page from RemoteApp](images/07-remoteapp-iis-desde-rdp.png)

After authenticating, the RemoteApp opens Microsoft Edge and loads the IIS page of the lab. This confirms that the custom page was published correctly via RemoteApp.

## RD Web Client HTML5

RD Web Client HTML5 is the modern client for Remote Desktop Services. It allows opening published resources directly from the browser, without relying on manually downloading a file `.rdp`.

![Login to RD Web Client HTML5](images/08-rdwebclient-html5-login.png)

The screenshot shows logging in to the HTML5 client using the same domain and user from the lab.

![Published Resource in RD Web Client HTML5](images/09-rdwebclient-html5-work-resources.png)

Here you can see the available resource within the Web Client HTML5. This confirms that the RemoteApp feed is delivered correctly to the authenticated user.

![RemoteApp Opened from Web Client HTML5](images/10-rdwebclient-html5-recurso-abierto.png)

When opening the resource from the Web Client, the remote browser loads the IIS page directly. This test validates the functionality of RD Web Client HTML5, RD Gateway, and the published RemoteApp.

## NPS/RADIUS on Windows Server

NPS functions as the lab's RADIUS server. Its role is to receive authentication requests sent by router R1, validate users against Active Directory, and return a privilege level based on the corresponding policy.

The actual authentication flow is as follows:

```text
Kali Linux 10.8.45.10
        |
        | SSH
        v
R1 10.8.45.1
        |
        | RADIUS
        v
Windows Server NPS 10.8.45.130
```

Kali does not authenticate directly against NPS. Kali connects via SSH to router R1. Then R1 queries the NPS server using RADIUS to validate the user and receive the privilege level.

![RADIUS Client R1 in NPS](images/11-nps-radius-clients.png)

The RADIUS client **R1** uses the address `10.8.45.129`. This IP corresponds to the R1 interface on the Windows Server side. It is important because NPS identifies the router by this address when receiving RADIUS requests.

Main details of the RADIUS client:

```text
Name: R1
IP address: 10.8.45.129
Vendor: Cisco
Shared secret: <LAB_KEY>
Status: Enabled
```

## NPS Policies for Cisco Privilege

Two network policies were configured in NPS to separate the access levels to the router.

![NPS network policies](images/12-nps-network-policies.png)

The policies **Cisco AAA Privilege 15** and **Cisco AAA Privilege 1** allow NPS to not only authenticate the user but also return the privilege level that R1 should assign.

### Cisco AAA Privilege 15 policy

![Cisco AAA Privilege 15 policy](images/13-nps-policy-privilege-15.png)

The privilege level 15 policy applies to the group:

```text
LAB\RADIUS_PRIV15
```

The user associated with this group is:

```text
admin15
```

The policy returns the Cisco attribute to the router:

```text
Cisco-AV-Pair = shell:priv-lvl=15
```

This means that, when `admin15` connects via SSH, NPS validates its credentials and tells the router to enter with privilege level 15. In Cisco IOS, privilege level 15 represents full administrative access.

### Cisco AAA Privilege 1 policy

![Cisco AAA Privilege 1 policy](images/14-nps-policy-privilege-1.png)

The privilege level 1 policy applies to the group:

```text
LAB\RADIUS_PRIV1
```

The user associated with this group is:

```text
operador1
```

The policy returns the Cisco attribute to the router:

```text
Cisco-AV-Pair = shell:priv-lvl=1
```

This means that `operador1` can authenticate correctly, but enters with basic permissions. This difference demonstrates that RADIUS does not only allow or deny access, but can also authorize different levels of privilege.

## AAA/RADIUS on R1

AAA means:

```text
Authentication
Authorization
Accounting
```

On R1

- **Authentication** validates the user and password.
- **Authorization** defines what privilege level the user will have after authentication.
- **Accounting** records login and logout events on the RADIUS server.

The relevant router configuration is found in:

```text
configs/R1.cfg
```

## Main AAA configuration on R1

### AAA model activation

```cisco
aaa new-model
```

This command enables the AAA model in Cisco IOS. Without `aaa new-model`, the router would not use authentication, authorization, or accounting lists defined to query an external server like RADIUS.

### RADIUS server group

```cisco
aaa group server radius NPS-GROUP
 server name NPS-SERVER
```

This block creates the group `NPS-GROUP`, which represents the RADIUS/NPS server configured in Windows Server. The idea is that authentication and authorization lines do not point directly to an IP, but to a group of RADIUS servers.

RADIUS server configured on R1

```text
10.8.45.130
```

### RADIUS server

```cisco
radius server NPS-SERVER
 address ipv4 10.8.45.130 auth-port 1812 acct-port 1813
 key <LAB_KEY>
```

This block defines the NPS server as a RADIUS server for R1.

- `10.8.45.130` is the IP of the Windows Server.
- `auth-port 1812` is used for RADIUS authentication.
- `acct-port 1813` is used for RADIUS accounting.
- `key <LAB_KEY>` is the shared secret between R1 and NPS.

The shared secret must match on both sides. If the secret configured on R1 does not match the one on NPS, the server may reject or ignore the router's requests.

### Source interface for RADIUS

```cisco
ip radius source-interface GigabitEthernet0/1
```

This command makes R1 send RADIUS requests using `GigabitEthernet0/1` as the source IP, which in this lab is:

```text
10.8.45.129
```

This is important because in NPS the client RADIUS R1 was registered with the IP `10.8.45.129`. If the router sent requests from another IP, NPS might not recognize it as an authorized client.

### Login authentication

```cisco
aaa authentication login default group NPS-GROUP local
```

This line defines how users are authenticated when they attempt to log in to the router.

The order is:

```text
1. Query RADIUS through NPS-GROUP first.
2. If RADIUS does not respond, use the local account database.
```

That is why there is a local user `localadmin`. This user functions as an administrative backup if the RADIUS server is not available.

### EXEC authorization

```cisco
aaa authorization exec default group NPS-GROUP local if-authenticated
```

Authentication only validates if the user and password are correct. The EXEC authorization defines what permissions the user will receive upon login.

In this case, R1 queries NPS and waits to receive a Cisco attribute such as:

```text
shell:priv-lvl=15
```

or

```text
shell:priv-lvl=1
```

Thanks to this part, `admin15` logs in with privilege 15 and `operador1` logs in with privilege 1. Without this configuration, the router could authenticate the user, but not apply the privilege level sent by NPS correctly.

### Accounting of sessions

```cisco
aaa accounting exec default start-stop group NPS-GROUP
aaa accounting system default start-stop group NPS-GROUP
```

The accounting records events related to sessions. With `start-stop`, the router sends information when a session starts and when it ends.

RADIUS records access events. To confirm that the router sent them, check the counters in `show aaa servers`.

### Common session identifier AAA

```cisco
aaa session-id common
```

This command allows AAA records to use a common session identifier. It helps correlate authentication, authorization, and accounting events within the router.

## SSH configuration and VTY lines

For Kali to connect remotely to the router, R1 was configured to accept SSH on the VTY lines.

```cisco
ip ssh version 2
ip ssh time-out 60
line vty 0 4
 transport input ssh
 login authentication default
 authorization exec default
 accounting exec default
```

This configuration does the following:

- `ip ssh version 2` enables SSH version 2.
- `transport input ssh` allows only SSH on the VTY lines.
- `login authentication default` applies the AAA authentication list.
- `authorization exec default` applies the AAA authorization to assign privileges.
- `accounting exec default` logs the session via accounting.

In other words, when Kali connects to R1 via SSH, the VTY line uses AAA. R1 receives the access attempt, queries NPS for RADIUS, and then assigns the corresponding privilege level.

## Local backup user

```cisco
username localadmin privilege 15 secret <LAB_PASSWORD>
enable secret <LAB_PASSWORD>
```

The user `localadmin` was configured as a local backup. This is important because, if RADIUS fails or the Windows Server does not respond, the router can still be managed locally.

The `enable secret` protects access to the router's privileged mode.

## Local user validation

![Local login on R1](images/15-r1-login-local.png)

The screen shows access to the router with the local user `localadmin`. This test validates that there is a backup account on R1 and that the device does not rely solely on the RADIUS server for administration.

This section relates to the configuration:

```cisco
username localadmin privilege 15 secret <LAB_PASSWORD>
aaa authentication login default group NPS-GROUP local
```

The `local` at the end of the AAA line indicates that the router's local database can be used as a backup if RADIUS does not respond.

## SSH validation via RADIUS from Kali

To connect from Kali, it was necessary to use legacy SSH options because Cisco IOSv uses old algorithms that modern OpenSSH blocks by default.

### SSH test with admin15

![SSH from Kali with admin15](images/16-kali-ssh-admin15.png)

Kali connects to R1 via SSH using the user `admin15`.

The lab session used legacy compatibility options for this IOS image. To repeat the check, use an up-to-date image and the default client algorithms.

```bash
ssh admin15@10.8.45.1

```

This test is directly related to these router configurations:

```cisco
line vty 0 4
 transport input ssh
 login authentication default
 authorization exec default
 accounting exec default
```

When `admin15` attempts to log in, R1 receives the SSH connection and uses the AAA list `default`. It then queries the NPS server via RADIUS. Since `admin15` belongs to the group `RADIUS_PRIV15`, NPS returns:

```text
shell:priv-lvl=15
```

That is why the user logs in with administrative permissions.

### SSH test with operador1

![SSH from Kali with operador1](images/17-kali-ssh-operador1.png)

Kali connects to R1 via SSH using the user `operador1`.

The lab session used legacy compatibility options for this IOS image. To repeat the check, use an up-to-date image and the default client algorithms.

```bash
ssh operador1@10.8.45.1
```

`operador1` also authenticates via RADIUS, but belongs to the group `RADIUS_PRIV1`. That is why NPS returns:

```text
shell:priv-lvl=1
```

This allows the user to log in to the router, but with limited privileges. The test demonstrates that access is not the same for all users and that authorization is controlled from NPS.

## Verification of assigned privileges

### operador1 privilege

![show privilege operador1](images/18-r1-show-privilege-operador1.png)

With `show privilege`, it is confirmed that `operador1` is set to level 1.

This validates that the policy **Cisco AAA Privilege 1** worked correctly and that R1 applied the attribute sent by NPS:

```text
shell:priv-lvl=1
```

Level 1 represents basic access. The user can log in to the router, but does not have full administrative permissions.

### Admin15 privilege

![show privilege admin15](images/19-r1-show-privilege-admin15.png)

With `show privilege` it is confirmed that `admin15` is at level 15.

This validates that the policy **Cisco AAA Privilege 15** worked correctly and that R1 applied the attribute sent by NPS:

```text
shell:priv-lvl=15
```

Level 15 represents full administrative access in Cisco IOS.

## Verification of RADIUS servers on R1

![show aaa servers part 1](images/20-r1-show-aaa-servers-1.png)

The command `show aaa servers` confirms that R1 has communication with the RADIUS server `10.8.45.130`.

The output confirms the configuration part:

```cisco
radius server NPS-SERVER
 address ipv4 10.8.45.130 auth-port 1812 acct-port 1813
 key <LAB_KEY>
```

In the output the server is in operational state and that authentication requests have been processed.

![show aaa servers part 2](images/21-r1-show-aaa-servers-2.png)

The continuation of the command shows counters related to authentication and accounting. These counters demonstrate that R1 not only has the RADIUS server configured, but that it actually used it during the tests.

The most important counters are:

- Authentication requests.
- Accepted responses.
- Rejected responses.
- Successful transactions.
- Accounting requests.
- Login and logout records.

This relates to:

```cisco
aaa accounting exec default start-stop group NPS-GROUP
aaa accounting system default start-stop group NPS-GROUP
```

## Verification of AAA sessions

![show aaa sessions](images/22-r1-show-aaa-sessions.png)

The command `show aaa sessions` shows active or recent AAA sessions within the router. In this evidence users such as `localadmin`, `admin15` and `operador1` are observed.

This test confirms that the access sessions were processed by the router's AAA system. It also demonstrates that the SSH tests from Kali were recorded within the AAA state of R1.

## Debug AAA and RADIUS

```cisco
debug aaa authentication
debug aaa authorization
debug aaa accounting
debug radius
```

These commands allow observing in real time the AAA process and the RADIUS communication of the router.

![Enabling debug AAA and RADIUS on R1](images/23-debug-aaa-radius-activo.png)

The screen shows the activation of the debug commands for the AAA and RADIUS process on R1. The commands `debug aaa authentication`, `debug aaa authorization` and `debug radius` are executed.

These debugs allow validation that R1 was prepared to show events related to:

- Authentication attempts.
- Responses from the NPS server.
- Authorization assignment.
- RADIUS communication.
- AAA processing on the router.

To disable the debugs:

```cisco
undebug all
show debugging
```

## Useful Commands

### Verification on R1

```cisco
show ip interface brief
show running-config | section aaa
show running-config | section radius
show running-config | section line vty
show aaa servers
show aaa sessions
show users
show privilege
```

### Debug events

```cisco
terminal monitor
debug aaa authentication
debug aaa authorization
debug aaa accounting
debug radius
```

### Disable debug

```cisco
undebug all
show debugging
```

## Validation summary

| Requirement | Check from the original session |
| --- | --- |
| Custom IIS page | The page is available on the web server. |
| RemoteApp publication | Opening the published application displays the IIS site. |
| Classic RD Web Access | The portal lists the assigned resource. |
| RDP client | The `xfreerdp3` session opens the application. |
| RD Web Client HTML5 and RD Gateway | The web client opens the page through the remote session. |
| NPS server | R1 is listed as a RADIUS client. |
| Administrative policy | The SSH session returns level `15` with `show privilege`. |
| Operator policy | The second session returns level `1`. |
| Local fallback | The local validation section records the fallback access test. |
| RADIUS server on R1 | `show aaa servers` records server status and message exchanges. |
| Sessions | `show aaa sessions` identifies the recorded sessions. |
| Diagnostics | AAA and RADIUS events tie requests to the authorization result. |

## Result

The published application opened the IIS page. From Kali, `show privilege` returned `15` for `admin15` and `1` for `operador1`. The router recorded both sessions and exchanged RADIUS messages with NPS.

### Separate publishing from authorization

If a resource is listed but its window never opens, check the collection assignment and the host session. To verify IOS privileges, start a new session with each lab account and record the two `show privilege` results separately. Match each session to its NPS policy. Seeing the IIS page verifies only the RemoteApp path.

## Conclusion

NPS centralizes authentication for the Cisco IOSv router. R1 uses AAA for RADIUS authentication, `Cisco-AV-Pair` for privilege authorization and accounting for session records.

---

iClexi · [MIT License](LICENSE)
