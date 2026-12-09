# MonoPbx nightly channel: what's new

## 1.1.11+20261208212646.2c84c25 (2026-12-08)

This update stops the automatic address blocking from blocking people who did nothing wrong, and explains a block when it happens.

### New

- **An alert for every blocked address.** When the system blocks an address automatically, the alert recipients get a critical alert (alert centre, e-mail and push) with the address, the reason and when the block ends, and a link to Admin, Blocked IPs. Many blocks in a short time give one extra alert instead of a flood; there is a daily limit. Blocks you add by hand raise no alert.

### Improved

- **A blocked person is told why.** The console sign-in page and MonoPhone now say that the address is blocked and until when, instead of failing without a reason. An administrator can lift the block or add the address to the allow list under Admin, Blocked IPs. A block no longer signs anyone out.
- **Revoked devices are hidden.** Revoked desk phones, MonoPhone installs and app sign-ins no longer appear in the console's device lists; the change history keeps the record. On an extension, **Show expired** shows sign-ins that have expired.

### Fixed

- The console, MonoPhone, connected assistants and desk phones could get your own address blocked during normal use (for example after a session ended, during a sign-in with a second factor, or while a phone downloaded its settings). Only real failed sign-ins, forged or unknown keys and scanners now count towards a block.
- The console now returns to the sign-in page when a session ends, instead of retrying in the background.

### Security

- Security fixes (medium): failed attempts on connected-assistant access are counted towards a block, and blocked addresses get a short, fixed answer.

## Earlier releases

### 1.1.10+20261208120222.21e702c (2026-12-07)

Before you update, check that your licence is active and read the notes about licensing, TCP port 10443 and TLS inspection.

#### New

- **Automatic updates.** New installations made with the installer now update themselves between 02:00 and 05:00 in the server's time zone; an update restarts the system and may end calls. A System Owner can turn this off or change the window under Upgrades. Existing servers are not turned on by this update: the Upgrades page asks once, and you may need to run `sudo mpbx-ctl updater enable` on the server once first.
- **Phone certificates for desk phones (optional).** A desk phone can now prove who it is with a client certificate while it downloads its settings, on TCP port 10443. Under Desk phones, upload the certificate authority of your phones' factory certificates and choose **Off**, **Report** or **Require**. New companies start in **Report**, where nothing is refused; existing companies stay **Off**. While it is on, Fanvil phones that use the standard template are moved to port 10443, so open that port first. Not available behind your own TLS proxy or on Kubernetes.
- **LLDP and voice VLAN for desk phones.** Set LLDP, voice VLAN, priority and PC port VLAN (not on Snom) for the company or for one phone. By default nothing is changed on your phones. Written for supported Fanvil, Yealink, Grandstream and Snom desk phones; these settings are not yet confirmed on real phones, so try one phone first and keep physical access to it.
- **See at a glance whether a phone works.** The Devices list shows each device's connection, how it registered, when it was last seen and its firmware, with a **Needs attention** view. A device page explains the last registration problem in plain words.
- **Work with many phones at once.** Resend settings, change network mode or template, set firmware or revoke for selected devices, and import desk phones from a CSV file.
- **AI overview and Pause all AI.** AI, Overview shows providers, features in use, spend and pending approvals, and one button pauses all AI.
- **Build and test call flows more easily.** A **Main number** template, a **Test a call** tool, checks while you edit, a summary of changes before you publish, and restoring an older version as a draft. The designer also works with the keyboard.

#### Improved

- **Installing and first setup.** The setup link is shown last, the wizard has six screens that resume where you stopped and check your phone and test call, and a lost link can be replaced. A self-test can check whether your ports are reachable from the internet.
- **Settings pages.** One save bar, clear field errors, no lost edits when someone else saved first, and a confirmation with Undo before turning Stealth SIP, the VPN or the TURN relay on or off.
- **AI pages** are reorganised, with clearer rules for what connected assistants may do, and costs shown in your company's currency.
- **New addresses and look.** MonoPbx services and documentation have new web addresses (the old ones keep working), and the console and MonoPhone have a new icon.
- **MonoPhone** buttons and message boxes fit better in languages with long words.

#### Fixed

- Container logs are now limited in size, so they no longer grow until the disk is full.
- Fixed-term licences now end on their end date; the grace period applies to subscriptions that renew.

#### Security

- Security fixes (high): without a valid licence the system now blocks normal calling, messaging, automation, AI, phone setup and most changes. This includes no licence, a damaged one, or a trial or licence that ended beyond its grace period. Sign-in, licensing, viewing and exporting data, backups and diagnostics stay available. Losing contact with the licence server alone blocks nothing while the licence is valid.
- Security fixes (medium): connections to the licence server and the push service now accept only well-known public certificate authorities. If your network inspects TLS traffic, exclude these two services from inspection.
- Security fixes (medium): automation run history hides values when a run ends and keeps them for a shorter time. Message texts are shown only to people allowed to read messages.

### 1.1.9+20261207102710.2c28295 (2026-12-07)

Desk phones on the built-in VPN now register, and the Apps signed in list shows only the apps in use.

#### Improved

- **A cleaner Apps signed in list.** On a person's extension page, apps that were signed out or never finished signing in are hidden by default, with a **Show revoked and expired** checkbox to bring them back. Each active app shows its name and version, platform, device, a short install ID you can copy, when it signed in and when it was last seen.

#### Fixed

- **Desk phones on the built-in VPN could not register.** A phone that joined the VPN reached the PBX but its registration was refused, so it never came online. Phones that use the PBX's tunnel address now register normally.

### 1.1.9+20261206190149.9dabb1b (2026-12-06)

One People page, a working built-in VPN for desk phones, and fixes to the bottom bar and extension links on phones.

#### Improved

- **One People page.** People and Colleagues were two screens that looked alike. There is now one **People** page under **Directory**. Administrators manage people, lines and their phones and apps there. People who can only look colleagues up see the same page with live status and favourites. Contacts, Customers and the team board moved into Directory too, and every old address still opens the right page.
- **A tidier People table.** The select column now lines up with the rest of the table, and the row dividers run the full width, in light and dark.
- **A shorter Directory page on phones.** The Directory landing groups its pages so it fits on a phone screen.

#### Fixed

- **The built-in VPN for desk phones kept restarting.** On some installs the VPN service started, then restarted every few seconds. The console showed it as not running, phones with a revoked certificate stayed connected, and new certificates did not take effect. The VPN service now starts once and stays up, and its status is shown correctly.
- **The unread badge in the bottom bar on phones.** The badge on Inbox was cut off under the bar. It now sits on the icon's corner and is fully visible, including for large counts.
- **The extension link on a person's page.** Tapping the extension number did nothing. It now opens the extension, and the short description under it reads clearly.

### 1.1.9+20261206133422.4ad6e4d (2026-12-06)

A redesigned admin console that opens on Home and finds anything with one search, guided steps for the jobs you do most, approval screens for changes proposed by an AI assistant, pause reports for call centers, and fixes for desk-phone passwords and text messages from the MonoPhone app.

#### New

- **A new console.** After you sign in, the console opens on **Home**. A narrow navigation rail on the left holds Home, Inbox, Workspaces and your pinned pages, and the top bar has a search field and your account menu. Pages are grouped into workspaces (such as Directory, Devices, Routing, Telephony, Contact centre, Insights, Messaging, AI, Integrations, Mobile network, Platform and Settings) instead of one long menu.
- **Nothing is lost in the move.** Every page and setting is still there, your permissions are unchanged, and old addresses and bookmarks open the right page in the new place with a short "moved here" note.
- **Home shows what needs you.** Home lists the things that need attention (for example a phone that cannot register or a number without a route), the jobs you do most as tiles, your recent and pinned pages, and **Your calls** with forwarding, voicemail and your status.
- **Search and the command palette.** Press **Ctrl K** (**Cmd K** on a Mac) or use the search field in the top bar to find a page, a setting, a person, a number, a queue, a ring group or a device by name. Results can carry actions, so you can open a person's page, reset a password or give calling permissions without leaving the search. Chords such as **g** then **i** (Inbox), **w** (Workspaces) or **s** (Settings) jump to the main places, and **Everything, A to Z** lists every page, setting and task with what it is for and who may open it.
- **Guided steps for common jobs.** **Add a person**, **Add a desk phone**, **Replace a phone**, **Route a number**, **Add a trunk**, **Port a number** and **Import a call flow** are short guided steps that start from Home or from the search. A step shows what it will change before you confirm it, and it can take you straight on to the next one, for example from adding a person to routing a number to their extension.
- **Route a number with office hours in one step.** The route-a-number step can create the office hours (name, when open, when closed) in the same place and set a fallback extension for the times the office is closed.
- **People, Devices and Numbers pages.** Each person has one page with their extension, devices, number, voicemail and calling permissions as sections, and quick actions such as **Reset password**, **Calling permissions** and **Invite to the app**. Devices list desk phones and MonoPhone apps together with their state in words and a suggested next action. Numbers shows each number with where it rings.
- **Fewer lost edits and shorter pages.** Forms warn you before you leave with unsaved changes, and long pages are split into sections so a page rarely needs more than about one and a half screens of scrolling.
- **The classic console is gone.** There is no switch back to the previous menu any more. Old addresses, bookmarks and links in e-mails keep working: they open the right page in the new place with a short "moved here" note.
- **People and the company phonebook.** The list of people is called **People**, and each person has one page. The company phonebook by department is a view of People (the department view), so it is no longer a separate page.
- **One security reminder instead of two.** A single quiet notice asks you to add a second sign-in step or a passkey, and replaces the red bar and the separate passkey prompt. The warning about a missing second sign-in step comes back at each sign-in; the passkey reminder stays closed for a week once you close it, separately for each person using the browser.
- **Approve an AI assistant's change set in the console and the app.** When an assistant proposes configuration changes, you open an approval page in the console or in MonoPhone that shows who proposed it, when it expires and every step with its values before and after, and you approve or deny it with your own permissions. Changes that could send calls outside your company or spend money are always flagged and need this page.
- **Pause reports for call centers.** A new report, available through the API, shows pauses by reason, queue and agent with the intervals of one agent. The scorecard shows the pause share, the average and the longest pause and the pause time by reason, schedule adherence now takes pauses into account, and an alert tells you when a pause lasts longer than the limit of its reason or the company limit (**Call-center options**).
- **More tools for your AI assistant on call flows.** A connected assistant can install a template as a draft, duplicate a flow, change a draft, delete a flow, read its runs and manage data tables, with the same read-back and approval rules as other changes.

#### Improved

- **Lists look and behave the same.** Lists show a count, a search box and filter chips kept in the page address, sortable columns, a **...** menu on each row and **Show more**, with cards on a phone. Going back returns you to the row and scroll position you left.
- **Easier to read and to use by keyboard.** The new console has a light and a dark look, status is shown in words and icons and never by colour alone, every control can be reached by keyboard with a visible focus, and the layout adapts from a phone to a wide screen.
- **Approvals from assistants are off until you turn them on.** The company setting that lets assistants apply ordinary changes without an approval is off by default. Switching it on still asks for approval on flagged steps.
- **The approval link and code message.** The link to approve a change set uses your company's own console address, and the approval code message shows the values that will change.
- **Clearer text-message errors in MonoPhone.** When a message cannot be sent, the app now explains why (for example the recipient opted out, a daily limit was reached or the sign-in expired) and ends an unexplained failure with a short reference you can give to support.
- **A map of the move.** The administrator guide has a new **What moved where** page that lists the old and the new address of every page, and an updated console map.

#### Fixed

- **A desk phone kept an old SIP password.** After you issued a new password, moved an account to another SIP domain or used a device QR code on a desk phone, the phone could be given the previous password in its configuration file and fail to register. The new password is now stored with the device in the same step, and the confirmation text says what happens.
- **Text messages from MonoPhone failed with a generic error.** Sending a plain text message from the app could be refused with a generic "Could not send the message". Plain text messages are now accepted.
- **Pause fields and alerts for call centers.** Reports and alerts that read pauses now respect which queue a pause belongs to and which agents a supervisor may see.

### 1.1.9+20261204084728.dfd0bd6 (2026-12-04)

Pause screens for call-center agents and supervisors in the MonoPhone app and the console, hold, transfer and first-call-resolution figures in the reports, hidden agent names on the live views, safer configuration changes from AI assistants, a transcript step for automations, and fixes that stop MonoPhone from signing people out after a lost network answer.

#### New

- **Pause and resume in the MonoPhone app.** An agent taps **Pause** on the contact-centre page, picks one of the company's reasons and chooses all queues or one queue. An amber banner such as "Paused: Lunch since 10:32" with **Resume** stays on the page, and a pause after missed calls shows as a pause with the reason Missed calls and a **Resume** button. This needs the new MonoPhone version; with a server older than the app the earlier behaviour stays.
- **Supervisors can pause agents in the app.** The Queues screen shows each agent's pause reason and how long it has lasted, with **Pause** and **Resume** buttons. A supervisor's pause does not hold: the agent can resume at any time.
- **Pause and resume in the console.** The agent page has a **Pause** menu (all queues or one queue) with the reason, the time and **Resume**, and the supervisor page shows each agent's pause with **Pause** and **Resume** buttons. A paused agent stays logged in and is not offered queue calls. The same actions are available through the API: agents for their own account only (never with an API key) and supervisors for the agents in their reach.
- **Pause reasons page.** Admin, Contact center, Queues, **Pause reasons** lists the company's reasons and the built-in ones. You can add, edit, archive and restore reasons and set whether a reason counts as paused or productive time. Built-in reasons are read-only, and a reason cannot be archived while an agent is paused with it.
- **Call-center options page.** Admin, Contact center, Queues, **Call-center options** holds the **Hide agent names in reports** switch (until now only available through the API) and the first-call-resolution window of 1 to 30 days. It asks you to confirm before names are shown again.
- **Hold time, transfers and first-call resolution in the reports.** The agent, extension, queue and scorecard reports and their CSV, spreadsheet and PDF exports now show hold time, transfers (completed, failed, unanswered) and the share of callers who did not call again within the window. A new transfers report, available through the API, shows who transferred calls, from which queue and to whom; external numbers are shown in full only to users who may read the whole company's call history.
- **Where this data was not recorded.** The cell is empty in exports and reads **Not recorded**, never 0, and each report says since which date the figures are recorded. A period that starts before that date counts only what was recorded. For earlier calls, ask your administrator or support to run the call-history refold once, which rebuilds the last 90 days.
- **Configuration changes proposed by an AI assistant, approved by you.** A connected assistant can propose changes to users, departments, extensions, ring groups, queues, schedules and holidays, inbound routes, outbound rules and call-flow drafts, but it cannot make them. The server applies the steps one by one with your own permissions, only after you approve.
- **How you approve a change set today.** For now, for plain changes, you approve by typing back the one-time code you receive in an app message. The approval screens in the console and the app, where you will see every change with its values, arrive in a later release.
- **Limits of change sets.** A change set holds up to 25 steps and an approval is valid for 10 minutes. Nothing is deleted this way, and roles, API keys, sign-in, trunks, passwords, backups and security settings are out of reach. An applied change set can be undone through the assistant within 24 hours, with a new approval.
- **Changes that need the approval screens.** Changes that could send calls outside your company, such as a forwarding destination or an outside number in a route, cannot be approved with a code, so they cannot be applied through an assistant until the approval screens arrive. Assistants only see change sets their own user proposed, and API keys cannot use these tools.
- **Permission for change sets.** The tools need the AI copilot permission and the new opt-in permission `changesets:write`, which an assistant must ask for by name on the consent page. A connection made with a one-time sign-in code cannot be given it. The built-in Owner, Manager and Department Admin roles hold it; custom roles need it added on the roles page.
- **Read call transcript in automations.** The new step brings the stored transcript and summary of a call recording into an automation, for example after the **Recording ready** or **Transcript ready** triggers, so later steps can summarise it, e-mail it or write a CRM note. It never starts speech recognition: when the words are not stored yet the step can retry or carry on without them.
- **Rules for the transcript step.** Saving or running such an automation needs the permission to read all recordings of the company, and personal flows cannot use the step. The words are not kept after the run ends, so a **Wait**, **Wait for an event**, approval or waiting sub-automation step cannot follow it.

#### Improved

- **Hidden agent names now cover the live views.** With **Hide agent names in reports** on, the live supervisor panel and wallboard feed, the live queue view, queue callbacks, the live queue tool for assistants and the agent events sent to connected apps show the same pseudonyms as the reports. Supervisors then log an agent in or out, pause, resume or set the status by the pseudonym key.
- **What hidden names still do not cover.** Call history, recordings, the live calls and call-control tools, people's presence and status, the agents listed in a queue's configuration and webhooks (sent as published) still show real names, and in a queue or department with one agent the pseudonym still points to that person. The setting is a privacy aid for widely shared screens and reports, not anonymity towards someone with wider access.
- **Confirmed changes from AI assistants are read back first.** A tool that deletes something, switches protection off, reaches outside the company or changes live behaviour (publishing, rolling back, importing or switching call flows on and off) now does nothing on its first call. It answers with a read-back of what the call would do and a one-time confirmation token valid for 5 minutes, and the change is made only when the assistant repeats the same call with it. A connection can ask for 20 read-backs in 5 minutes.
- **What the confirmation token proves.** It shows that the call was read back and repeated unchanged, not that a person saw it. Keep the approval prompt of your assistant's app switched on and, for configuration changes, approve change sets yourself: those remain the real controls.
- **Sign-in session details for troubleshooting.** Through the API, the sessions list of your own account now shows when and from which app and address a session last refreshed, and the administrators' list shows when and which app, never the address. When a replaced sign-in token is presented again, the audit record now says which of the session's tokens it was, how long ago it was replaced and which app presented it. A session whose old token is reused is still ended by the server: that safeguard is unchanged.

