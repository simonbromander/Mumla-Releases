# Mumla for Mac

Private, on-device dictation. These are signed and notarized Mac beta builds
for macOS 14 or later, on Apple silicon and Intel.

[Download the newest beta](https://github.com/simonbromander/Mumla-Releases/releases)

1. Quit existing copies of Mumla.
2. Download the ZIP, unzip it, and move Mumla to Applications, replacing the
   older copy. Do not run multiple copies at once.
3. Launch Mumla. Grant Microphone, Input Monitoring, and Accessibility in
   System Settings when needed.
4. From build 35 onward, choose **Check for Updates** in Mumla's menu or Settings
   to install future betas without replacing the app manually.

The first updater-enabled build requires one manual installation. The updater
does not migrate local history, dictionary, settings, or downloaded models.
Updates do not change macOS privacy permissions or bypass system security.

Updates are checked only when requested. There is no analytics or system
profiling. Only public release metadata and the app download are requested;
audio and transcripts are never included in update requests.

This repository contains release metadata and signed downloads only. The app's
source is [open under MIT](https://github.com/simonbromander/Mumla); models and
libraries have separate licenses. iOS and sandboxed Mac TestFlight builds use
TestFlight instead of this update feed.

Experimental meetings require Apple silicon and macOS 14.2 or later. From build
47, System audio + microphone is the default, including other apps' sounds.
Choose a specific app or Microphone only for narrower capture. Allow microphone
and system-audio recording permissions, obtain participants' consent, and start
and stop recording explicitly. Real-call audio and permission acceptance remain
outstanding; passing release checks does not establish meeting accuracy.

From build 49, unassigned system speech is labelled "Unassigned remote" rather
than "Them". Select a passage's speaker label to assign just that passage to an
existing speaker from the same audio source. Other passages and transcript words
are not merged or rewritten. Existing recordings are not automatically relabelled;
speaker-model accuracy on real group calls still needs review.

From build 51, Meetings opens on a dated, locally searchable library. Open one
meeting to read its complete transcript; Copy transcript and Export remain above
the document and always include every passage, even while viewing filtered
results. Compact windows use All meetings to return, while wide windows retain
the list beside the transcript. Browsing does not stop an active recording.

From build 53, meeting setup includes an inline microphone picker and separate
Meeting preferences. Disconnected preferred microphones use the system default;
failed starts keep the recording choices available for retry instead of opening
an empty meeting. Partial recordings are retained. Headphones are not required
to start recording. The exact reported Slack startup error and real-call
acceptance remain unverified.

From build 54, Settings include a middle mouse button dictation trigger and
Instant Mic (AirPods). Instant Mic is off by default; with it off, Mumla
behaves as in build 53. With it on, supported AirPods switch to Stereo HFP
while recording and the microphone stays warm. Stereo HFP has not been tested
with real AirPods before this beta.

From build 55, the Instant Mic setting is replaced by high-quality AirPods
sound from Airband. It keeps AirPods in 48 kHz stereo while the microphone is
open, and it is off by default. The microphone starts on key press. A Get
started card on the Dictate screen guides new users through the model,
microphone, dictation key and Accessibility. A full spoken dictation into
another app was not checked for this build.

Build 56 adds dictation modes (Original, Clean, List, Message and Email),
chosen in the recorder pill and remembered per app. Command Mode edits
selected text: hold Shift and the dictation key and say the change. Build 56
also fixes paste on Macs where the system-wide Accessibility lookup fails, and
finds text fields in Electron apps such as Slack. All text stays on the Mac.

**Beta status:** actual hotkey and cross-app paste acceptance depends on the
target Mac and its permissions. Downloads and signatures have been verified;
live update installation/relaunch and populated-data preservation still need
acceptance. These checks are not proof that every editor supports paste.
