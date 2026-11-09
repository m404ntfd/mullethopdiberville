MULLET HOP WAIVER KIOSK FOR WINDOWS
==================================

This package creates a full-screen Windows kiosk for:

https://mullet.lilypadpos.app/public/onlinewaiver/waiver.php?l=English

GitHub repository and update feed:

https://github.com/m404ntfd/mullethopdiberville

Latest Windows installer:

https://github.com/m404ntfd/mullethopdiberville/releases/latest


SOURCE FOLDER LAYOUT
--------------------

* src\ contains the full-screen Mullet Hop Waiver Kiosk application.
* controller\src\ contains the office Mullet Hop Systems Controller application.
* controller\install\ contains the controller installer and uninstaller.
* controller\README.md contains controller setup and network instructions.
* pos-controller\src\ contains the full-screen front-desk Mullet Hop POS.
* pos-controller\install\ contains its installer and uninstaller.
* pos-controller\README.md contains Mullet Hop POS, Firefox, status, and linking instructions.
* assets\ and scripts\ contain kiosk branding and screensaver build files.
* installer\src\ contains the single all-programs installer application.
* MulletHopKioskSuite.sln opens all four Windows applications together in Visual
  Studio.

The three operating applications retain separate settings and update channels.
They are built and released together, and the all-programs installer lets staff
choose any combination from one Windows application.


QUICK INSTALL
-------------

1. Open https://github.com/m404ntfd/mullethopdiberville/releases/latest.
2. Download MulletHop-All-Programs-Installer.exe to choose the Waiver Kiosk,
   Systems Controller, Mullet Hop POS, or any combination. The individual setup
   packages remain available when only one standalone installer is needed.
3. For a kiosk-only standalone installation, download
   MulletHop.WaiverKiosk-Setup.exe.
4. Exit an older copy of the kiosk with Ctrl + Alt + M.
5. Run the downloaded installer. This first Velopack installation is required
   once; later versions install automatically.
6. The kiosk opens after installation. Existing staff passwords, settings, and
   advertisement files are retained. A fresh computer asks you to create a
   4-8 digit numerical staff password.

The installer creates a desktop shortcut named "Mullet Hop Waiver Kiosk."
If the previous kiosk was configured to start with Windows, the new installation
keeps that preference and retargets the startup shortcut automatically.


AUTOMATIC UPDATES
-----------------

The Velopack-installed kiosk checks its public GitHub Releases feed whenever the
program starts. When a newer release is available, the kiosk downloads it,
installs it, and restarts automatically before opening for guests.

Staff can also press Ctrl + Alt + M, open Staff Settings, and select
"Check for Updates." Update failures are written to the normal kiosk log
and do not prevent the waiver from opening.

The first upgrade from the older script-built kiosk to version 2.0.0 cannot be
automatic. Run the Velopack Setup file once to establish the updater. All later
updates can be delivered remotely.

The GitHub repository containing the Releases feed must be public. Do not place a
GitHub password, personal access token, or other secret in the kiosk application.


REMOTE KIOSK CONTROLLER
-----------------------

Version 2.1.0 and newer can be paired with the optional Mullet Hop Kiosk
Controller installed on another Windows PC on the same private network. The
controller can show each kiosk's online status, version, open/closed screen, last
check-in, and IP address. Staff can open or close one kiosk, open or close all
kiosks, check one kiosk for an update without installing it, or tell one kiosk to
install an available update. The controller can also publish Business Hours and
Kiosk Appearance settings, including Auto/Light/Dark mode and a selected-day
Dark-mode schedule, to one kiosk or all kiosks. The lower-right Controller
Program section can check for controller updates, download the latest Kiosk or
POS software, choose the single master controller, restart the controller, or
close it. Red and green lenses show the saved master role and the name of the
current master PC. Local controllers discover each other when they launch;
non-master installations automatically mirror the master's saved kiosk
connections and relay commands to it. The master also keeps a dedicated
master-connections.json recovery catalog in its local controller data folder.
Use Pull Connections in the Controller Program section to reload that file on
the master or fetch the active master's stored list on another local controller.
If no master is detected, that button changes to Connect to Master and accepts
the master PC's local IPv4 address or full pairing key. A verified master is
saved by stable controller ID and computer name as well as its last address, so
the controller can find it again after DHCP changes the IP. Assistance,
open/close/reset, and kiosk-update commands retry through this saved connection.
The controller also checks for its own updates automatically whenever it opens.

