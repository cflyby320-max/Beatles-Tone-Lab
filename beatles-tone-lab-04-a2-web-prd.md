# Beatles Tone Lab — NAM A2 Web Studio PRD

**Status:** Proposed architecture and product plan — owner review required
**Date:** 2026-12-29
**Scope:** Successor proposal for the browser product after the existing M5 ship gates

This document proposes the next product phase. It does not replace the adopted technical
PRD or mark the current M5 milestone complete. Once approved, the owner should update the
authoritative PRD, roadmap, and project status together.

## 1. Product decision

Build a responsive, installable web app first. It serves desktop Chrome on Windows and
macOS, and Safari on iPhone and iPad through an HTTPS URL and Add to Home Screen. There is
no App Store dependency. Keep the existing anonymous demo path. Offer optional,
user-initiated TONE3000 sign-in when someone chooses an A2 capture.

Use the official TONE3000 NAM WebAssembly engine as the A2 processor inside the browser
audio graph. Keep the existing WaveShaper engine as a compatible classic engine and
no-login fallback while its assets and audio provenance are cleared. Organize the product
around researched recording-era studies, with a creator-attributed, user-authorized
capture occupying a specific gear stage.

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

1. From a named signal-chain block, choose “Browse TONE3000.”
2. Show the required TONE3000 partnership splash and full logo before redirecting.
3. Use the supported OAuth 2.0 PKCE Select or Load Tone prompt flow. TONE3000 owns sign-in
   and catalog selection. The user must request each model download through the
   authenticated flow.
4. Fetch the chosen tone metadata and model with that user's bearer token, keep the model
   bytes in memory, and load them into the NAM AudioWorklet.
5. Keep TONE3000 logo/mark, creator, gear title/type, model format, and creator license
   visible beside the loaded block. Provide a persistent route back to TONE3000 browsing.
6. If the user cancels, loses access, or the API is unavailable, return to the prior chain
   and explain the state. The anonymous demo continues to work.

