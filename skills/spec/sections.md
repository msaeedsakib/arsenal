# Spec Sections

What each file of `docs/arsenal/<release>/spec/` holds, and the shape the
coverage script and the reviewers expect. The sections follow the software
requirements specification of ISO/IEC/IEEE 29148, cut down to what a
product built by a small team needs.

Two shapes are fixed, because the coverage script reads them:

- A requirement is a bullet that starts with its bold ID and ends with the
  decisions it cites: `- **R-001** <statement> (D-01, A-02)`.
- A table belongs to the requirement directly above it, and every cell of
  it says something.

Keep each file small enough to read in one go. When a file grows past
about 40 KB, split it by area (`data-bookings.md`, `data-fleet.md`) and
list the parts in the index.

## index.md

```markdown
# <Project> <release> — Spec

## Purpose
<what this release is for, and for whom>

## Scope
<what the product does once this release is in, in a few lines, and where
it ends: what stays outside it>

## Not in this release
- <thing decided against or deferred> (D-09)

## Glossary
- **<term>**: <the one meaning it has in this spec>

## Sections
| Section | File |
|---------|------|
| Users and access | users.md |
| Data | data.md |
| Lifecycles | none — no record in this release has a status |
| Events | events.md |
| Functions | functions/bookings.md (R-100 to R-199), functions/pricing.md (R-200 to R-299) |
| Interfaces | interfaces.md |
| Quality and constraints | quality.md |
```

All seven rows are always there, with these names. A row names its files,
or says `none — <reason>`.

## users.md — Users and access

Who uses the software, and who may do what to each record.

```markdown
- **R-010** The software has these roles. (D-03)

| Role | Who they are | What they come to do |
|------|--------------|----------------------|
| dispatcher | the transport team | plan tomorrow's transfers |

- **R-011** Each role may do the following to each record. (D-03, A-04)

| Record | Create | Read | Change | Remove |
|--------|--------|------|--------|--------|
| booking | sales, admin | all staff | sales, admin | nobody |
```

Every record of `data.md` has a row. "Nobody" is an answer.

## data.md — Data

The data dictionary: every record the software stores and every field of
it. This is where the meaning of a field is fixed, so write it for someone
who has never seen the business.

```markdown
- **R-020** A transport job holds these fields. (D-12, A-07)

| Field | Meaning | Filled by | Required | Values | Example | From |
|-------|---------|-----------|----------|--------|---------|------|
| pickup time | when the guest is collected | dispatcher | yes | time of day | 08:30 | D-12 |
| return pickup | when the guest is collected to come back; only on two-way trips | dispatcher | no | time of day | 20:00 | D-12 |
```

- **Filled by:** a role, the software itself, or an outside system.
- **Example:** a real value from the evidence where there is one.
- **From:** the decision this row rests on.

Also state, as requirements of their own: how records point at each other
(a job belongs to one service), what must be unique, and what happens to a
record's children when it is removed.

## lifecycles.md — Lifecycles

One table per record that has a status: every status against every action
that can be tried on the record.

```markdown
- **R-040** A booking changes status only as this table says. (D-15, A-09)

| Status | Confirm | Cancel | Change a service | Discard |
|--------|---------|--------|------------------|---------|
| draft | becomes confirmed | not allowed | allowed | removed with its services |
| confirmed | no change | becomes cancelled, R-046 | allowed, R-052 | not allowed |
| cancelled | not allowed | no change | not allowed | not allowed |
```

A cell says what happens, and points at the requirement that describes it
when there is more to say. "Not allowed" is an answer.

## events.md — Events

Everything that reaches the software from outside or happens by the clock,
with what the software does about it.

```markdown
- **R-060** The software answers these events. (D-21)

| Event | Comes from | Answer |
|-------|------------|--------|
| a supplier confirms a job | WhatsApp reply read by staff | staff mark the job confirmed, R-131 |
| 18:00 the day before a pickup | the clock | the pickup reminder is queued, R-140 |
| a WhatsApp number disconnects | the WhatsApp worker | admins are emailed, R-150 |
```

## functions/<area>.md — Functions

What the software does, one file per area. Write each requirement in one of
these shapes, so that the trigger and the condition are always stated:

- always true: "The system shall …"
- in a state: "While <state>, the system shall …"
- on an event: "When <event>, the system shall …"
- something unwanted: "If <unwanted thing>, then the system shall …"
- an option: "Where <option is on>, the system shall …"

```markdown
## Shared transport price

<a few lines of context for this group of requirements>

- **R-120** When staff set a pickup on a shared service, the system shall
  fill the transport price from the pickup's zone. (D-08)
- **R-121** While a transport price was set by hand, the system shall keep
  it when the pickup changes. (A-10)
- **R-122** If the pickup lies in no zone, then the system shall leave the
  price empty and show "Out of zone". (A-21)
```

A requirement that calculates something carries a worked example with real
numbers:

```markdown
- **R-125** The system shall price a shared service as the rate per person
  times the adults and children, plus the zone amount per person. (D-09)
  Example: 2 adults and 1 child at AED 35, Zone 1 at AED 15 per person:
  3 × 35 + 3 × 15 = AED 150.
```

For every "when" and every "while", ask what happens in the opposite case
and write that requirement too, or cite the one that covers it.

## interfaces.md — Interfaces

**Screens.** One requirement per screen:

```markdown
- **R-200** Screen "Planner list": the day's transport jobs for the
  dispatcher to order and assign. (D-30)
  - Shows: one row per job with pickup time, guest, service, pax, pickup
    point, drop-off point, driver.
  - Actions: drag a row to reorder; pick a driver; open the job.
  - When empty: "No transfers on this day".
  - When it fails to load: the list keeps its last rows and shows "Could
    not refresh".
```

**Messages and documents.** One requirement per message, with its full
text in a code block and each placeholder named:

````markdown
- **R-220** Message "Booking request" to a supplier. (D-41)

  ```
  *BOOKING REQUEST FOR _{{date}}_*
  *GUEST NAME:* {{guest_name}}
  ```
````

**Outside systems.**

```markdown
- **R-240** The software talks to these outside systems. (D-44, A-30)

| System | What is sent | What comes back | When it fails |
|--------|--------------|-----------------|---------------|
| Google Places | the typed text | matching places | the search shows "Could not search places" and staff can type a name |
```

## quality.md — Quality and constraints

Go through every line below. Each gets one or more requirements, or
`none — <reason>`.

- **Speed and load:** how fast, for how many users and how much data
- **Availability and recovery:** when it must be up, backups, what is lost
  in a failure
- **Security and privacy:** sign-in, who sees what, personal data kept
- **Devices and browsers**
- **Language, dates and money:** languages, time zone, date and currency
  formats, rounding
- **Accessibility**
- **Stack and constraints:** runtime, framework, hosting, limits the build
  must respect

```markdown
## Speed and load
- **R-300** The planner list shall show a day of 200 jobs within 2
  seconds. (D-50)

## Accessibility
none — an internal tool for four named staff (D-51)
```