Waiver Kiosk version 2.11.24, Systems Controller version 1.15.13, and Mullet Hop POS
version 1.7.28 are the matching package versions. Kiosk 2.11.24 adds the built-in
MH Fall video and schedules it from November 9, 2026 at 12:00 AM through November 26,
2026 at 11:59 PM before returning to MH Daily. Kiosk 2.11.23 checks for updates
every hour and automatically installs a pending update only after the screensaver has
remained active without guest input for an additional 60 seconds. Kiosk 2.11.22 adds
the built-in MH Halloween video and schedules it from October 23, 2026 at 10:00 AM through
October 31, 2026 at 11:59 PM. Kiosk 2.11.21 added a managed screensaver-video
catalog with an MH Daily default and scheduled MP4 overrides.
The prior versions add the POS Clear Call
command, the kiosk's 15-second help-is-on-the-way notice and automatic call clearing,
and the temporary orange clearing indicator. POS 1.7.18 forces a portrait Windows
device surface for wristbands, rotates LilyPad's wide artwork before rasterization, and
refuses to submit any device raster whose long axis runs across the printhead instead of
along the media feed. POS 1.7.17 was the previous package release. POS 1.7.17 preserves the Windows
printer's configured portrait wristband orientation and rotates LilyPad's wide PDF
artwork before rasterization, so the 10-inch dimension follows the media feed instead
of being mapped across the printhead. POS 1.7.16 was the previous package release. POS 1.7.16 submits a pre-scaled,
one-bit monochrome device raster through each WB printer's configured Windows driver so
the driver applies its saved media calibration, orientation, and alignment. It also logs
the exact raster dimensions and black-dot count for physical-output verification. POS
1.7.15 read each selected WB
printer's configured paper size, orientation, resolution, and model from Windows. Native
ZD411 output now centers the one-inch wristband artwork on the printer's 2.2-inch printhead
and leaves the printer's saved thermal mode and speed unchanged. POS 1.7.14 forced native
Zebra output onto a one-inch by eleven-inch wristband canvas and aligned artwork with the
feed edge. Kiosk 2.11.14 keeps waivers available
until the configurable Business Closed message window, which defaults to 30 minutes before
closing. The kiosk and Systems Controller both expose and synchronize that 1–240 minute
setting. POS 1.7.13 detects Zebra/ZDesigner wristband drivers and sends a native monochrome
ZPL raster directly to the printer, bypassing the Windows graphics path that continued to
advance blank wristbands. Other drivers keep the 24-bit Windows raster fallback. Version
2.11.13 adds a subtle yellow lens-flare sweep inside the Need Assistance box every 45
seconds by default. Staff can change the interval from 10 to 300 seconds on the Waiver
Station settings page. Systems Controller 1.15.6 and Kiosk 2.11.13 automatically set Last
1-Hour Jump to one hour before closing, preventing a full-hour wristband window from
extending beyond closing while a separate final half-hour sale can still end at closing.
Version 2.11.12 retains the 2.11.11 schedule behavior
that treats a 12:00 AM
closing as next-day midnight, plays the closure video at Last Jump Time Sold,
blacks out one minute after closing, supports a separate Dark-mode switch time
for every day, and defaults new installations to Light. Systems Controller 1.15.5
puts the complete Add, Edit, Remove, Make Active, and Make Inactive color list directly
on the first tab of the shared wristband settings screen. Version 1.15.4 made those
actions explicit in the separate color editor. Version 1.15.3 adds a synchronized wristband color catalog,
daily jump-time schedule, and current WB-1 through WB-7 color assignments shared with
every controller and POS. Version 1.15.2
starts elevated at Windows sign-in and remains in the system tray after its service
is ready. It launches Mullet Hop POS only when the optional POS auto-start setting
is enabled; the setting is off by default. Version 1.15.1 asks for confirmation
before a user switches the local PC to master. Version 1.15.0
adds an ordered Device-ID master list, confirmed automatic failover, and complete
replication of kiosk connections, advertisements, Business Hours, and appearance
settings to every controller. Systems Controller 1.14.3 uses
a responsive windowed layout with protected button sizes, a larger restore size,
and non-overlapping header and summary sections. Mullet Hop POS 1.7.5 records the
dedicated Firefox process identity and uses the Windows profile-lock owner to remove
only an orphaned Mullet Hop POS Firefox tree. Automatic recovery can reopen the most
recent healthy LilyPad page when it was active within the last four hours, while
manual Refresh Lilypad still performs a clean reset to the login page. Mullet Hop POS
1.7.4 selects the correct full-size Firefox window, detects a collapsed or incomplete
LilyPad page, forces a layout repair, and performs one clean automatic recovery if
necessary.
Mullet Hop POS 1.7.3 keeps Firefox
focused while the sidebar runs in the background, auto-collapses after browser
input, adds Restore Keyboard without reloading the sale, and redraws kiosk controls
only when their status changes. Version 1.7.2 requests
LilyPad's POS/location choices after username input settles and no longer reapplies
Firefox's window frame during routine health checks, preserving password focus and
native dropdown behavior. Systems Controller 1.14.2 applies
the directly connected IPv4-subnet rule to incoming controller requests as well
as scans, preventing the master from returning HTTP 403 on installations such as
128.0.0.0/25. Mullet Hop POS 1.7.1 adds a LilyPad login compatibility trigger so
focusing Password requests the location and station list even when the legacy
Username change event does not fire. Kiosk 2.11.6 and Systems Controller 1.14.1
initially added discovery across the Windows adapter's directly connected IPv4
subnet. Waiver Kiosk version 2.11.0 adds
Last Jump Time Sold schedules, the editable looping closed video and next-opening
time, closing-time blackout, and the reorganized staff settings navigation.
Waiver Kiosk version 2.11.3 is the matching kiosk package for the controller and
POS reliability release. Version 2.11.2 is the matching kiosk package for the
controller connection-recovery release. Version 2.11.1 keeps the assistance card at the bottom of the
right-side waiver controls. Waiver Kiosk version 2.10.1 places
guest assistance in a compact highlighted card
with the other right-side waiver controls and moves that card stack near the top
so it does not cover waiver information. Version 2.10.0 adds the guest-assistance
request itself. A guest can call for help, which produces a flashing yellow alert
in the Systems Controller and in the kiosk's assigned Mullet Hop POS panel.
Selecting Acknowledge in Mullet Hop POS acknowledges the call and changes the kiosk
message to tell the guest that assistance is coming. The kiosk continues flashing
until the guest or assisting staff member selects Clear Assistance Call.
Selecting Clear Call in Mullet Hop POS gives the guest the same on-the-way message for
15 seconds, flashes that kiosk's POS status light orange, and then clears the assistance
call automatically.

