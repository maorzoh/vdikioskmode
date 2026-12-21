<img width="1493" height="640" alt="image" src="https://github.com/user-attachments/assets/a846c561-6371-4b1f-aa1a-7514166a3c47" />




# VDIKioskMode \- Deployment and Operations Guide

**VDI Kiosk Mode (MaorZ)**

Quick setup and test guide


# 1. Before you start

- Kiosk PCs run **Windows 11 Enterprise or Education** (Enterprise LTSC also works). Not Pro.
- Omnissa Horizon Client for Windows (64-bit), version 2412 (8.14) or later (horizon-client.exe), is installed on each kiosk PC for all users. Older clients up to 2406 (vmware-view.exe) are also supported. See Appendix F.
- You know the Horizon server name (for example horizon.\<domain\>, no https and no path).
- You have Domain Admin rights (or equivalent) for the one-time setup.

# 2. One-time domain setup

1. **Create four AD security groups** (any OU): VDIKioskModeUsers, VDIKioskModeHelpdesk, VDIKioskModeAdmins, and the computer group VDIKioskModeComputers.
2. **Copy the package to SYSVOL.** Copy the folder deploy\\VDIKioskMode (KioskShell.exe, Bootstrap-VDIKioskMode.ps1 and Splash-Logon.cmd) to \\\\\<domain\>\\SYSVOL\\\<domain\>\\scripts\\VDIKioskMode\\.
3. **Install the ADMX files.** Copy admx\\VDIKioskMode.admx to \\\\\<domain\>\\SYSVOL\\\<domain\>\\Policies\\PolicyDefinitions\\, the en-US ADML to PolicyDefinitions\\en-US\\. The ADMX is English only.
4. **Create GPO 1: "VDI Kiosk Mode (MaorZ) - Computer".** Link it to the domain (not an OU). Security filtering: remove Authenticated Users, add VDIKioskModeComputers with Read and Apply. Settings: Computer Configuration \> Policies \> Windows Settings \> Scripts \> Startup \> PowerShell Scripts, add \\\\\<domain\>\\SYSVOL\\\<domain\>\\VDIKioskMode\\Bootstrap-VDIKioskMode.ps1 with parameter -Mode Ensure. Set "Turn on Script Execution" to Enabled (see open item 2). Under Computer Configuration \> Administrative Templates \> VDI Kiosk Mode (MaorZ), set **Connection Server host** (ServerUrl) to the Horizon server name. Leave **Action when Horizon Client closes** at Sign out the user (the default), or set it explicitly. The appendix lists every setting and its allowed values.
5. **Create GPO 2: "VDI Kiosk Mode (MaorZ) - Kiosk User Lockdown".** Link it to the domain. Computer Configuration \> Administrative Templates \> System \> Group Policy \> "Configure user Group Policy loopback processing mode": Enabled, mode **Replace**. Security filtering: remove Authenticated Users, add VDIKioskModeComputers (Read and Apply) and VDIKioskModeUsers (Read and Apply). Add VDIKioskModeAdmins and VDIKioskModeHelpdesk with **Deny** Apply group policy. Then configure the user lockdown settings in section 3.
6. **Add the logon script to GPO 2.** In the same lockdown GPO, go to User Configuration \> Policies \> Windows Settings \> Scripts (Logon/Logoff) \> Logon, click Add, and enter \\\\\<domain\>\\SYSVOL\\\<domain\>\\scripts\\VDIKioskMode\\Splash-Logon.cmd. It shows the Please wait window at logon.
7. **Optional: delegate helpdesk.** Let the helpdesk group add and remove members of VDIKioskModeUsers only. In Active Directory Users and Computers, open the properties of VDIKioskModeUsers, go to the Security tab, click Advanced, click Add, and select VDIKioskModeHelpdesk. Tick **Write member** and keep the other default entries that are already ticked. Click OK.
8. **Turn off the Horizon Client online update.** The client can download and install its own updates. The install runs after the client closes, and a sign-out during the install cancels it. Kiosk users are standard users and normally cannot complete the elevated install step. On the kiosk PCs, set these two settings in hzn_client.admx from the Horizon Extras Bundle to Disabled: Enable Horizon Client online update (value AutoUpdateAllowed), which turns off the online update feature, and Automatically check for updates (value AutoCheckForUpdate), which turns off the automatic check for new versions. Copy that file and its language file to the Central Store first, the same way as the VDI Kiosk Mode ADMX in step 3. Install new client versions through your deployment, when no kiosk user is signed in.

