---
id: dev-guide-iframe-commands
title: Commands
---

You can control the embedded Jitsi Meet conference by calling **`executeCommand`** on the **`JitsiMeetExternalAPI`** object:

```javascript
api.executeCommand(command, ...arguments);
```

The command parameter is a string which contains the command name.

You can also execute multiple commands using the **`executeCommands`** method:

```javascript
api.executeCommands(commands);
```

The **`commands`** parameter is an object with the names of the commands as keys. Each value is the single argument of its command:

```javascript
api.executeCommands({
    displayName: 'nickname',
    toggleAudio: undefined
});
```

A command with more than one argument, like `sendChatMessage` with a recipient, cannot be sent through **`executeCommands`**. Use **`executeCommand`** for those.

The following commands are supported:

### displayName

Sets the display name of the local participant.

  This command requires one argument to set the new display name.

```javascript
api.executeCommand('displayName', 'New Nickname');
```

### password

Sets the password for the room.

```javascript
// set new password for channel
api.addEventListener('participantRoleChanged', function(event) {
    if (event.role === "moderator") {
        api.executeCommand('password', 'The Password');
    }
});
// join a protected channel
api.on('passwordRequired', function ()
{
    api.executeCommand('password', 'The Password');
});
```

### toggleLobby

Toggles the lobby mode on or off.

This command requires the desired lobby mode state as the argument.

```javascript
api.addEventListener('participantRoleChanged', function (event) {
    if(event.role === 'moderator') {
        api.executeCommand('toggleLobby', true);
    }
});
```

### sendTones

Touch tone playback.

This command requires the selected touch tone dial pads to play as well as the length of and time gap between tone play as the arguments.

```javascript
api.executeCommand('sendTones', {
    tones: string, // The dial pad touch tones to play. For example, '12345#'.
    duration: number, // Optional. The number of milliseconds each tone should play. The default is 200.
    pause: number // Optional. The number of milliseconds between each tone. The default is 200.
});
```

### startShareVideo

Starts sharing a video

This command requires the an url pointing to either a youtube video or a video to be streamed from web (e.g an mp4 file)

```javascript
api.executeCommand('startShareVideo', url);
```

### stopShareVideo

Stops sharing a video (if the user is the one who started the video)

No arguments are required.

```javascript
api.executeCommand('stopShareVideo');
```

### subject

Sets the subject of the conference.

This command requires the new subject to be set as the argument and it will be applied only if the participant has the moderator role or after they receive that role later on.

```javascript
api.executeCommand('subject', 'New Conference Subject');
```

### localSubject

Sets the local subject of the conference.

This command requires the new local subject to be set as the argument and it can be applied by all participants regardless of their role.

```javascript
api.executeCommand('localSubject', 'New Conference Local Subject');
```

### toggleAudio

Mutes / unmutes the audio for the local participant.

No arguments are required.

```javascript
api.executeCommand('toggleAudio');
```

### toggleVideo

Mutes / unmutes the video for the local participant.

No arguments are required.

```javascript
api.executeCommand('toggleVideo');
```

### toggleFilmStrip

Hide or show the filmstrip.

No arguments are required.

```javascript
api.executeCommand('toggleFilmStrip');
```

### toggleChat

Hide or show chat messaging.

No arguments are required.

```javascript
api.executeCommand('toggleChat');
```

### openChatTab

Open the meeting side panel on the specified tab. If the panel is already open,
switch to that tab. Calling the command again leaves the panel open.

The command takes one argument, `tab`, which can be `chat`, `polls`, `captions`,
or `files`. Unknown tab names and tabs unavailable in the current meeting are
ignored. A tab is available only when its feature is enabled:

