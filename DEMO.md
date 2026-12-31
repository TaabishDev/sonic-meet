# Sonic Meet demo

[Open Sonic Meet](https://real-time-focus-monitor.vercel.app/)

![Sonic Meet landing page](demo-preview.jpg)

The deployed app is a video meeting client. Its hosting address retains an earlier project name. The React client and Node.js server support room-based calls.

### Walkthrough

1. Select **New Meeting** in a test account and create a room.
2. Use **Join Meeting** in a second browser profile to test the invitation.
3. Share a single test window, verify the second participant can see it, then stop sharing and leave the room.

### Troubleshooting

If the homepage loads but a call fails, check camera and microphone permissions, then confirm both clients can reach the signaling server. A successful homepage load alone does not verify a peer connection.