# 3. Kiosk user lockdown settings

Configure these in **VDI Kiosk Mode (MaorZ) - Kiosk User Lockdown** (GPO 2). They are recommended, not required: the kiosk shell works without them. They apply only on kiosk PCs and only to members of VDIKioskModeUsers. Admins and helpdesk are not affected because of Deny Apply.

1. In Group Policy Management, right-click **VDI Kiosk Mode (MaorZ) - Kiosk User Lockdown** and select Edit.
2. Expand User Configuration \> Policies \> Administrative Templates.
3. Go to the location in the table below, double-click the setting, select the state shown, and click OK.
4. Repeat for each setting. Users see the change at their next sign-in.

|  |  |  |  |
| --- | --- | --- | --- |
| **Setting** | **Location (User Configuration)** | **Set to** | **Effect** |
| Remove Task Manager | Administrative Templates \> System \> Ctrl+Alt+Del Options | Enabled | Kiosk users cannot open Task Manager from Ctrl+Alt+Del. |
| Remove Run menu from Start Menu | Administrative Templates \> Start Menu and Taskbar | Enabled | Removes Run. Sources say it also blocks Win+R. Confirm on the pilot build (open item 6). |
| Prevent access to the command prompt | Administrative Templates \> System | Enabled. If asked "Disable the command prompt script processing also?", select Yes. | Blocks cmd.exe and .bat or .cmd scripts for kiosk users. |
| Prevent access to registry editing tools | Administrative Templates \> System | Enabled | Blocks Regedit. It does not block all registry access. |
| Prohibit access to Control Panel and PC settings | Administrative Templates \> Control Panel | Enabled | Blocks Control Panel. Sources disagree on the Settings app, so check it on the pilot (open item 6). |

# 4. Enroll and test one pilot PC

1. Add the pilot PC computer account to VDIKioskModeComputers.
2. Restart the PC once. The startup script installs the files, enables the Windows features and configures Shell Launcher.
3. If Windows asks for another restart while enabling the features, restart again.
4. In an elevated PowerShell on the PC, run the status command below. Expected: Shell Launcher enabled = True, both features Enabled, and no errors.
5. Sign in as a kiosk user (member of VDIKioskModeUsers). Expected: the Please wait... text with a spinner appears as the black screen starts (the logon script starts it). Then Horizon Client starts, opens maximized and connects to the ServerUrl server. The Please wait window disappears as soon as the client window appears (or after 90 seconds). The Windows desktop is not visible. If a Horizon sign-in screen appears, check the -loginAsCurrentUser option (section 6).
6. Sign in as a helpdesk user and as an admin user. Expected: normal Windows desktop. Run dialog works.
7. Check the kiosk user with whoami /groups. Expected: no Administrators (S-1-5-32-544) group.
8. Close the Horizon Client as the kiosk user. Expected: the user is signed out (default action).
9. After a GPO change, the PC picks it up within about 30 minutes (self-heal task). To apply it at once, run gpupdate /force. The shell uses the new values the next time the Horizon Client starts, so the kiosk user does not need to sign in again.
10. Check the logs if something fails (see section 6).

\# Status of the PC (run in elevated PowerShell)

powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\\Program Files\\VDIKioskMode\\Bootstrap-VDIKioskMode.ps1" -Mode Status


# 5. Daily use

|  |  |
| --- | --- |
| **Task** | **What to do** |
| Add a kiosk user | Add to VDIKioskModeUsers. The user signs out and back in on the PC. |
| Remove a kiosk user | Remove from VDIKioskModeUsers. Takes effect at next sign-in. |
| Add a helpdesk or admin user | Remove from VDIKioskModeUsers (one group per user). Add to VDIKioskModeHelpdesk or VDIKioskModeAdmins. Sign out and back in. |
| Enroll another PC | Add its computer account to VDIKioskModeComputers and restart once. |
| Remove a PC from the mechanism | Run the uninstall command below first, then remove the computer from the group. |
| Update KioskShell.exe or the bootstrap | Replace the two files in the SYSVOL package. Each PC copies them at its next self-heal run (within 30 minutes) or at boot. A running kiosk session keeps the old file until sign-out. |
| Change a GPO setting (for example the Horizon server) | Edit the GPO. The PC applies it within about 30 minutes, or run gpupdate /force. The shell reads the new values before each start of the Horizon Client, and after it closes. |

