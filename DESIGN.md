# Beatles Tone Lab Visual System

**Status:** Proposed direction for the NAM A2 and responsive web phase
**Product mood:** Recording-room instrument, organized like an editorial tone archive

This is the project-owned visual brief for future UI work. Use it with the adopted v1 UI
design document until the owner approves the next product phase. The goal is a clear
musician's tool with a recognizable story, not a replica of a commercial amp simulator or
any third-party brand.

## Product identity

The app helps a player hear and study the guitar character of a recording era. Make the
current recording study, active audio source, and signal chain the main things a visitor
can understand at a glance. Show concise story and source notes close to the tone they
describe. A preset is a musical study with evidence, not a marketing claim about exact
reproduction.

## Layout and hierarchy

- **Desktop:** a slim product masthead; horizontal era navigation; a focused session area
  with current study, ordered signal chain, controls, and input/output state; supporting
  story and provenance adjacent to the active chain.
- **Tablet:** retain the study title and active chain in the first view. Use two panes where
  width allows and move secondary evidence into clearly labeled disclosure panels.
- **Phone:** one column. Keep the main session action and compact transport available.
  Put device setup and long-form sources in accessible panels. Do not scale the desktop
  grid until its controls become tiny.
- Use stable layout geometry during era and preset changes. Show loading and model state
  in place; avoid full-screen interruptions for recoverable errors.
- Use groups and whitespace to show relationships. Add a container only when it helps
  distinguish a meaningful task or state.

## Color and type

- Use a shared neutral foundation for the app shell: deep charcoal for the instrument
  workspace, warm neutral paper for story/evidence surfaces, and high-contrast readable
  text.
- Give each era one restrained accent token. Keep functional states consistent across
  eras: record/live, error, muted, connected, and focus must not change meaning.
- Validate every token pair for WCAG AA contrast. Never rely on color alone to indicate
  input activity, loading, clipping, or permission.
- Begin with system font stacks to keep the PWA fast and resilient. Establish a clear
  title/body/label/numeric scale. Use tabular numerals for levels, latency, and knob values.
  Add a locally hosted font only after its license and size are checked.
- Keep labels short and human. Reserve technical terms for expandable explanations and
  provenance details.

## Components and behavior

- **Era navigation:** five clear segments, readable at touch size; selection changes the
  era accent and visible studies without resetting audio state.
- **Study header:** recording reference, year, musical role, draft/verified state, and one
  short description. No album cover art.
- **Signal-chain stage:** name the stage and whether it is local DSP, a NAM capture, or an
  IR. A TONE3000 block shows required logo/mark, creator, gear title/type, format, and
  license information. Give the user a clear add/replace action.
- **Controls:** use accessible native range behavior or a tested custom equivalent. Show
  numeric value and unit where useful. Keep the small, preset-declared control set.
- **Audio status:** show input/output device, permission, ready/loading/error state, input
  meter, clipping, and browser-reported latency estimate. Do not label an estimate as a
  hardware measurement.
- **Practice transport:** play, pause, restart, and repeat for original or cleared dry
  phrases. Show which phrase and which chain is processing it.
- **Tone selection:** present TONE3000 as its own service and send users to the approved
  Select or Load flow. Do not mimic their authentication page.
- Use focus rings, clear pressed/selected states, reduced-motion support, and 44 CSS pixel
  minimum touch targets. Keep modal and redirect entry points keyboard operable.

## Art direction and asset rules

- Use original illustrations, diagrams, and photographs with documented rights.
- Do not use Beatles recordings, lyrics, album art, or copied visual marks.
- Avoid piles of knobs, faux hardware texture, tiny label grids, glowing neon, and
  skeuomorphic details that get in the way of a real audio task.
- Use waveform or meter visuals only when they communicate audio activity or a real
  measured value.
- Build one cohesive interface, then let era accent colors and editorial details carry
  variation. Do not give every era a different layout.
- Respect TONE3000 logo and creator content requirements without implying endorsement.

## Visual review gate

Before a visual release, inspect the actual app at a narrow phone width, an iPad/tablet
width, and desktop. Check the first screen, an active Play session, Practice transport,
TONE3000 entry and loaded-capture attribution, permission failure, and model-load failure.
Review keyboard focus and reduced-motion behavior. Record screenshots and unresolved
issues in the feature PR. A successful tool run is evidence of review, not a substitute for
owner acceptance on the target audio hardware.