Download the controller package from:

https://github.com/m404ntfd/mullethopdiberville/releases/latest

On each kiosk, press Ctrl + Alt + M, open Staff Settings, and select Remote
Control Options. Check Enable remote control and network discovery, give the
kiosk a unique name, and save. No controller address or pairing key is entered
for normal discovery. On the office PC, select Discover Kiosks. A fresh 15-second network
scan starts automatically; select Scan Again to repeat it. Select the named kiosk
from the fresh results and choose Request Add. The kiosk displays the controller
computer and address and requires someone at that kiosk to approve the request
within two minutes. The encrypted pairing exchange saves the connection
information automatically, and the first authenticated check-in saves the kiosk
in the controller. A linked Mullet Hop POS then adds the kiosk to its next open
Kiosk 1-4 position and saves that assignment automatically.

If discovery does not show the kiosk, select Add Kiosk Manually on the
controller and enter the IPv4 address shown on the Remote Control tab on that
kiosk. Select Send Secure Request. The kiosk contacts the controller using its
normal outbound discovery connection, receives the encrypted key exchange, and
asks someone at the kiosk to approve the request. No code is required for this
IP-address workflow. After approval, the first authenticated check-in saves the
kiosk permanently by Device ID.

The existing setup code remains available as a last-resort fallback. It cannot
be reduced to 8–10 characters while remaining self-contained because it carries
the controller address and full 256-bit pairing key. Treat it like the pairing
key. Paste it under Manual Connection Fallback on the kiosk only when the
code-free IP workflow cannot communicate.

The saved kiosk identity is the persistent Device ID, not the IP or MAC address.
Every check-in updates the current IP shown by the controller. If DHCP later
assigns a different address to the kiosk computer, it keeps the same Device ID,
checks in from the new address, and remains the same saved kiosk. MAC matching is
not needed and would be less dependable on computers with multiple adapters or
randomized Wi-Fi MAC addresses.

In the Controller Program section, select Make This Master to designate the
primary local controller. A confirmation and fresh peer scan are required. If
another reachable master exists, the change is refused. When two controllers
that were temporarily isolated see each other again, they automatically resolve
the duplicate role so only one remains master. The green lens is lit on the
master; the red lens is lit on every non-master controller.

