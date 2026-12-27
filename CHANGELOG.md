# Changelog

Every release of OpenThinRDP Manager, newest first. Downloads: [Releases](https://github.com/OpenThinRdp/openthinrdp-manager/releases).

## 1.3.4 (2026-12-27)

**Beta.** With this many changes we mark it as a beta, so that you know something may not work as it should.

OpenThinRDP Manager 1.3.4: **update now if you use the Health Center or the Desktops page, on a Hyper-V cluster above
all.** The readings of the earlier releases left something behind on the servers each time. Over days it added up, until
a node could stop answering its cluster. This release leaves nothing behind, and warns you when anything else does.
It also brings a new Updates page, sign-in with PIN and badge (beta) and the card of the Raspberry Pi,
and the protected sign-in (beta).
Goes with OpenThinRDP 0.5.0 (FreeRDP 3.35.0 with our changes).

### What to do

1. Update the manager, and its service if you have it.
2. If you use the JEA endpoint, register it again: Settings > Checks and notices > Set the JEA endpoint > Register on the
   checked. What it may run has changed, and until then the readings of those servers say that it does not know them.
   WinRM restarts on each server 15 seconds later: better out of hours.
3. Look at the Health Center after the first reading. A host that still holds what the earlier releases left there gets
   the warning "Holds too much": Windows gives it back only when the server restarts. Restart the nodes one at a time,
   after moving their roles.
4. A manager up to 0.2.27 does not find this release by itself: download it from the
   [Releases](https://github.com/OpenThinRdp/openthinrdp-manager/releases) and install it by hand.
5. Accept once the certificate of every iDRAC and every platform whose certificate Windows does not trust
   (self-signed): open Infrastructure, check the thumbprint on the server, then "Trust the new certificate". Until
   then the manager sends no password to it, and says so. Earlier releases never kept the thumbprint and sent the
   password to whatever certificate answered.
6. If a mail notice goes to a relay with no user name and no TLS, send a test. The manager no longer signs in there
   with its Windows account: if the relay wants it, turn TLS on or set a user name.
7. If you lowered somebody's level in the vault with 1.3.3, their old keys still work: remove their access and give it
   again. The files `vault-before-levels-*.dpapi` in `%LOCALAPPDATA%\OpenThinRDP` can be deleted by hand. Lowering a
   level now also asks for the emergency password when its holder is above the new level.
8. As long as you stay on 1.3.3, do not tick "Empty the disk before the backup" in the disaster recovery backup: it
   could format a data disk with VMs on it.

### Fixed

- **One connection for each server, kept and used again.** Every reading used to open a new one. Through the JEA
  endpoint Windows makes a temporary account for each connection, and the cluster service can keep it for good: more than a
  thousand a day on a host.
- **The storage of a cluster is read from the cluster itself**, no longer from the storage service of the node, where
  each reading left threads and handles. The number of its disks and the repairs under way are not shown any more. A pool
  or a virtual disk that is not healthy still blocks moving the roles away.
- **A question to the cluster runs in a process of its own, which ends with it**, after a minute at most. A cluster that
  does not answer no longer collects questions.
- **The cluster is asked on a different node every 15 minutes**, no longer always on the same one.
- **The memory of the manager no longer grows** by a little at every reading of the hardware (iDRAC). The service also
  starts again by itself should it ever pass 2 GB.
- **A reading that does not stop** no longer blocks the ones after it, and no other is started on top of it.
- **The transcripts of the JEA endpoint** older than 30 days are removed from the servers. Copy them elsewhere if
  you must keep them longer.
- **Registering the JEA endpoint** said "registered" also when the server had refused the new one and kept the one of
  before. Now it says why it was refused, and what it sends stays well under the limit of WinRM.
- **A device is down only when it is silent twice.** An address that had just moved to another machine (a pair of servers
  with one address) was told as down for one reading.
- **The name of a Linux VM** that gives the error of its own resolver in place of a name is no longer a warning.
- **A backup of the VMs with a host that never finished** was shown as done. Now it is an error, and says which host. A
  backup can no longer be prepared while another one is running.
- **A mail notice with a user name and no TLS** to a server that is not this PC is no longer sent, because its password
  would travel in clear. The Health Center says which channel is affected: turn TLS on in its settings.
- **Only the `v<number>` tags of GitHub are versions of the devices**: the pre-release `notice` and other tags are no
  longer taken for one.
- **The service starts again through its scheduled task**, with its settings and port, and its account's Windows
  profile goes with it. The WebView2 installer is listed in `MANIFEST.txt`, so the installation copies it into Program
  Files.
- **Moving the management folder** stops the copy after 30 minutes with a clear message, and the copy can be
  cancelled: nothing is moved then.
- **Saving a scheduled job while its file could not be read** (the folder away a moment) saved that job alone and
  removed every other one. Now the save stops and says why; the Jobs page and Home say the file cannot be read
  instead of "no jobs".
- **A dialog over another one**: Esc closed both, the one under it left waiting for an answer.
- **The language bar comes back**: a translation added by hand, or a language file changed after it was signed, is
  said in a bar while it is in use (#258), as before 1.3.
- **Tables sorted by a number** (minutes, sizes) sorted them as text in some columns, and the sorted column showed no
  arrow.
- **The Access page without a vault** failed at every refresh; it now says the people are kept in the vault.
- A page with something typed and not saved says again why it waits for new data; a card updated alone is updated at
  the next drawing too; the suggestions of a field are no longer added to the page at every drawing.
- One reading of the devices at a time (a save, the timer and a button no longer read them together); the checks
  of the infrastructure stop what is still asked past their time.
- **Old update packages go as soon as no device needs them**: also when the version kept for the site, a group or a
  device changes, not only when the next release is downloaded.
- The welcome of a new folder knows whether the common settings were saved, instead of guessing it from the file.
- A window of this PC closed while the service stopped no longer leaves an error behind; two errors at once are both
  written to the log.
- A button with nothing to do (a session to sign out that is not there) is hidden by what its reason is, no longer by
  its words: in a language where two reasons read alike, a button that could not run for a real problem was hidden too.
- **The disaster recovery backup with "Empty the disk"** refused only the boot, system and cluster disks, so a data
  disk with VMs on it could be formatted. Now a volume with files of a VM of the host is refused, and so is a disk
  that is no longer the one chosen.
- **Scheduled disaster recovery backups**: one that did not start is said; one set for later is replaced only when the
  new one is registered; a second one cannot start on a host while one runs.
- **Turning off or acting on the wrong machine or person.** A VM outside the cluster with the same name as a clustered
  one could turn off the other. A sign-out, disconnect or message could reach somebody else who had got the same
  session number. Turning off several VMs at once, when their users could not be read, closed who was connected
  without a warning.
- **Actions allowed on what had not been read.** A host could be drained or restarted without the whole cluster read,
  a drain could be told as done with the roles not read, and the SQL primary could be moved with databases not read.
  Now they stop and say what was not read. Restarting a node also counts its VMs outside the cluster.
- **Green without having read.** A server or a folder that did not answer could show as all well, or as zero devices,
  groups or events, and the health report could end with code 0 after a partial reading. Now it says what was not
  read.
- **Ignore and "false alarm" work on one item**, no longer on every item of the same check.
- **Repairs**: the settings are written only after you say yes, the repair acts on the service it names, and "do not
  register in DNS" changes that address only, no longer the whole network card.
- **Settings that could not be saved**: saving the settings of the desktops or of the infrastructure (custom checks
  for named servers and sending the site key too) ended in an error, and a browser notice channel could not be added.
- **Settings that lost something.** With the vault closed, adding a line with an account removed the accounts of the
  other lines. Two managers saving the health settings could undo each other. A new vault or certificate authority
  could be written over one that could not be read for a moment. In a manager without a vault, saving a notice channel
  with its password field left empty erased the password.
- **Notices**: a mail on port 465 could never leave the installed manager; a notice that failed to send was not tried
  again.
- **Devices**: typed text was lost when the file could not be written; a WireGuard key was lost if the vault was not
  saved; two sticks could be written at once; a stick prepared on a device could be written to another disk that now
  had that name; the page did not always redraw after a change.
- **Versions of the settings**: a lost history index deleted versions, a second PC could erase the copies of the
  first, and a version saved during a copy was dropped.
- **GitHub not answering** moved the groups on a beta back to the stable version.
- **Log**: the export was cut at 2 MB, or empty while the file was busy.
- **Binding your own RDP certificate, or reading the TLS of the desktops**, failed.
- **Uninstalling** while the Task Scheduler did not answer left the service behind.

### New

- **The Health Center warns days before.** Of every Windows server it follows the threads, the handles and the memory of
  the main processes, and the sign-ins Windows keeps. When one only grows and never comes down, it says which one, how
  fast and what to do. A system service that never leaves the processor is said too.
- **The Health Center in areas, each with its switch.** Hyper-V, domain, remote desktops, SQL Server, servers, devices,
  backup and the rest: what is off is neither asked nor shown, and an area that is on without a server says so.
- **XCP-ng (XenServer too) in the Health Center**, from the API of the pool master: hosts, VMs, storage, HA, alerts.
  It has never been tried on a real pool: please tell us how it goes.
- **The versions, with what they change.** The versions of GitHub, of the folder and those your devices run, each
  with its type, its day, how many devices have it, a Changes button and Install... The changes are shown well laid
  out, with headings, lists and links, for the devices and for this manager too.
- **Every device, by version.** Every device is listed, off and without a group too, with its group, what it has,
  what it installs and its state. A click on a version (in the list or on its pill) shows only the devices on it.
- **Install... where you choose.** The whole site, some groups or some devices, ticked in a list; before anything is
  written the manager says how many devices change, those that would go back and those that go through the bridge.
- **Extend to the whole site.** How far the newest version is, and one button to give it to everyone after a pilot.
- **Devices too old taken through 0.4.4 one by one.** A device below 0.4.3 (the spare ones on 0.2 too, off or without
  a group) installs 0.4.4 first and then its version, by itself, without moving the other devices of its group.
- **A click on a check shows what it found.** In the Infrastructure and on Home: who SQL refused (from where, how
  many times, why), the errors of the System log with their words, the services that failed, with Repair and Ignore.
  The notices say what each new problem found, not its title alone.
- **The card of a Raspberry Pi 4.** Devices > the site > Add devices writes an SD card or a USB disk for a Raspberry Pi
  too, with the settings of the site on it: choose the device, then the card. The Raspberry Pi works from that card,
  nothing is installed. OpenThinRDP Assistant does the same for one PC. An SD card in a reader of the PC is listed too.
- **Choose the version of a stick.** A **Version** menu on the stick and on the card of a Raspberry Pi lists every
  version that has the image for the device, newest first, betas marked "(beta)"; the newest that is not a beta is
  proposed, else the newest beta. Whatever you choose is checked as before. Versions before 0.4.5 do not read the
  settings written on the stick.
- **Rename a group.** Right click on a group in the tree: its folder, the rules that put new devices in it, the
  scheduled tasks, the peripherals and the people of PIN and badge follow the new name. A device that is in the group
  by its own setting is named, and the group keeps its name.
- **Access (beta, needs OpenThinRDP 0.5.0 on the devices).** People sign in at the devices with a PIN, a badge, a QR
  card or badge and PIN instead of the Windows password: the operating mode first (desktop of the station or of the
  person), the people of each mode, the devices, the access log, and what the sign-in needs. A banner says it is a
  beta: while it is on at a site, the anonymous data of its manager (and of the devices that use it) stay on *Full*
  whatever is chosen ([privacy](https://openthinrdp.com/privacy.html)).
- **Protected sign-in (beta, needs OpenThinRDP 0.5.0 on the devices).** With Remote Credential Guard the password or the
  PIN does not reach the Windows computer. Off as it comes. It works only connecting straight to a PC or server of the
  domain, with Kerberos: where the configuration of a site or group connects straight, the manager offers it with one
  button; where it is on behind a broker or an RD Gateway, it warns that the sign-in will fail. While it is on, the
  anonymous data are sent in full.
- **Signed security notices.** The manager reads the notice of the project where it already looks for releases (at
  its start and every 6 hours), checks both signatures (OpenPGP and ML-DSA), and keeps the three files in
  `updates\notice\` of the folder: the devices with a management folder read it there and never contact GitHub for it.
  While a device of the site is below the version that fixes the problem, a red card at the top of the Health Center
  says what the notice says, how many devices are concerned (the first eight by name) and has a button to the Updates
  page. A notice withdrawn is taken out of the folder. Needs OpenThinRDP 0.5.0 on the devices.
- **Recommended, in the Health Center.** A list of what the site could do better, each entry only when its rule is
  certain and with one button: verify the RDP certificates when the domain has its own authority but the devices ignore
  them; a pilot group for updates; the secrets of the devices in the TPM when it is there; the security updates when
  they are off; devices that cannot update by themselves and are behind; a channel for notices. It is worked out from
  the last reports of the devices and the settings of the site: no server is asked.
- **Pages in their places.** The site and each group of *Devices* in tabs, one place for each thing; *Users* with
  sessions, experience and PIN and badge in tabs; *Infrastructure* with status, settings, backup and ignored notices in
  tabs (the *Tools* page is gone); *Updates* before *Scheduled*; *History* is now *Log*; a device has an *Activity* tab
  and rings for processor, memory and temperature under its name, with the free disk in its summary. The settings of the
  devices are in twelve smaller groups that fold (*Essentials* open), with the value as it comes and a filter for the
  settings that differ.
- **The manager in Dutch**, like the devices.

### Changed

- New installations name the service account and its group in English (`otr-manager-xxx`, `OTR-Manager`) and offer
  `OTR-SmartcardSignIn` as the certificate template of the badges. A group `OTR-Gestore` already in the domain is still
  the one used, and a template already chosen stays.
- **Actions refuse more before doing harm**: moving a VM with a vTPM to a host without its guardian key, stopping the
  last node that answers, the last domain controller, broker or SQL replica, or the host the manager runs on,
  restarting a host with a VM paused because it lost its disk, upgrading a VM so that the other host could no longer
  start it, and shutting down a VM where Windows is being installed. The same repair runs at most 3 times in 24 hours.
- **OpenVPN profiles** are filtered more strictly: a profile with directives that are not those of a client, taken
  before, is now refused.

### Removed

- **The management folder in the domain** (*Name it in the domain*, `folders.conf` in NETLOGON). Devices from
  OpenThinRDP 0.5.0 no longer look there; the manager no longer writes the file, nor updates it when the folder is
  moved. A device that had found its folder that way keeps it as its own setting. Set the folder in the settings of the
  device, in the image, or on a stick written by the manager.

### Security

- Found by a full review and fixed: what an operator sees on the sign-in page of a browser follows the level of who
  looks, not the manager's; checkpoints need an operator and new VMs an administrator; ignoring a notice or showing it
  back is for administrators and goes in the log; a command of the Health Center without a level is of administrators
  only; JSON nested past 100 levels is refused; one web sign-in try at a time per address; the password of the PFX
  files of a backup no longer stays in the job the host keeps (it goes apart, readable by SYSTEM and administrators
  only, deleted when read); `-Install` locks the folder in `%ProgramData%`; a CSV export cannot start a formula; the
  values read from devices and from the vault are quoted where they reach a command (account names, service names).
- The launcher: split by task, its messages in the language of the release, the check of the signed files in a part of
  its own; no `Invoke-Expression` left in the build.
- **A platform or iDRAC with a certificate not accepted** got the password all the same (see *What to do*).
- **A mail notice without TLS** could send the Windows account of the manager to the relay; with no user name and no
  TLS it now sends anonymously.
- **Lowering somebody's level in the vault** left them the keys of the level before.
- **Files of the management folder changed by someone else** were signed again as if the manager had written them, and
  removing one file turned signing off. A custom script changed between your confirmation and the signature was signed
  too. An open manager now leaves such a file unsigned and says so.
- **Web sign-in**: choosing a person from the list could give access to the wrong account; access removed or a
  password changed during a sign-in still let it in; writing the name in another way got around the lock after wrong
  passwords; the password can no longer end up in the address.
- **Another user of the same PC** could load a library of their own into the manager, or keep the rights on its folder
  in `%ProgramData%` by creating it first.
- **On the servers**, the files of the backup job and the records written as SYSTEM are readable by administrators
  only, and the file of the JEA endpoint now lives under Program Files.
- **Sticks written on a device** whose SSH key had never been seen are refused.
- **Removing the service** and answering no to the removal of its access to the vault still deleted its password and
  said it was removed.
- **A false alarm report** could still carry names of SQL databases, availability groups, instances and listeners,
  IPv6 addresses and two-letter names.

### Anonymous data

- With *Full*, the manager also sends the number of devices it manages (the range as before), a random id of its
  installation (made once, kept only on that PC) and a random id of the site: the manager writes it once in the common
  settings, and the devices from OpenThinRDP 0.5.0 send it too, so the project can tell which devices belong to the
  same site. Neither says which site it is.
- The errors of the manager are now sent with which ones they are, not only how many: the type of the error with its
  Windows number, what the manager was doing and the function it came from, in names of our code only. Never the text of
  an error. The privacy page lists it.
- The country and city are now kept from the anonymous data, worked out from the connection by the analytics service.
  The IP address itself is still never stored. The privacy page says so.

## 1.3.3 (2026-12-16)

OpenThinRDP Manager 1.3.3: the manager installed in Program Files with one click, its service that installs with its
own account and its rights on your servers, taken away completely when you remove it, and the beta channel for a
group. Goes with OpenThinRDP 0.4.7.

### New

- **Install in Program Files.** `OpenThinRDP-Manager.exe -Install`, or Updates > This manager > Install in Program
  Files: the manager copies itself into C:\Program Files\OpenThinRDP Manager (only the files of its signed release,
  checked before and after the copy, with your vault), puts OpenThinRDP Manager on the desktop and in the Start menu,
  and appears in Apps of Windows with its version, where it is removed again (its vault stays).
- **Updated there by its installer.** A manager in Program Files updates itself through the same installer: the
  signed files checked again, a file in use set aside and replaced, the service started again, the manager opened
  again. An automatic update in a window without administrator rights says so once, instead of asking.
- **Beta channel for a group.** Updates > Update to... > Beta: the group gets the test releases of OpenThinRDP as they
  come out, and the stable one again when that is newer. The beta goes only into updates\versions\, never becomes the
  version of the other devices, and the manager moves the group to every new beta by itself (never across a major
  update without you).
- **The version of OpenThinRDP on the stick of the site** is on the page before you write it.

### Service

- **Its rights on your servers, given as it is installed.** Choose "Read and safe repairs" (recommended), "Everything"
  or "None, I give them": the manager registers its endpoint on every server of the Infrastructure with the account of
  the service as operator, and gives it reading in SQL Server (the availability group, the error log, msdb and the
  broker database). Nobody becomes an administrator of the servers. At the end, server by server, what it has.
- **Its own account at every installation.** The group managed service account (gMSA) gets a name of its own each
  time (otr-gestore-xxx), and its task is registered by the SID the domain controller gave: Windows remembers a name
  for days, and a service made again with the name of a deleted account logged on as that one and never started.
- **Removed completely.** Remove takes away everything the manager put there: the task, the port and its
  certificate, the firewall rule, the account among the administrators and on the network folders, the gMSA and its
  group when the manager made them and nobody else uses them, its place in the endpoint, its reading in SQL Server
  and its access to the vault; at the end, what it could not take away and why.
- **A service that does not get to run is taken away too.** When the installation fails after its script (the
  access to the vault, the start), the manager removes it completely and puts the settings of the endpoint back.
- **It opens again by itself** on the service once it is installed or started, as it says.
- **A window while it installs.** "Installing and starting the service..." stays open until it is done.
- **It runs from the folder of the manager.** The service and the helper that writes a stick as administrator start
  the manager from its own folder, never from the copy of its shortcut in C:\ProgramData\OpenThinRDP, now closed to
  the users of the PC.

### Fixed

- **"Show the commands" and then Close froze the manager.** An answer to a dialog now resumes only after its click
  has been handled.
- **The endpoint dialog said nothing while it worked.** It works in a window that says so, on all servers at once,
  and gives the real result of each after its remote management has restarted. Lists of accounts are split at commas
  only: "Domain Admins" is one name, not two.
- **A Windows account given with its SID** (the account of the service) was refused by the vault as a bad name.
- **The gMSA waited for and made readable.** A new gMSA is made on the domain controller of this PC and waited for
  until it has it, with the access Windows' own tools give.

## 1.3.2 (2026-12-15)

OpenThinRDP Manager 1.3.2: every group updated on its own from the Updates page, the Windows updates of your servers
in the Health Center, the service that installs at the first try, and a security review of the whole manager.

### New

- **Windows updates of the servers, in the Health Center.** Every host, domain controller, broker and SQL replica is
  compared with the list of security updates Microsoft publishes (the Security Update Guide, read once a day, no key
  needed): "Build 26100.33650, the newest is 26100.34034 (KB5143580): the first update it lacks came out 35 days ago."
  A warning after 14 days, an error after 40 (Settings > Infrastructure > General changes both). Hotpatch builds are
  compared with the hotpatch line. Without internet the manager compares the servers with each other and with the
  day of their last update. The day of the last update is in the facts of every server.

### Updates, group by group

- **Every group in the Updates page.** How many devices it has and which versions they run ("0.3.14 on 4, 0.4.5 on
  1"), what it installs, how many are up to date, behind or with an error. A warning at the top when some groups are
  behind the newest published.
- **Update to... on every group.** Like all devices, always the newest, or one version (also an older one). The
  manager fetches it from GitHub when the folder does not have it, signed again with the key of your site.
- **Old devices go through 0.4.4 by themselves.** Devices older than 0.4.3 cannot install 0.4.5 or later directly.
  When a group has some, the manager sets it on 0.4.4 first and, when all its devices have it, moves it on to the
  version you chose. Nothing to remember, nothing to do by hand.
- **Back to the newest** on a group kept on a version.

### Service

- **Pick its account from a list.** Your own account, another account of the domain (with its password, checked
  before anything is installed), or a group: the manager makes a group managed service account (gMSA) that only this
  PC may use, in the group you choose (OTR-Gestore by default, or Domain Admins).
- **The certificate of your CA at the first try.** The manager asks the CA in your name, and offers only the templates
  you may use.
- **Nothing left behind when it fails.** A step that fails takes back every step done before it (account, port,
  certificate, firewall rule, folder), and the reason goes into the log too.
- **Refused from a folder others can change.** The service runs the program of the manager with its rights on your
  servers: from a share where every user of the domain can write, anyone could put their own program there. The
  manager now says who can change it and asks to install it in a folder only the administrators can change (such as
  C:\Program Files\OpenThinRDP Manager).

### Security

- **A value with a typographic quote (’) could close a PowerShell string.** PowerShell takes ‘ ’ ‚ ‛ for single quotes
  too: every value the manager puts into a script now has all of them doubled, and reads back as it was.
- **Scripts that run as SYSTEM on your servers sit in a locked folder.** The backup for disaster recovery and the
  broker self-repair are written into C:\ProgramData\OpenThinRDP with only SYSTEM and the administrators allowed to
  change them (as the RDP certificate task already was); a file a user put there first is replaced.
- **From a browser, at its level only.** Changing the anonymous data now needs an administrator; stopping the stick
  being written and copying into the clipboard work only in the window of the PC of the manager.
- **Outside a domain** the vault no longer offers access with Windows accounts, which Windows can only protect in a
  domain: it opens with its code.

### Fixed

- **A slow USB stick no longer ends in "The writing did not start"** (#287, thanks @wvanommen). The manager follows the
  helper that writes the stick through a progress file the helper replaces at each step; one read at that very moment,
  after the first minute, was taken for a helper that never started, while the stick went on being written. Now the
  minute only counts until the helper says anything, and only the helper really ending without its last word stops
  the wait. The same in OpenThinRDP Assistant, which writes sticks with the same code.

## 1.3.1 (2026-12-15)

OpenThinRDP Manager 1.3.1 fixes the update from 1.2.x.

- **The update from 1.2.x starts again.** After updating from 1.2.3, 1.3.0 did not start: "The files of the manager are
  not the ones of its release: lang\en.psd1". The launcher of 1.2.x starts first after an update, and it took the old
  language files that update leaves behind for files added by someone. 1.3.1 brings them along, signed, so the update
  goes through by itself.
- **Already on 1.3.0 and it does not start?** Extract the 1.3.1 zip over the folder of the manager, or move the files
  `lang\*.psd1` of that folder into `previous\lang`, then start it again.

## 1.3.0 (2026-12-14)

OpenThinRDP Manager 1.3.0, with [OpenThinRDP 0.4.5](https://github.com/OpenThinRdp/openthinrdp/releases/tag/v0.4.5). **Major update.** The manager is now one program (its engine in C#, no PowerShell window behind it), it can run as a
Windows service, and it opens in a browser too. Update it before the devices that come with this release.

### Highlights

- **OpenThinRDP Assistant 1.1.0**, released with this manager ([its release](https://github.com/OpenThinRdp/openthinrdp-manager/releases/tag/assistant-v1.1.0)):
  for a Windows PC at home or in a small office, automatic in two clicks. *Fix everything* gets the PC ready for Remote
  Desktop, *Create the stick* writes the signed image of OpenThinRDP already set to connect to this PC. The stick is
  written by the same code as the stick of the manager. It replaces Prepare the PC.
- **A new engine, the same manager.** Every page, dialog and action was moved from PowerShell to one C# engine, checked
  against the old manager on the same data. Pages are drawn once and changed in place: faster, and no flicker.
- **Runs as a service (optional).** Settings > Manager > Service installs it: the manager starts with Windows under an
  account of its own (a gMSA in a domain, or a dedicated local account), keeps reading the servers and the devices and
  sends its notices with nobody signed in. The window of this PC, and of every user of it, shows the engine of the
  service; each one signs in.
- **The manager in a browser** (with the service): `https://<server>:8443/` from the internal network or a VPN only,
  always with an account and its password (the accounts of the manager, the Windows accounts of the access list, the
  emergency code). Programs that open on a PC (Remote Desktop, the terminal, the stick) stay in the window at the PC.
  It installs as an app on PCs and phones, with its own icons outside Windows.
- **Notices on channels**: mail (also port 465), Microsoft Teams, Slack, Google Chat, Discord, Telegram, ntfy, Gotify,
  any webhook, the Windows event log, syslog, and the browsers signed in. Each one on or off, for every change or
  errors only, with *Send a test* that shows the real answer. Their passwords and tokens are kept in the vault.
- **Who is connected now** (Settings > Security, with the service): from where, at which level, since when, with
  *Disconnect*. Taking an access away, lowering it or changing its password ends its sessions at once.
- **Welcome in three steps** (management folder, site, installation stick) and a new **Tools** page: the installation
  stick of the site, and a backup for disaster recovery of the Hyper-V hosts.
- **The installation stick on a stick plugged into a device** (devices 0.4.5): the USB sticks of the devices that are on
  are in the list of Tools next to the ones of this PC (and on the page of each device, also from the browser); the
  stick of the site is written there, read back and compared. Only the stick has to be chosen: the account the devices
  read the folder with is taken from them, and its password, read once from a device that uses it, is kept in the vault.
- **The backup for disaster recovery followed**: its progress on Tools and on Home (for everyone who opens the
  manager), its log readable while it runs, the reminder of the Health Center waiting for its end. A good backup of
  Windows Server Backup counts for the reminder too, also when another program made it.
- **A failed update said in words** next to the device, with its repair. A release published without the key of the
  site, on devices that take only that key, is refused before it is copied; *Sign again with the site key* repairs one
  already published.
- **Users without reading the brokers** (#13, asked by @arnlav-dev): a user in session on a device is "signed in", with
  the server the device says it is on in *Host* (devices 0.4.5). Desktop and VM still come from the brokers.
- **A device showing a kiosk page has no user of its own** on the Users page while nobody is signed in on it: the name
  left in its sign-in form no longer puts that user's desktop (and its problems) on the device.
- **Most bits per colour of the screens** (`DISPLAY_MAX_BPC`, devices 0.4.5) in the settings of the devices.
- **One file per language**, shared with the devices and with OpenThinRDP Assistant (the program for a Windows PC at
  home).

### Good to know

- **Going back to a 1.2.x** is done by hand: start the launcher of that release (the 1.3.0 launcher starts only the new
  engine).
- **The service account is an administrator of its PC**: it reads the servers, writes the management folder and runs the
  actions you ask. The log of the changes still names who clicked, not the service.
- The old single webhook and mail of the Health Center become two channels by themselves; nothing to set again.
- A notice reaches a browser only while the manager is open in it (no push with the browser closed).

### Not in this release

- Sign-in with a PIN kept in the TPM: next release.

## 1.2.3 (2026-12-10)

OpenThinRDP Manager 1.2.3, with [OpenThinRDP 0.4.3](https://github.com/OpenThinRdp/openthinrdp/releases/tag/v0.4.3). Update the manager first: it knows the devices before and after 0.4.3.

- **The keyboard each device really types with**: devices on 0.4.3 report the layout they use, and a device whose keys are not the ones set is a warning in the list, with both layouts in its summary. Devices on 0.4.0 to 0.4.2 are flagged: they always typed with `us` ([OpenThinRDP #270](https://github.com/OpenThinRdp/openthinrdp/issues/270)).
- **The keyboard follows the language**: *Keyboard* is empty by default, in the settings of a device and of the site, and a device then uses the usual layout of its language. The list of layouts is in both places, with its help in every language.
- **Disconnect** works with devices on 0.4.3, whose kiosk keeps no file in `/tmp` any more.
- A management folder rebuilt from a device leaves out the device's SSH keys, checks every line it takes, and shows what decides its updates and its trust.
- *Versions* keeps the signatures of your own checks and commands.
- A virtual machine is found by its own name only when that name really leads back to it.

## 1.2.2 (2026-12-06)

OpenThinRDP Manager 1.2.2: **opens again when its zip was extracted with Explorer** ([#11](https://github.com/OpenThinRdp/openthinrdp-manager/issues/11)).

A zip downloaded with a browser marks its files as coming from the internet, and Windows refused to load the manager's WebView2 files from it: the manager said "WebView2 missing" on a PC that had it. Now it loads them from a clean copy in your profile (your folder stays as it is), and if the window ever fails to start it says the real reason.

Already on 1.2.0 or 1.2.1 and it opens? It updates itself. It does not open? Download 1.2.2 below and extract it, or in the folder of the manager run `Get-ChildItem -Recurse | Unblock-File` in PowerShell.

Also: **Versions** is now one click away on each device (its own versions) and on the devices of the site or a group, not only in the settings.

Thanks to @arnlav-dev for the precise report.

## 1.2.1 (2026-12-06)

OpenThinRDP Manager 1.2.1, with [OpenThinRDP 0.4.1](https://github.com/OpenThinRdp/openthinrdp/releases/tag/v0.4.1).

- **The manager in French, Chinese and Spanish** (Français, 简体中文, Español): every page, message and health check. Pick it in *Settings > The site > Language of this manager*.
- **One file per language**: every text of OpenThinRDP in one language, the devices and the manager, in one `.txt` ([the files](https://github.com/OpenThinRdp/openthinrdp/tree/main/translations)). *Add a language* takes it as it is: the devices get their part, the manager adds its part to the language list, and a wrong line is shown with its number.
- **Send to the project** makes one `.txt` for each language you added by hand, ready to drag into a new translation.
- Home, *Last 24 hours*: the hours under the grid are shown in full again.

A native speaker reading the French, Chinese or Spanish is very welcome: open the file of your language in [translations](https://github.com/OpenThinRdp/openthinrdp/tree/main/translations) and send what reads better.

## 1.2.0 (2026-12-06)

OpenThinRDP Manager 1.2.0, the manager of the **major update** [OpenThinRDP 0.4.0](https://github.com/OpenThinRdp/openthinrdp/releases/tag/v0.4.0).

- **Post-quantum, everywhere you manage** ([how to turn it on](https://github.com/OpenThinRdp/openthinrdp/blob/main/docs/post-quantum.md)):
  - the central configuration and its manifest are signed with ML-DSA-65 (FIPS 204) next to the classic signature, with Windows itself (CNG);
  - post-quantum TLS (X25519MLKEM768) for the RDP sessions of your Windows desktops, set by their GPO after a pilot on one desktop, with each desktop's key exchange shown in the health check;
  - post-quantum SSH to the devices, turned on only once the manager's own connection is ready for it;
  - a WireGuard pre-shared key per device, with the lines for the server ready to copy;
  - this manager and its updates are signed post-quantum too, and it checks that signature before installing itself.
- **Versions of the configuration**: every change is kept. See the history, compare any two versions, restore one with a click; a missing folder is made again.
- **RDP certificates of the desktops** from the CA of the manager, bound again after every renewal, so a desktop never falls back to a self-signed one.
- **Settings checked like the device checks them**: the list and the rules come from the device's own description of its settings, so a value the device would refuse is caught before you save.
- **Languages for the devices** (*Settings > The site > Add a language for the devices*, [#258](https://github.com/OpenThinRdp/openthinrdp/issues/258)): try or use a translation without building an image, checked before use, and send it to the project as a .zip.
- **The manager in German** (Deutsch), translated by @Mario-Geissler: every page, message and health check.
- **One window**: everything now lives in the web window.
- **Health check of the desktops**: a desktop with a vTPM whose configuration version is older than the host's gets one clear warning and the cure, *Update the version*.
- Secrets of the vault stored by level; **security** hardening.

Comes with [OpenThinRDP 0.4.0](https://github.com/OpenThinRdp/openthinrdp/releases/tag/v0.4.0): release it to a group of pilot devices first, then to all.

## 1.1.16 (2026-12-04)


- **A new, empty management folder** ([#7](https://github.com/OpenThinRdp/openthinrdp-manager/issues/7)). In a brand-new folder, with no `config\` inside yet, *Settings > Save* stopped with an error about `config\changes.log`. The first change now creates the folder.
- **Deutsch and Français** in the language list of the devices (*Settings*), for the two new translations of [OpenThinRDP 0.3.16](https://github.com/OpenThinRdp/openthinrdp/releases/tag/v0.3.16).

Comes with [OpenThinRDP 0.3.16](https://github.com/OpenThinRdp/openthinrdp/releases/tag/v0.3.16).


## 1.1.15 (2026-12-03)


- **Code signing again with the manager open** ([#5](https://github.com/OpenThinRdp/openthinrdp-manager/issues/5)). Signing again from *Settings > Security > Code signing* while the manager was open ended in "Unexpected error of the manager: … OpenThinRDP-Manager.exe … in use by another process": it tried to write the launcher it was running from. Files already signed with the chosen certificate are now left as they are, and a launcher in use gets a signed copy in its place, the way an update does (the one running is removed at a later start).

Comes with [OpenThinRDP 0.3.15](https://github.com/OpenThinRdp/openthinrdp/releases/tag/v0.3.15), a **major update** (a new base of FreeRDP): devices with a management folder install it once you release it from *Updates*, best to a group of pilot devices first.

Thanks to @arnlav-dev for the report.


## 1.1.14 (2026-12-02)

OpenThinRDP Manager 1.1.14: it now runs where only signed scripts run.

- **Execution policy AllSigned, e.g. by GPO** ([#5](https://github.com/OpenThinRdp/openthinrdp-manager/issues/5)). Signing the manager (Settings > Security > Code signing) signed its launcher but not the small script the launcher starts, so with *AllSigned* PowerShell refused it and the access window waited for ever. Both start scripts are now signed too, again after every update, and the manager still checks every file against what the release signed (only the signature block is set aside; code added after it is refused).
- **A clear message instead of a window that waits.** When PowerShell stops before the manager opens, the access window now says why, with the error of PowerShell.
- **Trusted Publishers.** Settings > Security > Code signing says when your certificate is not among the Trusted Publishers of the PC: with *AllSigned*, PowerShell refuses or asks for scripts of a publisher it does not trust yet. Best deployed by GPO: *Computer Configuration > Policies > Windows Settings > Security Settings > Public Key Policies > Trusted Publishers*.
- **No folder question at every start.** The management folder of the last time opens by itself; another one from Settings > Manager > Folder > *Open another folder...*.

The manager updates itself (Updates page, or at the next start with *Update the manager by itself*). With a certificate chosen for code signing, 1.1.14 signs its start scripts at its first start.

Thanks to @arnlav-dev for the report.


## 1.1.13 (2026-12-02)

OpenThinRDP Manager 1.1.13: the terminal in the older window too.

- **Terminal... in the older window** ([#6](https://github.com/OpenThinRdp/openthinrdp-manager/issues/6)). On a PC without WebView2 the manager opens its older window, which did not have the *Terminal...* button of 1.1.12. It is now next to *Remote screen...* there as well.
- **WebView2 offered where it is missing.** The manager comes with the Microsoft installer of WebView2, the engine of its newer window, but never offered it. It now asks once on a PC without it (about 150 MB from Microsoft); with a *no* the older window stays and the question does not come back.

The manager updates itself (Updates page, or at the next start with *Update the manager by itself*).

Thanks to @arnlav-dev for the report and the screenshots.


## 1.1.12 (2026-12-02)

OpenThinRDP Manager 1.1.12: a terminal on a device, and the USB list mode of the devices 0.3.14.

- **Terminal...** on the page of a device ([#6](https://github.com/OpenThinRdp/openthinrdp-manager/issues/6)): an SSH terminal on the device as `otradmin`, in a window of its own, with the key of the vault and the device's host key. For administrators only, since `otradmin` may use sudo; it needs SSH on and the key of the manager on the device, as the remote screen.
- **USB mode "list"** ([OpenThinRDP 0.3.14](https://github.com/OpenThinRdp/openthinrdp/releases/tag/v0.3.14)): only the listed USB devices reach Windows. On the *Peripherals* tab of a device, a device not in the list shows *stays on the device*; *whole* adds it to the list, *default* takes it off.

The manager updates itself to this release.


## 1.1.11 (2026-11-28)

OpenThinRDP Manager 1.1.11: the custom checks can be edited again, and a click on the menu is no longer lost.

- **Settings > Custom checks had no buttons**: *New check*, *Edit*, *Sign*, *Open folder* and *Delete* were missing from the page, and a click or a double click on a check did nothing. The same for the SSH keys of the devices in *Security*. Both have their buttons back, and a check opens with a double click.
- **A click on the menu could look lost.** Home is drawn again by itself every few seconds; a click on another page in that moment got Home first, the menu went back to Home and the click had to be done again. The page asked now always wins.

The manager updates itself to this release.

## 1.1.10 (2026-11-28)

OpenThinRDP Manager 1.1.10: a Hyper-V host with a VM switched off opens again in the Health Center.

- **The page of a host failed** with *Cannot convert ... to type "System.Double"* when one of its VMs was switched off. A VM that is off has no processor reading; that missing value came back from the server as an empty object instead of nothing, and the page tried to read it as a number. Every reading of the servers is now cleaned of such empty values, including the last reading the manager shows at start.

The manager updates itself to this release.

## Prepare the PC 1.0.0 (2026-11-24)

**Prepare the PC**: a small free program for the Windows PC you want to reach from an OpenThinRDP device. Open it, press **Fix everything**, and it shows in large type what to type on the device.

- It checks the edition of Windows (Home cannot receive Remote Desktop), Remote Desktop and its service, the Windows firewall, your account (a Microsoft account signs in with its email and password, not the PIN), the Windows 11 option that allows only Windows Hello, the right to connect remotely, sleep on mains power and the address of the PC.
- **Fix everything** turns on what is off, with the administrator confirmation of Windows only then.
- One file, nothing to install, Windows 10 and 11, English, Italian, Dutch and Chinese.
- The first time Windows may say *Windows protected your PC*: **More info**, then **Run anyway**.

The devices with OpenThinRDP 0.3.7 point to it when they cannot connect. Guide: https://openthinrdp.github.io/pc


## 1.1.9 (2026-11-24)

﻿OpenThinRDP Manager 1.1.9: the Health Center sees a DNS server that no longer resolves internet names.

- **Internet names**: each DNS server is asked for a made-up internet name, so no cache can answer for it. A server that still answers for the domain but no longer reaches the internet is shown in orange on its domain controller: every internet name of the devices would wait for its timeout first (5 s each on Linux).
- **Copy the forwarders**: when another domain controller resolves internet names, the repair copies its DNS forwarders (and root hints) to the one that lost them and clears its DNS cache, after a confirmation.
- **Forwarders in the details** of each domain controller, and a note on the domain when they differ between controllers.

The manager updates itself to this release.


## 1.1.8 (2026-11-16)

OpenThinRDP Manager 1.1.8: the new logo, and the settings of OpenThinRDP 0.3.6.

- **The new logo**: the icon of the program and of its window, at the foot of the menu, and big in *Settings › Manager › About*, with the version and the links of the project.
- **Three more Wi-Fi networks** for a site, a group or one device (*Wi-Fi network 2-4* with their passwords): each key computed for its own network and never read back, as the Wi-Fi password. The page of a device shows the Wi-Fi networks it knows.
- **Closing the session from the device**: the session bar and a key combination (*Key to close the session*, e.g. Ctrl+Alt+Q), both off by default.
- **Chinese** in the languages of the devices, and the `cn` keyboard.

The manager updates itself to this release.


## 1.1.7 (2026-11-09)

OpenThinRDP Manager 1.1.7: anonymous data at three levels, for itself and for the devices of OpenThinRDP 0.3.3.

- **Full, Errors only or Off.** *Settings > Manager > Anonymous data for the project* chooses how much the manager sends: *Full* once a day (its version, Windows, how many devices in ranges, the size of what it reads and the pages and actions used, as counts), *Errors only* only on a day with errors (how many, never what they say), *Off* nothing. A manager that sent the anonymous counts before sends *Full*.
- **For the devices.** The *Anonymous data for the project* setting of a site, a group or one device has the same three levels as OpenThinRDP 0.3.3 (`ANON_STATS` = `full`, `errors`, `off`).
- **Where it goes.** To PostHog in the EU, with a random id for each send, no person profile and no IP address kept. [privacy.md](https://github.com/OpenThinRdp/openthinrdp/blob/main/docs/privacy.md) lists every item.

The manager updates itself to this release.


## 1.1.6 (2026-11-08)

OpenThinRDP Manager 1.1.6: the settings of the site and of a group are back, and the new settings of OpenThinRDP 0.3.2.

- **Settings of the site and of a group.** On the Devices page, *Settings* of the site or of a group opens the settings that all its devices get (with *Managed here*), with *Devices* to go back. Since the web window it only showed the list of devices again. *All the settings of the devices* in Settings opens them too.
- **A computer on another port.** The remote computer or broker takes `name:port`, the fallback brokers and the other computers a list of them, as devices with 0.3.2 do.
- **Screen of the devices.** Two new settings for OpenThinRDP 0.3.2: *Screen resolution* (native or width x height) and *Screen scale* (auto, 100-200%).

The manager updates itself to this release.


## 1.1.5 (2026-11-05)

OpenThinRDP Manager 1.1.5: the memory of each VM as the hypervisor really maps it, and several VMs at once.

- **Memory of the VMs: large and small pages.** The bar of each VM now shows how its memory is mapped by the hypervisor: green the large pages (2 MB, 1 GB), red the small 4 KB pages, which make every memory access of the VM slower. A new column gives the share of small pages (marked from 20%, red from 50%) and the window opens on the worst VM first. Why it matters: on a real site, desktops with dynamic memory had 41-93% of their memory in small pages after a week of uptime, VMs with fixed memory 0-2%. A VM shut down and started again starts clean.
- **Actions on VMs side by side.** Starting, shutting down or restarting a VM, or signing a user out, now holds only that VM: the other VMs and sessions can be acted on while it runs. Actions on a whole broker, host or node still run alone, and wait until no VM action is running. A VM action that succeeds says so in a short note instead of a window to close.
- **Several VMs at once.** Desktops > "Shut down VMs..." and "Start VMs...": tick the VMs (each listed with who is signed in), confirm once, and they all run together, each result as it comes.
- JEA: if you use the JEA endpoint of the manager, make it again from this version (the reading of a host changed).

The manager updates itself to this release. The pages of each VM appear with the first reading made by 1.1.5.


## 1.1.4 (2026-11-05)

OpenThinRDP Manager 1.1.4: the processors of a Hyper-V host as they really are, and the use of each VM one click away.

- **Processors of a host**: until 1.1.3 the manager showed what Windows of the host itself uses (the root partition), which stays near 0% however busy the VMs are. It now reads the hypervisor: the whole machine, split into its VMs and Windows of the host. Readings below 10% show one decimal (1.5%, not 0 or 2).
- **The use of each VM**: in Infrastructure, click Memory or Processors of a host (or "Use of the VMs" on the card).
  - Processors: every VM with a bar from 0 to 100% of its own virtual processors, and its share of the whole machine; a VM at 80% or more is marked.
  - Memory: every VM with its assigned memory as a bar: green the fixed part (its startup memory), orange what dynamic memory added, the whole bar its maximum. The memory Windows in the VM asks for is shown beside it; a VM asking for more than it has is marked.
- The busiest VM is named under the processors of the host.
- JEA: if you use the JEA endpoint of the manager, make it again from this version (the reading of a host changed).

The manager updates itself to this release. The figures per VM appear with the first reading made by 1.1.4.


## 1.1.3 (2026-11-03)

OpenThinRDP Manager 1.1.3: the page of the devices works again.

- **Devices**: in 1.1.2 the detail of a device was not drawn (the page kept showing the one before). Fixed.
- Behind the scenes, so that it does not happen again: every change of the manager is now checked as code (ESLint on the page, PSScriptAnalyzer on PowerShell) and every page, tab and window is drawn and clicked in the real window, as a user does, before a release. These checks fail on 1.1.2 with exactly this error.

The manager updates itself to this release.


## 1.1.2 (2026-11-03)

OpenThinRDP Manager 1.1.2: exact numbers for a cluster that loses a node, ignored notices that really step aside, and every page checked on real data.

**Room if a node fails**
- Counted VM by VM, as the cluster does it: each VM restarts whole on one other node (by its startup memory), with 3 or 4 nodes they spread over the others, 2 GB a node are kept for Hyper-V, a node paused or down takes none. The same count on Home, in the *Room for a failure* check (now node by node in its facts) and before draining a node. Before, the free memory of all the nodes was added up, the free memory of the node that fails included.
- Home: *Spare memory if a node fails, 30 days*, below zero when the VMs of a node would not all restart, saved at each reading; the forecast only after the last jump in the data.
- Trends of memory and disks: a jump while the manager was closed (overnight) is no longer read as a trend.

**Ignoring a notice**
- An ignored notice leaves the counts, the score and the colours, with a state of its own (*ignored*), not *maintenance*.
- *Until it changes*: it comes back when what it says changes, not when a counter goes up; the hardware log comes back with a new event.
- The list of ignored notices says which ones still hide something, since when, and has a *Restore* button on each row.
- Fixed: with two notices ignored the list was saved wrongly and the next *Ignore* failed.

**Every page and window**
- Every action of a right click also behind a **⋯** button on each row.
- The tree of the Health Center shows the item that is open; device names whole and in natural order (2 before 10); versions newest first.
- Experience: the three tables fit their space. Groups: the devices in no group are listed.
- Version of a device: with no saved version the choice says so and how to get one (*Apply* did nothing).
- Update hours: empty when not set (an example looked like the setting).
- Settings, custom checks and notes with accents read correctly; numbers in the singular; temperatures with °C.

**Feedback**
- Once a week, until it is sent, the manager asks how it is going: a vote and what it is used for go as anonymous counts; the words open a GitHub discussion already written, which you post or not. Also from *Settings > Manager*. See [privacy](https://openthinrdp.github.io/privacy.html).

The manager updates itself to this release.


## 1.1.1 (2026-11-03)

OpenThinRDP Manager 1.1.1: fixes.

- **The window also when the manager starts from a network share.** Started from `\\server\share`, .NET refused to load the WebView2 engine from the network, and the manager opened its classic window without saying so (no *Ignore* on Home, for one). The engine is now copied once per version to your profile and loaded from there.
- **Time servers**: a server with several time servers set (for example `ntp1` and `ntp2`) is no longer reported as *Changed from what was approved* each time Windows moves from one to the other. The Health Center compares the list of the servers set, not the one in use at that moment; an approval made before this release is updated by itself.
- **Ignore until it changes**: a new choice when ignoring a notice. It comes back as soon as the notice says something new, such as a new critical event in the hardware log, so a fault you have already fixed does not stay on Home for 30 days.
- The help of the *Browser* setting matches OpenThinRDP 0.3.1 (no browser in the image; only the one chosen, and only with a web page).

The manager updates itself to this release.


## 1.1.0 (2026-11-01)

OpenThinRDP Manager 1.1.0: the settings of OpenThinRDP 0.3.0, and two tools for a Hyper-V host.

**OpenThinRDP 0.3.0**
- **Environment of a device**: *Active Directory domain* or *Workgroup* (`SETUP`). The settings that belong to the other environment are hidden, on the site, on each group and on each device.
- The new settings: other computers a device offers at sign-in, remembered password, Wake-on-LAN (the MAC address of each device's computer, and how long to wait), the live stick that keeps its settings, the browser of your choice (Chromium, Firefox ESR, Brave, Google Chrome, Microsoft Edge), Tailscale as a VPN.

**Tools on a Hyper-V host**
- **Checkpoint** of a virtual machine, from the host's row.
- **New virtual machine from an ISO**: Generation 2, fixed memory, virtual TPM, Secure Boot, first start from the DVD; started at once if you ask. The quick way to try OpenThinRDP, or to make a test machine.

The manager updates itself to this release.


## 1.0.1 (2026-10-29)

OpenThinRDP Manager 1.0.1: faster, no grey buttons without a reason, and what 1.0.0 got wrong on a real site.

**Faster**
- The window no longer stops while the servers are read: the model of the Health Center is built in the background (it took up to 2 s of the window after every reading and every part of one).
- During a reading only its progress bar moves; the pages are drawn again only when new data come. Home goes from about a second to under 0.2 s.
- The history of the Health Center is indexed and read once per day: Home no longer gets slower with every week of history.

**Buttons and actions**
- No grey button with nothing to do: a button that cannot do anything now (resume a node in service, start a VM already on, nothing to release) is not shown.
- Restart / shut down a cluster node in service: it drains the node first (with the checks of a drain), restarts it, waits for it and resumes it with its VMs.
- Restart the SQL primary: a planned failover first, then the restart. Restart the only broker: allowed, with a plain warning.
- Maintenance, VM backup, backup logs, FSMO guide and Approve were greyed by mistake; the button that trusts the new certificate of an iDRAC was missing.
- New **Tools** on every server, host and VM: PowerShell on it, Remote Desktop, the console of the VM, its C$, its events, Computer Management.

**Diagnosis**
- The hardware check says what the log of the iDRAC says (for example *Comm Error: Riser 1*); the hardware log is a tab of its own; the card of the checks can be enlarged.
- A network card a host no longer sees at power on (a riser, a card) is an error, and the link down on the other node is said to be the direct link to it, not a cable.
- Refused SQL sign-ins: who, from which computer, why and when, over 24 hours.
- Experience: *Where the time goes*, per broker, Hyper-V host and desktop, with the longest phase; the slowest sign-ins show their broker, desktop and host.
- The memory trend starts again after a restart or a drain (no more "full in 28 days" after a reboot).

**Fixes**
- Updating no longer ends with "the manager closed before opening" when the launcher has a `.args` with `-Folder` or `-Language`.
- VM backup window, group rules, JEA list, the desktop of a user, a scheduled job (fields shown only when they apply), lists of servers on a narrow window, a Refresh button on Home.

Updates from 1.0.0 by itself (Updates > This manager). From 1.0.0 the update shows the old closing error one last time if the launcher has a `.args`: the new launcher fixes it.


## 1.0.0 (2026-10-28)

The first release of the manager with **releases of its own**, numbered apart from the devices. It updates itself from here from now on; managers up to 0.2.27 get here through OpenThinRDP 0.2.28 (two updates in a row, by themselves).

- **Faster readings, shown as they come**: servers, iDRACs and the rest are read at the same time, the iDRACs with one Redfish session each (a whole site went from 3 minutes to under one), the hosts in bulk. The last reading is shown at once when the manager opens; the new one goes into Home and the Health Center part by part, and its progress is at the top of Home.
- **The Health Center no longer stays empty** when a number goes down very slowly (the days until it ran out were too many for the reading). A trend says how many days it was measured over, and for the memory of a Hyper-V host it names the usual cause: the ReFS cache of the shared volume.
- **A changed iDRAC certificate** (a reset iDRAC makes a new one) is said as such, with both thumbprints, and **Trust the new certificate** takes it after a confirmation.
- **No long .NET error** when the window closes after *Update the manager*. An error nobody caught is written to `%LOCALAPPDATA%\OpenThinRDP\manager-errors.log` and said in a few words.
- **Anonymous counts**: once a day instead of once a week, one count per send ([privacy](https://github.com/OpenThinRdp/openthinrdp/blob/main/docs/privacy.md)).

Signed with the project key (`LATEST.txt.sig`, and `MANIFEST.txt.sig` inside the zip); the launchers carry the Authenticode signature `CN=OpenThinRDP Project`.


## 0.2.27 (2026-10-28)


- **The anonymous counts get out** ([#167](https://github.com/OpenThinRdp/openthinrdp/issues/167)): a device started
  them in the background of its report, which runs as a oneshot service, and systemd stopped them when the report
  ended, before anything was sent, on every device. They now run in a unit of their own (`systemd-run`): seen on an
  OptiPlex 3000 Thin Client, they reach the counter within a minute. What is sent does not change
  ([privacy](docs/privacy.md)), and `ANON_STATS=off` still turns them off.
- **Manager: no more `-EncodedCommand`**: the launcher started Windows PowerShell with the manager as a Base64 command
  line, which EDRs such as SentinelOne report as suspicious. It now starts `OpenThinRDP-Manager.start.ps1`, a fixed
  script of a few lines signed with the release, and hands it the manager on its standard input: nothing of the
  manager goes on a command line or to the disk. After the update the manager starts once more through the launcher
  of before; from the next start on, through the new one.
- **Manager: the site key reaches every device by itself**: a device that was off when the site key was sent, or was
  installed again, took no update from the folder any more (`UPDATE_KEY=site`: "invalid signature"). The manager, open
  with the vault, now sends the key to such a device as soon as it is on (SSH), and notes it in `changes.log`.
- **Manager: it opens again after updating itself**: after an update of 0.2.24-0.2.26 it could close instead of
  starting again (the new start found the one still closing and gave way to it). It now waits for it.



## 0.2.26 (2026-10-26)


- **Webcams that keep up** ([#165](https://github.com/OpenThinRdp/openthinrdp/issues/165)): a webcam that compresses
  to H.264 by itself sent that H.264 to Windows as it was, and those frames cannot be dropped: a late one held the
  next and the picture fell behind. The webcam is now read in MJPEG and encoded by the device, which drops a late
  frame and keeps up, on the **video engine of the processor** (Intel Quick Sync, VA-API) so the processor stays
  free: 30 fps at 1080p on an OptiPlex 3000 Thin Client, the processor 89% idle. And Windows is offered at most
  **1080p** (720p on a device without such a video engine), where it picked the largest a 2K webcam had. Three
  settings change it: `CAMERA_H264`, `CAMERA_HWACCEL`, `CAMERA_MAX`, in the manager too.
- FreeRDP [fb0198dbe](https://github.com/OpenThinRdp/openthinrdp/releases/tag/freerdp-fb0198dbe): the options of the
  camera channel (`h264`, `hwaccel`, `maxres`), built with VA-API.
- Tip: in a dark room many webcams lengthen their exposure and give half the frames (10 fps instead of 20-30). More
  light, or a webcam with a fixed frame rate, helps more than any setting.



## 0.2.25 (2026-10-26)


- **The manager is signed with Authenticode**: `OpenThinRDP-Manager.exe` carries the signature of the project
  (`CN=OpenThinRDP Project`, with a timestamp). An EDR or antivirus that held the manager back (SentinelOne,
  [#133](https://github.com/OpenThinRdp/openthinrdp/issues/133)) is told once to allow it by signer, and every next
  release passes: [how](https://github.com/OpenThinRdp/openthinrdp-manager/blob/main/docs/code-signing.md). Your own
  code signing certificate still works too (*Settings > Security > Code signing*).
- **The right time after the change of the clock**: Windows takes the time zone of the device only when a session
  opens, so a session open across the change to or from daylight saving time showed the time one hour off until it
  was opened again. The device now opens it again by itself when the clock changes: a few seconds, the programs stay
  open.
- **A new release is said where you look**: Home lists *New version for the devices* (or of the manager) with
  what the folder publishes now, and the menu counts it on *Updates*. In 0.2.24 the window checked GitHub but showed
  it nowhere.
- **Readings that end**: the iDRACs are read in parallel, firmware, memory modules and processors only every 6
  hours, and the next reading starts 3 minutes after the end of the last one (a reading longer than 3 minutes ran
  back to back). Each step and each part of a controller keeps how long it took.
- **Rings in proportion**: memory, disks and the other rings of the manager were drawn full or empty, never in between.
- **A narrow window** puts the cards of a row two by two, then one under the other, instead of a scroll to the side.
- **Charts** keep their words straight (they were stretched with the drawing), the days of the scheduled jobs come in
  the language of the manager, and the hints that still named the settings of 0.2.23 lead to the line of the server.



## 0.2.24 (2026-10-26)


- **A new window for the manager**: every page and every dialog drawn on the WebView2 of Windows (the installer of
  Microsoft comes with the manager when a PC lacks it). Columns you can widen and sort, filters, a right click menu
  on each line, a page that stays as you left it when you come back, one copy open at a time, and a start in a
  fraction of a second.
- **Settings in one place**: *Site* first (time zone, language and keyboard of all the devices, language of the
  manager), then *Infrastructure and servers*, where each iDRAC, Proxmox, vCenter or Veeam server has its own account
  and a **Test** button that says in plain words what is wrong. No setting is written in two places any more.
- **The hardware of the servers as the iDRAC shows it**: what the iDRAC says of each part (processors, memory, disks
  and RAID, power supplies, fans, temperatures, voltages, batteries, chassis intrusion, licences, log), then every
  disk with its remaining life and predicted failure, RAID volumes and the controller battery, memory module by
  module, processors, network ports, temperatures with their thresholds, the hardware log of 30 days and every
  firmware version. One line per server in Home.
- **Ignore a notice for a while**, or until you restore it, with a note of why; it comes back by itself if it gets
  worse.
- **Who opens the manager**: personal access with the Windows account (a user or an AD group, at their level),
  the access code kept for emergencies.
- **A USB device as a drive, also when the others go whole**: `USB_LOCAL` (VID:PID) keeps it on the device in every
  mode, its storage a drive in Windows; the manager sets it, or `USB_REDIRECT`, from the peripherals of a device, for
  that device, its group or all, and plugs a device in again from there.
- **The time zone from a list** in the settings of the device: every zone of tzdata, with a search while typing
  ("rome" finds Europe/Rome) instead of the exact name to type ([#154](https://github.com/OpenThinRdp/openthinrdp/issues/154)).
- **Anonymous counts from the devices really leave now**: they were sent with curl, which is not in the image, so
  no device ever sent one; now python3, already in the image, sends them. A new device sends its first counts with
  its own settings, before it takes the central ones; `ANON_STATS=off` in the central settings holds from then on,
  also after an update ([privacy](docs/privacy.md)).



## 0.2.23 (2026-10-25)

The OpenThinRDP Manager 0.2.23: download **openthinrdp-manager-0.2.23.zip**, extract it, start **OpenThinRDP-Manager.exe**. The first time, choose *The servers alone* if you have no OpenThinRDP devices.

Its files are signed (MANIFEST.txt, the project key): the launcher refuses a changed copy. Windows SmartScreen may ask the first time (the launcher is not signed with a certificate).


- **The manager is a project of its own**: [openthinrdp-manager](https://github.com/OpenThinRdp/openthinrdp-manager),
  free for any use, also commercial, and closed from this release. What it runs on your servers stays readable
  (`commands\`, `rds\`), and it shows what it will do before you confirm. The manager of the releases up to 0.2.22
  stays under the GNU GPL. The thin client does not change: GPLv3, open.
- **It works without devices too**: the first start offers the servers alone, a Health Center for Hyper-V, clusters,
  Remote Desktop, SQL and backups.
- **A new Home**: the infrastructure, the devices, one list of what to look at, the sign-ins of today in their phases,
  the jobs of today, 30 days of memory with a forecast. It shows the last reading of your PC at once, with its time,
  while the new one comes (the infrastructure takes about half a minute).
- **Experience**: how long each sign-in takes (broker, VM, Windows), the latency of the sessions, dropped and frozen
  ones, per user and device, kept 40 days. Tell your users: see [privacy](docs/privacy.md).
- **Scheduled jobs**: restart, switch off, a message or an update, once, daily or weekly, on devices or groups; each
  device reports how it went.
- **Certificates and the enterprise CA**: every certificate of every server on its page (what uses it, when it
  expires, whether it renews by itself), the CA and its revocation list, and which RDP servers present a certificate a
  device could verify. *Security > Enterprise CA* requests the signing certificate of the manager from your CA and
  follows its renewals, sends the CA to the devices, which trust it from their next report, and gives the desktops
  their RDP certificate from your CA (a template and the GPO, renewed by themselves): the way to `RDP_CERT=verify`,
  the pilot groups first.
- **Not only Hyper-V**: Proxmox VE, VMware vSphere, Veeam Backup & Replication and Citrix Virtual Apps and Desktops in
  the Health Center, each from its own API, read only; the hardware of HPE iLO, Lenovo XClarity and Supermicro too.
- **Peripherals and inventory**: model, serial number, BIOS and the USB devices of each device; a required peripheral
  that is gone is shown to look at. Rules per group, an inventory to export, a status page in HTML.
- **Health Center**: maintenance per item, notices when a problem comes or goes, history and forecast, the services
  as their users reach them, leftovers, a baseline to come back to, iDRAC (power, supplies, temperatures), custom
  checks and commands, backup of the VMs to a share (a Linux VM is copied with its memory), the witness and the FSMO
  roles, administration without administrator rights (JEA), and `-HealthReport -Json` for Task Scheduler.
- **The manager starts at once**: its launcher draws the access window in a fraction of a second while the manager
  loads behind it; the menu and the titles come first, each page whole after. `OpenThinRDP-Manager.cmd` and `.vbs` go:
  start `OpenThinRDP-Manager.exe` (`-Install` for a shortcut on each PC).
- **The manager refuses changed files**: the files of a release are signed (`MANIFEST.txt`, the project key); a file
  changed, missing or added stops the start with their list.
- **Remote screen with consent**: `REMOTE_CONSENT=ask` asks the user of the device before the screen is shared.
- Note: Microsoft Defender with old signatures may hold the manager back; update its signatures.



