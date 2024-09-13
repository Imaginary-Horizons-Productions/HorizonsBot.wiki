### /about

> Usable in DMs: false

> Cooldown: 3 second(s)

Get the HorizonsBot credits
### /at-channel

> Usable in DMs: false

> Cooldown: 300 second(s)

Send a ping to the current channel
#### type
> Choices: `Only online users in this channel`, `All users in this channel`

Who to notify
#### message
The text of the notification
### /at-event

> Usable in DMs: false

> Cooldown: 300 second(s)

Send a ping to users interested in an event
#### event-id
The id of the event to make an announcement for
#### message
The text of the notification
### /at-permission
> Permission Level: ManageRoles

> Usable in DMs: false

> Cooldown: 3 second(s)

Disallow/Re-allow a user to use /at-channel
#### /undefined allow
(moderator) Re-allow a user to use /at-channel
#### /undefined disallow
(moderator) Prevent a user from using /at-channel
### /club-add
> Permission Level: ManageChannels

> Usable in DMs: false

> Cooldown: 3 second(s)

Set up a club (a text and voice channel)
#### club-host
The user's mention
#### voice-channel-type
> Choices: `stage`, `private`

Stage channels are visible to everyone
### /club-config

> Usable in DMs: false

> Cooldown: 3 second(s)

Change the configuration of the current club
### /club-invite
> Permission Level: SendMessages

> Usable in DMs: true

> Cooldown: 3 second(s)

Send a user an invite to a club
### /club-kick

> Usable in DMs: false

> Cooldown: 3 second(s)

Remove a user from a club
#### target
The user's mention
#### ban (optional)
Prevent the user from rejoining?
### /club-leave

> Usable in DMs: false

> Cooldown: 3 second(s)

Leave this club
### /club-update-host

> Usable in DMs: false

> Cooldown: 3 second(s)

Promote another user to club host
#### user
The user's mention
### /club-send-reminder

> Usable in DMs: false

> Cooldown: 3 second(s)

Re-post the reminder message for the club's next meeting
### /club-skip-meeting

> Usable in DMs: false

> Cooldown: 3 second(s)

Skip the next club meeting, cancelling/resetting reminders
### /club-sunset

> Usable in DMs: false

> Cooldown: 3 second(s)

Delete a club on a delay
#### delay
Number of hours to delay deleting the club
### /commands

> Usable in DMs: true

> Cooldown: 3 second(s)

Get a link to HorizonsBot's commands page
### /create-opt-in-channel
> Permission Level: ManageChannels

> Usable in DMs: false

> Cooldown: 3 second(s)

Set up an opt-in channel without petitions
#### channel-name
Discord forces channel names to lowercase
### /create-pingable-role
> Permission Level: ManageRoles

> Usable in DMs: false

> Cooldown: 3 second(s)

Set up a Pingable Role without petitions
#### role-name
Make sure the role doesn't already exist
### /data-policy

> Usable in DMs: true

> Cooldown: 3 second(s)

Get a link to the HorizonsBot's Data Policy page
### /list

> Usable in DMs: true

> Cooldown: 3 second(s)

Get the petition or club list
#### /undefined clubs
Get the list of clubs on the server
#### /undefined petitions
Get the list of open topic petitions
### /manage-mods
> Permission Level: ManageGuild

> Usable in DMs: false

> Cooldown: 3 second(s)

Promote/demote a user to moderator
#### /undefined promote
(moderator) Add a user to the moderator list
#### /undefined demote
(moderator) Remove a user from the moderator list
### /petition-check-channel

> Usable in DMs: false

> Cooldown: 3 second(s)

Check how many more signatures a channel petition needs
#### channel-petition (optional)
The Opt-In Channel petition to check
### /petition-check-role

> Usable in DMs: false

> Cooldown: 3 second(s)

Check how many more signatures a role petition needs
#### role-petition (optional)
The Pingable Role petition to check
### /petition-veto
> Permission Level: ManageChannels

> Usable in DMs: true

> Cooldown: 3 second(s)

Veto a petition
### /petition
> Permission Level: SendMessages

> Usable in DMs: false

> Cooldown: 3 second(s)

Allows server members to petition for text-channels or pingable roles
#### /undefined pingable-role
A role for pinging server members for grouping up
#### /undefined opt-in-channel
Make sure the channel doesn't already exist
### /post-reference
> Permission Level: ManageChannels

> Usable in DMs: false

> Cooldown: 3 second(s)

Post a reference message in this channel
#### reference
> Choices: `the petiton list`, `the club list`, `the rules embed`, `the press kit`, `the proxy thread hub embed`

which message to post
### /press-kit

> Usable in DMs: false

> Cooldown: 3 second(s)

Get info on Imaginary Horizons as a brand
### /proxy-thread
> Permission Level: SendMessagesInThreads

> Usable in DMs: false

> Cooldown: 3 second(s)

Manage proxy threads
#### /undefined create
Create a new proxy thread
#### /undefined disband
Disband a proxy thread
#### /undefined rename
Rename one of your proxy threads
### /roles-rundown

> Usable in DMs: false

> Cooldown: 3 second(s)

See what the roles on the server mean and how to get them
### /roll
> Permission Level: SendMessages

> Usable in DMs: true

> Cooldown: 3 second(s)

Roll any number of dice with any number of sides
#### dice
The dice to roll in #d# format
#### display (optional)
> Choices: `Result only`, `Compare to max total roll`, `Result for each die`, `Compare each die to max roll`

Choose output display option
#### label (optional)
Text after the roll
### /server-rules

> Usable in DMs: false

> Cooldown: 3 second(s)

Get the server rules
### /set-pingable-role-emoji
> Permission Level: ManageRoles

> Usable in DMs: false

> Cooldown: 3 second(s)

Set the emoji show with a Pingable Role in Onboarding
#### role-id
The role to update in onboarding
#### emoji
The emoji to add
### /timestamp

> Usable in DMs: true

> Cooldown: 3 second(s)

Calculate the unix timestamp for a moment in time, which Discord displays with timezones applied
#### start (optional)
The timestamp to start from (default: now)
#### days-from-start (optional)
86400 seconds
#### hours-from-start (optional)
3600 seconds
#### minutes-from-start (optional)
60 seconds
### /version

> Usable in DMs: true

> Cooldown: 3 second(s)

Get HorizonsBot's version notes
#### notes-length
> Choices: `Last version`, `Full change log`

Get the changes in last version or the full change log