#### Fixed

- **MonoPhone signing people out with "session expired".** The app could lose the network answer to a sign-in refresh, send the old sign-in again much later and be signed out. It now retries the same request within the server's short overlap, saves the new sign-in before using it, and no longer treats a busy or briefly unavailable server as the end of the session.
- **iPhone and Apple Watch refresh.** On iPhone the refresh is finished even if the app moves to the background, and on Apple Watch only one refresh runs at a time. Update MonoPhone on iPhone, Apple Watch and Android to get these fixes; no server change is needed for them.
- **False "SMS channel not bound" alert.** On installs that run two server processes, the alert for an SMPP connection is now judged once per provider instead of once per process, so the process on standby no longer raises a critical alert while SMS is working.

### 1.1.8+20261203194233.fab08d6 (2026-12-04)

A much larger set of tools for your AI assistant, new call flow components and templates, groundwork for call-center pauses, holds and transfers, an option to hide agent names in reports, and a new SMS channels page.

#### New

- **Your AI assistant can work with your own account.** A connected assistant can read and, when you allow it, change your own status, do-not-disturb, call forwarding and status schedule, your queue agent login and wrap-up codes, your call assistant, executive and profile settings, your language and your admin alerts.
- **More of your own things for your assistant.** It can also work with your voicemail (move, delete, claim and release messages, mail options, greetings), contacts, blocked and VIP callers, favourites, BLF keys, shortcuts and intercom, meetings, video rooms and video links, follow-ups, automation notifications and approvals, search and caller context, and the metadata, transcripts and AI summaries of your own recordings.
- **Your own account stays yours.** Changes need the optional `self:write` permission, which every built-in role holds and which the assistant must ask for by name. These tools work only for an assistant you connected yourself, never with an API key, and only on your own account. Tools that delete or overwrite ask you first.
- **Your AI assistant can control calls within your permissions.** It can list live calls and their participants, hang up a call it placed itself, answer your own ringing phone, and transfer or park the other party. It asks for your yes before each of these, calls to safety-service numbers are never touched, and there are daily limits.
- **Start a call between two parties from your AI assistant.** An assistant can ring one extension and connect it to another extension or an outside number. Calls from your own extension need only your own permission, other extensions need the call-control permission, and the usual outbound rules, barring and spending limits apply.
- **Tools for supervisors and the front desk.** Assistants can log an agent in or out of queues, retry or cancel queue callbacks, write quality evaluations and read schedule adherence data. For the front desk they can check hotel guests in and out, set and delete wake-up calls, read fax status and mute or remove conference participants.
- **Tools for campaigns and office hours.** Assistants can pause and resume dialer and message campaigns and read campaign statistics, audiences and recipients. They can read office-hours schedules, holidays and the current open or closed state, and, only with your yes, close or open the office for a limited time (at most 20 changes a day for the company).
- **Read tools for administrators.** Assistants can read how calls are routed (inbound and outbound routes, caller rules, blocklist, dial plan, call menus, and test runs that show where a call would go), the telephone estate (devices, registrations, firmware, hot desks, DECT bases, provisioning) and diagnostics (SIP events and traces, the audit log, activity, configuration history, live triggers, toll-fraud alerts).
- **SMS and SMPP administration for assistants.** An administrator's assistant can manage and troubleshoot providers, numbers and routing, the message log, stuck and failed messages and retries, see the health of SMPP connections and use Retry now. It needs the optional `sms_admin:read` and `sms_admin:write` permissions, and credentials and webhook addresses never pass through the assistant.
- **More read and chat tools.** Assistants can work with the company inbox (WhatsApp, Messenger, Telegram, SMS and web chat; replying needs your yes), team chat extras (reactions, editing and deleting your own messages, groups, pins), call-flow runs, paths, templates and quotas, the partner portal, and security status (how people sign in, API key metadata, and the assistant connections you approved, which you can also end).
- **Ready-made recipes for assistants.** Assistants get step-by-step recipes such as a morning brief, "why is my phone not ringing", vacation setup, missed calls of the team, closing the office, tracing a number, call my customer, and transferring a call. A recipe is offered only to a connection that can use its tools. The resource `mpbx://me` tells an assistant who you are and which permissions are missing for what you ask. The consent page now groups the permissions an assistant asks for by topic.
- **Call-center reports for your AI assistant.** A connected assistant can read a scorecard of every queue and agent against targets with the previous period for comparison, analyse missed calls by reason, queue, agent, hour and repeat callers, and show call trends by day, hour or weekday. Supervisors see only their own queues and agents.
- **New call flow components.** The call flow designer now has **Say** (speaks a text with text-to-speech, with readings for numbers, money, dates, times and digits, and a fallback when speech is unavailable), **Pause** (silence or music for 1 to 60 seconds), **Hold** (an announcement and music for up to 5 minutes), **Sub-flow** (runs another call flow and comes back), **Book a callback** (books a queue callback for the caller) and **Join a conference room**.
- **Record call in a flow.** The **Record call** component starts, stops, pauses and resumes the recording and follows your company's recording consent rules: the announcement plays first, a caller who declines is not recorded, and a call to which no consent announcement applies is not recorded unless you tick **Record even without an announcement** in the component.
- **Calculations, comparisons and patterns in automations.** Values in call flows and event automations can now be calculated (`{{vars.total * 1.16}}`), compared and matched against patterns. Conditions gain a **matches a pattern** test.
- **More automation triggers.** Automations can start when a call's recording is ready or its transcript is ready, and a call flow that fails now starts the automations that listen for failures.
- **More automation templates and a better template format.** There is a new **post-call SMS survey** template. The hotel front desk, clinic reception and real estate templates now ask for what they need with proper fields (your number, recordings, extensions, queues, ring groups, texts, data tables). Templates can offer optional parts, **Install** creates the automation as a draft, **Check** shows what would stop an install without creating anything, and an event automation is installed switched off until you turn it on.
- **SMS channels page.** Admin, SMS, Channels lists every SMS channel in one place: your Omni SMS channel, SMPP connections, SMPP peering partners and API providers. Each shows whether it is on, its sender numbers, TLS and rate settings and whether it is connected right now, with a Retry now button. Searching for "SMPP" or "SMS channel" finds it.
- **Pause reasons for queue agents (groundwork).** A queue can now pause an agent while keeping them logged in. Every company gets an editable list of pause reasons (Break, Lunch, Training, Meeting, Admin work) and built-in reasons (such as Missed calls, the status pauses and Paused by a supervisor); administrators with the queue permissions manage the list through the API. A pause is not offered calls. The automatic pause after missed calls is now a real pause with the reason Missed calls. Agent controls, screens and pause reports come in a later release.
- **Hold, transfer and first-call-resolution data (groundwork).** Calls now record how long each party held, and every transfer with who made it and why (agent hand-off, park, queue overflow and so on). First-call resolution can be calculated over your call history. The call-center reports and screens that show these numbers come in a later release. If you want hold and transfer data for the last 90 days of calls, ask your administrator or support to run the history refold once after updating.
- **Hide agent names in reports.** A new company option (call-center options, set through the API for now, off by default) makes every report show each agent as a stable pseudonym such as "Agent K7Q2MX" instead of the name, extension number and user id, for every reader including administrators, in the console, exports, scheduled report e-mails and assistants. The same agent keeps the same pseudonym across reports, and it differs between companies.
- **What hiding agent names does not cover.** Call history, recordings, the live supervisor and wallboard views, an agent's own statistics, shift plans and free-text comments still show names, and in a queue or department with a single agent the report still identifies that person.

#### Improved

- **After updating: custom roles.** A custom role that manages plain users now also needs `self:write` to reset or disable accounts that hold the User role: add it on the roles page. Built-in roles are updated for you.
- **After updating: assistant permissions.** An assistant has to ask by name for customer messages (`messaging:read`), the audit log, recordings and the partner portal (`audit:read`, `recordings:read`, `partner:read`) and the new sign-in setup reads (`security:read`, held by the Owner role). Connections approved earlier keep what they were approved with; to give an assistant a permission it does not hold, connect it again and approve it on the consent page.
- **Gentler SMPP reconnects.** A failing SMPP connection now waits 5 seconds, then 15 seconds, then 1 minute, then 5 minutes between tries, so a wrong credential can no longer get your address blocked by the provider. The Omni SMS card says why SMS is down and when the next try is, and a new alert reports a connection that is repeatedly refused.
- **Omni SMS recovers by itself.** If Omni refuses the SMS credentials, MonoPbx asks Omni for them again and reconnects without a restart.
- **You set how many calls assistants may place.** Admin, MCP access has a new card, **Calls placed by AI assistants**, for the hourly limits per user and per company and the limit of calls in progress at once. The defaults are unchanged and the limits now hold across all servers of a cluster.
- **Confirmation level for your own AI tools.** In Admin, AI tools, each tool has a **Confirmation before the tool runs** level: none, confirm, or confirm and read back up to five key fields. The server enforces it before the tool's address is called. It shows the assistant a read-back first, which does not prove that a person saw it: keep the approval prompt of your assistant's app switched on.
- **Assistants see less personal data.** The numbers and free-form data of dialer contacts are hidden from assistants, and every hidden value shows one clear note that it can be opened in the console.
- **Configuration change permissions.** The roles page lists `changesets:write` and `copilot:review`, which prepare approving configuration changes proposed through an assistant. No assistant tool uses them yet.
- **Schedule adherence and auto-pause.** An agent paused automatically after missed calls counts as out of that queue in schedule adherence and queue login time until they log in again or resume.
- **Call path analyzer** also counts calls that ended in a conference room.

#### Fixed

- **Login time and occupancy after an automatic pause.** Company-wide login time and occupancy no longer count the pause twice when a queue pauses an agent after missed calls, so occupancy is no longer overstated and login time no longer drops.
- **Reports no longer lead back to a hidden agent.** With hidden agent names on, the quality score and disposition of a call, quality evaluations and flagged calls show the same pseudonym as the reports instead of the agent.

#### Security

- Security fixes (high): AI copilot change sets are now visible and usable only by the person who asked for them. Other people's change sets, an Owner's included, no longer appear in the list and answer as not found.
- Security fixes (medium): assistants with team chat access can no longer read automated system conversations.
- Security fixes (low): dialer contact numbers and data are no longer passed to assistants (see Improved).

### 1.1.7+20261201052612.917e866 (2026-12-01)

A simpler Omni connection, team chat for your AI assistant, and a fix for new chat groups.

#### New

- **Connect to Omni in one step.** The Omni page is now a clear flow: one Connect button, then a status header with cards for the voice trunk, your numbers, SMS and number lookups. Connecting sets up everything for you, with no boxes to tick: the trunk, routing of your numbers to this PBX, SMS and number lookups. Each step shows its own result and has a Retry button, and the page works on a phone.
- **Your AI assistant can use team chat.** A connected assistant can list your conversations, read and search them, open files and images, and send a message, only in chats you are a member of. Administrators control it with the new chat permissions. Message text is never written to the audit log.
- **More read tools for assistants.** Assistants can also read a supervisor summary of the team.

#### Improved

- **Omni shows as installed.** After you connect, Omni now appears as installed in Integrations, the setup guide and the admin overview, and a broken connection is flagged there so you can reconnect.

#### Fixed

- **New chat groups appear at once.** After you create a group or a new chat in the console, it shows in the list straight away and opens, even if the list was refreshing at that moment.

### 1.1.6+20261130144005.02d5860 (2026-11-30)

Connect an AI assistant to your PBX more reliably, with a simple one-time-code sign-in.

#### New

- **Sign in to an AI assistant with a one-time code.** When an assistant connects to your PBX, the sign-in page offers "Sign in with a code". Enter your extension number, choose where the code goes (a message in the app, a push to your phone, or e-mail) and type the long code. The code works once, expires after 10 minutes and only approves that one connection.
- **Extra protection stays.** Administrators, accounts with an authenticator app or a passkey, and single sign-on accounts keep signing in with their password. Administrators can turn the code sign-in off in Admin, Security.

#### Fixed

- **AI assistants can connect.** Adding the PBX as a custom connector in an assistant no longer fails with an error while checking the server or signing in.

### 1.1.5+20261129183400.6c99542 (2026-11-29)

Passkey improvements for the console, a switch for the TURN relay, and a more truthful Health page.

#### New

- **Omni integration for voice, numbers and SMS.** Connect your PBX to an Omni account with a short code from Integrations or the setup wizard: it sets up the trunk and your numbers for calls and SMS. The integration also offers an SMS (SMPP) account, number lookups (ENUM) and a Refresh button; these become available as Omni rolls them out. Administrators who do not want it can switch the integration off in the server configuration (`[features] vinoc_omni = false`).
- **TURN relay switch in the console.** Admin, Restricted networks now has a TURN relay card. It turns the relay on or off and shows whether it is running, off, or on but not running, together with port 3478 and the UDP relay port range to open in your firewall. If the server refuses a change, the card says why, for example when port 3478 is already in use. Switching the relay restarts the PBX, so calls in progress lose audio for a moment. Installs without the update agent show the command to run on the server.

#### Improved

- **Passkey sign-in is always visible.** "Sign in with a passkey" is now shown on the console login page, so people with a passkey no longer have to look for it.
- **Add-a-passkey prompt.** People who have no passkey yet are offered to add one after signing in.
- **Confirm passkey changes with a passkey.** Adding or removing a passkey can now be confirmed with a passkey instead of the password.
- **Device-bound passkeys only.** Administrators can require that passkeys are bound to the device they were created on (Admin, Security, Two-factor policy).
- **Passkeys survive an address change.** An optional setting lets passkeys keep working when the console moves to another sub-domain of the same base domain.

#### Fixed

- **Health page no longer reports checks that cannot run.** On installs where the console and the SIP and media services run in separate containers, the network checks used to show "Skipped" with messages such as "the SIP stack is off", "no rtpengine node is configured" and "no DNS name is configured" even though calls were working. The SIP ALG, media server, DNS and TLS checks now run against the real setup, and a check is skipped only when it truly does not apply. Existing installs pick this up on the next update with `mpbx-ctl upgrade`.

### 1.0.0+20261129051218.6c42525 (2026-11-29)

Steadier video calls, remote mute indicators and a relay that is on by default for calls through restrictive networks.

#### New

- **See when someone muted you or turned their camera off.** During a call, MonoPhone and the web console show a clear indicator when the other person's microphone is muted or their camera is off (iPhone, Android, Mac, Windows, web console).
- **Calls through restrictive networks work out of the box.** The TURN relay is now switched on by default for new installations and after an update. The Admin health page shows whether it is on and reachable, and raises an alert when it is off or unreachable (Admin, Monitoring and reports, Health).

#### Improved

- **Android video calls are smoother.** Video on Android now uses a lower resolution that the phone can encode steadily, and the camera is released as soon as a call ends (Android).
- **Hold button responds at once.** The Hold button changes immediately when pressed (iPhone, Android).
- **Stale phones are cleaned up.** Push devices that no longer exist are removed automatically so they no longer slow down ringing.

#### Fixed

- **Video call dropping after the PBX media server re-anchored a call.** Calls now recover instead of ending, and a crash of the media server during a video re-negotiation is fixed (PBX).
- **Hold and resume during a video call.** Holding and resuming several times in a row no longer crashes the app (Android).
- **Camera after sharing the screen.** Stopping a screen share from the system controls now brings your camera back (Android).
- **Video freezing on Android after a call was re-negotiated.** The phone ignores unused retransmission streams the PBX re-offers, so the picture keeps moving (Android).

### 1.0.0+20261129010407.8b54284 (2026-11-28)

Call fixes for MonoPhone and the PBX: steadier calls on Android, no more stuck mute or Speaker on iPhone, and screen sharing that stops when it should.

#### Fixed

- **Android calls on mobile data.** A brief network change at the start of a call could drop the phone's connection to the PBX: calls rang without sound or ended with "Couldn't reach the phone server". MonoPhone now keeps the connection while a call is being set up and ignores short network blips (Android, iPhone, Mac, Windows).
- **Mute flipping by itself and freezes on iPhone.** After turning the camera off and on, mute could switch on and off by itself and the call screen could stop responding. Mute now stays where you put it, also from the lock screen, Control Center or AirPods (iPhone).
- **Speaker button.** If the phone was slow to switch the audio output once, the Speaker button stopped responding for the rest of the call. It now always responds (iPhone, Android).
- **Screen sharing stops when it should.** Sharing your screen now stops when the call ends, from either side, and when you close MonoPhone; closing the app on Android stops the share and keeps the call (iPhone, Android).
- **Calls end on both phones.** When one side of a call stopped answering the PBX, the other phone could keep showing the call in progress. The PBX now ends the call on both phones.
- **The screen stays on during video calls.** The screen no longer dims and locks during a video call or while sharing your screen. Audio-only calls still turn the screen off when you hold the phone to your ear (iPhone, Android).

### 1.0.0+20261128212730.53cbc54 (2026-11-28)

A push-to-talk fix for people who use MonoPhone on more than one device.

#### Improved

- **Please note: in push-to-talk, devices listen, not people.** When you talk in a push-to-talk channel, your own other phones and tablets signed in with the same extension no longer wake up or play back what you say. They show "You are talking on your other device" instead. Everyone else in the channel hears you as before.