Select Master Priority beside the status lights on the active master to add
detected controllers or manually enter a controller Device ID, then move them
into the required order. Device IDs, not IP addresses, decide the election. Each
controller keeps the last address and computer name only to find that same
Device ID after DHCP changes. When the master stops responding for the protected
offline interval, the highest-priority reachable candidate promotes itself. A
controller refreshes the full master replica on startup so the failover copy has
current kiosk connections, ads, business hours, and appearance settings.

Controller version 1.1.0 or newer must be installed once with its Setup-based
package to establish automatic updates. When a controller update is downloaded,
staff can restart and install it immediately or choose Install Later. A red
"! Update Ready to Install" notice remains visible when installation is deferred.
Existing pairing information and kiosk history are retained.

Kiosks check in every five seconds. Commands are authenticated with the shared
pairing key and signed timestamps. A kiosk does not accept unsolicited inbound
connections, so only the controller PC needs the TCP 47832 private-network
firewall rule created by its installer. See README.md in the controller download
for complete installation and network instructions.

Systems Controller version 1.13.0 is the renamed controller release. It preserves
the existing update identity and stored connections, fixes master pairing across
clock differences, lists other controllers and POS workstations, and can update
selected or all Systems Controller and POS applications from any controller.
Version 1.12.3 improves tray restoration, adds a tray Exit
command, enables checked multi-kiosk actions, and prompts for Staff or Business
Closure. Version 1.12.2 adds manual master connection by private IPv4
address or pairing key, remembers the master by stable controller identity, and
reconnects after DHCP address changes. Version 1.12.1 adds the dedicated master
connection recovery catalog and the manual Pull Connections control. Version 1.12.0 adds Software Downloads, master kiosk-connection
mirroring and command relay for non-master installations, the active master PC
name beside the status lights, and a live three-POS workstation count. Kiosk
Controller version 1.11.0 fixes dashboard restoration from the fish-and-
springs system-tray icon and adds guest-assistance status to each kiosk row.
Version 1.10.2 adds system-tray operation so minimizing or closing the dashboard
does not stop remote kiosk service. Version 1.10.1 enlarges
the Controller Program buttons and adds code-free manual pairing by kiosk IPv4
address. Waiver Kiosk version 2.10.0 uses
the existing outbound discovery and encrypted approval exchange for this release.
The long self-contained setup code remains available only as a fallback.


FRONT-DESK MULLET HOP POS
------------------------------

Mullet Hop POS is the third Windows application. Version 1.4.1 renames the
full-screen application and preserves its saved settings and update path. Version
1.4.0 expanded the former POS Controller into a full-screen front-desk shell. It
uses Mozilla Firefox installed on the computer to load:

https://mullet.lilypadpos.app/public/Login.php

LilyPad POS fills the main area. A docked right sidebar displays Kiosk 1 through
Kiosk 4. The button at the top collapses the sidebar to one status dot with compact
Clear Call and assistance acknowledgement buttons per kiosk; expanding it adds names,
messages, and Close, Open, and Reset controls.

A green dot means the assigned kiosk is online and open to guests. A blue dot
means it is showing the scheduled Business Closed screen or the business-hours
blackout screen. A red dot means it was closed by staff, is offline, cannot reach
the waiver website, or is in another error state. A gray dot is unassigned. When
a guest calls for help, that kiosk's dot flashes between its current status color
and yellow. Selecting ACK or Acknowledge tells the guest assistance is on the way.
The button then reads Answered, stays gray and inactive, and the dot continues
flashing until the call is cleared at the kiosk.
Clear Call appears directly above ACK. Selecting it gives the guest the same on-the-way
notice for 15 seconds while the POS light flashes orange, then clears the call and
returns an otherwise healthy kiosk light to green.

Selecting Close in a kiosk section asks whether to use Staff Closure or Business
Closure. Staff Closure displays the normal station-closed screen and reports red.
Business Closure starts the Business Closed video and reports blue. Open
clears either manually selected closure, while the configured business schedule
continues to apply.