As checked on 2026-12-29, the independent-developer API tier is currently free when
cross-promotion and design requirements are followed. It permits OAuth prompt flows and
bounded list endpoints; it does not grant a general custom catalog search experience.
Start with Select/Load. Do not build a custom catalog browser, scrape, mirror, preload, or
persist model files. Recheck [current TONE3000 API terms](https://www.tone3000.com/api/terms)
and [design requirements](https://www.tone3000.com/api) before implementation and public
release.

## 3. Goals and non-goals

### Goals

- Preserve six era-based recording studies as the product's organizing surface.
- Support live guitar and a no-hardware practice/preview path on the agreed web targets.
- Let an authenticated user load community NAM A2 captures into a browser signal chain.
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

## 4. Proposed product model

Each preset remains a recording/era study, not a generic “clean/crunch/lead” preset. Its
documentation separates confirmed facts from interpretation:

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

“Practice” means loading an original or cleared dry guitar phrase through the selected
chain, with transport, repeat, and a small set of short phrases. The first scope does not
need pitch-preserving slow-down or backing-track mixing. Practice and Live Guitar are
mutually exclusive audio sources.

## 5. Architecture

### High-level components

| Component | Responsibility |
|---|---|
| Responsive PWA shell | Navigation, era studies, practice transport, device selection, connection and attribution states |
| Preset and provenance data | Versioned recording studies, typed chain descriptors, control schema, evidence, model references |
| Audio runtime adapter | AudioContext, device permissions, source switching, meter, safe master, active-chain swaps |
| Classic engine adapter | Current headless WaveShaper/filter DSP as the anonymous demo path |
| NAM adapter | Official NAM WASM package and AudioWorklet nodes behind the same chain interface |
| TONE3000 adapter | PKCE callback, allowed prompt flows, authenticated requests, session expiry, error mapping |
| Static hosting | Cloudflare Pages output; no app backend or user database in the initial design |

### Audio route

Live Guitar: audio interface → MediaStream source → input meter and trim → selected typed
chain → output safety trim → selected audio output.

Practice: original/cleared DI phrase → the same selected typed chain → output safety trim →
selected audio output.

Browser UI and network code do not run in the render callback. Model selection, download,
validation, chain construction, and disposal happen asynchronously off the render path.
Once ready, replace the active chain with a short click-free crossfade. Do not run two
neural chains during a swap on a constrained device unless profiling proves it safe.

The NAM node runs in an AudioWorklet; use the official WebAssembly package rather than
implementing or training a NAM engine in this project. The package supports A2 models,
single-threaded WASM, live input, and slimmable A2 models. Keep the existing headless
engine invariant for classic DSP modules. A browser-only runtime may own AudioContext and
device APIs outside that headless core.

### TONE3000 authorization and data boundary

Use the publishable client ID with PKCE S256 and validate OAuth state. Never put a
TONE3000 secret key in browser code, the PWA, repository history, or a mobile package.
For the first release, keep access and refresh tokens in memory for the active tab and
session state only. Reconnect when needed rather than persisting long-lived credentials
across browser restarts. Keep PKCE verifier/state only long enough to complete the
redirect. Do not collect profile data except metadata required by the integration UI.

Download a model only after a user action. Hold authenticated model bytes in memory, hand
them to NAM WASM, and release them when the block is unloaded or the session ends. Do not
put model files in the service-worker cache, Cache API, IndexedDB, app build, Cloudflare
assets, or a server-side model cache. Preserve creator and license information. If direct
browser API/model requests fail because of CORS or provider flow constraints, ask
TONE3000 for an approved integration path; do not silently add a proxy that pools or
intermediates user accounts.

### Deployment and build

The current app is plain ES modules served from the repository root. NAM WASM needs its
engine bundle, worklet, and WASM assets served from the site. Its maintainers document
bundler handling for Vite and webpack 5. The proposed path is a small Vite build that emits
a static directory for Cloudflare Pages. This adds a build step but does not require a
persistent backend, server-rendering framework, or paid hosting.

The service worker may cache the app shell and only owner-recorded or redistributable demo
media. It must never cache TONE3000 models or authenticated catalog responses. Retain the
legacy AmpSim3 reference page during migration, either as a separate static path or an
explicitly preserved build input.

Do not make a Worker API proxy part of this design. The supported client OAuth flow uses
a publishable key, and the provider terms say integrations are user-scoped and prohibit
proxying/pooling accounts. Revisit backend architecture only for a first-party feature
that genuinely requires it and after written provider guidance.

### Chain adapter boundary

Preset data describes typed stages while engine adapters construct the concrete nodes:

- NAM A2 capture stage: authenticated, user-requested model.
- Local DSP stage: project-owned implementation with bounded safe controls.
- IR stage: separately licensed file, with attribution and redistribution record.
- Utility stage: input/output trim, meter, and other non-tone safety functions.

The preset schema validates order, required metadata, exposed controls, and incompatible
stage combinations. A model error or missing file leaves the last valid chain running or
returns to safe bypass/demo state; it never leaves a half-built chain silently active.
Model errors have plain-language status and technical detail for diagnosis.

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
- A2 full/lite/slim choice is an implementation detail until profiling shows a useful
  user choice. Never silently trade capture quality for CPU without an agreed visible
  state or adaptive policy.

### Security, privacy, and accessibility

- OAuth PKCE S256, state validation, explicit user intent, and least data collection.
- Publishable key only in the client. No secret key in the client-facing repo.
- No app-owned user account, analytics, or model-byte telemetry in this proposal.
- No remote model caching, cross-user reuse, or offline persistence of TONE3000 content.
- Use HTTPS for microphone and AudioWorklet APIs. Permission denial must not block demo.
- Keyboard operation, visible focus, screen-reader labels/status, reduced motion,
  non-color-only status, WCAG AA text contrast, and 44px minimum touch targets.
- Confirm the support matrix with current stable Safari on iPhone/iPad and Chrome on
  Windows/macOS. Do not infer live-input support from successful Listen playback.
- Explain browser capability failures and leave Practice/demo usable where possible.

## 8. Delivery sequence

| Phase | Outcome | Exit evidence |
|---|---|---|
| A. Close current M5 gates | Public demo assets are licensed/recorded, preset draft status is honest, owner checks are complete | Existing M5 owner checklist updated |
| B. A2 feasibility spike | One user-authorized A2 amp capture loads in desktop Chrome; direct OAuth/API/model CORS verified; live and practice routes run through it | Provenance, browser/audio measurements, failure behavior, and load size recorded |
| C. PWA and engine seam | Vite static build, app-shell PWA behavior, NAM adapter, typed preset chain, safe classic fallback | Cloudflare preview, legacy page preserved, app shell offline, no T3K model cached |
| D. Visual system and flows | DESIGN.md realized; six era studies, practice/live switching, device states, attribution, and OAuth Select/Load | Responsive screenshots and interaction/accessibility review on desktop/tablet/phone |
| E. Public beta and release | Six reviewed tone studies with source evidence and properly licensed/authorized capture references | Owner ear review, owner hardware tests, browser checks, honest accuracy wording, terms rechecked |

Do not start broad capture curation before Phase B proves live A2 load and direct user
authorization on target browsers. A technically valid model is not automatically a
historically appropriate Beatles tone; every mapping needs listening and research.

## 9. Acceptance criteria

1. A new visitor can use Practice without creating an account or granting microphone
   permission.
2. A guitarist can select the audio interface, grant permission, switch between Practice
   and Live Guitar, and hear only the active source.
3. A2 access begins from user intent, goes through the supported TONE3000 OAuth prompt
   flow, and loads only a capture that user can access.
4. No TONE3000 model or authenticated catalog response is packaged or retained in a
   persistent cache. Creator, gear, format, provider, and applicable license are visible.
5. Authorization/network loss produces a recoverable state and leaves the no-login path.
6. Audio remains continuous across model load, bypass, and preset switches on tested
   reference desktop/mobile configurations; no excessive CPU, memory growth, or audible
   dropout in the owner 10-minute check.
7. The interface works at phone, tablet, and desktop widths with keyboard, focus,
   screen-reader, reduced-motion, and contrast checks recorded.
8. Each public preset identifies evidence, assumptions, capture provenance, and owner
   verification state. No preset is called historically exact or 99.99% accurate.
9. TONE3000 logo, attribution, creator license presentation, and cross-promotion comply
   with current requirements at launch.
10. Current M5 placeholder audio is replaced or cleared before public exposure.

## 10. Risks and unresolved decisions

| Risk or decision | Proposed treatment |
|---|---|
| Safari/iOS real-time CPU and input/output routing vary by device/interface | Phase B and owner physical-device checks are release gates |
| Provider CORS or API contract changes | Use direct supported flow; ask provider before any proxy or custom catalog |
| T3K license differs by capture | Validate and display each license; skip unclear or incompatible captures |
| Historical chain evidence is incomplete | Keep mappings draft with source links, confidence, and owner listening notes |
| Neural/classic DSP gain and headroom differ | Normalize deliberately, add safety trim, measure transitions, avoid two amp stages by default |
| WASM payload/model sizes affect startup | Lazy-load engine/model, show progress, record size and device performance in Phase B |
| A2 cannot model a whole record by itself | Combine only documented, correctly ordered stages; frame the goal as tonal character |
| Non-commercial status changes | Recheck terms and pause T3K release if the project becomes commercial or accompanies paid products |

Before Phase B implementation, the owner needs to choose the reference audio interface and
test devices, create a TONE3000 publishable client ID and register the app redirect URIs,
and supply or record original dry phrases for Practice. The app must not need the TONE3000
secret key. Historical capture IDs remain unapproved until their creator license, gear
metadata, recording relevance, and by-ear result have been checked.

## 11. References

- [TONE3000 NAM WASM engine](https://github.com/tone-3000/nam-wasm) — browser AudioWorklet, WebAssembly, A2 loading, chain adapter surface.
- [TONE3000 API](https://www.tone3000.com/api) and [API terms](https://www.tone3000.com/api/terms) — PKCE, allowed indie flows, per-user model access, branding, attribution, limitations.
- [NAM A2 guide](https://www.tone3000.com/guides/nam-a2-the-complete-guide) — capture model boundaries and A2 architecture.
- [Taste Skill v2.6.0](https://github.com/Leonxlnx/taste-skill/releases/tag/v2.6.0) — installed for future design implementation and browser review.
- [Design tool evaluation](docs/design-tool-evaluation.md) — decision record for the three supplied resources.