#### Fixed

- **Talk from the iPhone Dynamic Island or lock screen.** Pressing Talk could switch straight from talking to listening, or do nothing at all, especially when the same extension was in the channel on a second device or after MonoPhone had been in the background. Leaving and rejoining the channel is no longer needed: Talk now starts transmitting reliably.

### 1.0.0+20261128101240.1f8e1f2 (2026-11-28)

A follow-up to 1.1: one place for every flow and what starts it, smoother video calls, and live push-to-talk presence.

#### New

- **One Flows area, any trigger.** When you create a flow you now choose what starts it: an incoming call, an incoming text message, a webhook, a schedule, a run by hand or another flow, among others. The same choice is on the Flow tab of every flow, and the list shows a new Starts when column with a filter. Call flows and automations are now simply called Flows (Admin, Call handling, Flows).
- **Contacts tab in Add participant.** On a call in MonoPhone, Add participant now has a Contacts tab next to Colleagues: the company phonebook, your own contacts and, if you already allowed it, the phone's address book. Pick people from both tabs and ring them all with one Add (iPhone, Android, Mac, Windows).

#### Improved

- **Camera button responds at once.** In a video call the camera button changes immediately and shows a progress ring while the video starts or stops. The other side sees "Turning camera on…" while the picture is on its way, and "Video paused, reconnecting…" instead of a frozen picture when video stops arriving; the picture then recovers by itself (iPhone, Android, Mac, Windows).
- **Push-to-talk presence is live.** The number of people online in a push-to-talk channel, and who is online, now update at once on every phone, also after the app comes back from the background.
- **Flow designer explains what is available.** The step palette says how many steps the chosen trigger cannot use, and offers Try again when the list of steps could not be loaded.
- **Please note: video and screen sharing only with colleagues.** On calls to ordinary phone numbers the Video and Share screen buttons are dimmed, with a short explanation, in MonoPhone and in the web console phone. Video conferences that include a phone caller keep working; that caller takes part with audio only.
- **Please note: a live flow keeps its kind.** A published flow that answers calls cannot be switched to a non-call trigger (or the other way round), because numbers and menus route calls to it. Create a new flow for the other trigger instead.

#### Fixed

- **Talking from the iPhone lock screen or Dynamic Island.** Push-to-talk from the system controls, a headset or a Bluetooth push-to-talk button sent no audio when MonoPhone had been in the background. It now works like the Talk button in the app.
- **Camera problems in video calls.** Tapping the camera button several times, switching apps during a video call, or turning the camera on while the call was being held or resumed could leave the camera off or out of step with the button. The other person's camera could also show as off for several seconds after they turned it on.
- **Automations listed as call flows.** An automation that had never been published was shown as a call flow in the list.

### 1.0.0+20261128052117.0b851dd (2026-11-27)

Release 1.1: messaging on a par with the best chat apps, group video rooms with screen sharing on every device, sign-in on as many devices as you like, self-service password reset, a rebuilt push-to-talk, and new tools for automations, managed-service providers and AI oversight.

#### New