Refresh Lilypad, Settings, Check for Updates, Minimize, and Exit Application
remain at the bottom of the sidebar. Minimize sends the application to the Windows
taskbar, where selecting its taskbar icon restores it. Only the passcode-protected
Exit Application command closes Firefox and stops Mullet Hop POS. Firefox runs with
its normal browser controls visible. The application restores Firefox input focus
when its window activates and checks the embedded browser for startup, hang, process,
tab-crash, collapsed-viewport, incomplete-page, and dedicated-profile-lock failures.
It first forces a Firefox layout repair, then closes and reopens the complete Firefox
session once automatically before showing a red problem message. Automatic recovery
can reopen the most recent healthy LilyPad page from the previous four hours. Refresh
Lilypad forcibly closes the dedicated Firefox process tree, clears its saved tabs and
session state, and opens one fresh window at the LilyPad home page. Ctrl + Alt + M
opens Settings. Settings requires the application's 4-8 digit passcode. The Settings
window finds kiosks already paired with the on-site Systems Controller, remembers the
controller address and pairing key, and saves each kiosk's identity and Kiosk 1-4 position.
Selecting a machine already assigned elsewhere moves or swaps it automatically.
The Application Startup checkbox can ask the Systems Controller to launch POS after
its service is ready at Windows sign-in. This checkbox is off by default.

Mullet Hop POS 1.7.12 sends each rendered wristband through Windows GDI as an opaque
24-bit device raster, bypassing printer-driver image records that can accept a job but
advance blank media. Version 1.7.11 flattens wristband pages into opaque printer-safe rasters, draws
inside the WB printer driver's actual printable surface, and stops before submission if
Windows renders a page with no visible content. Version 1.7.10 retrieves the current authenticated wristband PDF from its dedicated
Firefox session, renders it with Windows, and submits it directly to the selected WB-1
through WB-7 printer without opening Firefox's print preview or the Windows print dialog.
The POS-X Thermal Printer remains the receipt-printer default. After Windows accepts the
job, POS selects the Mullet Hop logo link so LilyPad returns to the page encoded in the
document. Version 1.7.9 opened Firefox's Windows system print dialog. Version 1.7.8
selected and submitted the matching printer in Firefox's built-in preview. Version 1.7.7
adds the shared wristband color editor to Settings and shows each
printer's configured color directly on the WB-1 through WB-7 print buttons. The daily
schedule creates one-hour jump windows every 30 minutes, beginning at opening and ending
at Last Jump Time Sold. Version 1.7.6 detects LilyPad wristband PDF print pages and changes
only the current Firefox print-preview destination, leaving Windows and the dedicated POS
Firefox profile set to use the POS-X Thermal Printer for normal receipts and cash-drawer
operation.

Mullet Hop POS 1.7.27 guarantees that when the Mullet Hop wristband printer selector
is disabled in POS Settings, Firefox
opens its native print dialog exactly once for each newly loaded LilyPad wristband
document. The POS now detects and focuses the completed wristband preview, then sends
Firefox its native Ctrl+P Print command with brief focus retries instead of relying on a
page-script print request that Firefox can ignore while its PDF preview initializes.
The dedicated Firefox profile keeps POS-X Thermal Printer as the
default receipt printer and does not save a manually selected wristband printer as the
receipt default.

Version 1.7.5 records the exact POS Firefox process, detects the Windows process that
owns a stale dedicated-profile lock, and terminates only that verified orphaned POS
Firefox tree. It retains the last healthy LilyPad URL for up to four hours for one
automatic recovery attempt; unsaved text in the failed browser process cannot be
guaranteed. Version 1.7.4 adds that optional auto-start setting and repairs or recovers
the blank/collapsed embedded Firefox condition. Version 1.6.0 fixes the embedded Firefox native focus crash and accepts software
update requests relayed by any Systems Controller. Version 1.5.1 minimizes to the Windows taskbar, renames the controls to Settings
and Refresh Lilypad, restores Firefox input focus, and performs one automatic
full-session recovery before reporting a Firefox failure. Version 1.5.0 keeps
Firefox controls visible, detects Firefox crashes, and makes
Reload LilyPad terminate the dedicated Firefox session, clear every tab, and
open one fresh LilyPad home page. Three POS workstations can simultaneously see
and control the same four kiosk assignments. Version 1.4.1 retains the former
POS Controller's internal package identity,
automatic-update channel, passcode, controller connection, known machines, and
assignments. Existing installations therefore update in place and their old
Start Menu shortcut is renamed automatically. See the README inside the
Mullet-Hop-POS download for installation instructions.


STAFF SETTINGS AND EXIT
-----------------------

Press all four keys together:

Ctrl + Alt + M

Enter the staff password, then select "Open Staff Settings." The menu provides:

Settings use a left-side navigation rail with Connection & Updates, Date & Time,
Appearance, Waiver Station, Business Hours, Screensaver Videos, Advertisements,
Remote Control, and Misc pages.

* Exit Kiosk.
* Check whether the computer can reach the live waiver website.
* Check GitHub for a newer kiosk version and install it immediately.
* Preview the waiver using a selected browser date and time.
* Return a date/time preview to the live date and time.
* Choose Auto, Light, or Dark kiosk appearance. Auto follows the Windows app
  theme, while Light and Dark override Windows.
