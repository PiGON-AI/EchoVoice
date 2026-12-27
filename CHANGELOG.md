# Changelog

## 1.5.1

> **Milo says:** Happy New Year! The Midnight Host just joined Santa, the Elf and Blitzen: he counts down like it's midnight and finishes every reply with cheering and a party blower. The holidays now last until January 6. And if I talk too slowly for you, you can speed me up: 1.25×, 1.5× or 2×.

*Why this release: one New Year voice, holidays that run through Three Kings' Day, and the talking speed you asked for.*

- **A New Year voice: the Midnight Host.** Status-bar menu → *Per-partner voices*, or *Choose Kokoro Voice*. A countdown host, a blend of two Kokoro voices tuned by ear in the listening lab, with a ▶ sample. He ends every reply with cheering and a party blower; `echovoice.halloween.endSound` turns the sound off and keeps the voice. Like every seasonal voice, he never expires. With EchoAvatar's New Year build, Milo wears his costume when he speaks.
- **The holidays run through January 6.** The Christmas voices and the Midnight Host stay at the top of the voice list until Three Kings' Day (it was January 1), in one group called *Christmas and New Year*. EchoAvatar's seasons change the same way.
- **Choose how fast replies are read: 1×, 1.25×, 1.5× or 2×.** You told us the voices were too slow. Status-bar menu → *Talking speed*: one choice for every voice and every partner, starting with the next reply, and the voice keeps its pitch. Until you choose, nothing changes; once you do, it takes the place of the separate Kokoro, Piper and System voice speed settings. The seasonal end sounds and the ▶ samples stay at their own pace.
- **Heard in the meeting.** During an EchoLive call, Milo's window is silent on purpose, so lines meant for the meeting could play there without anyone hearing them. EchoVoice now plays those itself: the spoken recording notice and, with EchoLive's New Year build, the chat messages Milo reads. His other lines stay as they were.
- **For extension authors:** `echovoice.speakText` takes two new marks, each exactly `true`. `meeting: true` is for the people in a call: EchoVoice plays it itself, never in EchoAvatar's window. `neverInCall: true` is the opposite: the line is dropped during a call, stopped if one starts, and resolves `false`. If both are set, `neverInCall` wins.

## 1.4.0

> **Milo says:** Merry Christmas! Santa, the Elf and Blitzen the reindeer just moved in, and each of them makes a little sound when they finish talking. I'll also stay quiet while you're on an EchoLive call, react to more of your emoji, and read your longest replies in your ElevenLabs voice.

*Why this release: Christmas, and quiet. Three voices tuned by ear, Milo holding his tongue during a call, and fixes for the rare cases that could freeze or silence EchoVoice. Ships alongside EchoAvatar's Christmas build.*