\# Uninstall on one PC (elevated PowerShell). Logs are kept.

powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\\Program Files\\VDIKioskMode\\Bootstrap-VDIKioskMode.ps1" -Mode Uninstall


# 6. If something fails

- Logs: C:\\ProgramData\\VDIKioskMode\\Logs\\bootstrap.log (setup) and shell.log (kiosk session). When shell.log passes 1 MB, it is kept as shell.log.1 and a new shell.log starts.
- Kiosk user sees the desktop: check membership with whoami /groups, sign out and back in, then run the status command.
- "Horizon Client not found": install the client machine-wide, or set the ClientPath policy to the full path of horizon-client.exe. The message is shown once, in English. After the user clicks OK, the user is signed out. The shell retries on the next sign-in.
- Settings missing on the PC: run gpresult /r /scope computer and confirm the PC is in VDIKioskModeComputers, then restart.
- Helpdesk or admin gets the kiosk shell: keep groups exclusive, run Start-ScheduledTask -TaskName VDIKioskMode-SelfHeal as admin, then sign out and back in.
- Black screen before Please wait... appears: the shell has not started yet (sign-in and profile load). The shell cannot cover that part. To measure: compare the sign-in time (Event Viewer, Security log, event 4624) with the first Shell start line in shell.log. The line Logon splash started N ms after process start shows when the logon script started the Please wait window. The line Splash window created N ms after the shell process started shows the same for the shell.
- Kiosk user is not signed out after closing the client: open shell.log and find the last Starting client line. It must show OnClientExit=Logoff. If it shows Relaunch, the policy has not reached the PC: run gpupdate /force, check the registry key HKLM\\SOFTWARE\\Policies\\VDIKioskMode (ServerUrl and OnClientExit must be present), then sign the kiosk user in again.
- Arguments shows -logInAsCurrentUser on the PC: the bootstrap replaces that exact old default on its next run. If a GPO sets Arguments, change the GPO value to -loginAsCurrentUser.
- Client starts without a server (the Add Server screen appears): run the status command and check ServerUrl. If it is empty, the GPO setting is not applied to the PC. Check gpresult /h, and confirm that Connection Server host is Enabled in the GPO that is linked to the domain and filtered for VDIKioskModeComputers. If ServerUrl has a value, open shell.log and check the last Starting client line. It must contain -serverURL. If it does not, the shell started before the value was written: sign the kiosk user out and in again.
- bootstrap.log shows Package copy failed: the file was in use. Sign out all kiosk users, then run the Ensure command again.
- Wrong spelling of an option: find the last Starting client line in shell.log. It shows the exact client file and arguments. Confirm the spelling with the client help on that PC (vmware-view.exe /? for the legacy client, horizon-client.exe /? for the current one), then correct the GPO value. See Appendix F.

# Appendix. Policy settings and Horizon options reference

The shell reads its policy values before each start of the Horizon Client, and after it closes. Computer policy reaches the PC within about 30 minutes (self-heal task), or at once with gpupdate /force.

**A. VDI Kiosk Mode (MaorZ) settings.** Computer Configuration \> Administrative Templates \> VDI Kiosk Mode (MaorZ). Stored under HKLM\\SOFTWARE\\Policies\\VDIKioskMode. Not configured means the value is missing, and the bootstrap writes the default shown.

