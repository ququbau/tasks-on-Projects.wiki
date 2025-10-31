Zoom workspace reservation - POC

#  {#section .TOC-Heading}

# Contents {#contents .TOC-Heading}

[1. POC setup [1](#_Toc211945670)](#_Toc211945670)

[1.1. Introduction [1](#_Toc212723703)](#_Toc212723703)

[1.2. Workspace reservation [1](#_Toc211945671)](#_Toc211945671)

[1.2.1. Main Interface [1](#_Toc211955694)](#_Toc211955694)

[1.2.2. Interoperability with outlook
[2](#_Toc212723706)](#_Toc212723706)

[1.2.3. Workspace types [3](#_Toc211945672)](#_Toc211945672)

[1.2.4. Reservation permission and overlapping
[4](#_Toc211945673)](#_Toc211945673)

[1.3. Vico (zoom-room) setup and reservation
[5](#_Toc212723709)](#_Toc212723709)

[1.4. Workspaces reservation -- consideration aspects
[6](#_Toc211955697)](#_Toc211955697)

[2. Zoom interfaces -- access how-to
[9](#_Toc211945791)](#_Toc211945791)

[2.1. Zoom web App [9](#_Toc211945792)](#_Toc211945792)

[2.2. Zoom client desktop [11](#_Toc211945793)](#_Toc211945793)

1.  []{#_Toc211945670 .anchor}POC setup

    1.  []{#_Toc212723703 .anchor}Introduction

The Zoom workspace reservation solution appears quite essential in
features that offers. Though some of our EPO user and admin cases sound
in need to be tailored accordingly

We try to introduce as "*USABILITY drawback"* the aspects of the
solution that appear as not so "user-friendly".

Or there is missing information regarding the configuration of Zoom and
the workspace reservation process and concept to reach seamless and
integrates user experience.

2.  []{#_Toc211945671 .anchor}Workspace reservation

    1.  []{#_Toc211955694 .anchor}Main Interface

Connect to the workspace management (via web or client desktop, please
refer to the section how-to zoom access ) :
<https://app.zoom.us/workspace>

On that interface is set a demo environment and you can book a workspace
and "admin" your reservation.

You can select floor etc. Not so many workspaces are configured since:

![A screenshot of a phone AI-generated content may be
incorrect.](media/image1.png){width="5.374054024496938in"
height="2.1711548556430444in"}

 

![](media/image2.png){width="6.979166666666667in" height="4.90625in"}

2.  []{#_Toc212723706 .anchor}Interoperability with outlook

Zoom workspace reservation and meeting schedule will be reflected on the
user outlook calendar. This is accomplished via "calendar integration"
at admin level. From the calendar you can reserve workspace and/or
create a zoom meeting via the add-in.

![A screenshot of a computer AI-generated content may be
incorrect.](media/image3.png){width="4.9267705599300085in"
height="3.7388068678915136in"}

In Outlook Add-in the \"reserve a workspace\" option is added BUT
actually retrieve ONLY desk or room that has their calendar created in
Outlook. Consulting docu (a.i.) and confirmed by Zoom Support seems the
correct setup.

*USABILITY drawback* - This will imply additional admin tasks when
workspaces created: create a room mailbox for each desk.

(now we don't have resources for each desks, ONLY for vico where
calendar have a need)

 

3.  []{#_Toc211945672 .anchor}Workspace types

From the direct booking (screenshot below) menu interface you can book
[ONLY]{.underline} 2 types of workspace. Reservations for offices/desks
in Zoom that appear on a user's Outlook calendar depend on the type of
\"resource-workspace\" configured in Exchange/Outlook.

Only reservations made for resources set up as default zoom resource
(typical conference rooms or default workspaces) are automatically
replicated to the user\'s Outlook calendar. Custom or non-default
workspace types, or workspaces not properly configured in Exchange as
resource mailboxes, do not automatically synchronize with Outlook
calendars.

![A screenshot of a computer AI-generated content may be
incorrect.](media/image4.png){width="4.791666666666667in"
height="2.1458333333333335in"}

 

 

In NewMain floor 25 there are configured some room/office/desk. The one
with "custom" in the name are resources custom created , no-standard out
of the box ones. When you book them no update on the outlook calendar is
done.

Custom resourced are the one you create specifying them on the workspace
account setting menu.

Zoom-Room and desk are the standard resources.

![A screenshot of a computer AI-generated content may be
incorrect.](media/image5.png){width="6.6930555555555555in"
height="5.715277777777778in"}

4.  []{#_Toc211945673 .anchor}Reservation permission and overlapping

We should aim to be able to book Only 1 desk/office a day. This is
accomplished, when try to book another desk, will give a warning and
possibility to change.

*USABILITY drawback* - How to permit a user to book a Vico and a
desk/Office?

![A screenshot of a computer AI-generated content may be
incorrect.](media/image6.png){width="6.6930555555555555in"
height="3.494694881889764in"}

In Zoom Workspace Reservation, permitting one user to reserve a
workspace for another user is configured through Workspace Reservation
scheduling privileges. Specifically, the user (User B) for whom
reservations will be made must designate another user (User A) with the
reservation scheduling privilege.

This means User A is authorized to schedule and manage workspace
reservations on behalf of User B.

*USABILITY drawback* - will be needed groups to define the proper
matrix, via provisioning then.

 

3.  []{#_Toc212723709 .anchor}Vico (zoom-room) setup and reservation

Zoom room are created and a code is generate. With that code devices
(neatbear) are configured and "linked" to the room.

When create a Zoom Room, Zoom automatically generates a [unique internal
email address]{.underline} for the room (e.g., zoomroom_xyz@zoom.us).
This is not the same as the Outlook room mailbox (e.g.,
<vico_PH_2738@epoclouddev.onmicrosoft.com>). You Cannot change this
internal address.

The way to "associate" the zoom-room with the outlook-room is configure
that unique address as alias email address to the outlook-room.

Even with the "integration" of o365 calendar to the zoom room and
association at zoom level to the outlook room, the email addresses will
not "sync":

![A screenshot of a
computer](media/image7.png){width="6.473767497812774in"
height="2.6699759405074364in"}

*USABILITY drawback* - will be necessary to define/adapt email aliases
for each vico etc.?

*Hybrid meeting : teams and zoom bridging ? (only for information)*

*we configure the vico room with NeatBear, and schedule a meeting Hybrid
with Zoom and Teams link: you need to schedule from add-in in outlook.*

*Next step is to create the "bridge" between Teams and Zoom via Pexip.*

*In any case why to have meeting with the 2 systems link (Teams and
Zoom) even without bridging :*

1.  *Guest flexibility: Some external participants may only have access
    to Zoom, while internal users prefer Teams (or vice versa).*

2.  *Fallback option: If one platform fails (e.g., Teams has issues),
    attendees can switch to Zoom.*

3.  ***Different roles:** Sometimes organizers use one platform for
    presentation (e.g., Zoom webinar) and another for backstage
    coordination (e.g., Teams chat).*

4.  *Compliance or policy: Some organizations require meetings to be
    available on both platforms for accessibility or legal reasons.*

*In most hybrid setups without a bridging solution, you'll end up with
two independent groups unless you use a room system or third-party
interop service that can route SIP channels and bridge the platforms:*

***Pexip**: Offers gateway services between Team and Zoom.*

1.  []{#_Toc211955697 .anchor}Workspaces reservation -- consideration
    aspects

Reservation on "custom" workspaces not sync in user calendar

Zoom currently does not support linking calendar resources to "other
workspace" types unless those workspaces are configured as desks or
rooms. Here\'s why:

- The Zoom Workspace Reservation system only allows calendar integration
  for workspace types that are recognized as calendar-enabled resources
  (e.g., desks, rooms).

- When you create a custom workspace type, Zoom does not expose an
  option to assign a calendar resource to it --- neither via the UI nor
  via API.
  [\[devforum.zoom.us\]](https://devforum.zoom.us/t/no-endpoint-exposure-to-modify-calendar-service-on-workspaces/125511)

- [Only desks and rooms]{.underline} can be linked to a calendar service
  like Office 365 or Zoom Calendar. These types are designed to support
  scheduling, availability, and calendar sync.
  [\[support.zoom.com\]](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0058896)

> *USABILITY drawback* - this imply we cannot "book" other resources
> type : unless the user will admin only via their zoom client? But the
> user will not have their booking visible on the calendar.
>
> Custom workspaces are not limited by the 1 a-day policy as well

Recurring booking

Complexity on admin and maintain them: especially from add-in in
outlook. For example:

When created a recurrent , will not able to "edit" the series from web
interface, only from desktop client with some limitation:

![A screenshot of a computer AI-generated content may be
incorrect.](media/image8.png){width="6.6930555555555555in"
height="5.120833333333334in"}

The synergy outlook calendar and workspace reservation in admin booking,
is mainly one way Zoom\--\>outlook with Zoom being master.

*USABILITY drawback* - users must (?) use Zoom client as master for
workspaces reservation, but then for Vico meeting etc. that need to be
admin/changed from outlook?

Desks/office workspaces admin

Friendly to add and delete numbers of workspaces . There is an REST API
available to admin the zoom, a module can be imported in PowerShell for
use these REST API!! Good. NOT a *USABILITY drawback !!*

Reservation Delegation and permission

Delegation/permission matrix on who can book for what. Discerning
between desk and vico/meeting room etc. For define easier delegation
matrix and other aspects of zoom-outlook integration, we need to clarify
which groups etc. are synchronize from EntraID to Zoom (in prod actually
only users, and in one way only)

We can deploy SCIM provisioning (System for Cross-domain Identity
Management). That is a standards-based system used by Microsoft Entra ID
and Zoom to automatically synchronize user lifecycle data --- meaning
that when a user or group is created, modified, or removed in Entra,
those changes are automatically reflected in Zoom

Here:
<https://learn.microsoft.com/en-us/entra/identity/saas-apps/zoom-provisioning-tutorial>

License in dev environment don't have SCIM add-on : **Zoom Workplace
Enterprise Essentials** does **not** include SCIM provisioning by
default.

*USABILITY drawback* - If a user is de-provisioned from Zoom via Entra
ID (e.g., removed from the assigned group or disabled), Zoom will Delete
the user account (depending on your SCIM provisioning settings). Cancel
all future meetings scheduled by that user, Remove them as host or
co-host from any meetings or webinars, Break any calendar integrations
tied to that user.

This can cause disruption, especially if the user is a chairperson or
host of recurring meetings, or if their meetings are tied to shared
resources like Zoom Rooms. (need to implement a workflow automation?)

Zoom Workflow Automation

Zoom Workflow Automation is a feature that lets you create automated
actions based on triggers within Zoom --- without needing to write code.
It's especially useful for managing Workspaces, Rooms, and Reservations.

For example to create an outlook entry when reserved an "other
workspace" type resource ??

Neighbour and reservation visibility.

Admins can designate specific workspaces on the floor map for certain
teams or groups.

These designated areas are called neighbourhoods.

Users will only see and be able to reserve workspaces assigned to their
group or neighbourhood

*USABILITY drawback* - This cannot be configured in "ONLY see" mode (?)
, that users can see only its group reservations.

Reservation deletion/update

Unlike Zoom Meetings, workspace reservations [do not support
auto-sync]{.underline} with Outlook calendar updates.

When you reserve a workspace via Zoom, it creates an event in Outlook
(if calendar integration is configured). If you cancel or modify the
reservation in Zoom, it updates the Outlook calendar. But changes made
in Outlook (outside Zoom) do **not sync back** to Zoom Workspace
Reservation

because:

Workspace reservations are treated as resource bookings, not standard
calendar events.

Zoom uses calendar integration (via Microsoft Graph API or EWS) to read
availability and create reservations, but it does not track or update
changes made directly in Outlook.

If you modify a reservation in Outlook (e.g., change time or attendees),
Zoom will not reflect those changes automatically in the workspace
reservation system

*USABILITY drawback* - As for other aspects, Users will need to use as
Master reservation tool the zoom client , no via calendar outlook.

Vico zoom-room and associated exchange-room mailbox.

Zoom Workspace Reservation uses the **calendar integration** to send
reservation invites. If the workspace is linked to a Zoom Room or
calendar resource with default email (the one when the internal zoom
user is created) , then the reservation invite will be sent to that
email and will not work. ONLY changing the email address or the outlook
resource seems to work then.

Even events deletion from outlook, will delete workspace reservation.

WONDER what happen with a good provisioning:

The "user Vico will be created upfront so with the right email address?

*USABILITY drawback* - already mentioned the match zoom user email and
vico mailbox email.

The \"big\" calendar entry

When you book a workspace for the entire day using Zoom Workspace
Reservation, the resulting event on your Outlook or Google calendar
is not automatically created as an "all-day" event pinned at the top of
the calendar. Instead, it appears as a regular time-blocked event
spanning your organization's configured working hours (for example,
9:00 AM -- 6:00 PM), occupying that full duration in your calendar's
timeline view.

*USABILITY drawback* - Users will see a full day meeting entry?

2.  []{#_Toc211945791 .anchor}Zoom interfaces -- access how-to

 There are several challenges when working in a development
(epocloudDEV) environment that is accessed from a production (PROD)
Windows environment. Let's guide how to connect to zoom interfaces
properly.

1.  []{#_Toc211945792 .anchor}Zoom web App

Start an incognito browser (or even better run the chrome with another
user with right click on chrome startup icon and \"run as different
user) otherwise you will end up on your personal \@epo.org zoom
instance. 

To connect to the zoom web app front end <https://app.zoom.us/profile>

![A screenshot of a computer AI-generated content may be
incorrect.](media/image9.png){width="6.6930555555555555in"
height="4.936111111111111in"}

For reach workspace directly: <https://app.zoom.us/workspace>

![A screenshot of a computer AI-generated content may be
incorrect.](media/image10.png){width="6.6930555555555555in"
height="4.313961067366579in"}

2.  []{#_Toc211945793 .anchor}Zoom client desktop

 

Start it from start menu. If the client will login as \@epo.org user,
please sign-out from it and then type your user in the dev environment :

![A screenshot of a computer AI-generated content may be
incorrect.](media/image11.png){width="6.6930555555555555in"
height="4.066157042869642in"}![A screenshot of a computer AI-generated
content may be
incorrect.](media/image12.png){width="6.6930555555555555in"
height="3.898480971128609in"}

Zoom "ecosystem"

To be noted, outside of the pure "workspace scope", user could have the
outlook calendar, and even mailbox associate and readable from the zoom
interface. This is optional and can be done by the user via his profile.
Via this *:*

![A screenshot of a computer AI-generated content may be
incorrect.](media/image13.png){width="5.477612642169729in"
height="3.984468503937008in"}

You can do it in the PROD environment as well. This will make visible
the outlook calendar on the zoom client for better interoperability as
noticeable below:

![A screenshot of a calendar AI-generated content may be
incorrect.](media/image14.png){width="6.072782152230971in"
height="4.270657261592301in"} 

 

This is part of a wider aspect of interoperability between o365 and
Zoom, that is outside the scope of pure workspace reservation.

Improving the interoperability between Office 365 and Zoom would provide
a more seamless and integrated user experience for workspace
reservation, enabling users to efficiently coexist within both platforms
and so address some of our usability drawbacks?