- **Three Christmas voices: Santa, the Elf and Blitzen the reindeer.** Status-bar menu → *Per-partner voices*, or *Choose Kokoro Voice*. Like the other seasonal voices, each is a blend of two Kokoro voices tuned by ear in a listening lab, with a ▶ sample, and each ends every reply with its sound. Christmas runs from December 1 through New Year's Day, so they sit at the top of the list then; like every seasonal voice, they never expire. With EchoAvatar's Christmas build, Milo wears the costume of the voice that is speaking.
- **A lighter package.** The Halloween and Thanksgiving end sounds left the package; they'll come back later as season packs. Until then the Witch, the Pumpkin, the Ghost and the Turkey speak without their sound (their ▶ samples still end with it). EchoVoice is now 8.5 MB to download.
- **Milo is quiet during an EchoLive call.** While a call is live, partners' replies aren't read aloud, in any window or editor on the machine, and a reply that was playing when the call started stops. They aren't saved for later either, so nothing bursts out when the call ends. What you ask for still speaks: Replay, voice samples, and lines other extensions ask Milo to say (like EchoLive's recording notice). Reading aloud resumes when the call ends. It needs EchoLive's Christmas build; if EchoLive closes without saying goodbye, Milo speaks again within three minutes.
- **ElevenLabs reads long replies.** A reply was sent as one request with a 20-second wait, so on a slower model a reply over about 1,000 characters missed it and fell back to your system voice. Now a reply over 500 characters goes in pieces at sentence boundaries, the first one short so speech starts sooner, each made while the one before plays. Stop cancels them all. If something fails partway, your system voice reads only the rest.
- **Milo reacts to more of your emoji.** With EchoAvatar's Christmas build, a reply can bring up to seven reactions (was four), and only emoji Milo actually knows count, each once, in order, so an emoji he has no reaction for no longer uses up a slot. With an older EchoAvatar, nothing changes.
- **No more freezes on strange text.** A reply made of thousands of blank lines or unclosed `[` brackets could make the text cleanup run for seconds (200 KB of blank lines took 46 seconds) while the editor waited. It's now at most a third of a second on anything we could throw at it. In every release since 0.2.0; ordinary replies were never affected.
- **A huge burst can't silence a conversation.** If over 512 MB was added to a transcript between two reads, the read failed and that conversation went quiet for good. EchoVoice now reads new text in 64 MB pieces. Very rare, and fixed.
- **Keeping up with the partners.** Kimi Code's new "forked" record (a conversation branched from another) is recognized and never spoken; it no longer counts toward the "can't read" warning. Kimi Code now speaks in a project whose folder name has a hyphen (like `my-app`); before, its replies there stayed quiet. Claude Code 2.1.336, Codex up to 0.176 (preview), Kimi Code 2.9 and Antigravity were checked against real conversations and needed nothing else.
- **For extension authors:** `echovoice.callState({ inCall })` tells EchoVoice a call started (`true`) or ended (`false`). Each `true` holds the quiet for three minutes, so send it again at least that often while the call lasts. It takes a real boolean only, resolves `{ ok: true }` or `{ ok: false, why: "bad-request" }`, and never throws. Nothing about the call is passed or read.

## 1.3.0

> **Milo says:** Happy Thanksgiving! Three new voices joined us: the Pilgrim, the Pumpkin, and a Turkey who gobbles when he's done talking. You can hear every voice before you pick it now, and if you have an OpenAI or Fish Audio key, their voices can read to you too. Replies also speak in the window they belong to.

*Why this release: Thanksgiving, and choice. Three voices tuned by ear, a way to hear any voice before you pick it, and two more cloud voices with your own key. Ships alongside EchoAvatar's Thanksgiving build.*

