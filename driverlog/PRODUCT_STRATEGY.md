# DriverLog — Product Strategy

## Vision

DriverLog replaces the paper notebook that lives on every HGV, van, and fleet
driver's dashboard. It is the fastest way to log a shift, a vehicle, a wait,
or a photo — fast enough to use one-handed, in a cab, with gloves on, with no
onboarding. If a driver has to think about how to use it, we've failed.

**Positioning:** Not a fleet management suite, not a tachograph replacement,
not a TMS. It's the digital notebook — the single habitual artifact drivers
already reach for every day. Everything else gets built around that habit,
not instead of it.

---

## 1. User Personas

| | **Long-Haul Len** | **Van Vicky** | **Fleet Frank** |
|---|---|---|---|
| **Role** | Class 1 HGV driver, national/international trunking | Multi-drop van/courier driver, urban and suburban | Owner-operator, drives his own wagon + manages 2–3 hired drivers |
| **Day shape** | Long single runs, overnight "tramping," infrequent but long stops | 40–80 short stops a day, constant starting/stopping | Mix of driving and admin; logs his own shifts, later checks his drivers' |
| **Device & context** | Older Android in a cab holder, patchy signal in transit, gloves in winter | Phone in hand or armband, moving between van and doorstep all day | Phone or tablet, sometimes in office reviewing past entries |
| **Core need** | Quick end-of-day log: hours, truck, trailer, any hold-ups, done | Rapid-fire waiting-time capture at each site without breaking flow | Trustworthy history he can search when a customer or accountant asks "what happened on the 14th" |
| **Frustration with paper** | Illegible after a 12-hour shift, easy to lose, no copy for himself | No time to write anything mid-round, notebook stays in the door pocket | Chasing drivers for notebooks at month-end, deciphering handwriting |
| **Tech comfort** | Low–medium, wants zero learning curve | Medium, comfortable with apps but impatient | Medium–high, will use a "manager view" if one exists later |
| **What makes him a convert** | It's faster than writing, and nothing gets lost | He can log a wait in the time it takes the barrier to lift | He can find any shift, any driver, any truck in seconds |

A secondary, non-primary stakeholder worth designing *for* even though they're
not the direct user: **the back office** — the person who currently has to
read the notebook to resolve a pay or POD query. DriverLog's value to them is
searchability and legibility, delivered as a byproduct of the driver's daily
habit, not a separate workflow they have to police.

---

## 2. User Journeys

Every journey below is designed to the **3-tap rule** for its core action.
"Tap 0" is opening the app.

### A. End-of-shift log (the core loop, used daily by everyone)
1. Open app → lands on **Today**, a big "End Shift" button already showing
   elapsed time.
2. Tap **End Shift** (1 tap).
3. Confirm truck/trailer (pre-filled from this morning) + optional voice
   note → **Save** (2nd–3rd tap).
Done. Truck reg, trailer, hours, and notes are captured; the entry is on disk
before any network round-trip.

### B. Start of day — assign truck & trailer
1. Open app → **Start Shift** button front and center.
2. Tap **Start Shift** (1 tap).
3. Pick truck/trailer from a short "recently used" list, or tap **New** if
   swapped — both are single taps because reg/trailer numbers are stored
   entities, never retyped (2nd–3rd tap).

### C. Logging a wait time mid-day (must survive interruption at any point)
1. Open app → **Log Wait** is a persistent quick-action, not buried in a
   shift screen.
2. Tap **Log Wait** — timer starts immediately (1 tap).
3. Tap **Stop** when moving again; optional voice note dictated hands-free
   while still sitting in the cab (2nd–3rd tap).
This is the journey most likely to be interrupted (a gate opens, a phone
rings), so state is saved continuously, not just on exit.

### D. Searching a previous shift (office dispute, "what happened on the 14th")
1. Open app → tap **Search** in the persistent bottom bar (1 tap).
2. Type or say a date, reg, or trailer number — results appear as you type
   (2nd tap to select a result).
