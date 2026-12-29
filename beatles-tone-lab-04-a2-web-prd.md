# Beatles Tone Lab — NAM A2 Web Studio PRD

**Status:** Proposed architecture and product plan — owner review required
**Date:** 2026-12-29
**Scope:** Successor proposal for the browser product after the existing M5 ship gates

This document proposes the next product phase. It does not replace the adopted technical
PRD or mark the current M5 milestone complete. Once approved, the owner should update the
authoritative PRD, roadmap, and project status together.

## 1. Product decision

Build a responsive web app first, served from an HTTPS URL and addable to the home screen
where supported. There is no App Store dependency. Keep the existing anonymous demo path.
Target Chrome on Windows/macOS and Safari on iPhone/iPad, but prove live input early on
one desktop and one iOS device with the owner's interface before investing in a broad UI
rewrite. Offer optional, user-initiated TONE3000 sign-in when someone chooses an A2 capture.

Use the official TONE3000 NAM WebAssembly engine as the A2 processor inside the browser
audio graph. Keep the existing WaveShaper engine as a compatible classic engine and
no-login fallback while its assets and audio provenance are cleared. Organize the product
around the six existing recording-era studies. The first A2 slice adds one
creator-attributed, user-authorized amp capture to the existing Get Back study; the other
presets stay on their current engine until that path works and their mappings are researched.

The product promise is a historically researched, capture-backed interpretation of the
recording's guitar character. Do not promise “99.99% accurate.” An A2 capture models one
captured device and its recorded conditions; it does not reproduce a finished song mix,
instrument performance, microphone placement, room, tape chain, or every changing setting
in a recording.

## 2. User flows

### Anonymous demo

1. Open the public URL on desktop, tablet, or phone without an account.
2. Choose an era study and read the gear story and confidence notes.
3. Start Practice with an original or cleared dry DI phrase, or start Live Guitar after
   granting microphone permission and selecting the audio interface.
4. Hear the current classic or otherwise redistributable demo chain.

The demo remains useful if TONE3000 is unavailable. Public demo audio, impulse responses,
and any model must have verified provenance before public release. The existing M5 blocker
for unconfirmed placeholder IR and riff assets still applies.

### TONE3000 A2 capture

1. From the Get Back amp stage, choose “Load TONE3000 capture.”
2. Show TONE3000's full logo, “Powered by TONE3000,” and a link before redirecting. Use
   neutral integration copy; do not say “partnered with” or imply endorsement without
   written approval. Confirm the exact intro wording against TONE3000's design requirements.
3. Use the supported OAuth 2.0 PKCE Select or Load Tone prompt flow with architecture=2.
   TONE3000 owns sign-in and catalog selection. The user must request each model download
   through the authenticated flow. Validate the redirect state; if the user cancels selection but
   returns a valid authorization code, keep the session available without downloading a
   model until they make a separate load request.
4. Fetch the selected tone's A2 model list and metadata with that user's bearer token. If
   there are several A2 variants, let the user pick one; if there are none, return to
   TONE3000 selection with a clear explanation. Fetch only the selected model, keep its
   bytes in memory, and load them into the NAM AudioWorklet.
5. Keep TONE3000 logo/mark, creator, gear title/type, model format, and creator license
   visible beside the loaded block. Provide a persistent route back to TONE3000 browsing.
6. If the user cancels before authorizing, loses access, disconnects, or the API is
   unavailable, return to the prior chain and explain the state. Disconnect clears the
   token and disposes the active model. The anonymous demo continues to work.