- **Three Thanksgiving voices: Pilgrim, Pumpkin and Turkey.** Status-bar menu → *Per-partner voices*, or *Choose Kokoro Voice*. The Pilgrim is an old man's voice, the Pumpkin is warm and gentle, and the Turkey gobbles half a second after his last word. Like the Halloween voices, each is a blend of two Kokoro voices tuned by ear in a listening lab. `echovoice.halloween.endSound` turns the gobble off with the other end sounds and keeps the voice. With EchoAvatar's Thanksgiving build, Milo wears the costume of the voice that is speaking.
- **Seasonal voices never expire.** The season that's on sits at the top of the voice list, and every other season waits in one group below the everyday voices, nothing hidden. A seasonal voice you picked keeps speaking all year.
- **Hear a voice before you choose it.** Every Kokoro voice (the seasonal ones too), every OpenAI voice, and five Piper voices have a ▶ play button in the pickers. The samples ship inside EchoVoice (about 1.1 MB together), so they play before anything is downloaded and cost nothing. The other Piper voices have no sample because their licences don't clearly let us ship one.
- **OpenAI's live voices, with your own key.** *EchoVoice: Set OpenAI API Key*, then pick a voice (marin and cedar sound best). They read with real expression, and long replies are made in pieces, two ahead of the one playing, so speech starts in a couple of seconds. These voices understand what they read, so by default (`echovoice.openai.longReplies`, `summarize`) a reply over about 1,200 characters becomes a short spoken summary starting "In short:", keeping numbers, file names and decisions exactly; the full reply stays on screen and in Replay. The summary is checked before it plays and asked for once more if it misses its opening or runs long; after a second miss the better of the two plays. Choose `read` to hear every word: each piece is checked against what OpenAI actually said, and asked for again if words went missing. EchoVoice uses OpenAI's live model, the successor OpenAI names for its speech models that shut down on January 6, 2027. The voices are AI-generated.
- **Fish Audio, with your own key.** *EchoVoice: Set Fish Audio API Key*, then paste a voice ID or the voice's link from fish.audio. Long replies stream in, so a slower model still finishes. The Output log shows each reply's size and list price.
- **Cloud voices are your choice, and your terms.** ElevenLabs, Fish Audio and OpenAI are third-party services: choosing one sends your partners' replies (code blocks removed) to that company with your key, under their terms. The docs and the editor say so once. Any failure falls back to your system voice. Kokoro, Piper and the system voice stay on your computer.
- **Replies speak in the window they belong to.** A Codex or Gemini session speaks in the window that has its folder open; when none does, in the window you used last, so nothing goes silent. A window with no folder open no longer takes replies away from the window you're using.
- **A resumed conversation isn't read aloud.** Resuming an old chat copies its whole history into a new file. EchoVoice now passes over every copied line dated before that file was created, and speaks the new reply.
- **Only the replies meant for you.** Codex's automatic reviews and the reports of helpers your partners start on their own (Codex and Gemini subagents) are recognized and not spoken; the answer you asked for is. A Codex conversation whose header is too large to read whole (over 64 MB) is withheld and the Output log says so. Gemini's long replies are now spoken whole instead of cut off at about 4,000 characters, when the whole text is found and matches the cut one exactly.
- **Code stays out of the voice.** Code blocks are now found by a full Markdown parser (markdown-it, CommonMark), exactly as an editor would show them: fenced with backticks or tildes, indented, inside list items and quotes, or still being written, whatever the line endings. They are removed before anything is spoken or sent to a cloud voice. Before, only closed backtick fences were. If the parser ever failed on a reply, the whole reply would be withheld rather than sent. An HTML `<pre>`, `<script>`, `<style>` or `<textarea>` block is withheld the same way.
- **Keys stay out of the log.** A cloud service's error is logged as its status and code, not its raw text, and every log line passes a check that removes the keys EchoVoice has read and anything shaped like a key.
- **Stop means stop for OpenAI.** A Stop while a reply is still connecting no longer lets it reconnect and send, and a reply that falls back to the system voice closes everything it had started.
- **Keeping up with the partners.** The newest record types from Claude Code, Codex, Kimi Code and Gemini are recognized, checked against a week of real use here with nothing unrecognized.
- **A new icon:** Four Voices.
- **For extension authors:** `echovoice.notice({ kind, id? })` has Milo say a fixed line EchoVoice owns: `"recording"` ("This meeting is being recorded.") or `"recording-stopped"` ("Recording has stopped."), once per `id` on each machine, next in line without cutting what's playing. It resolves `{ ok, reason? }` and never throws. At most two notices wait at once and six are accepted an hour; past that it answers `busy`. EchoLive uses it so both people in a call hear that it's being recorded.

## 1.2.0

*Why this release: Halloween. Three voices tuned by ear in a listening lab, each a blend of two Kokoro voices with its own effect, and each with a sound that plays once the voice is done speaking. Ships alongside EchoAvatar's Halloween build.*

- **Three Halloween voices: Witch, Pumpkin and Ghost.** Status-bar menu → *Per-partner voices* → give any partner, or Milo himself, one of them: they are under *Halloween* at the top of the list. The Witch is thin and sharp with a flutter at the edges; the Pumpkin is low and hollow with a growl; the Ghost wavers in a cold hall. Each is a free local Kokoro voice (a half-megabyte download the first time, after the usual card) with its effect applied as it speaks, sentence by sentence, so the first word still comes fast. With EchoAvatar's Halloween build, Milo wears the costume of the voice that is speaking: each clip EchoVoice hands him now names its voice, and EchoVoice tells him when a reply begins and ends, so he holds the shape through the pauses between sentences instead of drifting back to idle.
- **A sound when the voice is done.** Every reply in a Halloween voice ends with its sound: the Witch cackles, the Pumpkin laughs, the Ghost leaves a haunted hush. It plays after the last sentence, every time, short replies too. `echovoice.halloween.endSound` turns the sound off and keeps the voice. Stop cuts the sound with the reply.
- **The first word comes sooner on Kokoro.** The first thing spoken is now the first sentence alone, never two short ones joined, and a long first sentence is cut at a breath. Replaying 13,642 real replies through the pipeline's timing, the typical wait for the first word halves (3.2 to 1.6 seconds on our test machine) with the same flow between sentences as before. On a machine that synthesizes slower than it speaks, the pauses between sentences on long replies may grow a little in exchange; the pace line in the Output log still says exactly how much. Piper is unchanged.
- **What it costs.** The effect is plain arithmetic, about one percent of the audio's length, so it never shows in the pace line; the Output log says what it took. The three sounds ship inside the package (half a megabyte together), so nothing waits on a download. Credits in `THIRD_PARTY_NOTICES.md`.

