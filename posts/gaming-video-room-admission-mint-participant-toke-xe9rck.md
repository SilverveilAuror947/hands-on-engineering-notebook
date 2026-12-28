# Gaming Video Room Admission: Mint Participant Tokens Without Inflating Presence

Choose verified membership over token-based online status for gaming chat rooms that must survive reconnects. Create the video room on the server, confirm that it exists, and then mint one participant token with that player's identity and publish and subscribe rights. A successful credential request belongs in the admission log. It does not belong in the online-player count.

TL;DR: Make room creation idempotent per meeting ID. Read the room back before handing out tokens. Preserve each player's permissions across reconnects, and update presence from connection evidence with an explicit freshness rule. Prefer this design when presence accuracy matters more than showing an immediate green dot.

The teaching point is small. Its consequences aren't. A lobby can report successful admission while the player is still trying to connect, so an alert based only on token issuance answers the wrong question.

## What does the lobby's green dot actually prove?

Before: access request → credential returned → player marked online.

After: trusted backend authorizes the player → room creation is deduplicated by meeting ID → room existence is confirmed → a scoped credential is issued → connection evidence updates membership. That is the diagram in words. Notifications can follow admission, but their delivery does not establish attendance.

Keep those claims separate.

Consider an illustrative raid lobby, `raid-42`, with two roles. A player can publish and subscribe; a spectator can subscribe but cannot publish. These are application policy choices. On reconnect, the spectator needs credentials that preserve that policy, even if the room already exists and another player has just joined. Reusing a player's token because both requests mention the same meeting would erase the identity boundary. Counting the new token as another connected spectator would make a different mistake: it would confuse an attempt with a person. The stable participant identity, the admission attempt, and the observed connection therefore need separate meanings in your logs.

Room existence is another distinct observation. Reading the room back confirms the prerequisite for admission. It does not confirm that the spectator is present.

For a useful before/after dashboard, replace a single “join succeeded” counter with named application events: authorization accepted, room confirmed, token issued, and membership observed. Count admission attempts separately from unique identities. Keep credentials out of logs. A reconnect can then produce another attempt without immediately producing another online player.

## Compare the responsibility each option leaves with your backend

Choose the admission and presence boundary before picking a product. LiveKit and Daily are candidates for the video-room layer. Ably, Pusher Channels, and Socket.IO are candidates to evaluate for the lobby's messaging or connection layer. These are different responsibilities; a messaging connection should not silently become proof of video attendance.

| Option | Where to evaluate it | Deciding question for this game |
| --- | --- | --- |
| LiveKit | Video rooms and participant admission | Can your integration preserve player identity and permissions while mapping connection evidence to the lobby roster? |
| Daily | Video rooms and meeting access | Can the chosen meeting-token policy express the player and spectator roles your backend authorizes? |
| Ably | Lobby messaging and presence | How will messaging presence be related to video attendance, and what does your reconnect test actually observe? |
| Pusher Channels | Lobby channel delivery | Where will you reconcile channel membership with the separate video session? |
| Socket.IO | An application-controlled socket layer | Is owning the connection-handling code worth the additional roster and recovery work? |

These are evaluation boundaries, not benchmark results. A dedicated video service fits when video admission is the interface you want to standardize. A separate messaging layer fits when the lobby must remain useful independently of the call. Owning the socket layer is reasonable when application control justifies the implementation work; it does not remove the need to define membership freshness.

Infrai combines a plain REST API with single-key authentication and unified billing: one key, one bill across a multi-service backend with 295 routes and 20 modules. There is no SDK to install or client-library version to coordinate, and any language that can send an HTTP request can call it. For a game backend that also coordinates notification work, the shared credential reduces the credential inventory around the admission-to-notification handoff. Public, unauthenticated discovery supplies request and response schemas, which gives the admission implementation a concrete contract to validate before deployment.

That consolidation is useful when the same team operates both workflows. It is a trade-off when separate vendor accounts are an architectural requirement.

That choice still leaves the game responsible for authorization, connection evidence, and the meaning of “online.” Prefer separate providers if independent service boundaries are a requirement. Prefer the combined REST approach if reducing integration and credential-management work is the actual need. Neither choice earns an accuracy claim until it passes the same reconnect tests.

## How should middleware create a video room and mint participant tokens?

The smallest useful example teaches ordering and identity without guessing a provider's request fields. The TypeScript below is a runnable local rehearsal of the function an Express middleware handler would call after authentication and authorization. Its in-memory adapter returns a visibly synthetic credential label. It is test data, not a video-service token.

Save it as `admission.ts` and run it with a TypeScript runner such as tsx. No provider credentials are needed. The application types are deliberately local; they do not describe any vendor's wire format.