* Schedule Dark mode for selected days and a selected time. When the underlying
  appearance is Light, the kiosk remains dark overnight and returns to Light or
  Auto at the next configured business opening.
* Set opening and closing times for every business day; the final one-hour jump
  is calculated automatically so it ends at closing.
* Set the Business Closed message to appear 1–240 minutes before closing (30 minutes
  by default), optionally play the closed video, black out after closing, and keep
  the pre-opening screensaver window.
* Preview the Staff Closure screen or the next-business-day closed video. Press
  Esc to leave the closed-video preview and return to Staff Settings.
* Add, edit, enable, disable, or delete scheduled JPG advertisements.
* View the currently active screensaver video, add and edit MP4 choices, select
  the main video, and schedule date-and-time ranges that temporarily override it.
  Existing kiosks begin with MH Daily using the original packaged screensaver.
  MH Halloween is included with the application and automatically overrides
  MH Daily from October 23, 2026 at 10:00 AM through October 31, 2026 at
  11:59 PM, after which the kiosk returns to MH Daily.
  MH Fall is included with the application and automatically overrides MH Daily
  from November 9, 2026 at 12:00 AM through November 26, 2026 at 11:59 PM,
  after which the kiosk returns to MH Daily.
  Imported MP4 files are copied into the kiosk's managed application files so
  the source USB drive or download is no longer required. The managed folder is
  %LOCALAPPDATA%\MulletHopWaiverKiosk\Data\Application Files\Screensaver Videos,
  which keeps staff-added videos in the application across software updates.
* View kiosk-manager advertisement sync status and progress, see the last
  successful sync time, or start a manual sync.
* Preview the complete thank-you page with all ads active for the current or
  staff-previewed date and time.
* Turn the guest-facing "Waiver Station Closed" page on or off. This setting is
  retained after the kiosk or computer restarts.
* Select how many minutes of guest inactivity pass before the video screensaver
  begins. The default is 3 minutes, and the saved delay is retained after the
  kiosk or computer restarts.
* Enable automatic business hours and set opening and closing times independently
  for every day of the week. Automatic business hours are off until staff enable
  them, so updating an existing kiosk does not unexpectedly close it.
* Choose how many minutes before closing the Business Closed message appears,
  whether its looping video plays, and whether the display becomes fully black
  after closing. The live message says
  that no jump times remain today and shows the next opening day and time from
  the saved Business Hours schedule.
* Select how many minutes before the next scheduled opening the normal video
  screensaver begins. The default is 30 minutes; selecting 0 disables the
  pre-opening screensaver.
* Start the Business Closed video immediately. It remains active until staff use
  Ctrl + Alt + M, enter the password, and select Return to Kiosk.
* Change the staff password after verifying the current password.
* Return to the kiosk and load a clean waiver starting page.

After applying a preview date/time or returning to live time, Staff Settings
opens again automatically so additional testing can be completed without
re-entering the password.

Date/time preview mode does not change the Windows clock. It changes the date
and time reported to client-side scripts in the waiver browser. Content created
by LilYPad's server may continue to use the server's live date and time. A purple
staff-preview bar remains visible until live time is restored or the kiosk is
restarted.


CHANGE THE STAFF PASSWORD
-------------------------

Open Staff Settings and select "Change Staff Password." Enter and verify the
current password, then enter the new password twice. The OK button becomes
available only after the current password is verified. Staff passwords must
contain between 4–8 numbers only. The kiosk checks each requirement and confirms
when the new password has been saved successfully.


SCHEDULED ADVERTISEMENTS
------------------------

Open Staff Settings and select the "Advertisements" tab. Each advertisement can:

* Upload a JPG or JPEG image up to 25 MB.
* Run once between a specific starting and ending date and time.
* Repeat every week on selected days and between selected daily times.
* Be temporarily disabled without deleting its image or schedule.

When one or more advertisements are active, the thank-you message moves to the
left and the active specials appear in a panel on the right. Multiple active ads
rotate automatically. When no advertisement is active, the thank-you message
remains centered.

Staff date/time preview also controls which advertisements are considered active,
so a future or repeating schedule can be checked before it goes live. The saved
JPG files are kept with this Windows account's local kiosk data.

Select "Preview Thank-You Page" in Staff Settings to display the exact completion
screen guests will see. Advertisement schedules are evaluated using the date and
time currently shown in Staff Settings, including a future preview time. The
normal thank-you countdown returns the kiosk to a fresh waiver automatically.