## 1.1.1

*Why this release: four things people hit after 1.1.0, found in real Output logs by the EchoAvatar window and fixed within the week. Install it with EchoAvatar 1.1.1.*

- **No more false "I can't read Claude Code".** Claude Code 2.1.289 writes seven new kinds of record, one of them in long bursts, and EchoVoice read a burst as a changed format. It now recognises a Claude Code record by its shape, so a new kind is a new word, not an outage.
- **No more old replies spoken the moment a window opens.** A transcript that appears already full (a fork, a restored chat, a partner migrating its session files) is history now; only a brand-new session is read from the start, and the log says which it saw.
- **A stuck clip in Milo's window no longer stalls a reply for five minutes.** EchoVoice waits about the clip's own length, then clears it and moves on. EchoAvatar 1.1.1 fixes its side too: a clip always finishes, and a reply is never marked spoken by mistake.
- **Kokoro stays fast with many windows open.** At most two windows keep a warm engine; a window that isn't the one speaking lets its model go. Every Kokoro line in the Output log now names its window.

## 1.1.0

*Why this release: Milo talks back. With EchoAvatar 1.1.0 and EchoMemory, you hold a button, ask out loud, and Milo answers from your notes in his own voice. EchoVoice is the voice of that, and the door it all speaks through.*

