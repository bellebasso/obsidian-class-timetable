# Class Timetable fork — development roadmap

This roadmap defines the intended implementation order for this fork. It builds on the upstream 3.4.0 snapshot and favors an adaptable, frontmatter-first Obsidian workflow over mandatory filename conventions.

The first milestone is a release gate, not an optional backlog item. No release dates or version numbers are committed yet.

## Milestone 1 — Metadata-first lecture notes (P0 / next implementation)

- [ ] Resolve an existing lecture note for the selected class and occurrence date using configurable frontmatter properties (defaults: `created` and `course`).
- [ ] Support date-only and date-time values, comparing the calendar date rather than requiring a date in the filename. Retain support for the existing `date` convention and filename matching for legacy notes.
- [ ] Match the selected course by its configured identity, including plain text and Obsidian wikilinks. If the course property is absent, allow the course name or configured short name in the filename as a fallback.
- [ ] Never use filename fallback to silently override conflicting explicit metadata. Scope candidates to the relevant course and eligible lecture notes; do not accidentally open an exam or assignment note for the same date.
- [ ] Use the same resolver for Today's Note, class slots in Today and Week, the command palette, and context-menu actions. Week must resolve the clicked occurrence's date, not necessarily the current date.
- [ ] Open the unique matching note; offer a choice when several eligible notes match; offer creation through the selected template when none match. Preserve access to the course shelves through a separate action.
- [ ] Add settings and regression tests for metadata-based matching, legacy filename matching, ambiguous matches, conflicting metadata, and duplicate prevention.

**Acceptance example:** A lecture note named `constitutional principles.md` must open for the relevant class on 2027-02-18 with no required course name, abbreviation or date in its filename:

```yaml
---
created: 2027-02-18
course: "[[constitutional law]]"
---
```

A note with a matching `created` value and a course's short name in its filename should also be eligible if the course property is absent.

Before installing experimental builds, verify the fork's plugin identity, compatibility with the upstream plugin, and safe migration or isolation of settings in a test vault.

## Milestone 2 — Unified coursework and note creation (P1)

The upstream README already describes linked coursework notes and external vault templates. Treat these as verification and integration tasks rather than automatically reimplementing them.

- [ ] Verify that exams and assignments can each create a note, link an existing note, or remain calendar-only.
- [ ] Verify linked coursework opens the correct note from all timetable views; preserve a separate edit action.
- [ ] Verify external Markdown templates, per-course templates, and Templater compatibility; fix missing behavior only.
- [ ] Allow lecture, exam, and assignment note creation to use appropriate templates and configurable metadata.
- [ ] Expose usable commands for external workflows (e.g. QuickAdd) with clear course/date context and no duplicate notes.

## Milestone 3 — Course management integration (P1)

- [ ] Define a single course identity and authoritative storage model shared by the timetable and notes (avoid duplicate course registries).
- [ ] Integrate course creation with course folders, folder notes, schedule, short name, customizable metadata and color presets / hex input.
- [ ] Support active and archived courses across semesters without moving or rewriting existing notes unnecessarily.
- [ ] Provide a migration path for existing course-folder and QuickAdd workflows. Do not remove existing automation until its replacement is verified.

## Milestone 4 — Reliability and release (P1)

- [ ] Exercise course, lecture, exam and assignment flows end-to-end in an isolated test vault.
- [ ] Verify desktop and mobile behavior, light/dark themes, rename/move handling, multiple notes on one day, semester navigation and existing vault compatibility.
- [ ] Document configuration, migration, and installation; preserve upstream attribution and license.
- [ ] Publish a fork release only after Milestone 1's acceptance criteria pass.

## Implementation principles

- Metadata first, filename fallback.
- Existing notes first, creation second.
- No mandatory filename structure.
- Preserve existing vault organization and user-defined templates.
- Prefer Obsidian's native metadata and links over opaque duplicated state.
- Avoid destructive migrations and preserve working upstream features.
- Keep the initial scope focused; expand only after the core workflow is reliable.