When the kiosk is paired with version 1.3.0 or newer of the Systems Controller,
the controller's Manage Ads window becomes the shared advertisement source.
Adding, editing, enabling, disabling, or deleting a manager ad publishes a new
catalog. Connected kiosks automatically download the changed catalog. Staff can
also use Sync Ads Now in the kiosk advertisement window. The sync section shows
transfer progress, the result, and the last successful sync time.

Every successful sync is saved as a complete local catalog, including the JPG
files and all schedules. If the kiosk manager is offline or cannot be found, the
kiosk continues displaying that last synced local catalog. A failed sync never
clears the saved ads. A later successful manager sync replaces the local catalog
with the newly published manager catalog.


WHAT THE KIOSK DOES
-------------------

* Opens the waiver in a borderless, full-screen window.
* Allows only HTTPS pages on mullet.lilypadpos.app inside the
  /public/onlinewaiver/ section.
* Cancels outside navigation, pop-ups, downloads, permissions, browser menus,
  developer tools, and normal browser shortcut keys.
* Provides a password-protected staff settings menu for exiting, testing the waiver
  connection, temporarily previewing a different browser date and time, and
  managing scheduled advertisements.
* Checks for a signed Velopack release on GitHub at startup and every hour. A newer
  version found during operation is installed only after the screensaver has remained
  active without guest input for an additional 60 seconds.
* Adds a floating Mullet Hop instruction card to the starting waiver page. The
  card stays visible while guests scroll and briefly explains when to choose
  "Just Me" or "Me and My Kids!"
* Provides a guest-facing Clear Data & Reset Form button on the starting page
  and throughout the waiver.
* Remembers the starting email and waiver type. On later waiver pages, guests
  can restart with the opposite type; the kiosk securely clears the first
  attempt, restores the email, selects the other option, and continues.
  A Start a New Waiver button is provided without displaying the normal green
  or yellow status banner. After returning to the starting page, an arrow and
  highlighted message briefly identify the newly selected option before the
  kiosk continues automatically.
* Applies the Mullet Hop theme throughout every waiver step, including
  touch-friendly fields, buttons, choices, validation messages, and the
  signature area. Touchscreen and stylus strokes are translated into the
  continuous drag events expected by the waiver's signature pad.
* Replaces the broken LilYPad header image with the full transparent Mullet Hop
  logo and embeds a clearer fish-and-springs image for the kiosk's compact logo.
* Uses a bright, softened Mullet Hop background across the live waiver,
  thank-you screen, and both closed pages. Orange trampoline energy is balanced
  with the park's blue and lime padding colors while the center remains pale so
  form text and controls stay easy to read.
* Plays the active Mullet Hop screensaver choice as a full-screen, looping video
  after the staff-selected period without screen or keyboard activity. MH Daily
  uses the original packaged video by default. Staff can maintain additional MP4
  options and schedule date-and-time ranges that temporarily override the main
  choice; an active screensaver switches when a schedule begins or ends. The first
  touch or keypress clears the prior session and loads a fresh waiver starting page.
  The start prompt has a separate footer so it never covers content in the video.
  The release build reassembles and verifies the exact uploaded MP4 from the
  source parts before placing it in the installed kiosk.
* Watches the page for common waiver-completion messages and completion URLs.
* Replaces the provider's completion screen with a Mullet Hop thank-you page that
  directs guests to the front desk to purchase their jump pass and socks. Active
  scheduled specials appear on the right; otherwise the message stays centered.
* Returns to a clean starting waiver after the branded thank-you screen.
* Resets after 3 minutes without guest activity if a waiver is abandoned.
* Clears cookies, local storage, cache, and other site data when it resets so the
  previous guest's browser session is not left for the next guest.
* Replaces browser connection errors with a branded "Waiver Station Closed"
  page that directs guests to the front desk. It reacts immediately when Windows
  reports that the network is available, also checks quietly every 60 seconds,
  clears the interrupted session, and automatically loads a fresh starting page
  when the waiver website becomes available again.
* Lets staff deliberately display a separate closed page without connection-error
  language. Ctrl + Alt + M continues to open Staff Settings from both
  closed pages. The password dialog opens in the foreground with its entry field
  focused so staff can type immediately. Staff Settings also controls the
  screensaver delay, and Return to Kiosk reloads a clean waiver starting page.