- **Messaging, rebuilt.** Chat in MonoPhone now works the way people expect from their favourite messenger. You see when the other person is typing and when they were last online, in the chat header and in the Messages list. Ticks show sent, delivered and read; in a group a message counts as read only when everyone has read it, and Info on your own message lists when each member received and read it. Search finds message text, not only chat names. The web console chat shows typing, last seen and message info too (iPhone, Android, web console).
- **Albums, offline media and a richer composer.** Photos and videos sent together appear as one album. Photos, videos, voice notes and files wait on the phone while you are offline and send themselves when you are back, never twice. Replies in a one-to-one chat appear as quotes in the conversation, Edit is one tap away, and the reaction bar opens every emoji, with categories, search in nine languages and your recent emoji. Share a contact, start a video call from a one-to-one chat, and keep a draft's reply and mentions (iPhone, Android).
- **Clearer group chats.** Groups show who created the group, who joined, left or was added, and the members' names under the group's name; a new group starts by picking people (iPhone, Android, web console).
- **Group video rooms that hold up.** Rooms with several people (tested with five: tablets, phones and browsers together) now show every member once, in a named tile, and keep working through a network change, a held call or a member who joins from two devices. Any member can add another person to the room. In a group video call the browser phone in the web console now receives everyone's video too. A video call or room shows live captions, and a refused recording is explained in your language (iPhone, Android, Mac, Windows, web console).
- **Screen sharing everywhere, including iPhone and iPad.** Share screen sits beside Hang up on every MonoPhone, now also on iPhone and iPad (stop it from the red status-bar pill or Control Center), and the web console can share a browser tab, window or screen in one-to-one calls and video rooms. A shared screen gets the large tile in a room (iPhone, iPad, Android, Mac, Windows, web console).
- **Sign in on all your devices.** Signing in on a new phone, computer or browser never signs out or disconnects the ones you already use; calls ring on all of them. A set-up code for a device that is already in use now adds a new device instead of taking that one over. See the note under Improved about the sign-in limit.
- **Forgot password?** Users can reset their own password from the console sign-in page and from MonoPhone: they receive an e-mail with a link and an eight-digit code, valid for 30 minutes and usable once. The answer never reveals whether an account exists, the number of requests is limited, and a reset signs the account out everywhere. Accounts that sign in with single sign-on are told to use it instead. Requires outgoing e-mail to be set up on the PBX.
- **Push-to-talk, redesigned.** The channel page works like a radio: who is online updates at once, your own row says You, the big button shows who is talking and cannot be pressed while someone else talks (a supervisor can hold to take over), and notification and key settings moved into a channel settings sheet. Talking is shown in the accent colour and listening in blue on the phone, the widgets, Control Center and Apple Watch (iPhone, Android, Apple Watch, Wear OS).
- **End-to-end encrypted chat.** A one-to-one chat can be encrypted so that only the two phones can read it: open the chat's menu, choose Turn on end-to-end encryption, and compare or scan the security code with the other person. Encryption survives app restarts, the chat shows when it is being set up and when someone's security code changes, and replies keep their quote. Group chats, calls, search, AI features and attachments are not covered yet, and it cannot be turned off for that chat. An administrator allows or blocks it (Admin, Settings, Company, Chat controls) (iPhone, Android).
- **Group video tile grid.** On a video call with more than two people, MonoPhone and the browser phone in the web console show everyone in a grid with names, a ring around whoever is speaking, and a photo or initials when someone's camera is off. In MonoPhone you can drag your own picture to any corner, and it never covers a name. The earlier note about multi-party video calls described this feature before it was fully in place; it works as described from this release.
- **Video rooms for guests: screen sharing, recording and captions.** Anyone in a room can share their screen. The host can record the meeting, and everyone sees a clear banner while it records (the recording is kept for your company's usual retention period). Live captions can be turned on in a room, off by default; each person chooses whether their own speech is captioned. A room holds up to 12 people, a limit based on a measured load test (Admin, Settings, Telephony, Video).
- **Copilot everywhere.** Ask Copilot from the search bar of the web console (Ctrl+K or Cmd+K) and from a new icon in MonoPhone. It sees and changes only what you could yourself: users get answers about their own calls, supervisors about their team, administrators about the whole company. The icon appears only when your company's AI is on (iPhone, Android, Mac, Windows).
- **SMPP server for messaging partners.** A partner's messaging system can now connect to MonoPbx over SMPP to send and receive text messages on your numbers, with per-partner logins, address allow-lists, rate and daily limits, optional TLS, and a live view of which partners are connected. A partner can keep several connections open at once (up to 4 by default, at most 10), and messages are spread over the least busy one. Messages they send follow the usual STOP and blocklist rules and can start an automation (Admin, Messaging, SMS).
- **Move a company between installations.** Partners can export one company's configuration to an encrypted file and import it as a new company on another installation, from the partner portal (Export a company in the company menu, and Import a company) or with the `mpbx` command-line tool. An import is always checked first and shows what it will create, what conflicts and which credentials must be entered again, before a separate Apply step. With the command-line tool, call history, and recordings, voicemail and fax files, can be included for companies not under a legal hold.
- **Turn any call into a video conference.** In MonoPhone, More, Video conference moves the call you are on, including one with a person on an ordinary phone line, into a video conference, and Back to audio call returns. The browser phone in the web console has the same button in its More menu. Automations get a matching step (iPhone, Android, Mac, Windows, web console).
- **Add participant.** On a call, pick colleagues by name or extension, or type a number. People are rung in turn and joined automatically when they answer, and you can see who is on the call and remove someone (iPhone, Android, Mac, Windows).
- **Picture-in-picture for video calls.** Leave MonoPhone during a video call and the other person's picture keeps floating over your other apps (iPhone, Android).
- **Active speaker settings.** Administrators can tune how loud someone has to be to count as speaking, and how long the highlight stays (Admin, Settings, Telephony, Video).
- **My follow-ups.** A new Follow-ups page in the web console and a list in the app show the promises you made on calls: overdue, due today, upcoming. Mark one done or snooze it; supervisors see a read-only My team tab. Reminders on iPhone have Done and Snooze buttons, and Android has its own notification channel.
- **Chat media composer.** Photos and videos open in a full-screen preview where you can add more shots, remove items and trim a video before sending. Locations are small map bubbles, with one-tap send of your position, and live location can be shared for 15 minutes, 1 hour or 8 hours. A Shared tab shows thumbnails, file icons, playable voice notes and link previews (iPhone, Android).
- **AI governance and activity ledger.** One page shows what every AI feature actually did: the voice agent, chat assist, the admin copilot, automation AI steps, connected AI assistants and captions and summaries. Switch each AI surface on or off, limit the tools it may use, and optionally store the text (off by default, with retention and redaction settings). The ledger records what was done, never the prompt or answer unless you choose to store it (Admin, AI, AI agents, AI governance).
- **Fully private AI.** A mode that keeps AI inside your own network: while it is on, AI features can only use language and speech providers on a list of private servers approved by the person who runs the installation, and a verification report shows what was checked. MonoPhone prefers on-device AI in this mode (Admin, AI, Fully private AI).
- **Call path analyzer.** See where callers of a call flow go: which menu options they press, where they give up, and where calls fail, with sample calls behind each number (Admin, Call handling, Call flows, Call path analyzer).
- **Registration health.** A live view of which extensions are registered, on which phone or app, and whether the busy lamps on desk phones are being kept up to date. A new alert tells you when watched extensions go offline (Admin, Monitoring and reports, Registration health).
- **Database step and data tables for automations.** Look a caller up in your own PostgreSQL, MySQL/MariaDB or SQL Server database, using a saved credential, with read-only access by default. Data tables are small spreadsheets your automations can read and write (call-back lists, VIP numbers), with CSV import and export (Admin, Call handling, Call flows, Data tables).
- **Seven new call-flow steps.** The flow builder gains seven new steps, plus regex, date and sum transforms, and every step now offers all of its options in the editor. Appointment and payment reminders arrive as five ready-made templates in the template gallery.
- **More automation steps: files, Google Workspace and parcels.** Read or save a file in your own Amazon S3, S3-compatible or Google Cloud Storage bucket using a saved credential. Send an e-mail, search Drive or save a file to Drive as a chosen user with a connected Google account. Watch a DHL, Estafeta or FedEx shipment by tracking number (shipments of marketplace orders are watched automatically) and start an automation when its status changes.
- **Export and import call flows.** Export a flow, with the flows it calls and its data tables, as one file and import it into another company or installation. Integrations, saved credentials, queues, numbers and other things a flow refers to are matched by name and reported before you apply, and an imported flow is never published automatically (Admin, Call handling, Call flows: Export on the flow list, and Import a flow).
- **Copilot and AI assistants can build automations.** The admin Copilot can now draft and edit call flows and automations as change sets you review before applying, and AI assistants connected over MCP get matching tools to build, check, test and publish flows. Nothing is published without an explicit step.
- **PayPal payment links.** Send a PayPal payment link from a flow or an AI assistant and check the payment's status (Admin, Settings, Integrations).
- **Jira steps for automations.** Create a Jira issue or add a comment from a flow, using the company's Jira connection (Admin, Jira).
- **Salesforce, HubSpot and Pipedrive in automations.** These three CRMs can now be installed as integrations, so automations and AI agents can look up a caller and create contacts and notes in them (Admin, Settings, Integrations).
- **Company key-value store for automations.** Three new steps keep and read small values (a counter, a last-seen date, a flag) across runs without setting up a table.
- **Report ad conversions from a flow.** A flow can report a call as a Google Ads or Meta Ads conversion, using the same attribution and minimum talk-time rules as the automatic upload, and tells you why when nothing was sent.
- **ConnectWise Manage and Autotask for managed-service providers.** The caller card shows the caller's company and open tickets, missed calls and voicemails can open a service ticket, and the partner portal can import PSA customers as client companies and export monthly usage per client (Admin, Settings, Integrations).
- **Number reputation checks.** Look up whether a number is valid, its line type and carrier, and (with Twilio) a fraud-risk score, using your own Twilio Lookup or Numverify account. Use the answer in a flow, from an outbound-number monitor, or from a connected AI assistant (Admin, Settings, Integrations).
- **Integration status.** Each integration now shows how far it has been checked against a real vendor account, and a new documentation page lists the status of every connector.
- **Customer offboarding wizard for partners.** Hand a client company over in five steps: revoke devices, release numbers or mark them for port-out, record a final usage bill, and more. Each step is remembered and audited, nothing is ever deleted, and a legal hold blocks company deletion (Admin, Settings, System, Companies, Partners).
- **MonoPhone for Mac updates itself.** The Mac app checks for updates daily and from Check for Updates in the app menu, the menu bar icon and Settings, shows what changed, and installs verified updates. Companies can turn it off with a device-management profile. The Mac app is now a signed, notarized drag-to-install disk image (Mac).
- **Browser extension for Firefox.** Click-to-dial, the caller card and the phone panel (in the sidebar) now work in Firefox 140 or later, matching Chrome and Edge. Firefox for Android is not supported (Firefox).
- **Message from your iPhone contacts.** On iPhone, Message on a contact card now offers MonoPhone, and you can ask Siri to send a message with MonoPhone (iPhone).

#### Improved

- **Please note: sign-in limit.** When a user reaches the maximum number of signed-in devices, a new sign-in is now refused with a clear message instead of silently signing out their oldest device. The default limit is now 100 devices per user, and only devices used recently count. Users can sign out old devices from My devices.
- **Please note: update the PBX for the newest app features.** Typing and last seen, per-member message info times, encrypted-chat quotes, the improved video rooms and Forgot password need this PBX release. Newer MonoPhone apps keep working for calls and chat with an older PBX.
- Too many devices on a line: MonoPhone and the web console now say so plainly, explain that each installation counts as a device, and offer Remove an old device, after which the line connects (iPhone, Android, Mac, Windows, web console).
- Recents in MonoPhone now combines this phone's own calls with the company call history, so a call missed seconds ago is always listed and counted, even when the history cannot be loaded. Names come from your contacts and the company phonebook, each day is shown once, and times use one format.
- MonoPhone looks and feels more native on iPhone: system alerts, action sheets and menus, destructive actions in red, one empty-state style, coloured icon tiles on the Me page, clearer settings pages, and permission screens that explain each permission before the system asks for it, instead of a notification prompt right after sign-in.
- MonoPhone on Android supports predictive back and a per-app language, uses Android wording in its settings, keeps live Quick Settings tiles and widget previews up to date, and goes Up to the right page after opening from a widget, tile or shortcut.
- MonoPhone stays readable at large text sizes: the keypad fits above the tab bar on small phones, words and numbers no longer break mid-word, and Sign in stays reachable with the keyboard open on small phones.
- When push notifications are not working, MonoPhone shows an amber notice that calls ring only while the app is open, instead of a general error (Android).
- The call screen shows when the other side has put you on hold, offers only the controls that work while a call is ringing, explains when a video call has no camera, and shows a colleague's name instead of their extension.
- Push-to-talk is more reliable: it notices a lost connection, reconnects at once when the network returns, rejoins your last channel after a restart, and keeps the last words of a transmission on Android.
- Push-to-talk tells you when you are talking on your other device instead of dropping the audio silently.
- Every page of the help documentation is now translated and kept current in all nine languages, and translated pages link correctly to their sections.
- Automations that start from an integration event now cover more kinds of connectors, including ticketing, accounting, e-commerce, meetings and messaging. Orders from Amazon Mexico, Liverpool and Coppel are checked every 15 minutes and start those automations too.
- The SMPP server can use a chosen certificate, reloads it without a restart, and checks that partner connections are still alive.
- Notion gets a tool to append text to a page, usable from flows and AI assistants.
- The automation "send webhook" step is now described as the way to trigger Zapier, Make and n8n.
- A server address typed with the plain (non-secure) scheme in MonoPhone is now kept instead of silently switched to the secure one, with a clear warning on plain connections and the exact address named when it cannot be reached. An address typed without any scheme always uses the secure one (iPhone, Android, Mac, Windows).
- Sending the onboarding invitation to a new device is much faster.
- The call-flow designer can go full screen (a button in the zoom bar, or Ctrl or Cmd plus Shift plus F), and remembers your choice in that browser.
- The automation "send SMS" step can send an MMS with picture or video links, on providers that support it (Twilio today).
- The automation "post to Microsoft Teams" step posts to the channels of your Microsoft Teams integration.
- The payment-link step lists only the payment connectors you have installed.
- Automations can now start from an integration event only for a chosen record, for example a single order, using a field filter on the event.
- The "add a note to the CRM" automation step no longer offers professional-services (PSA) and accounting connectors as if they were CRMs.
- The automation "send email" step can set a reply-to address, so replies go to a person or shared mailbox instead of the sending address.
- Maps follow the platform: Apple Watch shows Apple Maps, Android and Wear OS show Google Maps.
- Video calls now prefer the more widely compatible video format, the same order audio already used.
- When someone turns their camera off, their picture is replaced by their photo or initials and name.
- The MonoPhone menu bar icon menu on the Mac is reorganized and shows the current version.
- An SMS whose delivery result is unclear is now looked up before it is sent again.
- On iPhone your own camera stays on in picture-in-picture during a video call or room, so the others still see you while you use another app, and your own picture appears in a small inset (iPhone).
- Video rooms name every colleague on the tiles and in the room list, also in the web console when the colleague was dialled by number, and the web console's call header follows who is still in the room.
- Add person in a video room no longer puts the room on hold while the new person's phone rings. When they cannot be reached, the room comes back at once and MonoPhone says why: busy, declined, cannot be reached, no answer, not found or not allowed (iPhone, Android).
- German texts on Apple Watch and Wear OS now use the formal address like the rest of MonoPhone, and Spanish (Mexico) and Italian texts in the console, MonoPhone and the help documentation consistently use the informal address.
- The integration status page now also lists HubSpot, Pipedrive, Salesforce, Numverify and Twilio Lookup, and eight help pages that could only be reached by a link now appear in the documentation menu.

#### Fixed

- Fixed attended transfer in MonoPhone: Transfer to your other call now works, and the transferred caller keeps their audio.
- Fixed calling back from Recents or a contact card on iPhone, which did not place the call (iPhone).
- Fixed push-to-talk being silent right after a voice or video call (iPhone, Android).
- Fixed links from widgets, Quick Settings tiles, launcher shortcuts and app actions doing nothing on Android, including the push-to-talk tile (Android).
- Fixed screen sharing crashing MonoPhone on Android 14 and later (Android).
- Fixed the camera freezing when MonoPhone moved to the background during a video call; it now pauses and resumes (iPhone, Android).
- Fixed chat problems: words typed while a message was being sent were lost, a chat left open in the background marked messages as read, a failed message disappeared instead of offering a retry, a deleted message came back while offline, the unread divider stayed put, and tapping a quote of an older message did nothing.
- Fixed a message written offline showing the time it was finally sent instead of the time it was written.
- Fixed an encrypted message being shown as unreadable text in notifications, or offered for editing, copying, quoting or forwarding as text (iPhone, Android).
- Fixed Messages showing "Direct chat" instead of the other person's name for a moment.
- Fixed the "Calls can't reach this phone" notice staying on the keypad after the line had connected.
- Fixed importing a call flow that calls another flow: the called flow is now always created as a new one instead of reusing a same-named flow.
- Fixed the Mac app's update check sometimes reading the iPhone App Store listing instead of the Mac one (Mac).
- Fixed live updates (SMS status, chat, presence and live events) not reaching open screens on installations without the analytics database.
- Fixed the agent scheduling tabs running off the screen on a phone-width window (Admin, Contact centre, Scheduling).
- Fixed Android video calls: switching cameras mirrored the picture, video could stop when the app moved to the background, and camera errors were not reported (Android).
- Fixed the Mac app not asking for camera permission, so video calls had no picture (Mac).
- Fixed a crash when registering for push notifications on the Mac (Mac).
- Fixed repeated keychain password prompts after sign-in on the Mac (Mac).
- Fixed people added to a video room dropping out when the person who added them left.
- Fixed call flows with a Jira, Google Workspace, key-value, file storage, parcel tracking or ad conversion step failing to save.
- Fixed the password-reset e-mail sent through the MonoPbx mail relay containing only the link: it now includes the eight-digit code too.
- Fixed the `[auth]` section of the server configuration not being read, so the signed-in device limit can now be raised with `max_sessions_per_user` as documented.

#### Security

- Security fixes (low): a regular user could trigger the application of a change set that the admin Copilot had proposed for an administrator. It is now refused before anything runs and the proposal stays available to the administrator.

### 1.0.0+20261126065147.d935d5c (2026-11-25)

A big update across calling, messaging, integrations, and help documentation.

#### New

- **Screen sharing in calls.** Share your screen during a call on desktop (macOS, Windows) and Android.
- **Microsoft Teams notifications.** Get chat notifications posted into Microsoft Teams channels (Admin, Integrations).
- **Salesforce and HubSpot calling panels.** Make and manage calls directly inside Salesforce (Open CTI) or HubSpot (Calling Extensions), with the matching contact shown alongside the call.
- **Zapier and n8n automation.** Connect MonoPbx to thousands of other apps from a new Automation section (Admin, Integrations).
- **PayPal and Mercado Pago payment alerts.** Get notified automatically when a payment is approved, refunded, or charged back (Admin, Integrations).
- **Compliance export for legal holds.** Export the recordings covered by a legal hold, with a full chain-of-custody record (Admin, Compliance).
- **Push-to-talk home-screen widget (Android).** Start talking on a channel right from your home screen.
- **Help documentation in nine languages.** The help center is now available in German, English, Spanish, French, Italian, Japanese, Portuguese, Russian, and Chinese.
- **Deploy on Microsoft Azure.** MonoPbx can now be set up from the Azure Marketplace.
- **App lock.** Require Face ID, Touch ID, a fingerprint, or Windows Hello to open the MonoPhone app, with an admin-configurable company-wide policy (Admin, Security). Calls and push-to-talk keep working while the app is locked.
- **Visual IVR.** A caller navigating a voice menu can get a text with a tappable version of the same menu, so they can choose an option by touch instead of pressing keys (Admin, Call Flows).
- **On-hold promotional messages.** Play targeted messages between hold-music tracks instead of just music, with rules for which caller hears which message (Admin, Media).
- **Branded calling.** Show your business name, logo, and the reason for the call on the recipient's phone, built on top of STIR/SHAKEN caller-ID verification (Admin, Numbers).
- **Agent scheduling and shift management.** Build shift templates, set up rotations, and manage the team calendar with drag-and-drop (Admin, Workforce).
- **Public and guest video meeting rooms.** Share a link so anyone can join a video meeting without an account, with a waiting room the host admits people from.
- **Live sentiment badge for supervisors.** See how a captioned call is going in real time on the supervisor's call-monitoring view.
- **Automatic caption language detection.** Live captions now detect the language being spoken instead of requiring it to be set by hand.
- **Number lookup (MNP/ENUM).** Look up a number's current carrier before dialing out, and use it to route calls (Admin, Call Flows).
- **AI reply drafts in your own style.** Turn on a personal writing style so AI-drafted chat replies sound like you; the style is built only from your own sent messages, and you can view, edit, or delete it at any time (off by default; your administrator can allow it).
- **Follow-up reminders.** When an agent promises a follow-up on a call ("I'll call you back Friday"), they get a reminder when it is due and a nudge if it goes overdue; the promise also shows on the customer's timeline.
- **Multi-party video calls.** Everyone in a merged call can turn their camera on and be seen by the whole group, not just two people at a time.
- **Saved credentials.** Save each provider's key, service account or login once and pick it wherever it is needed, with "+ Create new" right in the form (Admin, Saved credentials): AI, storage, backups, integrations and CRMs, SMS and messaging channels, SIP trunks, e-mail, single sign-on, Duo, LDAP, Jira, door phones and more. A credential in use cannot be deleted, and "Used by" shows where it is used.

#### Improved

- Video calls show an improved ongoing-call banner, and merging two calls together works more reliably.
- A third person can now join an already-merged call instead of only ever starting a new two-party one.
- On a tablet or large foldable screen, the app now shows a list and its details side by side instead of stretching the phone layout.
- The app shows a preview card before an outbound campaign call connects, so the agent sees who they are about to talk to.
- AI provider setup: Google's Gemini can now sign in with a service account, and "Test connection" shows exactly what was sent and received.
- Integration setup forms show clearer field descriptions and no longer prompt your browser to autofill saved passwords into settings fields.
- Failing integrations are now checked automatically and raise an alert instead of failing silently.
- Sending photos, videos, camera shots and voice notes inline now works the same way over SMS as it already does in team chat.
- A failed integration install now cleans up after itself properly instead of leaving stray leftovers behind.
- Swipe left/right or long-press a row in Calls or People for quick actions, instead of only opening the row.
- People working away from the office can set their own 911 address in the app, so a 911 call made from home sends the right location.
- AI assistants connected to MonoPbx over MCP can now read a customer's full timeline in one step: calls with summaries, messages, open promises and the AI memory.
- When the other person turns their camera on during a call, you are asked whether to turn yours on too, and while someone's camera is off you see their photo or initials and name instead of a black square.
- Adding a user in the admin console now suggests the next free extension number and can create the user and their extension in one step.
- The call-flow builder now supports arithmetic, a "once per caller" throttle, waiting until a flow is open, dedicated error paths, triggering a flow from an integration event, and a node that can call any connected integration's own action.

#### Fixed

- Fixed a bug where recovering from a weak connection could leave the "can't reach this phone" banner stuck even after the line had recovered.
- Fixed company-directory lookups (LDAP) when the directory server sits behind a certificate-checking proxy.
- Fixed broken home-screen widgets on Android.
- Fixed several Push-to-Talk and Apple Watch issues: talking after a call ends, Wi-Fi and ringing glitches, and watch navigation.
- Fixed a crash that could happen when hanging up a video call.
- Fixed CRM connections sometimes reporting a permanent failure for what was really a temporary one.
- Fixed Apple Watch message conversations that could not be opened.
- Fixed calls not actually ringing a phone that was asleep when it was pulled to, or transferred to it.
- Fixed a backup-restore issue and verified the restore process end to end on a fresh server.
- Fixed a bug where receiving a long text message split into several parts could end up garbled.
- Notifications for photos, videos, voice messages, files, locations and GIFs now show a clear label such as "Photo" or "Location" instead of raw message data or a map link (iPhone, Android and Apple Watch), and the Messages list shows the same labels for the last message.
- Fixed a silenced sender's SMS reply still reaching the shared inbox.
- Fixed the trunk-approval page in the admin console, which had no way to actually approve an allow-list entry.
- Fixed a layout bug in the Google Meet and Google Chat marketplace setup forms, and a field that could get the admin's own email address autofilled into it by mistake.
- Fixed 4 call-routing bugs: a dead-end instead of an office-hours fallback, an unpublished call flow still answering calls, a queue-overflow edge case, and calls from click-to-call being double-counted against the toll guard.

#### Security

- Security fixes (critical): a private-network component could accept connections from untrusted sources. Update soon.
- Security fixes (high): under specific conditions, one company's eSIM activation details could be read by another company. Update soon.
- Security fixes (medium): the AI provider connection test could show a sensitive token in its diagnostic output. Update soon.

### 1.0.0+20261124034337.6b8033b (2026-11-23)

Desk phones and DECT bases that place calls with sound, the company phone directory on more phones, voicemail prompts that always play, faster push-to-talk, stickers in team chat and a quicker start for new companies.

#### New

- **Push-to-talk talk notifications.** When someone talks on a channel you belong to but have not joined, MonoPhone shows "is talking" with a Join button; Join plays the rest of the live transmission. Notifications are limited to one every two minutes per channel, follow Do not disturb and can be turned off for each channel.
- **Every device hears push-to-talk.** All devices of the same extension now hear live push-to-talk audio and get its notifications; only the device that is talking is left out.
- **Quick push-to-talk channels.** Switch channels from the push-to-talk pill on the Keypad, keep up to three favourite channels as chips, and start a private channel with one or more colleagues from People. Favourites come first in the iPhone widget channel picker and on Apple Watch.
- **Online members in push-to-talk.** The channel page and the Keypad pill show who is online.
- **Starter examples for new companies.** A new company can start with ready-made examples: four extensions, a sales ring group, a support queue, office hours with a holiday, a main menu and call flows, all marked "(example)". Choose it in the setup wizard or when you create a company; existing companies add them from System, Setup guide. Examples use no licence seats and never touch your trunks or numbers.
- **AI and GIF steps in the setup wizard.** Optional steps set up an AI provider from a list of presets (with where to get a key and a key test) and GIF search with a GIPHY key. Admin, AI, Add provider offers the same presets, and Test key now works for every provider kind, including speech services.
- **Stickers in team chat.** A sticker button in the MonoPhone message field opens a panel with GIFs and Stickers tabs: favourites, recently sent stickers, your own stickers made from photos, and GIPHY stickers when GIF search is on. Favourites and your own stickers follow you on every device. Stickers show without a bubble, and the web chat now shows GIFs and stickers too.
- **Find desk phones (administrators).** Administrators can use MonoPhone on a phone, tablet or computer to find desk phones on the local network and provision one to a new or existing extension in one step. Discovered phones also appear in the console (Admin, Devices) with Provision to extension.
- **Company phone directory on DECT bases.** Yealink W-series and Gigaset N670/N870 bases now receive the company phone directory (LDAP), so handsets can search colleagues.
- **RSA certificate for older phones.** Next to each automatic (Let's Encrypt) certificate the PBX now also obtains an RSA certificate of the same name and gives it to older phones that cannot use the modern certificate, for the web, secure SIP and the phone directory. Admin, Certificates shows both.

#### Improved

- **Media encryption is optional on every desk phone.** Provisioned phones of all vendors offer encrypted media (SRTP) but still accept calls without it, on every transport; only the restricted-network profile requires it.
- **Phone directory on every model.** Every desk phone model with a directory setting receives the company phone directory when it is on, and DECT bases such as the Yealink W52P get the right server names on every account.
- **Phone directory diagnostics.** Failed secure directory (LDAPS) connections and sign-ins now appear in the phone's provisioning log and in the TLS failures view, with a hint about what the phone could not accept.
- **Key rotation** now also re-encrypts the TR-069 and phone directory passwords.
- **Live location** tells MonoPhone how long to wait when updates are sent too fast.
- **Live captions in MonoPhone** have a new card: the newest words on top and always visible above the call controls, phrases grouped by speaker, adjustable text size, and Copy, Summarise and Key points in one menu.
- **MonoPhone call readiness** follows the line, so "Calls can't reach this phone" no longer stays on screen after the line is ready.

#### Fixed

- **Yealink desk phones and DECT handsets (for example the W60B) ended calls with "Error (Media)".** The provisioning file now writes codec settings in the form current Yealink firmware expects. Htek, Fanvil and Cisco codec and encryption settings were corrected too, and Grandstream, Snom, Poly and the other vendors were checked.
- **Voicemail (`*86`) could fail because prompts were missing.** The voice prompts now ship with the media service, are checked at start and fall back to English when a language is missing.
- **Push-to-talk on iPhone and Mac.** Your voice now reaches the channel, and iPhone receives and plays transmissions. The priority mark is no longer shown as a warning.
- **Live location** keeps updating on iPhone when you stand still and keeps sending on Android.
- **Live captions** now hide when you turn them off, and on-device captions no longer show "Reconnecting".

### 1.0.0+20261123195331.d6234b4 (2026-11-23)

Calls from DECT bases such as the Yealink W60B, an easier push-to-talk pill in MonoPhone and a tidier desk phones page.

#### Improved

- **Leave push-to-talk from the Keypad.** When you are in a push-to-talk channel, the pill on the MonoPhone Keypad has a Leave button next to the channel name.
- **Quieter push-to-talk channel page.** Past voice messages are hidden by default; Show recent messages opens them, and MonoPhone remembers your choice for each channel.
- **Revealing phone credentials** in Devices no longer asks you to sign in again. The permission to see device secrets decides who can reveal them; every reveal is still recorded in the audit log.
- **Phone address always available.** Administrators allowed to see device secrets find the phone's provisioning address, with a Copy button and its login when one is needed, in the phone's settings on the desk phones page and in Reveal credentials, for every provisioned phone. Others are offered Regenerate to get a new address.
- **Desk phones page.** The desk phone time and codec settings and the vendor redirect servers now sit in a collapsed Advanced section, which remembers whether you opened it.
- **Yealink phones behind NAT.** Provisioned Yealink desk phones and DECT bases now turn on rport, and DECT handsets also send a NAT keep-alive, so calls keep working behind routers.

#### Fixed

- **Some desk phones and DECT bases (for example the Yealink W60B) registered but could not place calls.** Calls stayed on "calling" with no sound because the phone did not answer the call sign-in request. These phones now get a sign-in request they understand.
- **Click-to-call** no longer sends an extra update to your own phone once the other party is connected.

### 1.0.0+20261123104026.20d5c26 (2026-11-23)

Much wider desk and DECT phone support with a phone directory, remote management and many new phone features, Twilio-compatible call scripts, custom AI prompts, business locations and a dispatchable location for 911 and 112 calls. **Upgrade note:** the phone directory is now on by default. If your desk phones use it, allow 636/tcp (LDAPS) from the phones' networks to the server.

#### New

- **Every Yealink desk family and the W-series DECT kits.** Provisioning recognises all current Yealink desk phones (including expansion modules) and the W-series DECT bases and handsets such as the W60B, with the right time zone and daylight saving time and the base's web login.
- **Every current Grandstream family.** GXP, GRP, GXV, WP, the DP75x DECT bases and the HT analogue adapters are provisioned with time zone, language, codecs, line keys and the phone book.
- **More phone vendors.** New templates for Gigaset Pro DECT (N510, N670, N870), Cisco IP DECT 110/210, Panasonic, Mitel, Alcatel-Lucent Enterprise, Akuvox and Avaya J100.
- **A unique web password for every phone.** Each provisioned phone gets its own web page password instead of a shared default.
- **Reveal credentials.** Devices has a Reveal credentials action for the SIP account, the phone web page and the phone directory, protected by a fresh sign-in check.
- **Phone directory on desk phones.** A read-only company directory (LDAP over TLS) is provisioned on desk phones and is on by default. Work e-mail addresses stay hidden from phones unless you switch them on.
- **Remote phone management (TR-069).** A company switch (off by default) lets MonoPbx manage supporting phones remotely: status, parameters, reboot and resync actions, bulk actions and firmware jobs.
- **Re-enrolment after a factory reset.** A phone that was reset to factory settings waits in a re-enrolment queue so an administrator can hand it its configuration again.
- **Phone-screen apps.** Desk phones with an XML browser get MonoPbx apps on the phone screen, reachable from a free line key.
- **Voicemail key and message lamp everywhere.** The voicemail key and the message waiting lamp work on every supported desk phone and DECT handset, including phones that never subscribe for message alerts.
- **Texts between phones.** Desk and DECT phones can text each other, and their texts reach MonoPhone chat and SMS.
- **Do not disturb and forwarding stay in sync** between the phone and MonoPbx, and forward dial codes work from desk phones.
- **More desk phone features:** the connected caller's name after a transfer, distinctive ring tones, BLF pickup, a record key, keep-alive for phones behind NAT, intercom auto-answer, a second registrar for failover, the company certificate authority, and Opus as an opt-in codec.
- **Twilio-compatible call scripts.** Calls created through the Twilio-compatible API can run TwiML, including live updates, status callbacks, Dial actions, Say voices and remote Play media. Compiled flows keep their prompts in the prompt library.
- **Custom AI prompts.** Tailor the instructions for AI answers per company, feature and channel, with a preview.
- **AI answers on delivery orders.** Customers writing about a delivery order can get an AI reply in the order thread.
- **Business locations on calls.** Inbound calls are tagged with the business location of the number that was called.
- **911 and 112 calls with a dispatchable location.** Calls to 911, 112 and other public safety numbers carry the caller's registered location to trunks that support it, and administrators are alerted when a location is missing.
- **Call quality thresholds** are now a company setting.
- **Callback order.** Queue callbacks can call the agent first or the customer first; customer first plays a short announcement while the agent is connected.
- **Push-to-talk on the Keypad.** MonoPhone shows a push-to-talk pill on the Keypad for quick access to your channels.

#### Improved

- **Smart callback:** a "yes" reply on WhatsApp books the callback at any step of the flow.
- **Click-to-call** keeps the audio path of your device when the call is answered.
- **Call supervision** (listen, whisper, barge) continues after a server restart.
- **CRM and Jira call logs** include a link to the recording in the console.
- **The browser extension** refreshes order cards when a shop order changes.
- **Clinic integrations** use one set of safety rules that cannot be edited away.
- **Fanvil, Snom, Poly, Cisco and Htek** provisioning was checked again, with better model detection and resync.
- **Test builds of MonoPhone** receive calls through their own push channel.
- **Voice fraud protection** now also e-mails the account owner when voice is stopped.

#### Fixed

- **Provisioning behind the HTTPS front** no longer refuses phones as plain HTTP.
- **Apple Watch push-to-talk** wakes correctly for listening, and the call label no longer clips.
- **Links on the error code pages** open the right pages.

#### Security

- Security improvements (medium): each phone has its own web password, phone credentials are shown only after a fresh sign-in check, and queue callbacks have per-number and per-hour limits with alerts.

### 1.0.0+20261121164815.3918fe8 (2026-11-21)

Simpler MonoPbx Voice packs, reliable push-to-talk with new widgets, messages and calls on Apple Watch, a monthly transcription quota and update settings for every install.

#### New

- **MonoPbx Voice packs, no pay as you go.** Choose the regional minute packs you need as a checklist, in any combination; each pack can be held once. The console (Numbers, MonoPbx Voice, Plan and usage), the account page and the pricing calculator show the ticked packs and their total. Calls to destinations that no pack covers, or after a pack's minutes are used up, are refused with a short announcement instead of being charged. Removing a pack stops it at the end of the current period, with no refund.
- **Push-to-talk widgets.** Add a push-to-talk widget to the iPhone Home Screen for one channel or several, with a Talk button per channel, the member count and who is talking. Apple Watch has push-to-talk complications and a Smart Stack widget that open the channel directly.
- **Messages on Apple Watch.** Read your chats with unread badges, see photos and the first page of PDF files, play and record voice notes, reply with dictation, Scribble, emoji or quick replies, react and start a new chat. Chat notifications on the watch offer Reply, thumbs-up and Mark read.
- **Calls on Apple Watch.** Search people by name or extension and call them, call back from the watch, and see whether a call goes through the watch or the iPhone.
- **Push-to-talk on Apple Watch over mobile data.** A watch with mobile data or Wi-Fi can use push-to-talk without the iPhone nearby. It is woken for new talk and shows its connection (Wi-Fi, mobile data or via iPhone) and reconnects on its own.
- **Monthly transcription quota.** Set a monthly limit of transcription minutes for the company in Admin, AI, Transcription. Recordings, voicemail, voice notes and live captions count towards it. Administrators are warned at 80 % and mailed at 100 %; new transcriptions then wait until the next month or a higher limit, and nothing is deleted. Admin, AI budgets shows the use per source.
- **Speaker labels for mono recordings.** An optional company setting labels the speakers in transcripts of mono recordings.
- **Update check settings for every install.** Admin, Updates, Update check settings now works on every kind of install: switch the update check on or off and choose the channel, stored per install. Settings fixed in the server environment are shown as locked.

#### Improved

- **Selecting messages in MonoPhone** works like in common messengers: a long press selects a message, taps add more messages, files, photos and voice notes, and the bar offers Forward, Copy, Delete and Share. With one message selected you also get Reply, Pin, reactions and Info. In the console, Forward starts the same selection.
- **Sharing to MonoPhone on iPhone** suggests your recent chats in the share sheet, and you can send a share to up to ten chats or people at once. Files are uploaded once; a chat that could not receive the share is named with a retry. Android has the same multi-chat share screen.
- **Voicemail transcripts** count towards the new transcription quota, so transcription costs stay predictable.
- **Call readiness** in MonoPhone now simply says whether push notifications are Working or Not working, with tips under "Calls not ringing?".
- **MonoPhone on macOS** uses the system glass look on macOS 26.
- **Fraud protection for MonoPbx Voice** stops voice for the company at once when unusual calling is detected and alerts your provider, who can resume it.

#### Fixed

- **Push-to-talk** no longer stays on "Connecting…" after joining a channel. A channel that cannot be reached shows the reason and a Try again button, Leave works at any time, and a channel you left shows Join.
- **Apple Watch** no longer breaks the line of a held call row on the larger watch sizes.

#### Security

- Security fixes (medium): AI catalogue updates are accepted only when they are signed with a trusted key, and unsigned catalogues are refused.

### 1.0.0+20261121064912.93f668d (2026-11-21)

Voicemail on by default, bringing your own numbers from the account page, clearer console pages, and more reliable call readiness and licence check-ins.

#### New

- **Voicemail on by default.** New extensions get a personal mailbox automatically, whether they are added in the console, by CSV import, by user provisioning, by single sign-on or by configuration as code. Administrators can still switch this off in Admin, Voicemail defaults. Companies that never changed this setting have it turned on with the update. Existing extensions keep what they have.
- **Turn on voicemail in the console.** The extension page and the user page have a Voicemail card: turn voicemail on, switch it off again, set e-mail delivery, retention and the message limit, reset the PIN and manage greetings.
- **Turn on voicemail for many extensions at once.** Select users or extensions and choose Turn on voicemail, or use Admin, Voicemail defaults, "Create mailboxes for existing extensions without one". The console shows the count first, then the progress, and reports what was created.
- **Bring a number.** Request to move your existing numbers to MonoPbx Voice from the account page: enter the numbers and the current provider's details, upload the signed authorisation and an optional bill, and follow the request's status. Available when MonoPbx Voice is enabled by your provider.
- **Cancel a number port request.** Cancel a port request from the account page or from the console (Numbers, MonoPbx Voice, Port requests) while it can still be withdrawn. Requests already sent to the carrier show "Cancellation requested" until the carrier confirms.
- **MonoPbx Cloud server sizing.** Cloud servers show their size and recent use of memory, disk and load, with advice when the server is getting full and a one-click request for a larger server where the provider supports it.

#### Improved

- **Turning MonoPbx Voice off** now also stops your minute bundles from renewing at the end of the current period. There is no refund for the running period.
- **MonoPbx Cloud backups** start at staggered times so that cloud servers do not all back up in the same minute, and a server that has not received its backup plan gets it again automatically.
- **Audit log** shows the names of people, extensions, devices and API keys instead of identifiers, with shorter times and all filters in the filter bar.
- **User search** in the console finds users by name in either order, e-mail address or extension number.
- **Live calls** shows a clear message when no calls are in progress.
- **Status** buttons are at the top of your settings page, and the inbox uses the same filter bar as other pages.
- **Voicemail settings in MonoPhone** are always reachable from Calls, Voicemail. If you have no mailbox yet, the app explains this and lets you, or asks your administrator to, turn voicemail on.
- **MonoPhone** offers a ringtone choice on iOS and Android and shows the caller's name and company on incoming calls.

#### Fixed

- **Call readiness** in MonoPhone no longer keeps showing an old push service error after the service has recovered, and the wake-up rate now counts calls that reached the phone over its live connection.
- **Licence check-ins** keep working after the licence service is restored from a backup. Servers are no longer mistaken for copies of another server in that case.

### 1.0.0+20261121015022.0e64a05 (2026-11-21)

Forwarding in chat, a default push-to-talk channel, easier MonoPhone sign-in for users, voicemail settings in the app, better live captions, and subscriptions you can see and manage in one place.

#### New

- **Chat: select and forward.** Select several messages and forward them to other chats or straight to a colleague, in MonoPhone and the console. Order and attachments are kept and each message shows "Forwarded". Live locations cannot be forwarded, because they belong to the person sharing them.
- **Push-to-talk channel "Everyone".** Every company gets a default push-to-talk channel with everyone who has an extension, joined automatically on their devices. People who join or leave the company join or leave the channel.
- **Push-to-talk channels in the console.** Create and manage channels and their members in Admin, Messaging, Push-to-talk.
- **Add the MonoPhone app from the extension page.** Send a sign-in link or show a QR code for the extension. No MAC address, no new device and no new SIP password are needed.
- **Voicemail settings in MonoPhone.** Calls, Voicemail now opens your greetings, voicemail PIN, e-mail delivery and transcription settings directly.
- **Favourites in your order.** Drag favourites into the order you want in People, Favourites. The order is shared with MonoPhone and your other devices.
- **Alert e-mails.** Toll-fraud, spending and MonoPbx Voice alerts can be e-mailed to administrators who opt in, in their own language, with a limit on how often they are sent.
- **Subscriptions and billing.** See your running subscriptions, renewals and payments in the console and the account portal. Prices shown include tax.
- **MonoPbx Voice.** Available when enabled by your provider. New permissions for the voice plan and for numbers, a switch to turn the service on or off, one payment card shared with your licence, and requests to bring your own numbers (number porting).
- **MonoPbx Cloud backups.** Cloud servers back up to cloud storage without any storage key on the server. An administrator can show the backup key to keep it safe.
- **MMS files.** Incoming MMS pictures can be received with a per-provider application key, and files sent over SMPP arrive as text with a download link that expires.
- **Liquid Glass on iOS 26.** MonoPhone uses the system's glass look for its tab bar and toolbars on iOS 26.
- **Google AI example.** The AI setup guide now shows how to use Gemini and Google Cloud Speech.

#### Improved

- **Live captions** remember your language, start faster and recover more reliably after network changes.
- **Chat videos** start playing at once while they load, and round video notes can be turned into text.
- **Live location sharing** updates every 10 to 30 seconds, can be stopped from the Android notification, and stops when you sign out. The console shows a read-only card.
- **Sign-in links** show "Signing you in..." while the app or console finishes signing in.
- **MonoPhone design.** Me, the four tabs, call screens, people, messages and sign-in follow the new design more closely. Hints under settings are never cut off in long languages.
- **Colours.** Busy and Do not disturb are shown in amber, not red. Green and red are used only for calls and hanging up, in the app and the console.
- **SIP domains.** Each SIP account belongs to one domain, which is also its sign-in realm, so phones on your own SIP domain register cleanly.
- **AI assistant tools** can read more of your settings, and company-wide limits and confirmation steps protect changes.

#### Fixed

- **Licence check after a restart.** A server that restarts no longer risks being reported as running on another server.
- **Language of system messages.** Security notices and announcements in Messages show in each reader's language.
- **Admin menu on foldable iPhones.** The Admin and Supervisor menu now lays out correctly on both screens and in every hinge position.

#### Security

- Security fixes (high): sign-in protection for connected AI assistants was strengthened, and changes made through them now require the latest version of a setting. Update soon.

### 1.0.0+20261120021735.33f9626 (2026-11-20)

Much richer team chat in MonoPhone, MonoPhone that keeps working offline, redesigned Admin and Supervisor screens, and MonoPbx Voice and Cloud plans you can manage and pay for in the console and the account portal.

#### New

- **MonoPhone works offline.** Recent chats, contacts and call history are kept in an encrypted cache on the phone, so you can read them without a connection. Messages you write while offline wait in an outbox and are sent when the connection returns. A slim strip at the top shows when you are offline.
- **Chat: voice note transcripts.** Voice notes in chats, text messages and channels can be turned into text, on demand or automatically when your administrator enables it.
- **Chat: who reacted.** Each person has one reaction per message, and you can see who reacted with which emoji.
- **Chat: pins, edits and search.** Pin up to three messages in a conversation, edit your own message for 15 minutes (earlier versions are kept in the history), and search inside a chat or across all chats, with highlighted matches. Long messages are supported.
- **Chat: drafts.** An unsent message is kept per chat, and the Messages list shows "Draft:" next to it.
- **Chat: video messages and round video notes.** Send video clips (MP4 or MOV) with a preview picture, or tap the microphone button to switch to the camera and record a round video note that plays in place.
- **Chat: live location.** Share your live location for 15 minutes, 1 hour or 8 hours. The card shows a moving pin and the time left, and you can stop sharing at any time.
- **Chat: street maps and documents.** Shared places open on a street map, and documents show inside the conversation with a "Save to Google Drive" option.
- **Share into MonoPhone from other apps.** Use Share in another app and pick MonoPhone to send text, photos, videos, audio and documents to a chat or a colleague, with a progress indicator and a retry for each file.
- **GIFs and stickers.** Teams can send GIFs and stickers from the company's own GIPHY key. This is off by default: an administrator turns it on and enters the key in Admin, Settings, Company, GIFs and stickers, and can choose the content rating.
- **WhatsApp-like conversations.** Chats, texts and the inbox share one familiar conversation layout in the app and, at phone width, in the web console.
- **MonoPbx Voice: Plan & usage and Numbers.** Available when enabled by your provider. See your minutes bundle and usage, buy minutes and phone numbers, and choose monthly or annual billing, in the console and in the account portal (Voice and numbers). Bundles have a monthly minutes allowance. After it is used, pay-as-you-go rates apply or calls are refused, depending on your setting.
- **New pricing calculator.** Choose Cloud or Self-hosted, then users or simultaneous calls, a minutes bundle, phone numbers, and monthly or annual billing, and see the price before you buy.
- **MonoPbx Cloud: annual billing.** Pay for a year at once at a lower price than twelve monthly payments, chosen when you create the cloud server.
- **Open console from your account.** A button in the account portal signs you in to the console of your server.
- **Admin and Supervisor in MonoPhone.** Every Admin and Supervisor screen now follows one page layout, so lists, filters and actions are in the same place everywhere.
- **Wear OS call controls.** Hold, transfer, call waiting, swap and keypad on the watch, and numbers shown in phone format.

#### Improved

- **Calmer app feedback.** MonoPhone shows one short message above the tab bar and one status strip instead of many hints. The keypad no longer shows line buttons.
- **People.** Favourites tab and a details page for each person in the app and the console.
- **My status in the console** looks like the one in the app, and the trial notice takes less room.
- **Calls from the console** start on the browser phone, or ask which device to call from, instead of ringing all your devices. Home and Admin are easier to use at phone width.
- **Web phone** keypad and call screen follow the MonoPhone design.
- **Version and build** are shown in What's new and in the app's About page.
- **Licence checkout** shows one clear payment result and returns to the same tab.
- **Cloud servers** can run on Google Cloud, with backups, monitoring and a staged update channel.
- **Cancellations.** Cancellations take effect at the end of the paid period; unused minutes don't carry over.

#### Fixed

- **Translations.** Several texts in the console and the app were corrected in all supported languages.
- **MonoPhone connection on restricted networks.** Secure connections that do not announce a protocol now reach the website normally, and sharing the secure port with other services is optional.

### 1.0.0+20261119052924.36e9e95 (2026-11-19)

Updates from the console now bring the whole release, not only the new software images.

#### Improved

- **Complete updates from the console.** Updating from the console now also installs the release's server tools and configuration files, not only the new images. Your settings and your own files are kept, the download is checked before anything changes, and a failed step puts the previous version back. Fixes that live in the server configuration now reach every server through a normal update.
- **Disk space after updating.** The first update from the console now also applies the 7-day limit for the analytics database's internal diagnostic logs on servers installed earlier, and clears old ones before checking free space.

#### Fixed

- **Calls between desk phones and the web phone** are covered by stronger automatic checks of the audio in both directions.

### 1.0.0+20261119042855.8db9720 (2026-11-18)

A redesigned MonoPhone app and web console, SIP that works on restricted networks, more control over the call assistant, new automation steps for CRM, WhatsApp and calendars, and safer editing in the API.

#### New

- **A redesigned MonoPhone app.** The app now has four tabs: **Calls**, **Messages**, **People** and **Keypad**. Calls and voicemail share one list (All, Missed, Voicemail), People holds your team, the company phonebook and your own contacts with favourites and a VIP switch, and your photo at the top opens **Me**, where every personal setting is grouped by what you want to do. Phone numbers are written the way people in your country write them.
- **A new call screen.** A waiting or held call stays visible at the top, the controls sit in a tidy grid, a small icon shows the connection quality, and tablets show the caller's card beside the call.
- **Call assistant roll-out.** Turn the assistant on for a department or the whole company (Admin, Call assistant), optionally so people cannot switch it off. Each person gets a notification when their assistant is turned on. The console also has a shared assistants page, editable rules under My assistant and a "Screen with AI first" option on ring groups.
- **Call assistant on your phone.** A call assistant widget shows whether the assistant is on, paused or out of budget (iPhone Home Screen and Lock Screen, Android home screen). On iPhone the live screening banner is driven by the server, and a Focus filter can switch the assistant mode while a Focus is on.
- **AI budgets page.** Set spending limits for AI use in one place (Admin, AI, AI budgets).
- **More automation steps.** WhatsApp messages can be free text inside the 24-hour window, with a template as fallback. Kommo, Bitrix24 and Odoo can create contacts, leads and tasks and update deals. Automations can use the AI assistants' Google and Microsoft 365 calendars. Click-to-call can ring a group or queue first.
- **More caller languages.** The assistant follows callers in 28 more common languages.
- **Instagram and Apple Messages for Business.** Both are now described in the guides, and Apple Messages connects through your messaging provider.
- **A new web console.** One sidebar replaces the top bar, the long More menu and the separate admin menu. **Home**, **Calls**, **Messages** and **People** are the same four places as in the app, and **Me** (your name at the bottom of the sidebar) holds your personal settings. Press **Ctrl K** (Cmd K on a Mac) to find any page, person, queue or ring group and jump to it. On phones the sidebar becomes a tab bar with a Keypad tab.
- **Home shows what needs you.** Missed calls grouped by caller with Call back, new voicemail with a transcript line, unread team chats and customer conversations, plus today's numbers, favourites and your queues.
- **Calls, Messages and People are one list each.** Call history, voicemail and recordings share one Calls list with a detail panel; team chat, customer conversations, SMS and fax share Messages; the directory, your team, contacts and customers share People. Old addresses open the new pages.
- **A redesigned web phone.** The phone is docked at the right edge of the page (it collapses to a thin strip, and becomes a sheet or full screen on small windows). One search finds colleagues, contacts, the company phonebook, queues and groups. An incoming call shows a card on any page, and the call screen has a waiting-call card, a held-call row, a call-quality icon and a tidy control grid, like the app.
- **The admin console in eight sections.** Overview, People and devices, Numbers and trunks, Call handling, Contact centre, Messaging, AI, Monitoring and reports, and Settings, with at most seven entries each. Related pages are tabs of one page. Every old address still works. Call flows (menus, call flows, automations and personal flows) are one list with a Type filter.
- **An admin status board.** The Overview shows live tiles (calls now, agents, queue waits, phones online, trunks, licence seats), **Needs attention** with a Fix button that opens the exact page, **Live now**, calls per hour against the same weekday last week, and recent changes with who made them.
- **Standard lists and a Save bar.** Lists across the admin console share one look: live search, filter chips kept in the address, sortable columns, a "..." menu on each row, bulk actions, Show more, and cards on phones. Settings pages share a sticky **Save bar** that shows unsaved changes.
- **Restricted networks.** Desk phones on networks that block or break SIP can register with **SIP over TLS on port 443**, shared with the web console, or through the **built-in VPN** with a certificate per phone. Switch either on or off in the console (Admin, Restricted networks), run the built-in checks, and choose the network path per device; provisioning profiles are included for all supported desk phone brands.
- **Widgets and Live Activities.** MonoPhone has widgets for favourites, missed calls, voicemail, your status (one tap for Do not disturb), the call assistant and, for supervisors, the live queue, on iPhone and Android. iPhone adds Lock Screen versions, an administrator widget and Live Activities for a call in progress and for call screening. Widget names and labels follow the language of the phone.
- **eSIM in MonoPhone.** My eSIMs (Settings) shows when each eSIM was last seen, lets you switch mobile data on or off for sponsored eSIMs, and a notification opens My eSIMs straight away when an administrator makes an eSIM ready to install.
- **MonoPhone extras.** Connect your Google account from the app (Me, Account), import and export the company phonebook as CSV with a preview, and on Android show messages in your language and summarise a recorded call, both on the phone itself.
- **Video and screen-share links for customers.** From the phone panel (More, Video link) or a conversation, send a customer a link by SMS, in the conversation or by e-mail. The customer opens it in a browser with no app and no account, agrees to the notice, and talks face to face or shares their screen. The agent can record the session only with the customer's consent. Links expire after 30 minutes by default and a session lasts at most four hours.
- **Website widget with an AI button.** On a live chat channel routed to an AI agent, visitors get an AI button, and the host page is told when it opens, a message is sent and a reply arrives (never the text). New per-channel protection: hCaptcha or Turnstile, a visitor address read through your trusted proxies, and a chat transcript mailed only when the visitor asks.
- **Extension sign-in for every user.** The click-to-call browser extension now signs in with single sign-on for any user, not only roles that control other people's calls; it can only place calls from your own extension.
- **Pictures in text messages.** MMS pictures show in the console and in MonoPhone, and are kept with the conversation.
- **Apple Watch transfers and call waiting.** The watch app can transfer a call (blind or attended), handle a second call (answer and hold the first, swap, end), and reports call quality.
- **More integrations.** Zendesk and ServiceNow connect with sign-in instead of pasted tokens. Calendly and a second booking tool, ServiceTitan, Jobber, Zendesk, Freshdesk and ServiceNow events reach automations, the call assistant's own bookings raise appointment events, and a field-service job can give the number to call. Kommo and Bitrix24 log calls (with the recording link) and show e-mail, phone and company in the pop-up.
- **Company SIEM export and lead list.** A company can send its audit events to its own SIEM, with a health check and a dropped-events alert. Real-estate and clinic leads have their own list under Admin, Integrations.
- **More telephony.** A silenced number routed to a ring group goes to the group's no-answer destination without ringing. Queues skip agents in Do not disturb unless the caller is a VIP, and callback numbers are checked against the do-not-call lists before every attempt. Callers refused for the simultaneous-call limit hear a spoken message. A media session that loses its port is moved to a new one in a live call. Hot-desk and conference prompts have audio in all nine languages, and IVR input hand-offs can send headers and map the answer.
- **More messaging.** Meta channel tokens are watched and an alert appears seven days before they expire. Template messages can be sent again after the 24-hour window. Chinese, Japanese and Thai conversation search finds whole words. A reached SMS cap also notifies administrators on their phones. Call keypad shortcuts (send a digit while on a call) can be chosen in the web console and in MonoPhone.
- **Platform.** Terraform can read a device's SIP credentials without keeping them in state, the PBX answers the relay's proof-of-work request on enrolment, and a Helm chart and cloud image sources are included.
- **More for administrators.** Trunk forms control how inbound calls are identified (number, caller and host); queue pause, wrap-up and available times are kept for reports; an assistant's desk phone gets a key for each executive; Cisco phones follow the company language; exported recordings say whether the caller heard the recording notice; storage compliance holds now work on Google Cloud Storage and Azure Blob; and a language chosen in a call flow menu reaches live translation.
- **The console finished everywhere.** The **Calls** hub has more filters (direction, dates, number or extension, tag), one Export menu and a row menu (add contact, block, create a Jira issue, save or delete a recording). Call history, voicemail and recordings are standard lists with a player in the row. Chat has one search box and a "+" for a new chat, and the inbox shows one icon and one badge per conversation and opens the first conversation on wide screens. Contacts have an empty state with **Add contact** and **Import CSV**.
- **Supervisor control.** Listen, Whisper and Barge are one segmented control, and each agent's state is a pill with a Status menu.
- **Reports with tabs, tiles and a chart.** Extensions, Queues, Quality and Scheduled are tabs, with tiles for the period, a ranking chart, a totals row and a column picker.
- **Settings home with search.** Search finds pages, settings and their usual names, and each category lists its sections with **Open here** (the real form) or **Open full page**.
- **Numbers and trunks.** Numbers show **Where it rings**, with an empty state that offers **Add your first number**, and each trunk has a status card (state, latency and channel limit).
- **Agent login and logout codes moved to Dial codes** (Settings, Telephony). Queues links to the new place.
- **Toasts with Undo, a globe language menu and your photo on Me.** Short confirmations offer **Undo**, the sign-in page has a globe menu to choose the language, and the Me button shows your photo.
- **Upgrades help without a shell.** The Upgrades page explains how to update from the server's command line with a copy button and a link to the guide.
- **MonoPhone sign-in and forms.** First sign-in leads with **Scan QR code**. Forms have labels above fields and are grouped into sections, the Me page is reorganised by what you want to do, pages show skeleton placeholders while loading, there are new dialogs, the supervisor pages follow the redesign, and one icon set is used everywhere. Call assistant counters show on the assistant pages.
- **Redesigned Apple Watch and Wear OS apps.** Both have Calls (recent calls and voicemail, with All, Missed and Voicemail on Apple Watch), People, Keypad and Me. Numbers are formatted like on the phone, Me offers Available, Busy and Do not disturb, and "Ready" shows only when something needs fixing. Apple Watch shows a compact call-waiting card and a slim held-call row, and both watches follow larger text sizes.

#### Improved

- **Licence sign-up in the setup wizard is checked end to end.** Signing up, confirming your e-mail, signing in and receiving the trial licence with its end date are now tested automatically on every build, against a real licence service.
- **Console lists and forms everywhere.** Settings pages (Security, Recording, Logging, Transcription limits, Storage, Backups, Companies, AI settings, Integrations) share the sticky **Save bar**, and many more pages (Calling profiles, Door phones, Hotel, Hot desking, Park slots, Shared voicemail, Phonebook, Executives, Backups, Legal holds, Languages, Support, Export jobs, Partners, Companies, Device extras and others) use the shared list with search, filters, a "..." row menu, empty and error states, and cards on phones. Forms that sat beside a list now open in a dialog.
- **One page header and calmer status colours.** Every page uses the same heading, with its actions beside it. Status chips no longer use call-green or hang-up-red: enabled and failed states use the accent and warning colours.
- **Dark mode, phone width and readability.** Colours that stayed light in dark mode now follow the theme, dimmed hint text is easier to read, and filters, toolbars and forms no longer run off a phone screen in German or Russian.
- **Setup bar.** The set-up box on Overview is one line: steps done, progress, the next step and Continue setup.
- **Calmer colours and keypad in MonoPhone.** Green always means call, red means end or decline, and every switch uses the same accent colour. Lists show placeholders while loading and say clearly which list failed.
- **Readiness and forwarding.** Call readiness shows only what needs fixing. Forwarding has a quick set-up (ring my mobile too, voicemail after 20 seconds, forward everything).
- **Paging a group no longer rings members twice.** Members that answer join the page once.
- **Failed secure SIP connections** are now listed with the reason next to other unattributed failures, and incoming caller-certificate revocation lists are checked.
- **Safer concurrent editing in the API.** More settings now require the current version when you change them and refuse an out-of-date edit, and long lists are paged (see the API guide).
- **Media sessions survive a restart** of the media service, including call recordings.
- **Keyboard shortcuts.** `l`, `m` and `c` now open Calls, Messages and People. Custom bindings of shortcuts that no longer exist are reset to the defaults. Old console addresses (history, voicemail, recordings, chat, inbox, SMS) redirect to the new pages and keep their filters.
- **Clearer colours, names and numbers in the console.** Green is only for call and answer, red only for hang up, decline and missed. Phone numbers are written the way people in your country write them, names come before numbers, times are relative, and empty values show a dash instead of a raw placeholder. Loading lists show placeholders.
- **API conventions (for API users).** Changing a stored setting requires the current version in `If-Match` (the server answers 428 when it is missing and 412 when it is out of date) and returns a new `ETag`. More lists use cursor paging (`limit`, `cursor`, `next_cursor`), including music-on-hold playlists, Jira call-log entries and the new call groups list. If your integration edits settings or reads long lists, check the API guide. A new status board endpoint backs the Overview.
- **Notifications** show phone numbers grouped for every country, and a paged group keeps members that were woken by a push as listeners.
- **Assistant translation.** Each assistant can turn live translation of its phrases on or off, and translated phrases are cached per company. The call page can summarise a call on the phone from its transcript.
- **AI.** The WhatsApp confirmation template is checked when you save, and conversation search finds old segments without a database extension.
- **Standard lists and Save bars on every remaining page.** The last raw tables use the shared list, and the remaining settings forms use the sticky **Save bar**.
- **A distinct success colour.** Successful and enabled states use their own colour, separate from call-green.
- **A stricter, more accurate API description.** The API document now states the length, range and pattern limits the server enforces, and documents more responses (for example a 201 on first save and 429 on chat routes). For API users: optional query parameters are no longer nullable (a null used to be sent as the text "null"), and a storage destination requires a name.

#### Fixed

- **Disk filling up over time.** The analytics database kept its own internal diagnostic logs forever, which could fill a small server's disk and block upgrades. It now keeps them for 7 days, and an upgrade clears old ones before it checks for free space.
- **File dialogs closing.** Choosing a file again, or cancelling the file chooser, no longer closes the whole dialog (a second contacts import lost its dialog).
- **Saving the Company step of setup** was refused when the country also changed the time zone; it now saves.
- **Menus in lists** closed on their own right after being opened by an automated click or a small scroll; they stay open.
- **Waiting calls on the call screen** were drawn under the buttons on small phones; they are now always visible.
- **Installing a personal call-assistant template** for someone without an assistant no longer shows a misleading message.
- **Several setting pages** showed raw `undefined` or untranslated placeholders; they now show a dash or a clear message.
- **Failed secure SIP connections** are now kept for 30 days per company, so the list survives a restart.
- **Group paging** no longer drops a member that registers late after a push wake.
- **Call flow designer behind the docked phone.** At narrower window widths the canvas, palette and properties panel ran under the phone panel; the designer now adapts to its own width.
- **Setup wizard** no longer refuses the Company step on a fresh install, and the Extension step is covered by tests.
- **Searches containing a null character** returned a server error; they now answer with a clear validation error.
- **Partner routes** now answer errors in the same format as every other route.
- **Fax received label** showed a raw key instead of its name; it is translated in all nine languages.

#### Security

- Security fixes (low): the certificate of an incoming secure trunk call is now also checked for revocation (OCSP).
- Security fixes (low): the browser extension's sign-in no longer asks for control over other people's calls.
- Security fixes (low): video-link tokens are stored only as a hash, expire quickly and are rate limited, and a web chat widget can require a captcha.
- Security fixes (low): the e-mail library is updated to fix several published advisories (STARTTLS handling, message formatting and panics), and other dependencies are updated, including a web networking library.

### 1.0.0+20261117104623.86ed40b (2026-11-17)

Automations get a full designer, AI steps and ready-made templates; the AI call assistant reaches every app; setup, meetings, failover and the Android app are better.

#### New

- **Automations v2.** A new visual designer (Admin, Automations) with a palette of steps, typed forms, an expression editor and a trigger picker. New steps cover logic, approvals and notifications, messaging, integrations, calendar and data tables, and placing calls. Every automation keeps a run history and can be tested from the designer before it goes live.
- **AI steps and budgets.** Automations can use AI to read, summarise and write text and to make AI-driven calls. Set spending budgets so AI use stays within a limit you choose.
- **Template gallery.** 18 ready-made automations (Admin, Automations, Templates) install in a few clicks and can be exported and shared in the new template format.
- **AI call assistant and call screening.** The assistant answers and screens incoming calls and shows the caller's reason live. It is available in the MonoPhone app (a live screening screen, a Live Activity on iPhone, an Android notification and a screened calls history), on Apple Watch, the Mac and Windows apps and the web console. A "My assistant" card on the app home screen sets it up in three taps. Administrators control it with a company policy (Admin, Call assistant).
- **Guided setup, steps 5 to 18.** The setup guide now walks through the rest of a new installation, with ready templates, direct links to each page and hints for network and NAT settings.
- **Meetings and several click-to-call widgets.** Run meetings with your company's own keys, and create more than one click-to-call widget, each with its own target, number, opening hours, languages and analytics (Admin, Meetings and Widgets).
- **Legal hold and active/standby failover.** Place users or data under legal hold so nothing is deleted, across recordings, chats and call history. A standby server can take over automatically if the main one fails.
- **Customer timeline and AI agents that do work.** A single timeline shows every call, chat and note for a customer (Customers). AI agents can record outcomes, pause recording while card details are spoken, and prepare quotes.
- **Internet-down survival.** If the office internet connection drops, calls between local phones and over backup routes keep working. A new page shows the status and what to prepare.
- **Latin America and Mexico first.** Mexican numbers, language and common local providers are now the default starting point, and a migration assistant helps move from another system. New guides cover programmable voice and SMS.
- **Contact centre.** Agent scheduling, a preview dialer card, national do-not-call lists and consent tracking, and customer details shown to the agent when a call arrives.
- **Google Drive and Gmail in chats.** Share Drive files and email threads in chat conversations.
- **Push-to-talk on iPhone.** Push-to-talk now works through Apple's own framework, with iOS controls, more Shortcuts actions and Android quick tiles for push-to-talk and the call assistant.

#### Improved

- **Presence and door phones.** Custom statuses are shown correctly to other phones, door phones support digest sign-in, and the share of connections reserved for SIP is configurable.

#### Fixed

- **MonoPhone for Android no longer crashes when it is opened** on release builds.
- **Several wording fixes** in the console menus and in a few translated texts.

### 1.0.0+20261115224006.5ef8def (2026-11-15)

A corrective update: installs that took the morning update can update again, and one invitation now sets up several phones.

#### Fixed

- **Updating from this morning's version works again.** The previous update was refused on installs that had taken this morning's update ("the database is newer than the target"). Nothing was changed by the refused attempt; this update installs normally.
- **One invitation sets up up to 10 phones.** A setup QR code, link or code can now be used up to 10 times while it is valid; each use sets up its own device. Signing out on one phone no longer ends the invitation. Ending it is still possible: an administrator revokes it, the user is removed, or the user answers "That wasn't me". The console shows how many more devices the current invitation can set up, and an invitation used 10 times says so clearly.
- **Platform clean-ups** from the follow-up list, including storage export resume and setup preferences used across the console and the app.

### 1.0.0+20261115195754.33fcc19 (2026-11-15)

Export jobs to your own storage, Ask your PBX, proactive health warnings, push-to-talk channels, an AI call assistant, contact-center skills, quality reviews and surveys, reseller partners, eSIMs in MonoPhone and the console, on-device AI and a refreshed look in MonoPhone, and many fixes.

#### New

- **Export jobs.** Admin, Connections, Export jobs: copy recordings, voicemail, call history, team chat with its files, transcripts with AI summaries, SMS and channel messages, the audit log, faxes and reports to one of your storage destinations, once or on a schedule. Choose the folder and file names from templates, audio as WAV or Ogg Opus, tables as CSV, JSONL or Parquet, optionally compressed. Every file is checked after upload and each run leaves a manifest of what it wrote. Install-wide jobs are under Admin, System, Backups.
- **Call the customer of a delivery order.** In the inbox, Call customer on a delivery conversation calls the customer through the PBX, in the console and in MonoPhone.
- **Ask your PBX.** Contact center, Ask your PBX: ask about your calls in plain language and get the answer as numbers and a chart, with the question that ran shown. Save questions, pin them to the dashboard and have them mailed on a schedule. Department supervisors see only their own departments. Uses your company's own AI model.
- **Proactive health.** Logs, Health: early warnings for trunks that degrade or keep losing registration, disks filling fast, late backups and drops in call quality, each with what to do and one-click fixes where possible. The dashboard shows the three most important items; system administrators get an install-wide report.
- **Push-to-talk channels.** Channels for a list of people, a department or a team chat group, with talker, listener and supervisor roles, one speaker at a time, a talk limit, supervisor take-over and optional recordings. Members' phones are woken when someone talks. Talking from MonoPhone comes with the app update that supports it.
- **Push-to-talk voice notes in chat.** A finished push-to-talk message can be kept as a voice note in the channel's chat group, marked with the channel and time. Chat recordings show a live waveform while you record, and you can pick a place on the map to share.
- **AI call assistant.** When you do not answer within the set time, the assistant can take the call, ask the caller who they are and why they call, and then put them through with a whisper, take a voicemail, transfer to a colleague or block the call. VIPs, colleagues and your own devices skip it; an executive's human assistant is tried first. It is also a step in call flows. It follows the caller into nine languages, the disclosure line is optional, and Admin, AI, Usage shows the estimated cost per day.
- **Agent skills.** Calls and routing, Agent skills: named skills with levels per agent and skill requirements per queue, with a coverage report. Agents without a required skill are not rung.
- **Quality reviews.** Score calls by hand with the same scorecard as the AI, compare manual and AI scores per agent and week, run calibration sessions, and let agents read and acknowledge their own reviews.
- **Post-call surveys.** Calls and routing, Post-call surveys: send a short satisfaction or recommendation survey by text message after a queue call, answered on a simple page without sign-in. Results per survey, queue and agent, and alerts on low scores.
- **Wallboard and kiosk widgets.** Kiosk widgets with their own queues and service-level thresholds, and per-user widgets and team queues on the wallboard.
- **Reseller partners.** Admin, System, Companies, Partners: partners with their own portal to create and manage their companies within a seat allocation, with branding, a usage report and support access that the company approves, declines or revokes on its Support access page.
- **Company templates.** Admin, System, Companies, Templates: create a company, its first administrator and its whole starting setup from a versioned template in one step.
- **eSIMs for users.** MonoPhone Settings, My eSIMs and the console's My eSIMs show the eSIMs on your own extensions with the data left, and install one on the phone, by QR code or by activation code. Administrators assign eSIMs to users, send install links, issue them again or revoke them on the new eSIM assignments page.
- **Automation triggers and limits.** Automations can start from a live call trigger, from their own web address (webhook) or on a schedule, and can be run now by hand. Each company has limits on runs, and administrators are alerted when one is reached.
- **On-device AI in MonoPhone.** On supported iPhones and Android phones: summaries, suggested replies and Show in my language, with no text leaving the phone and no AI cost on the server.
- **Liquid Glass look in MonoPhone.** A floating glass tab bar and sheets on the newest iOS and macOS, a classic translucent bar on older iOS, an opaque version with Reduce Transparency, and a Material 3 look on Android.
- **Android contacts, files and watch.** Colleagues can appear in Android Contacts (Settings, off by default). Recordings, voicemail and chat files can be saved to Files. Wear OS shows presence and unread chats with quick replies, and an On a call widget is available on Android.
- **Company blocklist in MonoPhone.** Settings, Admin, Blocklist: view, add, change and remove the company's blocked numbers and prefixes from the phone.
- **Voice one-time codes and translation defaults.** One-time codes can be sent by a voice call that reads the code. AI, AI agents, Live translation sets default caller and agent languages per queue, optionally from the caller's country, and can speak the agent's translated sentences into the call. Transcripts can be read translated into your language.

#### Improved

- **Inbox attachments.** The console and MonoPhone say what each channel can send as a file, send other kinds as a link, and hide the file button where a channel takes neither. Videos in the MonoPhone inbox play full screen.
- **Jira issues from chat.** An issue created from a chat gets an AI summary when call summaries are switched on.
- **Console navigation.** Admin settings pages are gathered in one Settings area grouped by category (Company, Telephony, Users and security, Integrations, AI, Storage and compliance, System), with an All settings overview. A menu entry with sub-items now only folds and unfolds; its page is the first sub-item. Every page keeps its address.
- **Notifications in MonoPhone.** Chat and SMS notifications can show the start of the message when your company allows it. Missed calls offer Call back and Message, are grouped, and call notifications show the number and a short Call ended note.
- **Call screen.** Transfer and Move to another device are under a More button on the MonoPhone call screen, next to Record, Captions and Park. When a call cannot use them they are greyed out with the reason.
- **Sign-in.** In MonoPhone and the console, passkey and single sign-on are under More sign-in options below the main Sign in, shown only when the PBX offers them, and the last method you used is remembered.
- **Chat in the console.** Photos or initials everywhere in chat, a compact conversation header with Call and a menu, and Shared shown only when there is something shared. The quiet-hours time zone is a searchable list.
- **Chat in MonoPhone.** A lean header with only Call and a menu; tap the photo or name for the person's or group's details. Photos that failed to load are tried again, and groups show their picture in the lists.
- **Create Jira issue.** In the inbox, call details and voicemail details, in MonoPhone and the console, the button shows only when Jira is connected and you may create issues.
- **Settings in the console.** Settings has five tabs: Profile (where you can now change your photo), Calls and devices, Notifications, Privacy and security, and Language and display. Old addresses still work.
- **Test connection.** Test on an installed integration now checks an integration in four steps (settings, reachability, read access and AI tools) and gives a hint to fix each failure.
- **AI knowledge and receptionist.** Knowledge-base limits are company settings, shown with the current use. A website can be crawled again on demand with a list of what changed. Call history shows a quality panel, and a compliance miss can raise an alert.
- **Hand-over summary.** The web phone and MonoPhone show the AI agent's hand-over note on a ringing and an answered call.
- **Admin alerts on phones.** Tapping an admin or role alert in MonoPhone opens the matching alert page. Recents shows contact names, and chat forwards keep their images.
- **API changes: new endpoints.** Ask your PBX, health reports, push-to-talk channels, agent skills, quality reviews, post-call surveys, reseller partners and support access, company templates, eSIM assignments and installs, automation quotas, webhooks and run now, AI knowledge limits, translation defaults per queue, receptionist re-crawl and translated transcripts.
- **API changes: existing endpoints.** Test connection answers also list the steps. Chat messages carry an optional `ptt` field for push-to-talk voice notes. New chat messages accept `null` for optional fields. All changes are additive; new error codes are listed on the error code pages of the documentation.

#### Fixed

- Sending a location in MonoPhone chat failed with a message about file types; it is sent again, and each failed send now says what went wrong for a photo, file, voice note or location. Chat sheets stay above the keyboard.
- A MonoPhone setup link stopped working without a reason after the device it was for was removed (for example by signing out of the app). The setup page now says why a link stopped working and what to do.
- MonoPhone Settings, Executive and assistant showed only Could not load on a PBX without that feature. It now says when the PBX needs an update, shows a friendly message when you are neither, and shows the real error otherwise.
- Admin and supervisor recordings downloaded but did not play in MonoPhone; they now play, whatever the audio format.
- Admin and role alert notifications did not reach phones and browsers; they arrive again.

### 1.0.0+20261115124700.1859804 (2026-11-14)

Live call triggers, custom statuses and a personal blocklist, chat retention with legal hold and export, executives with assistants, door phones, number porting, caller-ID names, an AI admin copilot and a simpler chat and Messages screen in MonoPhone.

#### New

- **Live call triggers.** Admin, AI, Live call triggers: when a phrase or topic comes up on a live call, alert supervisors, post in chat, send a webhook event, add a CRM note, open a helpdesk ticket, tag the call or show a hint to the person on the call. Six ready-made triggers in nine languages are enabled with one click, and a tester shows what would fire on typed or spoken text. Never stores what was said; needs live assist with a speech provider.
- **Custom status.** Make a status of your own with a text of up to 60 characters, an emoji, a colour (available, away or busy) and an automatic end (30 minutes, 1 hour, 4 hours, today or this week). Colleagues see it in Team, in presence and in chat headers, and it can carry forwarding rules like any other status. In MonoPhone and the console.
- **Blocklist for calls and SMS.** Block or silence a number, a prefix or withheld numbers, for calls, SMS or both, optionally until a set time. A blocked caller hears rejected, busy or not in service; a silenced call goes straight to voicemail. Block from Recents or Contacts. Each user's list is their own.
- **Executives and assistants.** Admin, Calls and routing, Executives and assistants: an assistant screens the calls of an executive (outside callers only, or every caller), with a private line of numbers that always ring the executive. Assistants can set the executive's Do not disturb and forwarding when allowed.
- **Door phones.** Admin, Calls and routing, Door phones: SIP door stations ring people inside, show a still image of the camera and open the door with a key press in the call or a relay, also from the Open button in MonoPhone. An office-hours schedule decides when they ring.
- **Chat retention, legal hold and export.** Admin, Chat retention: a company retention period with the shortest and longest period a chat may set, and whether group owners and admins may set their own. Place a legal hold on a chat or a person (nothing is deleted while it lasts) and export a chat as PDF, JSON or ZIP with its attachments. Members see the period in force and any hold in the console and in MonoPhone.
- **Number porting.** Admin, Calls and routing, DIDs, Number porting: keep a port request in one place (numbers, account at the old carrier, the signed letter of authorisation, dates and carrier answers) with reminders. On the confirmed date the numbers join the chosen trunk by themselves.
- **Caller-ID names.** Admin, Calls and routing, DIDs, Caller names: the name each of your numbers shows on outgoing calls, and names for incoming outside callers looked up in the directory, company contacts and other sources.
- **Recording policies and card-payment pause.** Admin, Recording: policies per company, site, extension, user, queue, number or trunk, with never, on demand and a percentage of calls. Pausing for a card payment can also hide the keys pressed while the recording is paused.
- **Storage compliance.** Admin, Backups, Storage status: one page for the backup state, extra backup copies on other storage destinations with their own schedule and retention, write-once storage and legal hold, signed manifests that prove a backup is unchanged, and alerts when a backup fails or is late. Also in MonoPhone's admin status.
- **AI admin copilot.** AI, Admin copilot in the console, and Settings, Admin, Copilot in MonoPhone: configure and troubleshoot the PBX in plain language. It looks things up with your permissions, shows every change as a preview before you apply it, logs it in the audit log and undoes a whole change set in one step. Uses your company's own AI model.
- **PBX updates in MonoPhone.** Settings, Admin, PBX updates: the installed version, Check for updates, the What's new notes of every newer version, and Install update with progress, for administrators with the matching permission.
- **Rich chat notifications.** Chat notifications on iPhone, iPad, Mac and Android show the sender's name and photo and are grouped per chat. Notifications never carry the message text through the push service.
- **Better browser notifications.** Answer or decline a ringing call and reply to a chat message from the browser notification; one counted notification per chat and per SMS conversation; the sender's initials as the icon; admin alerts named by kind that open the right page. On iPhone and iPad, Safari shows how to add the web phone to the Home Screen.
- **Hours for one date.** Office-hours schedules can have different hours for a single date. In MonoPhone, changing Today's hours applies to today only by default.
- **Password reset by e-mail.** Admin, Users: Send password reset mails a single-use link valid for one day. Also in MonoPhone's admin user page.

#### Improved

- **One kind of chat.** A chat is now a direct message or a group. A group has two plain settings: Who can post (everyone or only admins) and Who can join (invited people only, anyone can ask to join, or anyone in the company). New groups take a name, photo and description. One list with All, Unread, Groups and Direct filters, and error messages that say what went wrong where it happened.
- **New Messages screen in MonoPhone.** A lean header with only New and a menu, one search field, one row of small filters, Archived chats folded into one row at the top, Mark all as read, and a clear reason when team chat is not available.
- **Admin and Supervisor menus in MonoPhone.** Both sections now open a side menu from the menu button or an edge swipe, with grouped entries, badges for counts and Back to MonoPhone at the bottom. Tablets show the Supervisor menu as a side list.
- **Contact and call details in MonoPhone.** Actions are shown as tiles that wrap instead of being cut, list rows keep only the Call button and open the details on tap, colleague and contact details list recent calls with that person, and About shows the version with Check for updates on one tile. MonoPhone also works better with older PBX versions.
- **Finish setup box.** While setup steps remain, a box at the top of the admin home shows how many are left and continues with the next one. It can be collapsed, or hidden for the whole company.
- **Call flow editor.** A palette of components grouped by kind sits next to the canvas. Remove a node with its ×, the Delete key or Delete node (with a confirmation when it has connections, and undo), and a click on a node opens its properties.
- **Call pull is clearer.** Dialling `*85` when there is no call to pull now says "No call to pull" instead of reporting an unknown feature code, and MonoPhone shows the pull button only when one of your calls can be pulled.
- **Integrations page.** Admin, Integrations shows a searchable list next to the details of the selected integration: what it does, the data it reads and writes, its permissions and settings. The install form puts required fields first and masks stored secrets.
- **Single sign-on.** While single sign-on is required, accounts without a system role are given no password, and the sign-in pages say so. Accounts created on first sign-in get an extension from a range you choose, SAML group claims can also set the department, and identity providers with ECDSA keys are supported.
- **Sites.** A new phone joins its user's site, or the site whose network it is provisioned from. A site you choose by hand is kept.
- **Web phone ringing and closing.** Outgoing calls in the web phone play a ringback tone until answered (or the network's own tones), the ring volume can be set, and an × closes the phone. During a call it asks whether to keep the call in the background or hang up, and never hangs up by itself.
- **MonoPhone polish.** Opening the Admin section asks only for your passkey when you have one, with no separate password. Chat and SMS headers show the other person's photo or the group picture, Team shows a colleague's custom status emoji on their photo, and keypad tones moved to Advanced settings.
- **BI feed ready out of the box.** Admin, BI feed: the feed is set up by the installer and the updater, so you only create a BI user; no server settings to edit.
- **Toll-fraud limits per calling profile.** Calling profiles can set their own limit on simultaneous international calls and calls per hour at night.
- **Dialer campaigns.** A compliance page per campaign shows calling-window checks and the abandoned-call rate; contacts can be edited and imported from a file, and opt-outs imported from CSV.
- **API changes.** On chat message tasks the field `external_key` is now `external_ref`. Chat lists (mentions, starred messages, threads, the Shared tab, reactions, scheduled messages, reminders) are paged with `cursor` and `next_cursor`; the `before` and `before_seq` parameters were removed. Following threads, starring, chat settings, company chat controls, poll votes, scheduled messages and reminders now require `If-Match` when changed, and their answers carry a `version`. Update scripts and integrations that use these.

#### Fixed

- SIP trace now captures calls made from MonoPhone and the web phone on installs where the console and the call engine run on separate servers; such traces showed no calls before.
- Install update in Admin, Updates showed the previous update as already installed and stopped; it now shows the progress of the new one at once.
- MonoPhone: Make default now switches the line, the keypad and outgoing calls to that account at once and is remembered at the next start. It is shown only when the phone has more than one account.
- Backups failed on installs updated to the version with sites; they run again.
- Profile photos uploaded from MonoPhone showed as broken images in the console.
- MonoPhone: call recordings and voicemail in the Admin and Supervisor sections now play on iPhone and Android, from the loudspeaker, and an error says exactly why a file cannot be played.
- MonoPhone: a phone set up with a setup code no longer asks for a password sign-in.

#### Security

- Security fixes (low): sign-in and account protection, and data separation between companies.

### 1.0.0+20261115010156.3e51443 (2026-11-13)

SIP tracing in the console, chat channels and webhooks, a MonoPhone admin section, toll-fraud protection, storage destinations, live captions and calls that recover by themselves. After updating, calls to high-risk destinations and premium numbers are refused until an administrator allows them (see Toll-fraud protection).

#### New

- **SIP trace.** Admin, Logs, SIP trace: trace one extension, trunk or number, or a caller, called number or address, for a set time and with limits on calls, messages and size. Watch the messages live as a ladder diagram, open any message in full, search, and download a pcap file per call or for the whole trace.
- **Readable SIP events.** Admin, Logs, SIP events: each line opens into the request and every response. A sign-in challenge and its retry are shown as one line, and a reason code explains in plain words why a call failed. Links start a trace of the extension or the peer, or open the call. SIP events now also name the trunk.
- **Toll-fraud protection.** Admin, Call routing, Toll fraud and CLIR (Toll-fraud policy): built-in lists of high-risk destinations and premium numbers, your own blocked and allowed prefixes (or allow listed destinations only), a night-time limit, a limit on simultaneous international calls per user, and an automatic temporary block when international calls suddenly spike. Current blocks are listed there and can be lifted.
- **Action after updating: high-risk calls are refused.** Calls to the built-in high-risk destinations and premium numbers are refused until an administrator allows them in Admin, Call routing, Toll fraud and CLIR (Toll-fraud policy). Allow only the destinations your company really calls.
- **Chat announcement channels, webhooks and rich cards.** Announcement chats where only chat admins post (members can still react), chat admins and pinned messages, and webhooks per chat so other systems can post messages and rich message cards into a chat. In the console and in MonoPhone.
- **Chat: mute and delete.** Mute a chat for 8 hours, a week, until a chosen time or until you turn it back on, and still be notified when someone mentions you if you like. Delete a message for yourself or for everyone (within 48 hours; moderators at any time), or clear a chat for yourself.
- **Chat channels, groups and media.** Every company gets What's new, General and Announcements channels; What's new shows the release notes of each installed update. Create groups and channels with a description, picture and visibility; find, join or ask to join them; pin and archive chats. Send photos, videos, your location and voice notes, and share files through links that expire.
- **MonoPhone admin section.** Administrators can now manage the PBX from MonoPhone (Settings, Admin): users, phone setup, devices and who is online; live calls, office hours, forwarding, queues and IVR; system status with push alerts for administrators, company call history with the readable SIP view, and the audit log; voicemail and recordings; SMS, eSIM and licence (view only). Each screen appears only with the matching permission, and the server checks every action as it does for the console.
- **Passkeys in MonoPhone and confirmation for admin actions.** Sign in to MonoPhone with a passkey on iOS, macOS and Android, with the same passkeys as the console. Before opening the app's Admin section and before destructive admin actions, MonoPhone asks for a passkey, or the password and the second factor; a confirmation stays valid for ten minutes. Switch it in Admin, Security.
- **"That wasn't me" notices.** When a QR code, setup link or setup code is used to set up a device, the user and the administrator who issued it get an e-mail and a chat message from MonoPbx Security with the device, the approximate country, the address and the time. "That wasn't me" removes the device and ends its sign-ins at once.
- **Live captions.** Supervisors can turn on live captions for a queue call on the supervisor page, recognised on the server with the company's speech provider. Captions reach only the people on the call and the supervisors who joined, and an announcement tells the callers first. Rules in Admin, AI calls: consent, transcripts and verification codes; saving the captions as a transcript is off by default and has a retention period. Switch the feature on in the AI settings.
- **Storage destinations.** Send files to Amazon S3, S3-compatible storage, Google Cloud Storage or Azure Blob storage, for the whole install (Admin, System, Install storage destinations) or per company (Admin, Storage destinations). Encryption options, write-only credentials, and a Test connection button that names any missing permission. Every upload is checked after it is written, and the local copy is released only then.
- **App update checker.** MonoPhone tells you when a newer version is available in the App Store or Google Play, and the PBX can set a minimum and a recommended app version. About now shows the real app version.
- **Siri, Shortcuts and Live Activity on iPhone.** Ask Siri or use Shortcuts to call a colleague or a number, set your status or hear who is on a call. During a call, the Lock Screen and Dynamic Island offer Mute and Hang up and show "Reconnecting…" while the call recovers.
- **Ongoing-call card on Android.** The call notification shows the timer (also on hold), "Reconnecting…" while the call recovers and a Mute button that works on the lock screen. Calls can be added to the phone's call log, and Bluetooth, car audio and holding for a mobile call go through the system.
- **Second-factor banner.** The console shows a red banner while your account has no second factor (an authenticator app or a passkey), with a link to set one up.
- **What's new in the console.** Admin, Updates now shows the release notes of every version newer than the one installed, next to the Update button and in the confirmation, and shows what changed right after an update.
- **Default speech model per AI provider.** In Admin, AI, Providers you can set the speech-to-text model a provider uses by default and see which kind of credential it holds. A model chosen on a feature still takes precedence.
- **Profile photos in MonoPhone.** Change your own photo in MonoPhone (Settings, My profile: take a photo or choose one, then crop it). Colleagues' photos now appear in Contacts, Recents, call screens, voicemail, Messages and Chat.
- **Reconnecting during calls.** When a phone's connection drops for a moment, MonoPhone shows "Reconnecting…" in place of the call timer and restores the audio by itself; the timer continues where it was. The PBX also notices when one side of a call stops sending audio and asks the app to reconnect.
- **Chat collaboration.** In the console and in MonoPhone: react with any emoji and see who reacted; reply in threads and follow them; mention `@all` or `@here` where the chat allows it, and find your mentions in one list; sent, delivered and read ticks with "Seen by"; forward messages to up to 10 chats; link previews; start a group voice or video call from a chat and join a running one; a Shared tab with the media, files, voice notes and links of a chat; saved messages; and polls.
- **Chat: plan, prioritise and get help.** Send a message later and set reminders; mark a message as urgent; summarise, translate and draft replies with AI (always labelled); create a task in a connected system from a message; and set your own quiet hours and out-of-office answer.
- **Chat controls.** Admin, Messaging, Channels, Chat controls: set company rules for read receipts, link previews, urgent messages and who may mention everyone.
- **Sites.** Admin, People, Sites: group departments, users, devices, trunks and numbers into sites, each with its own country, time zone, address and music on hold. Outbound rules can apply to chosen sites, and a site's local trunk is used first for its calls (local breakout). Site reports with export, and site administrators who manage only the departments of their site.
- **Call costs, account codes and spend limits.** Admin, Call routing, Call costs: set rates per trunk (connection fee, minimum, billing increment) and see what answered outgoing calls cost, by user, department, cost centre, site, code or trunk, with a chargeback export. Require a project or authorisation code for chosen kinds of destination (on desk phones dial `*55`, the code, `*` and the number; MonoPhone and the web phone ask for it). Daily or monthly limits on cost or minutes for the company, a department, a site or a user warn first and then block calls or ask for an authorisation code.
- **Setup guide.** Admin, System, Setup guide: after the first-run setup, a guided list of steps with progress, the time left, Skip for now and a Test button that explains how to fix a problem. Steps 1 to 4 are guided in place: licence or trial, company and region (country, time zone, language, currency, number format), your domain with a DNS check, and office hours with the public holidays of 20 countries. The dashboard shows a "Finish setting up" card until you are done.
- **Live captions in MonoPhone.** Turn on captions during a call: recognised on the phone by default (nothing leaves the phone), or by the company's speech provider when that feature is on. Choose the language, copy the captions or save them to the call's notes when the company allows it.
- **iCloud in MonoPhone.** iPhone, iPad and Mac offer to save your sign-in to iCloud Keychain and fill it in on your other devices; the list of PBX addresses, the appearance and keypad tones sync through iCloud; voicemail and team recordings can be saved to Files or shared.
- **Focus and Contacts on iPhone.** Focus filters set your MonoPhone status (for example Do not disturb) while a Focus is on and restore it afterwards. Colleagues can be added to the iPhone's Contacts in their own group, with photos (off by default; removed again when you turn it off or sign out).
- **Widgets and Watch.** A new Admin widget on iPhone (Home and Lock Screen, StandBy) and a Night mode widget on Android show night mode of your office-hours schedules and who is on a call, for administrators with the matching permission. A new Presence complication on Apple Watch stays current while the watch app is closed. Android widgets use the phone's Material You colours.
- **Android chat notifications, sharing and saved passwords.** Chat messages appear as conversations with the sender's photo, Reply and Mark as read, and as bubbles for direct and pinned chats. Recent chats appear in the share sheet, so you can share text, photos, videos and files into a chat. MonoPhone can use and save passwords from the phone's password manager, and offers your PBX addresses again after you reinstall or move to a new phone.
- **Move a call between iPhone, Apple Watch and Mac.** Move a running call to another of your devices, or tap "Take it here" on the device you want, without the caller hearing a ring or hold. Handoff continues calls, chats and contacts on your other Apple devices, and on iPhone you can share photos, files and links into a chat from any app.
- **Managed Android phones.** Mobile device management can set MonoPhone's server address (and lock it), the sign-in e-mail or domain, require a passkey and turn off the device contacts book.
- **SIP trace with audio.** Admin, Logs, SIP trace: a trace can also capture the call audio, with limits per call and per trace, and the pcap files then carry the audio next to the SIP messages (where the install stores recordings). Refused registrations and messages now carry a reason code in SIP events too.

#### Improved

- **Contacts and Recents in MonoPhone.** A Message button on each colleague opens the chat, contacts have a Text action when SMS is set up, and Recents shows full numbers and opens call details (call, video, message or text, add to contacts, favourite, copy). MonoPhone also shows a microphone level during calls and plays audio clips inside inbox messages.
- **Single sign-on and SCIM.** A new Sign-in policy in Admin, Single sign-on can require single sign-on for the company (a break-glass administrator sign-in is kept and you cannot lock yourself out) and create accounts on first sign-in with a department, role and licence limit. A directory group can be mapped to administer one department; adding or removing a mapping now updates current members at once, SAML group claims can grant roles, and API keys of a removed user are revoked. Departments now lists each department's administrators.
- **Invitation links last 7 days.** App setup links, setup codes and user invitations are valid for 7 days by default. Change it from 1 to 30 days in Admin, Security, Invitation links; links already sent keep their expiry.
- **The administrator always has an extension.** Setup now always creates the administrator's extension, with a voicemail box and a MonoPhone device, and the last setup step shows the MonoPhone QR code. After updating, every System Owner without an extension gets one.
- **Faster console.** The console loads about a third less code when it opens, so the first page appears sooner.
- **Supervisor monitoring stays silent.** Listening, whispering and barging in stay silent by default; a beep for the agent or for everyone remains a choice in the supervisor settings.
- **Calls recover after a media restart.** Conferences, calls answered by apps and calls the PBX placed are restored after a media service restart, and a recorded conference continues recording as a new part. Problems of the media service now appear in the system log.
- **Integrations.** WhatsApp calling as a trunk type in the trunk form; Jira: Sync now, the last sync result and SLA rules per destination; a Notion page picker and clearer field errors; opt-outs kept in step with connected marketing tools; delivery orders in the inbox; icons and descriptions in the integrations catalogue; a yes-reply on WhatsApp accepts a queue callback offer; public holidays for more countries and the company time zone in the dialer.
- **API changes.** Fields were renamed: AI provider `credential_kind` is now `auth_kind`, chat webhook `secret_hint` is now `address_hint`, integrations `secrets_set` is now `filled_settings`, and the Jira SLA `key` is now `issue`. The chat user mapping list is now paged with `next_cursor`. Several chat, hotel and settings changes now require `If-Match`. Update scripts and integrations that use these.
- **Admin menu.** Sidebar sections start collapsed and remember which ones you opened, per browser. The section of the page you are on still opens by itself.
- **SMS centre address.** The SMS centre address of the mobile core (Admin, IMS) now defaults to `123`, so eSIM orders and SMS work without setting it first. An address you already set is kept.
- **Sessions and sign-ins in MonoPhone.** Active sessions and new sign-in alerts are now one page; pull down to refresh. A phone set up from the app setup page is listed under its app name instead of the browser's name.
- **App setup links.** The app setup page checks the link first and explains when it has expired, was already used or was replaced by a newer one, instead of opening the app with a link that cannot work.
- **Built-in mail service.** Installs on a trial can send as many e-mails through the built-in mail service as licensed installs. When the sending limit is reached, the console says so and links to Admin, E-mail to set up your own provider.
- **Licence changes apply faster.** Changes to your licence apply within about a minute, without a restart. With its licence check-in the PBX now also sends a short technical health summary (counts, service status, certificate expiry dates, load); it contains no call, message or contact data.
- **AI receptionist templates.** When a template creates an opening-hours schedule, the agent's after-hours greeting now follows that schedule automatically.
- **Leave-a-voicemail code is now `*88`.** Dialling `*88*` and an extension leaves a voicemail directly (was `*84`), so the code no longer clashes with call-park slots. Companies that never changed their dial codes move automatically; a code you changed yourself is kept. Tell your users if they used `*84`.
- **Licence checkout.** Buying or changing a licence shows the current plans, add-ons and prices for your country and currency, accepts coupon codes, and add-ons assigned to you now raise your licence limits.
- **Privacy requests include live captions.** A person's privacy export and erasure now cover saved live-caption transcripts.
- **Setup guide API.** In the setup guide steps the field `key` is now `step`, and changing a step or hiding the guide requires `If-Match`.

#### Fixed

- MonoPhone: pasting into the dialer number field works on iOS, Android and macOS. An empty dialer offers "Paste number", and pasted text is cleaned up (spaces, dashes, brackets, call prefixes, other digit styles, an extension); text that is not a number is refused with a hint.
- MonoPhone: tapping a setup link while the app was closed opened the sign-in screen and did nothing; it now signs in.
- Messages taken by an AI agent now light the message-waiting lamp on desk phones and count as unread, also for users without a voicemail box.
- An expired or signed-out session no longer counts towards the automatic blocking of an address after failed sign-ins.
- A call that ends unexpectedly now disappears at once from the switchboard of department-limited users.
- Calls that were picked up again after a server restart can be put on hold with music on hold.
- The limit of callback requests per caller number now also holds when several requests arrive at the same moment.
- One side of a call could lose audio on mobile data while the call stayed up; such calls now recover. A quiet media server is no longer mistaken for a restarted one after the last call ends.
- AI events sent to webhooks (handover, outbound calls, low answer rate) are no longer lost when the server restarts at the wrong moment.
- Queue views no longer keep showing agents who were deleted or removed from a queue.
- The button on the app setup page could become unreadable on iPhone after tapping it.
- MonoPhone: long filter labels no longer overflow their buttons, and the call status line fits small phones and long calls.
- Kubernetes installs with a separate SIP engine: the engine's monitoring port no longer clashes with the media service, and the SIP engine can use an external database.
- MonoPhone on Android: a second incoming call could be answered by mistake when the first call was answered on the notification; it now rings on its own.
- Simultaneous changes to hotel rooms and guests no longer overwrite each other.
- Deleting a company now also deletes its SIP events right away.

#### Security

- Security fixes (medium): connecting and disconnecting an online store integration is checked more strictly, and disconnecting now also revokes the PBX's access at the store.
- Security fixes (medium): connections to company storage destinations are checked more strictly.

---

Latest build: `1.1.11+20261208212646.2c84c25` (commit `2c84c25`), published 2026-12-09T01:13:00Z.

Images (by digest):

- MPBX_IMAGE=ghcr.io/ilinaya/monopbx@sha256:b998547acd2e1ffac20610b5c5d07b39d86389bb836f929174e7195ead37c96f
- MPBX_RTPENGINE_IMAGE=ghcr.io/ilinaya/monopbx-rtpengine@sha256:a1388faa98daa9e5cb1c9a1c26d8738d0945a64ffc49ab643c2341c0e89068f6
- MPBX_MEDIA_IMAGE=ghcr.io/ilinaya/monopbx-media@sha256:73455d67603da5120b3394cf04efc713c148d1f5ad3746c5df89c6636dda7056
- MPBX_UPDATER_IMAGE=ghcr.io/ilinaya/monopbx-updater@sha256:8b0d6ffc074e5da569ee2b68022eb6245c5e4cc2b6c47d2071cda86fa5e3a69f
- MPBX_OPENVPN_IMAGE=ghcr.io/ilinaya/monopbx-openvpn@sha256:d71d94d601884629ebbd1fbf87cb30101cc76ab8cffb13f09a12a19ab2f9ead3

A build installs over any older build of the same major version. Check for updates in the console (Admin, Updates).
