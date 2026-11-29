# drjaythakkar.github.io

Portfolio site for clinical operations tooling I build and maintain as a
practising hospitalist and associate medical director.

**Live: https://drjaythakkar.github.io/**

## What is here

| | |
|---|---|
| [`demos/availability-form/`](demos/availability-form/) | Monthly availability intake. Enforces the scheduling rules at the point of entry: a monthly date minimum, a consecutive-day cap, ranked shift preference, and a running tally the submitter sees before they submit. One HTML file, no framework, no build step. |
| [`demos/practice-needs/`](demos/practice-needs/) | The demand side of the same schedule. Programme directors state next month's coverage needs; the form enforces the block arithmetic that makes a request fillable and resolves the submitter from the site they pick. |
| [`demos/barrier-coder/`](demos/barrier-coder/) | Discharge-barrier coder: spoken or typed phrase in, code from a 78-entry card out. Deterministic matcher, no model call, no network. [`board.html`](demos/barrier-coder/board.html) is the same matcher running a live throughput round, with a small-sample guard on the comparison and a drafted summary email. |
| [`demos/csc-map/`](demos/csc-map/) | A month of travel-hospitalist coverage rendered geographically instead of as a spreadsheet: sites sized by headcount, searchable by hospital or by clinician. |

Related repository: **[clinical-ops-ai](https://github.com/DrJayThakkar/clinical-ops-ai)**
— constraint-based scheduling, schedule-equity auditing, and discharge-barrier
classification in Python, standard library only.

## About the data

The production versions of these tools run on real schedules for real clinicians
at real hospitals. That is my employer's work product and is not mine to publish.

So nothing here is a copy of a production file. Each page is **derived** from its
private source by a build script that replaces the roster, the hospitals, the
contact addresses, the submission endpoint and every measured count with invented
ones. Three properties of that pipeline are worth stating, because they are the
reason I am willing to publish at all:

1. **Every substitution asserts that it matched.** If an upstream template changes
   shape so that a replacement no longer applies, the build fails loudly rather
   than emitting a page with the original value still in it.
2. **The denylist is harvested from the private sources, not written by hand.** A
   name added upstream is checked automatically instead of being quietly missed.
3. **A separate verifier runs over the whole published tree** and fails on any real
   name, address, hospital, employer string or endpoint that survived. It is the
   gate, not a formality: it has caught leaks that the sanitiser missed.

Synthetic email addresses use the `.example` TLD, which RFC 2606 reserves, so they
cannot route anywhere. The demos post nothing: submit renders the JSON payload the
backend would have received and stores it in your own browser.

The build scripts and the private templates they read are deliberately **not** in
this repository.

## Licence

MIT. See [LICENSE](LICENSE).