As checked on 2026-12-29, the independent-developer API tier is currently free when
cross-promotion and design requirements are followed. It permits OAuth prompt flows and
bounded list endpoints; it does not grant a general custom catalog search experience.
Start with Select/Load. Do not build a custom catalog browser, scrape, mirror, preload, or
persist model files. Recheck [current TONE3000 API terms](https://www.tone3000.com/api/terms)
and [design requirements](https://www.tone3000.com/api) before implementation and public
release.

## 3. Goals and non-goals

### Goals

- Preserve the six existing era-based recording studies as the product's organizing surface.
- Support live guitar and a no-hardware practice/preview path on the agreed web targets.
- Let an authenticated user load one community NAM A2 amp capture into the existing Get
  Back signal chain, then expand to other studies after the pilot works.
- Keep one coherent visual identity across eras, input modes, and responsive layouts.
- Explain what is researched, inferred, captured, and still awaiting ear validation.
- Keep the real-time signal path responsive, safe, and testable with an audio interface.
- Keep TONE3000 integration user-scoped, attributed, and within its current independent
  integration terms.

### Non-goals for the first A2 release

- App Store or Play Store distribution; a native wrapper or DAW plug-in.
- A public model marketplace, capture hosting, file sharing, or anonymous access to
  community captures.
- Recording/export, a Beatles Tone Lab cloud account, community preset uploads, or
  user-to-user sharing.
- A claim that a web capture exactly reproduces a Beatles master or the complete studio rig.
- A custom TONE3000 catalog/search UI beyond what the independent tier permits.
- More than one neural model block per preset in the first real-time A2 slice. Multi-model
  chains can be reconsidered after CPU and latency measurements.
- A generalized chain-schema rewrite, service worker, offline mode, practice-phrase
  library, or pitch-preserving slow-down in the first A2 slice.

## 4. Proposed product model

Each preset remains a recording/era study, not a generic “clean/crunch/lead” preset. Keep
the existing preset format for the pilot. Add only the optional Get Back capture reference
and provenance needed to load one A2 model. A later schema change must be justified by a
second real capture-chain use case.

For capture-backed studies, documentation separates confirmed facts from interpretation:

| Field | Purpose |
|---|---|
| Recording reference, era, and musical role | Explains what the study is trying to evoke |
| Gear-chain stages | Ordered guitar/pedal/amp/cab/effect story, with stage type |
| Evidence and confidence | Links sources and labels facts as confirmed, likely, or approximation |
| Capture reference | Provider, tone ID, creator, gear title/type, NAM architecture, current license |
| Controls | Small safe controls declared by that preset |
| Verification state | Draft, ear-tuned, or owner-verified; never upgraded automatically |

A preset can use a NAM A2 stage, local DSP, a separately licensed IR, or an intentional
combination. Model metadata must state whether a capture includes a cabinet or other
processing so the chain does not double-amplify or double-cabinet by accident. A tone ID
may be kept as a reference only if current API terms allow it; the app re-authorizes and
revalidates access for the current user each time. Creator content and model bytes are not
app-owned assets.

Reuse the existing Listen Mode as the first Practice path: one original or cleared dry DI
phrase, current transport and looping, through the selected chain. Do not build another
practice subsystem or phrase library yet. Practice and Live Guitar remain mutually
exclusive audio sources.

## 5. Architecture

### High-level components

| Component | Responsibility |
|---|---|
| Responsive web shell | Navigation, era studies, practice transport, device selection, connection and attribution states |
| Current preset data | Existing era studies and controls; minimal optional model/provenance fields for the Get Back pilot |
| Audio runtime adapter | AudioContext, device permissions, source switching, meter, safe master, active-chain swaps |
| Classic engine adapter | Current headless WaveShaper/filter DSP as the anonymous demo path |
| NAM adapter | Small wrapper for one A2 amp node in the existing Get Back chain |
| TONE3000 adapter | PKCE callback, allowed prompt flows, authenticated requests, session expiry, error mapping |
| Static hosting | Cloudflare Pages output; no app backend or user database in the initial design |

### Audio route

Live Guitar: audio interface → MediaStream source → input meter and trim → active preset
chain → output safety trim → selected audio output.

Practice: original/cleared DI phrase → the same active preset chain → output safety trim →
selected audio output.

Browser UI and network code do not run in the render callback. Model selection, download,
validation, chain construction, and disposal happen asynchronously off the render path.
Keep the working chain active while downloading. When the new model is ready, fade output
down, swap the single active NAM node/stage, then fade output up. Do not render two NAM
chains for a crossfade in the pilot.

The NAM node runs in an AudioWorklet; use the official WebAssembly package rather than
implementing or training a NAM engine in this project. The package supports A2 models,
single-threaded WASM, and live input. For the pilot, put one NAM node in the current Get
Back amp position and bypass the old amp stage. Keep or bypass the cab stage according to
the selected model's metadata. Keep the existing headless engine invariant for classic DSP
modules. Do not generalize the whole graph before a second real use case needs it.

### TONE3000 authorization and data boundary

Use the publishable client ID with PKCE S256 and validate OAuth state. Keep the PKCE
verifier and state in sessionStorage only across the OAuth redirect, then delete them on
success, cancellation, or expiry. Never put a TONE3000 secret key in browser code, the
PWA, repository history, or a mobile package. For the first release, keep access and
refresh tokens in memory for the active tab and session state only. Reconnect when needed
rather than persisting long-lived credentials across browser restarts. Do not collect
profile data except metadata required by the integration UI.

Request architecture=2 explicitly on the OAuth Select/Load flow, authenticated tone
metadata request, and model-list request. Download a model only after a user action. The
NAM WASM convenience fetchModel helper
does not accept a TONE3000 bearer header and caches fetched models by URL, so the adapter
must fetch the selected model URL itself with the user's Authorization header and
no-store cache behavior, then pass the in-memory model text to loadModel. Set cache:
no-store on every authenticated TONE3000 GET, including tone metadata and model lists, and
bypass service-worker caching for all provider requests. Hold model bytes only in memory
and dispose of the NAM node on unload, sign-out, authorization failure, or session end.
Preserve creator and license information. Prove model URL CORS in Phase B. If direct
browser requests fail because of CORS or provider flow constraints, ask TONE3000 for an
approved integration path; do not silently add a proxy that pools or intermediates user
accounts.

### Deployment and build

The current app is plain ES modules served from the repository root. NAM WASM needs its
engine bundle, worklet, and WASM assets served from the site. Its maintainers document
bundler handling for Vite and webpack 5. The proposed path is a small Vite build that emits
a static directory for Cloudflare Pages. This adds a build step but does not require a
persistent backend, server-rendering framework, or paid hosting.

Do not add a service worker or offline cache to the first A2 slice. A manifest and
home-screen launch can be considered after the audio path works. If offline shell caching
is added later, use an explicit allowlist of app files and owner-recorded or
redistributable demo media; provider requests must always bypass it. Retain the legacy
AmpSim3 reference page during migration, either as a separate static path or an
explicitly preserved build input.

Do not make a Worker API proxy part of this design. The supported client OAuth flow uses
a publishable key, and the provider terms say integrations are user-scoped and prohibit
proxying/pooling accounts. Revisit backend architecture only for a first-party feature
that genuinely requires it and after written provider guidance.

### Minimal A2 adapter boundary

For the Get Back pilot, the adapter owns only the authenticated fetch, one NAM AudioWorklet
node, model metadata, and load/unload lifecycle. The existing app continues to own the
preset and the rest of its signal chain. Ensure an amp-plus-cab capture does not also pass
through the old amp or cab stage. A failed download or model load leaves the previous
working preset available and shows a recoverable error. Add generic typed stages only when
another researched preset requires a materially different chain.

## 6. Visual product direction

Use the project-owned **recording-room instrument** direction in DESIGN.md: an editorial
archive that feels like a modern musician's studio tool. Keep a calm neutral foundation,
strong type hierarchy, precise metering, tactile but readable controls, and one restrained
era accent at a time. Give the signal chain and active audio source the strongest visual
hierarchy. Tell the gear story in concise, source-aware language.

Desktop can show era navigation, current study, signal chain, controls, and story together.
Tablet keeps the chain and main action visible with compact supporting metadata. Phone
uses one column with a persistent compact transport; device setup, provenance, and creator
details remain easy to reach without crowding audio controls. No era theme may reduce
contrast or obscure error/permission states. Every core action is keyboard accessible,
touch targets are at least 44 CSS pixels, and reduced motion is respected.

Show real sound states: input device and permission, AudioContext readiness, signal meter
and clipping, output route if supported, browser-reported latency estimate, model
download/load state, and creator attribution. Do not call a browser estimate a measured
round-trip latency.

Use original graphics and typography. Do not use Beatles album art, Beatles recordings,
lyrics, copied commercial UI, or close imitation of a third-party product. Keep the
existing museum/era vocabulary, with more precise instrument-like controls and a
responsive operating layout.

## 7. Non-functional requirements

### Audio and performance

- Keep the worklet render path allocation-light and free of network, DOM, and long-running
  main-thread work.
- Maintain a user-safe master ceiling. Model changes and bypass actions are click-free.
- Load one NAM model at a time in the initial slice, only after a user requests it.
- Measure browser-reported base/output latency and perform owner hardware loopback checks.
  Preserve the existing target of about 20 ms or less total input-to-output round-trip on
  the named reference interface when the hardware can achieve it. Report the system and
  conditions rather than promising this on every device.
- Profile 10-minute continuous play with the actual interface on desktop and iOS/iPadOS.
  A release candidate must have no audible dropouts or progressive memory growth in the
  tested setup.
- Load one capture only in the pilot. Defer full/lite/slim choices until profiling
  demonstrates a real need.

### Security, privacy, and accessibility

- OAuth PKCE S256, state validation, explicit user intent, and least data collection.
- Publishable key only in the client. No secret key in the client-facing repo.
- Use a restrictive Content Security Policy compatible with WebAssembly and the required
  TONE3000 origins. Never log OAuth codes, tokens, or authenticated model URLs.
- No app-owned user account, analytics, or model-byte telemetry in this proposal.
- No remote model caching, cross-user reuse, or offline persistence of TONE3000 content.
- Use HTTPS for microphone and AudioWorklet APIs. Permission denial must not block demo.
- Keyboard operation, visible focus, screen-reader labels/status, reduced motion,
  non-color-only status, WCAG AA text contrast, and 44px minimum touch targets.
- Confirm the support matrix with current stable Safari on iPhone/iPad and Chrome on
  Windows/macOS. Test live input, not just Listen playback, on the owner's hardware before
  claiming live support on a platform.
- Explain browser capability failures and leave Practice/demo usable where possible.

## 8. Delivery sequence

| Phase | Outcome | Exit evidence |
|---|---|---|
| A. M5 public-demo cleanup (parallel) | Clear current placeholder audio and finish existing M5 owner gates | Public demo remains blocked until existing M5 criteria pass |
| B. A2 desktop spike | Load one user-authorized Get Back amp capture in current Chrome app; reuse current Play and Listen paths; prove direct OAuth, API/model CORS, and exact provider origins for CSP | One capture loads/unloads, current interface plays without dropout, provider metadata/license shown, size and latency recorded |
| C. A2 platform check | Try the same minimal path on one iPhone or iPad with the owner's interface before broad UI work | Live input plus Listen verified, or platform limitation written down and a product decision made |
| D. Minimal integration and visual pass | Add only the small NAM adapter and responsive presentation for the proven path; preserve other presets and current engine | Browser review at phone/tablet/desktop; current six studies remain available; no provider model cached |
| E. Expansion | Add more capture-backed studies only after the pilot is stable and each mapping is researched, licensed, and ear-reviewed | One preset at a time, with owner validation and current provider terms checked |

The M5 public asset gates do not block a local/private A2 spike. They do block public
release. Do not start broad capture curation before the one-model path works. A technically
valid model is not automatically a historically appropriate Beatles tone; every mapping
needs listening and research.

## 9. Acceptance criteria

1. A new visitor can use Practice without creating an account or granting microphone
   permission.
2. A guitarist can select the audio interface, grant permission, switch between Practice
   and Live Guitar, and hear only the active source.
3. The Get Back A2 pilot begins from user intent, goes through the supported TONE3000
   OAuth prompt flow, and loads only a capture that user can access. A valid canceled
   Select callback does not trigger a download.
4. The user can disconnect; disconnect or a 401 clears the session and unloads/disposes
   the active model.
5. No TONE3000 model or authenticated catalog response is packaged or retained in a
   persistent cache. Creator, gear, format, provider, and applicable license are visible.
6. Authorization/network loss produces a recoverable state and leaves the no-login path.
7. The owner measures end-to-end latency on one named interface/browser configuration;
   the target is 20 ms or less for that setup. Record the result and conditions. If it
   exceeds the target, live mode on that setup stays blocked until the cause is fixed or
   the owner revises the target after a hardware listening check. Do not claim the same
   result for untested devices.
8. The interface works at phone, tablet, and desktop widths with keyboard, focus,
   screen-reader, reduced-motion, and contrast checks recorded. Live iOS support is only
   claimed after the owner verifies it with the interface.
9. Existing presets retain honest draft/verified state. No preset is called historically
   exact or 99.99% accurate.
10. TONE3000 logo, attribution, creator license presentation, and cross-promotion comply
   with current requirements at launch. Copy does not imply an official partnership
   without written approval.
11. Current M5 placeholder audio is replaced or cleared before public exposure.

## 10. Risks and unresolved decisions

| Risk or decision | Proposed treatment |
|---|---|
| Safari/iOS real-time CPU and input/output routing vary by device/interface | Phase C must prove the minimal path on one device before broader UI work; owner physical-device checks remain release gates |
| Provider CORS or API contract changes | Use direct supported flow; record and allowlist exact API/model CDN origins, then ask provider before any proxy or custom catalog |
| T3K license differs by capture | Validate and display each license; skip unclear or incompatible captures |
| Historical chain evidence is incomplete | Keep mappings draft with source links, confidence, and owner listening notes |
| Neural/classic DSP gain and headroom differ | Normalize deliberately, add safety trim, measure transitions, avoid two amp stages by default |
| WASM payload/model sizes affect startup | Lazy-load engine/model, show progress, record size and device performance in Phase B |
| A2 cannot model a whole record by itself | Combine only documented, correctly ordered stages; frame the goal as tonal character |
| Non-commercial status changes | Recheck terms and pause T3K release if the project becomes commercial or accompanies paid products |

Before Phase B, the owner needs to identify the reference interface and iOS device, create
a TONE3000 publishable client ID and register the app redirect URI, and provide one
original/cleared DI phrase if Listen is part of the spike. The app must not need the
TONE3000 secret key. Historical capture IDs remain unapproved until creator license, gear
metadata, recording relevance, and by-ear result are checked.

## 11. References

- [TONE3000 NAM WASM engine](https://github.com/tone-3000/nam-wasm) — browser AudioWorklet, WebAssembly, A2 loading, chain adapter surface.
- [TONE3000 API](https://www.tone3000.com/api) and [API terms](https://www.tone3000.com/api/terms) — PKCE, allowed indie flows, per-user model access, branding, attribution, limitations.
- [NAM A2 guide](https://www.tone3000.com/guides/nam-a2-the-complete-guide) — capture model boundaries and A2 architecture.
- [Taste Skill v2.6.0](https://github.com/Leonxlnx/taste-skill/releases/tag/v2.6.0) — installed for future design implementation and browser review.
- [Design tool evaluation](docs/design-tool-evaluation.md) — decision record for the three supplied resources.