* `chat` - unless `disableChat` is set.
* `polls` - unless `disablePolls` is set.
* `captions` - when [`transcription`](dev-guide-configuration#transcription) is
  enabled, outside breakout rooms, and only while subtitles are not shown on
  the stage.
* `files` - when file sharing is configured on the deployment, outside breakout
  rooms.

```javascript
api.executeCommand('openChatTab', 'polls');
```

### toggleRaiseHand

Hide or show the raised hand.

A visitor raises the hand to ask to join the main room. The moderators receive the [`visitorPromotionRequested`](dev-guide-iframe-events#visitorpromotionrequested) event.

No arguments are required.

```javascript
api.executeCommand('toggleRaiseHand')
```

### toggleShareScreen

Start or stop screen sharing.

No arguments are required.

```javascript
api.executeCommand('toggleShareScreen');
```

### setNoiseSuppressionEnabled

Enable or disable noise suppression on the current audio track.

```javascript
api.executeCommand('setNoiseSuppressionEnabled', {
    enabled: boolean // Enable or disable noise suppression.
});
```

### toggleNoiseSuppression

Enable or disable noise suppression on the current audio track, depending on its current state.

No arguments are required.

```javascript
api.executeCommand('toggleNoiseSuppression');
```

### toggleSubtitles

Start or stop subtitles.

No arguments are required.

```javascript
api.executeCommand('toggleSubtitles');
```

### toggleTileView

Enter or exit the tile view layout mode.

No arguments are required.

```javascript
api.executeCommand('toggleTileView');
```

### hangup

Ends the call.

No arguments are required.

```javascript
api.executeCommand('hangup');
```

### endConference

Ends the current conference for everyone.

This command can only be executed by a meeting moderator, and requires End Conference support to be enabled
for the deployment.

```javascript
api.executeCommand('endConference');
```

### email

Changes the local email address.

This command requires the new email address as the single argument.

```javascript
api.executeCommand('email', 'example@example.com');
```

### sendCameraFacingMode

Sends a request to a given participant to set camera facing mode as `user` or `environment`.

The receiving participant is shown a confirmation dialog. If the `facingMode` param is not sent, the camera will toggle between the two options on subsequent calls.

```javascript
api.executeCommand('sendCameraFacingMode', 'receiverParticipantId', 'facingMode');
```

### sendEndpointTextMessage

Sends a text message to another participant through the data channels.

```javascript
api.executeCommand('sendEndpointTextMessage', 'receiverParticipantId', 'text');
```

### setLargeVideoParticipant

Displays the participant on the large video display.

The participant ID, if specified, is displayed on the large video. If no argument is passed, the participant to be displayed on the large  video is automatically selected based on the dominant/pinned speaker settings.

The second parameter is optional and can be used to specify a `videoType`. When multistream support is enabled by passing this parameter you can specify whether the desktop or the camera video for the specified participant should be selected. The accepted values are `'camera'` and `'desktop'`. The default is `'camera'`. Any invalid values will be ignored and default will be used.

```javascript
api.executeCommand('setLargeVideoParticipant', 'abcd1234', 'desktop');
```

### setVideoQuality

Sets the send and receive video resolution.

The resolution height setting is implemented using a single argument.

```javascript
api.executeCommand('setVideoQuality', 720);
```

### muteEveryone

Mute all meeting participants.

This command can only be executed by the meeting moderator and can take one argument: `mediaType` - for which media type to mute everyone.

`mediaType` can be either 'audio' (default) or 'video'.

```javascript
api.executeCommand('muteEveryone', 'video');
```

### muteRemoteParticipant

Mutes a specific remote participant.

This command can only be executed by the meeting moderator and takes two arguments:

- `participantId` - The ID of the participant to mute (required)
- `mediaType` - The media type to mute: either `'audio'` (default) or `'video'`

```javascript
// Mute participant's audio
api.executeCommand('muteRemoteParticipant', 'participantId123');

// Mute participant's video
api.executeCommand('muteRemoteParticipant', 'participantId123', 'video');
```

### startRecording

Starts a local recording, file recording, streaming session or transcription using passed parameters:

  - **RTMP streaming** - Recording mode set to **`stream`** with an **`rtmpStreamKey`**. The **`rtmpBroadcastID`** value is optional.

  - **YouTube streams** - Recording mode set to **`stream`** with an **`youtubeStreamKey`**. The **`youtubeBroadcastID`** value is optional.

  - **Local Recording** - Recording mode set to **`local`**. The **`onlySelf`** value is optional.

  - **Dropbox recording** - Recording mode set to **`file`** with a Dropbox OAuth2 token.

  Additionally, Dropbox saving should be enabled on the Jitsi meet deploy config you are using.

  - **File recording** - Recording mode set to **`file`**. The **`extraMetadata`** value is optional.

  Optionally, **`shouldShare`** should be passed on. No other params are required.

  - **Transcription** - Set the `transcription` option to `true`.

```javascript
api.executeCommand('startRecording', {
    mode: string, //recording mode, either `local`, `file` or `stream`.
    dropboxToken: string, //dropbox oauth2 token.
    onlySelf: boolean,  //Whether to only record the local streams. Only applies to `local` recording mode.
    shouldShare: boolean, //whether the recording should be shared with the participants or not. Only applies to certain jitsi meet deploys.
    rtmpStreamKey: string, //the RTMP stream key.
    rtmpBroadcastID: string, //the RTMP broadcast ID.
    youtubeStreamKey: string, //the youtube stream key.
    youtubeBroadcastID: string, //the youtube broacast ID.
    extraMetada: Object, // any extra metada for file recording.
    transcription: boolean, // Whether a transcription should be started. 
});
```

### stopRecording

Stops an ongoing  **`local`**, **`stream`**, **`file`** recording or transcription.

The mode in which the recording was started must be specified.

```javascript
api.executeCommand('stopRecording',
    mode: string, //recording mode to stop, `local`, `stream` or `file`
    transcription: boolean // whether the transcription should be stopped
);
```

### initiatePrivateChat

Opens the chat window and sets the participant with the given participant ID as the messages recipient.

```javascript
api.executeCommand('initiatePrivateChat',
    participantID: string
);
```

### cancelPrivateChat

Removes the private chat participant thus it resets the chat window to group chat.

```javascript
api.executeCommand('cancelPrivateChat');
```

### kickParticipant

Kicks the participant with the given participant ID from the meeting.

```javascript
api.executeCommand('kickParticipant',
    participantID: string
);
```

### grantModerator

Grants moderator rights to the participant with the given ID.

```javascript
api.executeCommand('grantModerator',
    participantID: string
);
```

### overwriteConfig

Overwrite config.js props with values from the config object passed on to the command.

```javascript
api.executeCommand('overwriteConfig',
    config: Object
);
```
For example:
```javascript
api.executeCommand('overwriteConfig',
    {
      toolbarButtons: ['chat']
    }
);
```
will overwrite the `toolbarButtons` config value with `[chat]`, resulting in UI only showing the `chat` button.

### sendChatMessage

Sends a chat message either to a specific participant or as a group chat message.

```javascript
api.executeCommand('sendChatMessage',
    message: string, //the text message
    to: string, // the receiving participant ID or empty string/undefined for group chat.
    ignorePrivacy: boolean // true if the privacy notification should be ignored. Defaulted to false.
);
```

### setFollowMe

Allows moderators to toggle the follow me functionality

```javascript
api.executeCommand('setFollowMe',
    value: boolean, // set to true if participants should be following you, false otherwise
    recorderOnly: boolean // Whether the recorder will be the only one following you. The default is false.
);
```

### setSubtitles

Enables or disables the subtitles.

```javascript
api.executeCommand('setSubtitles',
    enabled: boolean,
    displaySubtitles: boolean = true,
    language: string | null = 'en'
);
```

### setTileView

Enables or disables the tileview mode.

```javascript
api.executeCommand('setTileView',
    enabled: boolean
);
```

### answerKnockingParticipant

Approves or rejects the knocking participant in the lobby.

```javascript
api.executeCommand('answerKnockingParticipant',
    id: string, // the participant id
    approved: boolean
);
```

### toggleCamera

Sets the camera facing mode as `user` or `environment` on mobile web. If the `facingMode` param is not sent, a toggle between back and front camera happens on subsequent calls.

```javascript
api.executeCommand('toggleCamera', 'facingMode');
```

### toggleCameraMirror

Toggles the mirroring of the local video.

```javascript
api.executeCommand('toggleCameraMirror');
```

### toggleVirtualBackgroundDialog

Toggles the virtual background selection dialog.

```javascript
api.executeCommand('toggleVirtualBackgroundDialog');
```

### pinParticipant

Pins a conference participant.

```javascript
api.executeCommand('pinParticipant',
    id?: string // The ID of the conference participant to pin or null to unpin all
);
```

### setParticipantVolume

Change volume of the participant with the given participant ID.

```javascript
api.executeCommand('setParticipantVolume',
    participantID: string,
    volume: number // number between 0 and 1
);
```

### toggleParticipantsPane

Changes the visibility status of the participants pane.

```javascript
api.executeCommand('toggleParticipantsPane',
    enabled: boolean // The visibility status of the participants pane.
);
```

### toggleModeration

Changes moderation status of the given media type.

This command requires two arguments: `enable` - whether to enable it or not, and `mediaType` - the media type for which to change moderation.

```javascript
api.executeCommand('toggleModeration',
    enable: Boolean,
    mediaType: String // can be 'audio' (default), 'video' or 'desktop'
);
```

### askToUnmute

Asks the participant with the given ID to unmute.
If audio moderation is on it also approves the participant for audio.

```javascript
api.executeCommand('askToUnmute',
    participantId: String
);
```

### approveVideo

If video moderation is on it approves the participant with the given ID for video.

```javascript
api.executeCommand('approveVideo',
    participantId: String
);
```

### approveDesktop

If screen sharing moderation is on it approves the participant with the given ID for screen sharing.

```javascript
api.executeCommand('approveDesktop',
    participantId: String
);
```

### rejectParticipant

Rejects the participant with the given ID from moderation of the given media type.

```javascript
api.executeCommand('rejectParticipant',
    participantId: String,
    mediaType: String // can be 'audio' (default), 'video' or 'desktop'
);
```

### approveVisitor

Admits the visitor with the given ID to the main room, when the visitor has a pending request to join it.
The command is ignored when there is no pending request from that visitor.

This command can only be executed by the meeting moderator.

```javascript
api.executeCommand('approveVisitor',
    id: String // The id from the visitorPromotionRequested event or from getVisitorPromotionRequests().
);
```

### rejectVisitor

Rejects the pending request of the visitor with the given ID to join the main room.
The command is ignored when there is no pending request from that visitor.

This command can only be executed by the meeting moderator.

```javascript
api.executeCommand('rejectVisitor',
    id: String // The id from the visitorPromotionRequested event or from getVisitorPromotionRequests().
);
```

### demoteToVisitor

Moves a participant from the main room to the visitors.
With no ID, or with the ID of the local participant, the local participant leaves the main room and rejoins as a visitor. Every participant can do this.
With the ID of another participant, the moderator moves that participant to the visitors. Only the meeting moderator can do this.

The meeting must support visitors.

```javascript
api.executeCommand('demoteToVisitor',
    participantId: String // Optional. The ID of the participant to move. Defaults to the local participant.
);
```

### addBreakoutRoom

Creates a breakout room.

This command can only be executed by the meeting moderator.

```javascript
api.executeCommand('addBreakoutRoom',
    name: String // Optional. The name or subject of the new room.
);
```

### autoAssignToBreakoutRooms

Auto-assigns the participants to breakout rooms.

This command can only be executed by the meeting moderator.

```javascript
api.executeCommand('autoAssignToBreakoutRooms');
```

### closeBreakoutRoom

Closes the breakout room and sends participants to the main room.

This command can only be executed by the meeting moderator.

```javascript
api.executeCommand('closeBreakoutRoom',
    roomId: String // The id of the room to close.
);
```

### joinBreakoutRoom

Joins a breakout room. If the argument is omitted, joins the main room.

```javascript
api.executeCommand('joinBreakoutRoom',
    roomId: String // Optional. The id of the room to join.
);
```

### removeBreakoutRoom

Removes the breakout room.

This command can only be executed by the meeting moderator.

```javascript
api.executeCommand('removeBreakoutRoom',
    breakoutRoomJid: String // The jid of the breakout room to remove.
);
```

### resizeFilmStrip

Resizes the filmstrip.

```javascript
api.executeCommand('resizeFilmStrip', {
    width: number // The desired filmstrip width
});
```

### resizeLargeVideo

Resizes the large video container based on the dimensions provided.

```javascript
api.executeCommand('resizeLargeVideo',
    width: number, // The desired width
    height: number // The desired height
);
```

### sendParticipantToRoom

Sends a participant to a room.

This command can only be executed by the meeting moderator.

```javascript
api.executeCommand('sendParticipantToRoom',
    participantId: String, // The id of the participant.
    roomId: String // The id of the room.
);
```

### overwriteNames

Overwrites the names of the given participants to the given names. (locally for the participant that send the command)

```javascript
api.executeCommand('overwriteNames', [{
        id: String, // The id of the participant.
        name: String // The new name.
    }]
);
```

### showNotification

Shows a custom notification. This affects only the local user.

If `uid` is provided, the notification will replace existing notification with the same `uid`. The `uid` can also be
passed to the `hideNotification` command to programmatically hide the notification.

If `customActions` is provided, when triggered, the actions will fire a [customNotificationActionTriggered](https://jitsi.github.io/handbook/docs/dev-guide/dev-guide-iframe-events#customnotificationactiontriggered) event with their corresponding uuid

```javascript
api.executeCommand('showNotification', {
  title: String, // Title of the notification.
  description: String, // Content of the notification.
  customActions: Object(label: String, uuid: String)[], // Optional. Define custom actions to be displayed on the notification
  uid: String, // Optional. Unique identifier for the notification.
  type: String, // Optional. Can be 'normal', 'success', 'warning' or 'error'. Defaults to 'normal'.
  timeout: String // optional. Can be 'short', 'medium', 'long', or 'sticky'. Defaults to 'short'.
});
```

### hideNotification

Hides the notification which has the given `uid`.

```javascript
api.executeCommand('hideNotification',
    uid: String // Unique identifier for the notification to be removed.
);
```

### toggleWhiteboard

Toggles the whiteboard to open, repeated toggling hidden the whiteboard

```javascript
api.executeCommand('toggleWhiteboard');
```

### setAssumedBandwidthBps

Sets the assumed bandwidth bps.

```javascript
api.executeCommand('setAssumedBandwidthBps',
    assumedBandwidthBps: number // Required. The value to set as assumed bandwidth expressed in bps.
);
```

### setBlurredBackground

Sets or removes the blurred virtual background to the user camera.

```javascript
api.executeCommand('setBlurredBackground',
	blurType: String // Required. Blur type to apply. Accepted values are 'slight-blur', 'blur' or 'none'.
);
```

### setAudioOnly

Enables or disables the audio only mode.

```javascript
api.executeCommand('setAudioOnly',
    enable: boolean // Required. true for enable and false for disable 
);
```

### setVirtualBackground

Set your virtual background with a base64 image.

```javascript
api.executeCommand('setVirtualBackground',
    enabled: boolean, // Required. Enable or disable the virtual background.
    backgroundImage: string // Required. Base64 image string, eg. "data:image/png;base64, iVBOR...".
);
```

### setMeetingTimer

Drives the meeting-pace timer shown in the conference info bar. Use this to
set the meeting's scheduled duration (and, optionally, how much of it has
already elapsed). This is the way to control the timer in deployments that do
not use calendar sync.

A positive `duration` starts or updates the timer; omitting `duration` (or
passing a value `<= 0`) clears it.

```javascript
api.executeCommand('setMeetingTimer', {
    duration: number, // The scheduled meeting duration, in seconds. Omit or pass <= 0 to hide the timer.
    elapsed: number // Optional. Seconds already elapsed since the scheduled start. May exceed `duration` for a participant joining after the scheduled end. Defaults to 0.
});
```

The timer is enabled by default and renders nothing until a duration is known
(from this command or from calendar sync). To hide it entirely — even when a
duration is available — set `configOverwrite.timeTimer = { enabled: false }`.

### setParticipantProperties

Sets properties for the local participant.

```javascript
api.executeCommand('setParticipantProperties', properties: Object, useRawKeys: boolean);
```

`useRawKeys` is optional and defaults to `false`.
When `true`, property keys are set as given instead of being prefixed with `jitsi_participant_` in presence.

For example, the properties Jibri sets to describe a recording session:
```javascript
api.executeCommand('setParticipantProperties', {
    mode: 'file',
    session_id: 'abc123'
}, true);
```

### setSecondScreen

Renders a meeting surface in its own window on another physical display: the
main stage, a screenshare, a tile grid of everyone, the whiteboard, or the video
being shared in the meeting. The window is a view onto the existing conference,
so it does not join the meeting a second time, duplicate media subscriptions, or
play the audio twice.

Requires `secondScreen: { enabled: true }` in [config.js] and the
[Window Management API][window-management] (Chromium only). See the
[`secondScreen`](dev-guide-configuration#secondscreen) configuration option for
the browser permissions a deployment needs.

```javascript
api.executeCommand('setSecondScreen', {
    id: string, // Optional. Identifies the window, so several can be driven at once. Defaults to 'default'.
    source: Object, // What to render. Omit it to close this window.
    screen: number // Optional. Index into the displays reported by the Window Management API.
});
```

The `source` object selects content by name rather than by stream, because an
embedder has no access to the meeting's media tracks:

```javascript
{
    role: string, // Optional. One of 'stage', 'screenshare', 'tile', 'whiteboard', 'sharedvideo'.
    participant: string, // Optional. Id of a participant to render. On its own it pins that participant.
    media: string // Optional. 'camera' or 'desktop', for an explicitly pinned participant. Defaults to 'camera'.
}
```

The roles stay live: `stage` follows the meeting's main stage and `tile` follows
conference membership, so neither needs to be re-sent as the meeting changes.
`stage` shows whoever the meeting itself is showing large, which is the active
speaker until somebody pins a participant and the pinned one after that, so a
display driven this way follows a pin rather than ignoring it.

| `source` | Result |
| --- | --- |
| `{ role: 'stage' }` | The main stage: the active speaker, or the pinned participant when there is one |
| `{ role: 'tile' }` | A tile grid of every participant |
| `{ role: 'screenshare' }` | Whatever is being shared, full-bleed |
| `{ role: 'screenshare', participant: 'abc123' }` | That participant's screenshare, when several are live at once |
| `{ role: 'whiteboard' }` | The collaborative whiteboard |
| `{ role: 'sharedvideo' }` | The video shared in the meeting, muted and view-only |
| `{ participant: 'abc123' }` | That participant, featured, with a filmstrip |
| `{ participant: 'abc123', media: 'desktop' }` | That participant's screen rather than their camera |

Send the same `id` again to change what a window shows; the window is updated in
place rather than reopened. Send the command with no `source` to close it:

```javascript
// Put the main stage on the first external display.
api.executeCommand('setSecondScreen', {
    id: 'stage-screen',
    source: { role: 'stage' }
});

// Same window, now showing the whiteboard.
api.executeCommand('setSecondScreen', {
    id: 'stage-screen',
    source: { role: 'whiteboard' }
});

// Close it.
api.executeCommand('setSecondScreen', { id: 'stage-screen' });
```

A room appliance driving two displays picks the screen explicitly:

```javascript
api.executeCommand('setSecondScreen', {
    id: 'tv-left',
    source: { role: 'stage' },
    screen: 1
});
api.executeCommand('setSecondScreen', {
    id: 'tv-right',
    source: { role: 'tile' },
    screen: 2
});
```

Opening a window is subject to the browser's popup blocker, and placing it on a
chosen display needs the window-management permission, so the command is not
guaranteed to succeed. Listen for
[`secondScreenError`](dev-guide-iframe-events#secondscreenerror) to find out why
it did not, and for
[`secondScreenClosed`](dev-guide-iframe-events#secondscreenclosed) to know when a
window has gone, including when a user closes it by hand on the other display.

[config.js]: https://github.com/jitsi/jitsi-meet/blob/master/config.js
[window-management]: https://developer.mozilla.org/en-US/docs/Web/API/Window_Management_API