|  |  |  |  |
| --- | --- | --- | --- |
| **Setting** | **Allowed values** | **Default** | **Effect** |
| Connection Server host (ServerUrl) | Text, required when enabled. Letters, digits, dots, hyphens and a colon for a port. Maximum 255. Example: horizon.contoso.local or horizon.contoso.local:443. No https:// and no path. | Empty. Without a server the client shows its own server screen. | The shell adds -serverURL \<value\>. An invalid value is ignored and logged. |
| Additional Horizon Client arguments (Arguments) | Text, maximum 1024 characters, separated by spaces. Options are listed below. | -singleAutoConnect -loginAsCurrentUser true -desktopLayout fullscreen | Added after -serverURL. Do not add -serverURL here. For vmware-view.exe (client up to 2406) the same default is used. See Appendix F. |
| Horizon Client path (ClientPath) | Text. Full path to horizon-client.exe, maximum 260 characters. | Empty. The shell searches the uninstall registry, then Program Files\\Omnissa\\Omnissa Horizon Client, then Program Files\\VMware\\VMware Horizon View Client. | Use only if the client is installed in a non-standard folder. |
| Action when Horizon Client closes (OnClientExit) | Dropdown: Sign out the user (Logoff) or Relaunch Horizon Client (Relaunch). | Logoff (Sign out the user). | Logoff signs the user out. Relaunch starts the client again after about 3 seconds. |
| Retry interval when the client is missing (RetrySeconds) | Number from 5 to 3600 seconds. | 30 | How long the shell waits before it checks again. The message about the missing client is shown once per shell start. |

**B. Computer settings used by the mechanism.** Set in GPO 1 "VDI Kiosk Mode (MaorZ) - Computer".

|  |  |  |  |
| --- | --- | --- | --- |
| **Setting** | **Allowed values** | **Default** | **Effect** |
| Startup script (Computer Configuration \> Policies \> Windows Settings \> Scripts \> Startup) | PowerShell script path, with parameter -Mode Ensure. | Not set. The mechanism is not installed. | Installs and repairs the mechanism at each boot. |
| Turn on Script Execution (Computer Configuration \> Administrative Templates \> Windows Components \> Windows PowerShell) | Not configured, Allow only signed scripts, Allow local scripts and trusted remote scripts, Allow all scripts. | Not configured. | Set to Allow all scripts so the startup script can run from SYSVOL (open item 2). |
| Set Group Policy refresh interval for computers (Computer Configuration \> Administrative Templates \> System \> Group Policy) | Minutes. Optional. | 90 minutes with a random offset. | Not needed with the self-heal refresh. Lower it only for testing. |
| Configure user Group Policy loopback processing mode (Computer Configuration \> Administrative Templates \> System \> Group Policy) | Not configured, Enabled with Merge, Enabled with Replace. | Not configured. | Set to Enabled with Replace on the lockdown GPO. User settings then come only from the computers GPOs. |

**C. Lockdown settings.** The user settings in GPO 2 are listed in section 3, with their location and effect. The logon script is also set in GPO 2 (User Configuration \> Scripts \> Logon) and points to \\\\\<domain\>\\SYSVOL\\\<domain\>\\scripts\\VDIKioskMode\\Splash-Logon.cmd. It starts the Please wait window at logon, before the shell.

**D. Horizon Client options used in Arguments.** The VMware Horizon Client for Windows 5.5 installation guide states the precedence: Group Policy settings of the client override its registry settings, and registry settings override command-line options.

|  |  |
| --- | --- |
| **Option** | **Meaning** |
| -serverURL \<host\> | Connects to this server directly, so the server selection screen is skipped. The ServerUrl setting already adds it. Do not repeat it in Arguments. |
| -singleAutoConnect | After sign-in, opens the desktop or published app automatically if the user has only one entitlement. This is the only auto-connect option found in the Horizon documentation. There is no separate setting for "connect when only one server is in the list": -serverURL already connects to that server directly. |
| -loginAsCurrentUser true | Signs in as the current Windows user (single sign-on). The Horizon client help output lists this spelling. The old spelling -logInAsCurrentUser is not in that output. |
| -desktopLayout fullscreen | Full-screen window. The client help output lists: fullscreen, multimonitor, windowLarge, windowSmall, or a size such as 800x600. |
| -monitors \<n,n,...\> | Only with -desktopLayout multimonitor. Indexes in quotes, for example "1, 2". Ignored with other layouts. |

# Appendix E. Full option list of the installed client

The list below is the help output of the Omnissa Horizon Client on the pilot machine (horizon-client /?). Options marked Used are set by this mechanism. The rest are available for future use.