* Supports an optional weekly business-hours schedule. At the configured lead time
  before closing (30 minutes by default), the kiosk clears the guest session and
  shows the branded Business Closed message and optional looping video. Live text says that no
  jump times remain today and calculates the next opening day and time from the
  kiosk's saved Business Hours. A local edit or controller sync refreshes that
  opening time while the screen is displayed. After closing, the kiosk can disable
  browser input on a completely black display. Only the staff shortcut and password can
  open Staff Settings while the display is black.
* Automatically changes the black display to the packaged video screensaver at
  the staff-selected lead time before the next opening. From that point the video
  behaves like the normal screensaver: the first touch or keypress clears the
  previous session and loads the waiver start page.


IMPORTANT FIRST-DAY TEST
------------------------

Complete one real waiver from beginning to end while a staff member observes it.
After the confirmation appears, verify that the branded thank-you screen appears and
the starting email page returns after the countdown. The LilYPad site controls the exact final confirmation wording and
can change it without notice. The inactivity reset remains active as a fallback.

Also test the Start a New Waiver button once in each direction. Verify that no
green or yellow status banner appears and that the orange arrow briefly points
to the newly selected choice before Continue is activated automatically.

To test advertisements, add a short schedule that is active now, complete a
waiver, and verify that the thank-you message moves left while the JPG appears on
the right. Disable the advertisement, complete another waiver, and verify that
the thank-you message is centered again. Use date/time preview to test a future
schedule without changing the Windows clock.

If the final screen does not reset automatically, record the final page address or
take a photo of the confirmation wording. The completion list can then be updated in:

%LOCALAPPDATA%\MulletHopWaiverKiosk\Data\settings.json

Close the kiosk before editing that file.


CHANGE THE RESET TIMES
----------------------

After the first launch, close the kiosk and open:

%LOCALAPPDATA%\MulletHopWaiverKiosk\Data\settings.json

IdleTimeoutMinutes controls abandoned-waiver reset time.
CompletionResetSeconds controls the delay after a detected completion.

Do not change StartUrl, AllowedHosts, or AllowedPathPrefixes unless the waiver
provider changes the website.


RESET A FORGOTTEN STAFF PASSWORD
--------------------------------

1. Exit the kiosk if it is open.
2. Right-click Reset-Staff-PIN.ps1 and choose "Run with PowerShell."
3. Confirm the reset. A new password is requested when the kiosk starts.

The reset tool keeps advertisement images, schedules, and the other kiosk
settings; it clears only the staff password.

Anyone with access to this Windows account and its files can use the reset tool, so
use a dedicated Windows kiosk account for public-facing computers.


REMOVE THE KIOSK
----------------

Right-click Uninstall-Waiver-Kiosk.ps1 and choose "Run with PowerShell."
The uninstaller asks before removing the application, shortcuts, password settings, and
local WebView browsing data.


WINDOWS LOCKDOWN NOTE
---------------------

The application locks website navigation and browser controls. For a computer left
completely unattended in a public area, also use a dedicated standard Windows user
account and Windows Assigned Access so guests cannot use Windows system shortcuts to
reach other applications. Ctrl+Alt+Delete is controlled by Windows and cannot be
disabled by an ordinary desktop application.


REQUIREMENTS
------------

* Windows 10 or Windows 11, 64-bit
* Internet connection
* Microsoft Edge WebView2 Runtime (normally already present with current Edge)
* The Velopack Setup file from the public GitHub Releases page

The installed application is self-contained and does not require the .NET SDK on
the kiosk computer. The .NET 8 SDK is needed only by GitHub Actions or a developer
building the source code.

If WebView2 Runtime is missing, install the Evergreen Standalone Runtime from:
https://developer.microsoft.com/microsoft-edge/webview2/


PUBLISHING A REMOTE UPDATE
--------------------------

The repository includes .github/workflows/release.yml. To publish a new version:

1. Change the Version value in src\MulletHopWaiverKiosk.csproj. Use a three-part
   version such as 2.0.1, 2.1.0, or 3.0.0. Never reuse an earlier version.
   When those applications change, also update the Version values in the Kiosk
   Controller and Mullet Hop POS project files.
2. Commit and push the tested change to the repository's main branch.
3. Open the repository's Actions tab.
4. Choose "Publish Kiosk Update" and select "Run workflow."
5. Wait for the workflow to finish successfully. It creates a public GitHub
   Release containing the Setup program and Velopack update packages.
6. Restart a kiosk, or use "Check for Updates" in Staff Settings.

The workflow uses GitHub's built-in GITHUB_TOKEN only while publishing the
release. No token is compiled into or stored on the kiosk computer.