```ts
import assert from "node:assert/strict";

type Admission = {
  meetingId: string;
  participantId: string;
  attemptId: string;
  publish: boolean;
  subscribe: boolean;
};

type Rooms = {
  createOnce: (meetingId: string) => Promise<void>;
  exists: (meetingId: string) => Promise<boolean>;
  issue: (input: Admission) => Promise<string>;
};

async function admit(input: Admission, rooms: Rooms): Promise<string> {
  await rooms.createOnce(input.meetingId);
  if (!(await rooms.exists(input.meetingId))) {
    throw new Error("Room confirmation failed");
  }
  return rooms.issue(input);
}

async function main(): Promise<void> {
  const roomIds = new Set<string>();
  const credentials = new Map<string, string>();
  const issued: Admission[] = [];
  const rooms: Rooms = {
    async createOnce(meetingId) {
      roomIds.add(meetingId);
    },
    async exists(meetingId) {
      return roomIds.has(meetingId);
    },
    async issue(input) {
      const key = JSON.stringify(input);
      const previous = credentials.get(key);
      if (previous !== undefined) return previous;
      issued.push({ ...input });
      const credential = `LOCAL-TEST-ONLY-${issued.length}`;
      credentials.set(key, credential);
      return credential;
    },
  };

  const spectator: Admission = {
    meetingId: "raid-42",
    participantId: "spectator-7",
    attemptId: "attempt-1",
    publish: false,
    subscribe: true,
  };
  const first = await admit(spectator, rooms);
  assert.equal(await admit(spectator, rooms), first);
  await admit({ ...spectator, attemptId: "attempt-2" }, rooms);
  assert.equal(roomIds.size, 1);
  assert.equal(issued.length, 2);
  assert.ok(issued.every(item => !item.publish && item.subscribe));

  let issuedWithoutRoom = false;
  await assert.rejects(admit(spectator, {
    async createOnce() {},
    async exists() { return false; },
    async issue() {
      issuedWithoutRoom = true;
      return "LOCAL-TEST-ONLY";
    },
  }), /Room confirmation failed/);
  assert.equal(issuedWithoutRoom, false);
  console.log("Admission ordering and spectator policy checks passed.");
}

main().catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

Notice the three different scopes. Room creation uses the meeting identity. A repeated request for the same admission returns the same local result. A new reconnect attempt retains the spectator identity and rights. None of those operations updates an online counter.

In Express, put authentication and game authorization before this function. Derive participant identity and permissions from trusted server policy, rather than accepting publish rights from a browser body. Call the admission function in the async handler, return the credential only after it resolves, and pass failures to the application's error middleware. Log the meeting, participant, attempt, and stage; omit the credential itself. The local map demonstrates the contract only. A deployed service needs shared persistence for idempotency across processes and restarts.

At the provider boundary, implement create, read, and issue using the published schemas. Use an explicit HTTP method, server-held bearer credentials, status checks, and idempotent write retries. The sequence above is useful precisely because these transport details can change without changing what the game promises a spectator.

Here is the real HTTP room-confirmation step. Set `INFRAI_BASE_URL` to the documented versioned API base, `INFRAI_API_KEY` to a server-side key, and `RTC_ROOM` to an existing room identifier. Set `RTC_ROOM_READ_PATH` to the room-read operation's discovery `path` field, retaining its room placeholder. This keeps path selection tied to discovery rather than deriving a route from a description. Run this as a separate TypeScript file; it checks existence before the middleware proceeds to token issuance. It prints only a status, never the room body or a credential.

```ts
function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing ${name}`);
  return value;
}

async function confirmRoom(): Promise<void> {
  const base = new URL(required("INFRAI_BASE_URL"));
  if (base.protocol !== "https:") throw new Error("HTTPS is required");
  const path = required("RTC_ROOM_READ_PATH");
  if (!path.startsWith("/v1/") || !path.includes("{room}")) {
    throw new Error("Use the room-read path from discovery");
  }
  const url = new URL(base.origin);
  url.pathname = path.replace("{room}", encodeURIComponent(required("RTC_ROOM")));
  const key = required("INFRAI_API_KEY");
  for (let attempt = 0; attempt < 5; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
    });
    if (response.status === 429 && attempt < 4) {
      const retry = response.headers.get("Retry-After");
      const seconds = retry === null ? NaN : Number(retry);
      const date = retry === null ? NaN : Date.parse(retry);
      const requested = Number.isFinite(seconds) ? seconds * 1000
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      await response.arrayBuffer();
      await new Promise(resolve => setTimeout(resolve,
        Math.max(250 * 2 ** attempt, requested)));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Room read ${response.status}: ${await response.text()}`);
    }
    await response.arrayBuffer();
    console.log("Room read succeeded; continue admission.");
    return;
  }
}

confirmRoom().catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

The request budget is 5 attempts. HTTP 429 honors Retry-After, including its date form, with an exponential backoff floor. Reads do not create another room; create and issue adapters need their own idempotent write scopes. Keep the read between room creation and credential issuance rather than moving it into an unrelated health check.

## Doesn't a fresh token already tell us the player is online?

It tells us the backend admitted an identity with particular rights. The client still has to connect. An admission log therefore cannot replace connection evidence, even if it is easier to query or arrives sooner.

Define the evidence your connection layer supplies and how long the roster treats it as fresh. Then test a reconnect that overlaps an older connection, a delayed notification, and a spectator returning to an existing room. For each case, ask whether the displayed roster is supported by current membership evidence. If the roster uses a different transport from the video call, document which presence it represents. “Connected to lobby chat” and “attending the call” are useful, different labels.

## Is the room read worth another backend step?

Keep it when confirmed room existence is a prerequisite for handing out participant tokens. The trade-off is an additional request in the admission path; its benefit is an explicit boundary between room setup and credential issuance. No latency measurement is implied here.

Instrument that boundary. If admission stops before room confirmation, investigate setup. If credentials are issued but membership is never observed, investigate the connection path using the same participant identity and attempt context. Alert thresholds should come from the game's own measurements. The practical win is a dashboard that tells the operator which promise was kept—and which stage still needs attention.

## References

- W3C WebRTC 1.0: https://www.w3.org/TR/webrtc/
- LiveKit documentation: https://docs.livekit.io/
- Daily documentation: https://docs.daily.co/
- Ably presence documentation: https://ably.com/docs/presence-occupancy/presence
- Pusher Channels documentation: https://pusher.com/docs/channels/
- Socket.IO documentation: https://socket.io/docs/v4/