**Security:** do not put a password in Arguments or in any policy. Policy and registry values are readable by administrators, and -password is visible on the command line. Use single sign-on with -loginAsCurrentUser true.

|  |  |  |
| --- | --- | --- |
| **Option** | **Value** | **Meaning** |
| --version |  | Show version information. |
| -?, -h, --help |  | Show help and usage. |
| -languageId | \<LCID\> | Language, for example 0x409 for English. |
| -nonInteractive |  | Suppress error message boxes (fully scripted startup). Not used. |
| -unattended |  | Start unattended and connect to the entitled desktop without user interaction. Not used. |
| -launchMinimized |  | Start the client minimized. Not used. |
| -printEnvironmentInfo |  | Print information about the system. |
| -shutdown |  | Shut down all desktops and client UI components. |
| -installShortcutsThenQuit |  | Connect to the broker, download shortcuts, then quit. Needs credentials, for example -loginAsCurrentUser true. |
| -serverURL | \<URL\> | Connection Server URL. Used (set by the ServerUrl policy). |
| -userName | \<name\> | User name for server login. |
| -lockUserName |  | Lock the user name for server login. |
| -password | \<password\> | Password for server login. Do not use (see the security note above). |
| -domainName | \<domain\> | Domain for server login. |
| -smartCardPIN | \<PIN\> | PIN for smart card login. |
| -usernameHint | \<hint\> | User name hint for smart card login. |
| -desktopName | \<name\> | Desktop to start automatically. |
| -desktopProtocol | \<protocol\> | Display protocol to use, if available. |
| -desktopLayout | fullscreen, multimonitor, windowLarge, windowSmall, or WxH such as 800x600 | Window size. Used (fullscreen). |
| -monitors | "1, 2" | Monitor indexes. Only with -desktopLayout multimonitor. |
| -listMonitors |  | List the monitors with their index and rectangle. |
| -file | \<file\> | Read more command-line parameters from a file. |
| -connectUSBOnStartup | true or false | Connect USB devices when a desktop or application starts. |
| -connectUSBOnInsert | true or false | Connect a USB device when it is plugged in. |
| -noHorizonAddins |  | Do not load Horizon-specific virtual channels. |
| -supportText | \<file\> | Support information file for the client. |
| -standalone |  | Kept for backward compatibility. Standalone is the default now. |
| -azureActiveDirectoryLogin | true or false | Sign in with Entra authentication. |
| -loginAsCurrentUser | true or false | Sign in as the current Windows user. Used (true). |
| -appName | \<name\> | Application to start automatically. |
| -machineName | \<name\> | Machine name used to start a desktop or application. |
| -appProtocol | \<protocol\> | Remote application display protocol, if available. |
| -singleAutoConnect |  | Connect automatically if only one launch item is entitled. Used. |
| -hideClientAfterLaunchSession | true or false | Hide the client window after a remote session starts. |
| -useExisting |  | If the user is already connected to that server, add the connection to that client instance. |
| -args | \<args\> | Parameters for a remote application. |
| -appSessionReconnectionBehavior | always, never, or ask | Reconnect to disconnected application sessions. |
| -unauthenticatedAccessEnabled | true or false | Try to log in anonymously (Unauthenticated Access). |
| -unauthenticatedAccessAccount | \<account\> | Account used for Unauthenticated Access. |

# Appendix F. Client version and argument sets

The shell chooses the argument set by the name of the client file it starts. The file name changed with the Horizon Client release listed below. The choice is made at each client start, so no separate setting is needed.

|  |  |  |  |
| --- | --- | --- | --- |
| **Client** | **File name** | **Releases** | **Default Arguments used** |
| Omnissa Horizon Client | horizon-client.exe | 2412 (8.14) and later | -singleAutoConnect -loginAsCurrentUser true -desktopLayout fullscreen |
| VMware Horizon Client (legacy) | vmware-view.exe | Up to 2406 | -singleAutoConnect -loginAsCurrentUser true -desktopLayout fullscreen |

How the shell applies these rules:

- The ServerUrl value adds -serverURL for both clients.
- Both rows use the same default string. The shell passes the same arguments to horizon-client.exe and to vmware-view.exe.
- If Arguments is set to any other value in GPO, the shell passes it as written, for both clients. Write the option spelling that the installed client accepts.