- **Voice input for the push-to-talk button.** Hold the button in EchoAvatar, speak, and Milo answers. EchoVoice provides the speech-to-text pack: an engine and an English model, about 150 MB, downloaded once after one card that names the size, verified against pinned fingerprints, offline after. Everything you say is transcribed on your machine; EchoMemory receives text only. *Prepare voice input* in the status-bar menu (or *EchoVoice: Prepare Voice Input*) downloads it ahead of time, and the bar shows real progress across the whole download. Built for Windows, Linux and Apple silicon Macs; on a Mac the download ends by running the engine once, so your first push-to-talk isn't kept waiting.
- **Milo has his own voice.** The lines Milo speaks himself (a summary, a greeting, "Codex finished: …") are marked as his. *Per-partner voices* gives him one voice in any engine, Kokoro, Piper, system or ElevenLabs, and he keeps it whatever engine your partners use: Kokoro on the partners and ElevenLabs on Milo works. The voice you pick last is his; his older picks in other engines are cleared. By default he speaks in your computer's own voice, so he works everywhere with no download. *Mute specific partners* has a Milo row, so you can silence him without silencing a partner.
- **One glance, one speaker.** While someone talks, the status bar shows their mark and colour: Milo's robot, Claude Code's sparkle, Codex's terminal, Gemini's telescope, Kimi's rocket, each in the tint Milo's body glows for that partner in EchoAvatar. The name stays beside the mark, so colour is never the only cue.
- **Teach Milo a word.** A name the voices say wrong, fixed in two questions from the menu: the word as written, and how it sounds spelled the easy way ("pie gone"). Milo says it back so you hear it before you keep it. It works for every voice; a blank answer forgets the word.
- **Milo reads developer text better, round four.** Words inside a path or a member go through the reading rules (`src/ui` is "source slash U I", `JSON.parse` is "jason dot parse"); a path from the root says its root (`~/.claude` is "home slash dot claude"); a number with a unit before a noun is said the English way ("a 30 second timeout", "a 92 megabyte download"); AKA, DIY, IIRC, AFAIK, IMHO and friends are spelled; and 24 developer words (iterable, gRPC, zlib, gitkeep, mojibake, erroring…) were each heard and kept by ear before they went in. On 400 real replies, the words the engine has to guess at are now one in 330 (one in 300 in 1.0.0, one in 37 before the lessons). On Piper a long first sentence is cut short so the first word comes sooner; on Kokoro one pause the ramp missed is gone.
- **The suite installs as a ladder.** EchoVoice works on its own; EchoAvatar brings EchoVoice with it; EchoMemory brings both. VS Code won't uninstall EchoVoice while EchoAvatar or EchoMemory needs it, and it names which one. Muting stays yours, always.
- **One place to report a problem or suggest an idea.** *Report a problem*, *Suggest an idea* and *Send Feedback* now open the EchoTools suite's shared home, github.com/PiGON-AI/echotools, with EchoVoice already picked, so one list holds every report for the three tools. Earlier versions still link to the EchoVoice repository, and reports there are still read.
- **A tidier menu.** The status-bar menu is grouped: *Speaking* (mute, Stop, Replay), *Voices* (provider, per-partner voices, mute partners, how much to read), *Words and voice input* (Teach Milo a word; Prepare voice input until it's downloaded), and *Help*. Two new doors: **Get help from Milo** opens his office in Milo's window (with EchoAvatar; without it, echotools.dev in a VS Code tab) for tech support, and **Show the EchoVoice log** opens the Output log in one click. Copy now lives inside Replay. The rarer commands (Export transcript, the ElevenLabs key and voice ID, picking a Piper or Kokoro voice directly) left the menu and are still in the Command Palette.
- **No black windows.** On Windows, no console window flashes when a voice speaks, a model downloads, or anything else EchoVoice starts in the background.
- **No more starting muted after every reload.** Older versions saved your mute in Settings, so EchoVoice started muted every time even after you unmuted. Now unmuting also clears that saved "off", and if your Settings still say off when EchoVoice starts, it asks once whether to turn it on.
- **The menu's Mute row tells the truth.** It now reads the same state as the status bar, so it never offers "Unmute" while EchoVoice is speaking.
- **A receipt for every hand-off.** The Output log now shows when a line arrived at the voice door, how long it waited in line, how long the system voice took to render it, and when it finished playing, so a slow answer can be traced to the step that was slow.
- **For extension authors:** `echovoice.speakText` still takes a plain string, and now also `{ text, source: "milo" }`. Both return a promise that resolves `true` when the line finished playing and `false` when it was muted, dropped or stopped, so a question and its answer never overlap. Every line through this door is Milo's, whichever form you use: the status bar names him, his mute row applies, his voice speaks. `echovoice.whisperPack` hands EchoAvatar the verified voice input engine and model; EchoVoice itself never touches audio.

## 1.0.0

*Why this is 1.0: EchoVoice now tells you when a partner's format changes
instead of going quiet, Milo has been taught to read developer text, Kokoro
and Piper were rebuilt around what people actually heard, and every behaviour
that matters leaves a receipt in the log.*

- **A reply written while EchoVoice was restarting is spoken, not lost.**
  EchoVoice has always refused to read history aloud — nobody wants a hundred
  old replies on a Monday morning — but that rule had a hole: when the editor
  restarted it for a couple of seconds (an update installing, a reload), a
  reply your partner finished in that gap looked exactly like history and was
  dropped in silence. Now EchoVoice remembers how far it had read each
  conversation and when; on the way back up it speaks what arrived during a
  short gap (up to two minutes) and still skips anything older. Close the
  laptop over lunch and you get silence, as before; blink through a restart and
  you get the reply.
- **Milo reads developer text better on the free voices.** Kokoro and Piper
  never dropped a character — the stumbles were pronunciation and flow. We
  surveyed 400 real replies for what tripped them and taught the reader five
  things: acronyms are spelled when they should be (`CPU`, `PR`, `HTML`) and
  said as words when they are words (`README` → "read me", `OK` → "okay");
  numbers keep their units ("3.4 seconds", "92 megabytes", "0.72 times");
  a commit hash is its first seven characters spelled, not forty letters of
  noise, and a UUID is just "an ID"; long asides in parentheses get a breath
  around them; and dashes, ellipses and symbol runs (`->`, `!=`, `&&`) become
  the pause or the word they mean. ElevenLabs, which already reads these
  well, is untouched.
- **Kokoro knows twice as many words, and reads the ones it doesn't as two it
  does.** The words that still stumbled were not exotic English — they were
  developer words the dictionary lacked (`async`, `TypeScript`, `linter`,
  `middleware`) and words it knew glued together: EchoVoice came out
  "etch-uh-voice", `runtime` as "run-tim", `changelog` as "chain-jel-og".
  Kokoro's dictionary is now built from misaki's — the pronunciations the model
  was actually trained on, used under their Apache-2.0 licence with thanks
  (see THIRD_PARTY_NOTICES.md) — over CMUdict: 254,000 words instead of
  126,000. A word not in it is read as two words that are (`echo` + `voice`,
  `hand` + `off`, `screen` + `shot`, `un` + `install`), possessives get the
  right ending, and a short list of our own names and everyday tools (Supabase,
  Vercel, Kubernetes, nginx, Postgres…) is spelled out by hand. Round two of
  the reading lessons follows the same receipt: plural acronyms (`LLMs`,
  `URLs`), letters with numbers (`MP4`, `S3`), lowercase shorthand (`ps`,
  `src`, `dbt`), filenames with versions (`echovoice-0.11.4.vsix`), dotfiles,
  bare domains (`echotools.dev`), `Date.now()`, and `EventDetailModal`. Round
  three came from the panel that judged this build before release: prices
  (`$0.99`, `$10/month`), ranges (`100-200ms`, `10–20`), `userId`,
  `console.log`, "a 30s timeout" as thirty seconds while "a 90s kid" keeps
  its decade, and wordpress, timeseries and scriptable read as the two words
  they are. Measured on 400 real replies: the words the engine had to guess
  at fell from one in 37 to one in 300 — the rest is in the log, not in your
  ear.
- **Kokoro's pauses, measured and explained.** On some machines Kokoro
  synthesizes slower than it speaks, and long replies pause between
  sentences while the next one is still cooking — the most-reported Kokoro
  complaint. EchoVoice now measures that waiting time on every reply (it's in
  the Output log as `kokoro: pace`), and if it's real and repeated it tells
  you once what's happening and offers the lighter voice — Piper on Windows
  and Linux, your Mac's own voices on a Mac. Kokoro also
  uses more of your CPU when you have it: up to 8 threads instead of 4 on big
  machines, and no longer parks half the cores on a 4-core laptop. A new
  `echovoice.kokoro.threads` setting lets you set it yourself (0 = automatic).
  This helps; it does not make a slow machine fast — that's a bigger job we're
  working toward. And on machines that *are* fast enough, the remaining pauses
  turned out to come from uneven sentence lengths, not speed: a short sentence
  followed by a long one left the engine no time to get ahead. Replies now ramp
  up gently from a quick first sentence and keep two sentences cooking ahead
  instead of one, and Kokoro wakes up the moment your partner starts working
  rather than when the reply arrives — so the first word comes sooner.
- **Piper is Windows and Linux; a Mac gets Kokoro.** Piper's published macOS
  build never ran: the archive labelled for Apple Silicon holds Intel binaries
  and neither Mac archive ships the libraries the engine needs, so every Mac
  that tried it downloaded well over a hundred megabytes to be told so. Our
  Mac test window proved it to the byte, and Piper has left macOS. It is no
  longer in any menu there; a Mac whose settings still say Piper speaks with
  Kokoro and is told so once — the setting itself is left alone, so a Windows
  or Linux machine sharing the account keeps Piper — and the slow-machine
  hint offers the Mac's own system voices instead. Kokoro runs perfectly on Apple Silicon. On Windows and
  Linux Piper stays what it was: the light voice for a slower machine — and
  its download prompt now tells you the real sizes.
- **Three things EchoVoice does now leave a receipt in the Output log.** When
  a code block is skipped ("code block omitted"), when emoji reactions are
  dealt out across a long reply, and when the after-update toast is shown —
  or deliberately not shown, and why. None of this changes what you hear; it
  changes what can be checked. If something ever sounds off, the log now says
  what EchoVoice decided instead of leaving you to guess from memory.

## 0.11.5

- **The intro panel works with a screen reader and a keyboard.** The audio
  player has a name instead of being announced as an unlabelled player; the
  speed buttons say which one is switched on, and show a focus ring when you
  tab to them; the tip titles are real headings, so you can jump between them
  the way you'd skim any page; and the buttons stay visible in themes that
  don't define their own button colours. The written transcript was always
  there and always will be — it's the audio's text alternative, not a bonus.
- **🐛 Report a problem** — a new item in the 🔊 menu that opens a bug report
  with your extension version, editor and operating system already filled in,
  so you don't have to go digging through the Extensions panel to answer three
  questions about your own setup. If EchoVoice currently can't read one of your
  partners, it says so in the first line for you. Your log is **not** attached —
  it names your sessions and file paths, so it stays yours to trim and paste.
  Nothing is sent from here; it's a door you push, and you see everything
  before you press submit.
- **EchoVoice now tells you when a partner stops making sense.** Your coding
  partners each write their conversations to disk in their own private format,
  and when one of them changes it — usually after that tool updates itself —
  EchoVoice can go quiet with no explanation, which looks like EchoVoice broke.
  Now it notices. If a partner's records stop being anything EchoVoice
  recognizes, it says so once, names the partner, and Milo wears it on his face.
  Silence because nothing is happening finally looks different from silence
  because something is wrong.
- **Your per-partner voices move into their own engine's list.** The old
  `echovoice.voice.<partner>` setting held a single voice for whichever engine
  was active when you set it — which is why giving a partner a voice sometimes
  seemed to do nothing at all. It still works, and now it tidies itself: the
  next time that engine speaks, EchoVoice moves the voice into that engine's
  own per-partner list and clears the old setting. **Nothing is lost** — the
  voice hasn't vanished, it has a proper home. Pick your engine first, then
  give each partner a voice from it.
- **A reply that trails off in whitespace no longer sends an empty request** to
  the voice engine.
- **The sentence cap reads its real default.** A setting that fell back to the
  built-in value was quietly capped at three sentences while Settings showed
  `0` — speak everything.

## 0.11.4

- **Milo's emoji reactions land on cue again.** With the free local voices
  (Kokoro and Piper) a reply is spoken in pieces, and every reaction was
  arriving inside the first piece — so a 😄 halfway down a long answer fired
  at the very start. Each reaction is now dealt to the piece it belongs to
  and timed inside it. ElevenLabs was always right, and is untouched.
- **Per-partner voices explain themselves.** The settings now say a Kokoro
  voice key is welcome too — they only mentioned Piper, ElevenLabs and
  system before. And if a saved voice belongs to a different engine than the
  one you're using, EchoVoice tells you once instead of quietly falling back
  to the default: pick your engine first, then give each partner a voice
  from that engine.
- **💡 Suggest an idea** — a new item in the 🔊 menu that opens the
  suggestion box in your browser. Nothing is sent from here; it's a door you
  push.
- **A quiet word after an update.** When EchoVoice updates, one small toast
  names what changed and offers the full changelog — once per version, asked
  once, and never a release page that takes over your editor. Turn it off with
  `echovoice.announceUpdates`.

## 0.11.3

- EchoVoice wears its mark: ™ on the listing name and readme.
- The one-time review invitation (after 25 spoken replies, asked once,
  never again) now reads the way we actually talk.

## 0.11.2 — Initial public release

EchoVoice gives your AI coding partners a voice inside VS Code. This first
public release includes:

- **Four voice engines**: system voices (instant, offline), Kokoro — 29
  local neural voices from one 92 MB model, Piper — 10 local neural voices,
  and ElevenLabs with your own API key. Local engines download once, with
  your consent, integrity-verified — then work fully offline.
- **A voice per partner**: Claude Code, Codex CLI, Gemini / Antigravity, and
  Kimi Code each get their own voice, so you know who's talking without
  looking.
- **Speaks what matters**: questions, blockers, errors, and final answers by
  default — progress chatter is skipped, code blocks are summarized as
  "code block omitted", and everything skipped stays available via replay
  and Copy Last Response.
- **Exactly-once across windows**: two open editors don't talk over each
  other.
- **Made yours**: pronunciation lexicon, per-engine speeds, sentence cap,
  one-click mute, transcript export to Markdown.
- **Private by construction**: no telemetry or analytics code; every byte
  that can leave your machine is itemized in DISCLOSURES.md.
- **Pairs with EchoAvatar**: install Milo and every voice plays through him,
  mouth-synced.

Changes from here on are listed per release, in plain language.