Search is single-field, forgiving of partial input (reg fragments, "last
Tuesday"), because a driver under pressure won't remember an exact date.

### E. First run — near-zero onboarding
1. Open app → one screen: "What's your truck reg?" with a big text field and
   mic icon.
2. Say or type it → **Start using DriverLog**.
No account wall, no tutorial carousel, no permissions dump. Camera/mic/
notification permissions are requested contextually, the first time each is
actually used (e.g., first photo attach), not up front.

---

## 3. MVP Features (v1.0)

Scoped tightly to the daily habit — the notebook, digitized:

- **Shift logging**: start/end with auto-calculated duration, editable if
  forgotten
- **Vehicle records**: store truck registrations, reusable across shifts
- **Trailer records**: store trailer numbers, reusable across shifts
- **Notes**: free text + voice-to-text dictation
- **Waiting time capture**: one-tap timer, attachable to a shift or standalone
- **Photo attachment**: POD, damage, defects — camera or gallery, tied to a
  shift or wait event
- **Search**: single field across date, reg, trailer, and note text
- **Offline-first storage**: every write lands locally first, full
  functionality with zero signal
- **Automatic background sync**: silent, resumable, no manual "sync" button
- **Dark mode by default**, large tap targets, bottom-anchored primary
  actions for one-handed use

**Explicitly out of scope for v1** (to protect the "almost zero learning"
promise): tachograph/driving-time compliance, route planning, payroll,
in-app messaging, multi-driver fleet dashboards. Adding any of these before
the core loop is bulletproof would dilute the product's one job.

---

## 4. Future Roadmap

**Phase 2 — v1.x, "the office wants in"**
- Web dashboard for fleet managers/back office: read-only view of drivers'
  shifts, export to CSV/PDF
- Digital POD signatures
- Defect/DVSA walkaround check reports
- Richer search filters (date range, site, driver, reg/trailer combined)

**Phase 3 — v2, "the app starts noticing"**
- Geofenced auto-detection of arrival/departure at sites to pre-fill waiting
  time, driver just confirms
- Tachograph / EU driving-time data integration (read, not replace)
- Team/fleet accounts with roles and multi-driver visibility
- API for integration into existing TMS platforms
- Offline maps for depot/site lookup

**Phase 4 — v3, "ambient logging"**
- Predictive insights: flag sites with chronically long waits, surface to
  managers for demurrage claims
- Fully hands-free voice logging while parked (no screen taps at all)
- CarPlay / Android Auto companion
- Multi-language support for cross-border European fleets

Each phase only ships once the phase before it is boring — reliable and
unremarkable in daily use. The core loop must never regress in speed to make
room for a new feature.

---

## 5. Technical Requirements

**Platform & framework**
- Cross-platform mobile (React Native, or Flutter) — one codebase for iOS
  and Android, native modules for camera, speech-to-text, and background
  sync where the framework's bridge isn't fast enough.
- Must run acceptably on low/mid-range Android devices — this is the
  hardware most drivers actually carry.

**Offline-first architecture**
- Local-first database (e.g., SQLite via WatermelonDB, or RxDB) as the
  source of truth on-device; the UI never blocks on network.
- Sync engine reconciles with the backend opportunistically — per-field
  timestamps or a CRDT approach to avoid clobbering concurrent edits (e.g.,
  the same shift edited on two devices).
- Photos queue for upload independently of the record they're attached to,
  so a large attachment never blocks a small text sync.

**Backend**
- REST/GraphQL API + Postgres for structured records (drivers, vehicles,
  trailers, shifts, wait events, notes).
- Object storage (S3-compatible) for photos, with signed URLs and
  client-side compression before upload to keep sync fast on poor signal.
- Encryption at rest; GDPR-aligned data handling given the UK/EU driver base
  (right to export/delete own data).

**Auth**
- Lightweight: phone number + PIN or biometric. No email-verification
  friction at first run — a driver should be logging a shift within a
  minute of install.

**Voice input**
- OS-native speech-to-text (iOS Speech framework, Android SpeechRecognizer)
  so dictation works offline wherever the OS supports it, with no added
  learning curve or third-party permissions dialog.

**Design system**
- Dark-mode-first token set; minimum 56–64pt primary tap targets; primary
  actions bottom-anchored for one-handed thumb reach; native platform
  animation APIs (not custom JS-driven transitions) to guarantee 60fps feel
  on modest hardware.

**Core data model (sketch)**
```
Driver      { id, name, phone }
Vehicle     { id, driverId, registration }
Trailer     { id, driverId, number }
Shift       { id, driverId, vehicleId, trailerId, startAt, endAt, note }
WaitEvent   { id, shiftId?, location, startAt, endAt, note }
Photo       { id, shiftId?, waitEventId?, url, capturedAt }
```
Vehicles and trailers are first-class, reusable records — never re-typed —
which is what makes the 1-tap "recently used" flow in Journey B possible.

---

## 6. Success Metrics

**North star:** % of a driver's shifts logged same-day (habit strength),
tracked as Weekly Active Drivers ÷ Registered Drivers.

**Activation**
- % of new users who complete a full shift log within 24 hours of install
- Time from install to first successful shift log

**Engagement (the "3-tap, <20s" promise, measured not assumed)**
- Median taps to complete a shift log
- Median time to complete a shift log
- Daily logging rate among registered drivers

**Retention**
- D1 / D7 / D30 driver retention
- W4 retention (habit formation past the first month)

**Reliability (offline-first only matters if it works)**
- Sync success rate and average sync latency once connectivity returns
- Sync conflict rate
- Crash-free session rate

**Outcome / qualitative**
- Self-reported "notebook replacement" rate via in-app survey
- Reduction in pay/POD disputes reported by fleet back offices (once Phase 2
  dashboard exists)
- NPS among drivers specifically (not fleet managers — they're not the
  primary user)

**Business (once monetized via fleet/company plans)**
- Free driver → fleet-plan conversion rate
- Seats activated per fleet account
