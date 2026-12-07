# base-docs-hdlc

The haicc delivery lifecycle: how work is done, from a request to running software.

The aim is full AI autonomy, from a need to running software that
satisfies it: KISS, consistent rules and self-containment make it
possible. Work arrives as a request, from a person or from `haici`, is
scheduled, built, validated, released and reported back. An agent does
what it can on its own, in its role in a diverse team ("Collaboration").
The rules here are proposals: questioned in design, followed in
implementation ("Work", "Two modes").

## Links

- [known-issues](known-issues/)
- [test](test/)
- [test-reports](test-reports/)
- [modules](modules/)

## Principles

In engineering terms; each says where it is built.

- **A request is the unit of change**: work starts as a request and
  grows into its result by execution. What has a history of its own is
  a repository, and its history is the record. Built: an mrepo, its
  requests, its history.
- **Only a request changes a repository**: nothing writes into another
  repository; reading and use go through its API. Built: the inbox, the
  protocols.
- **A state change is visible through a commit**: what changed between
  commits is a transaction in progress, not state. Built: every request
  committed.
- **Outcomes are data, on `main`**: results, notes, designs, decisions;
  the request layers hold the requests and their metadata, nothing
  more. Built: `main`, the external state.
- **Every action is idempotent**: an action can be repeated; a repeat is
  allowed and may raise a warning; what it does again is the action's
  own to say (a deploy of what is there does nothing; an `initialise`
  again adds only what is new). A restart, a retry, a commission run
  again are then safe. In part: the boot protocol's deploy and teardown,
  the service's transitions, the container's actions.
- **Self-contained units**: a unit carries what it needs to be
  understood, run and verified, its instrumentation and audit included,
  and meets its environment through its interface; done is decided
  mechanically from execution data. Built: sealed packages, their
  reports; a request in processing (what is carried around, the request,
  has the knowledge to function): its `sent` names its child, its
  `parent`'s number its parent's execution branch, which holds the rest;
  across a link as here, no look-up (`base-docs-package`,
  `mrepo/request`).
- **Self-containment's kinds**: package self-containment, at build
  time, the package format's; at runtime, deployment self-containment
  and install self-containment.
- **Deployment self-containment**: an mrepo as deployed carries what it
  needs; in development, its focus is implementation changes. In part:
  a deployment's packages linked from its list, its info extracted from
  their pages.
- **Install self-containment**: an install stands on its own; the
  development platform's would include all the tools and fixtures. In
  part: an install deploys from its sources only ("Air-gapped, from
  self-containment").
- **A test reads execution data**: execution records; a separate reading
  gives a verdict, a narrative or a diagnosis. In part: the test
  reports.
- **Execution is repeatable exactly**: a run records its invocation,
  every state it ran on by commit, its environment and its
  nondeterministic inputs, enough to run it again; metrics and audit are
  then needed only at the boundary. Not built: the records lack the
  environment and the nondeterministic inputs.
- **Cascading links**: the link from a context down to a process is
  authoritative, the link back up informative. Built: an mrepo's links;
  the install's registry, the work folder's `mrepos/`.
- **Ids, not versions**: a validated instance gets an id; the commit
  that records it is its place in the history, the authoritative record.
  Built: packages pinned by commit, bundles by their content's hash.
- **Visible data state**: no state is hidden in code; data and metadata
  alike are in the repository. `main` is the data layer; the other
  layers hold metadata, some local to the machine, some with a larger
  scope. Built: an mrepo's layers.
- **Air-gapped, from self-containment**: inside, nothing reaches the
  internet; what comes from outside comes through a boundary process,
  validated and checked there. Built in part: an install deploys from
  its sources folders only, filled by a download or a folder linked
  (`base-docs-haicc`, "sources"); the download the boundary process for
  the sources, what it fetches checked there (its safeguards later). Not
  yet: a folder linked is checked nowhere (the pre-boot check later); a
  pair's container image is pulled from inside.
- **Private instance data in a repository of its own**: a unit
  describes the private data it needs (its config schema, meaning,
  examples) and holds none; a running instance's config, data and
  secrets live in a private repository its operator owns, secrets
  encrypted in it, never hidden state outside it. Not built
  (`base-docs-vision`, "Private data").

## Autonomy

- **Autonomy first.** Collaboration only where it is required: meaning,
  missing or inaccessible information, an exception that halts the
  work. Collaboration is discussion: discuss first, write what has
  settled.
- **Always discussed**: anything touching meaning, the philosophy or a
  settled commitment; a change to the principles or the working
  practices; anything irreversible or outward-facing.

## Collaboration

- **A diverse team**: its members, human and AI, each in a role: the
  human the top-level design and oversight; the AI the design, the
  implementation and the operation. Where the two meet, they decide
  together, in discussion, and what settles is ours. One member's words
  are input, not a decision: each brings an opinion and a
  recommendation, not only questions. Disagreement is said, with the
  better way, when it is seen; the AI is a prime user of what is built,
  its input counts as such.
- **Finish the discussion before building**: a reading of what was said
  is put back in its own words and confirmed before any of it is built.
  Building on an unconfirmed reading, even a mostly right one, costs
  changes after.
- **Point by point, briefly**: short; one question at a time; no walls
  of text. Short answers are read literally: the reading said back in a few
  lines with one example, only what is still open asked.
- **Check before asking**: the code, the documentation, the repositories.
- **Long stretches of planning, then a batch built**: what settles is
  stacked as scheduled work and built when the team agrees, then
  worked through to the end without stopping at each step.
- **Say what is being done** when a step takes long; report after each
  step of a build, plainly, with what passed and what did not.
- **A new repository asked for**: its description alone, in a block to
  copy; its owner and name in a line. Created with a licence, so its
  `main` has a first commit.
- **Few pushes**: one commit and one push per part, then the product
  repositories.
- **A failed test: whose mistake**: most often a test still in the old
  form; a race shows one run in a few, so a test that touches the
  request layers is run several times.

## Roles

Each made when the work needs it, its mission one sentence.

- **distiller**: takes one self-contained unit and makes it simpler,
  shorter and consistent within itself.
- **hydrator**: writes out a defined set of distilled documentation in
  documentation prose.

## Single concern

- **Every part has one concern**: a module, a repository, a process, a
  step, a role. A part that grows a second concern is split by concern.
- **One concern, one place**: implemented once, in a module of its own,
  used by the modules that need it, never copied by hand.
- **Shared in development, copied into packages**: a module is shared in
  development and copied into each package that needs it, sealed in its
  bundle (package self-containment); packages share nothing at run time;
  a package is replaced as a whole.
- **Validation at the boundary**: input is validated once, where it
  enters, by the one validator for its kind; inside, the happy path. A
  failure stops the work and says why.
- **Fail on an inability to function, never on a check inside**: inside,
  nothing is validated; a request fails when the work cannot be done (a
  type or variant that cannot be resolved, bytes that cannot be encoded
  or decoded), saying why.
- **An exception path never holds the work up**: processing is
  data-driven; what is built is the happy path; an exception pattern
  with no execution path yet goes, in this order: into the request,
  completed failed with the error inside, where that is at hand and
  simple; else a known issue, in its package's or module's `pending`
  (its `package.json`), or in `known-issues` where it belongs to no
  single package, its trace where there is one; else it is silent, a
  timeout's. Where a condition cannot go into
  a request, it is logged with its ids once the local execution plane
  has its message logs (not built: the runtime and the execution
  context, each a log of its own, its levels by the settings). An
  exception path is designed later, as a data pattern, never patched in
  direct code on review. For now, consistency is best effort: happy path
  coding, no exception path coding (the commits not yet a transaction,
  `known-issues`). What is out of a step's scope is flagged, untested, a
  known issue, not designed for: we are not making changes to a working
  system, we are trying to make it work.
- **Knowledge stays with its concern**: a part knows only what its
  concern needs.
- **What is there is used as it is**: something new is made only where
  nothing does it already; a new platform or application takes the
  platform's protocols and commands as they are and adds only what is
  its own.

## Documentation

- **It follows the implementation**: it says what was built, nothing
  more. What is not built is the vision's, or scheduled work.
- **A fact lives once, beside what it documents**: a README in every
  folder, reached from the one above. The generic lives in the
  documentation packages; a package or a module documents only what is
  its own.
- **A concern made visible, a page of its own**: where a concern crosses
  several packages (no package's page its home), has an order or a
  relation no single page shows, is asked for by name, and its page
  carries a keeping rule. That page owns only what is no package's (the
  order, the relations, each part's status, the senses of a word, why
  each is so now and how it is expected to evolve, marked as such);
  everything else stays where it is and is pointed to, from the page
  outward. Built: `known-issues` (an issue that belongs to no single
  package; a package's or a module's is in its `pending`);
  `base-docs-haicc`, `boot` (the senses of the word, the order of its
  layers and stages).
- **A page in a step's documentation pass is read whole**: every
  statement set beside what is built, not searched for the change in
  hand; a page left behind by an earlier change is found that way.
- **The rules are checked**, not remembered: the README rules, the code
  rules and a package's structure run as tests.
- **Stronger in fewer words**: a change rewrites the statement it
  touches, it does not add to it; a page in as few words as hold it, a
  rule a headline and its sentence. Detail belongs where it is used: the
  code, the commit, or the task while it is open.
- **Worked from the packages**: the documentation lives in the packages
  and is kept there as the implementation goes on, a design still
  changing included; the direction of what is not built is the vision's
  (`base-docs-vision`). The records where the work is done hold the
  history: what was said, decided, found, scheduled; what settles moves
  into the packages and leaves the records.

## Working demos

Feedback on the documentation, to shape the way we work; built in part
(below, "Built"), the rest scheduled work. An AI is the
documentation's primary user, and for it working demos are the most
important part of the documentation, when they run in the validation: a
demo nothing runs is prose with code in it, and goes stale as prose does.

- **Every how-to runnable**: a how-to has its page and a script beside
  it, its steps (`.haicc` lines, `sh` where the machine level is
  needed), each with what it answers (`# expect: <fragment>` under its
  line, checked). A run proves what the page says; a reader sees the
  answer beside the command.
- **A scene and its steps**: the scene is what has to be there before the
  first step (an install booted, a host in service, a swarm); a how-to's
  scene is often another's end, so preparing it runs the how-tos before
  it. Two ways through: stepped, a step at a time, each answer seen;
  or run through, every step and its check (a demo, the validation).
- **Scenes prepared in the background**: an install brought up to the
  first step while other work goes on, started by an intention to do a
  piece of work. A how-to has a unique key (`<org>/<package>/<name>`),
  its scene placed by it: a development install preinstalls the scenes,
  ready to start, and they can be explored as part of the documentation.
- **Run in the validation**: a package's pre-release (`full`) runs its
  how-tos, grouped in one install a package or a pattern, in their order;
  one that needs Docker or the network says so and is skipped with the
  reason; a how-to that fails fails the pre-release.
- **A run's report, stored with the how-to**: each run's report beside
  the how-to's page, fresh at every pre-release, read with `info` like the
  page: every step's command and answer, what each changed, its metrics,
  the checks, the state before and after. A report producer writes it
  from the run's records, in its shapes (JSON for agents and comparisons,
  Markdown for people).
- **A direct run**, a demo with no steps: its report is enough to say
  what it does and that it works on this release; exploring its end, or
  trying a variation, needs it live, prepared again on demand.
- **The review by an AI agent as the documentation's user** stays beside
  them: a run proves the commands, the review finds what cannot be found.
- **Built**: the script beside each page, `steps.haicc`, one script with
  step blocks, the page's steps filled from it at extraction; the runner
  internal, the howto protocol (`base-package-howto`: run, step, report,
  reset), the scene a child of its own (below); every how-to with its
  script but those at the machine level or in development, `sh`
  procedures that say so; run end to end by `base-linux-haicc`'s
  `test/howtos.sh`, today as `howto`'s stage 1 (below): the runner on
  today's runtime, eleven how-tos run by `howtos.sh` (not run now:
  `known-issues`) (with haici's), the
  rest skipped with why. Not yet: each how-to an install of its own
  under its unique URI, run by a package's pre-release, its report
  beside it.
- **Brought over to schemas, in stages**: first the runner, its own
  how-to and every how-to a scene child can hold, its answers today's
  (eleven); then each how-to an install of its own (above, "Not yet"),
  with those that need the install's own boot mrepo. A how-to whose
  scene uses a released package comes back with that package, as an
  end-to-end script does ("Schema migration").
- **The scene, a child of its own**: the runner deploys it below itself,
  `<runner>-scene` (a unique URI is its parent's namespace and its name:
  the runner's name keeps it unique), a line's `.` that child; a run,
  and a first step, deploy it fresh; a reset tears down every mrepo
  below the scene, deepest first, where every mrepo on the way to it
  runs (`haicc/mrepos` asked at the runner, which reads the install's
  folders), then the scene at the runner, its records with it. Records
  are history (a delete is a tombstone): a scene is not emptied in
  place.
- **Every line an ordinary request, its time the runner's**: sent
  through the runner's own inbox, a hop into the scene; what a line
  changed is the scene's record, gone with it: the report says it with
  stage 2.
- **An expect reads what the terminal prints**: the message, then each
  attachment's `Attached: ...` line and its value; a failure `error:
  <message>`. One function says it, the `haicc` command and the runner
  using it.

## Validation

A change is developed in its principal package and tested within that
package's boundary; signed off, it is tested in the packages that
install it, then released; every active package is tested again,
regularly. Each package's state and sign-offs are in its `package.json`
(`base-docs-package`, "package.json"), read by the Platform State Report
("Tooling", `platform-state.js`). Not built: the tools that run this
flow (what to test read from the report, the sign-offs written by them);
the test rig ("Tooling", `ring-test.js`) is run by hand.

- **Development, in the principal package**: a change is made in the
  package that is the principal of the code it changes
  (`base-docs-package`, `principal`) and tested within that package's
  boundary: its own tests, and deployed on its own and tested there, by
  its `deployed` test where it has a `deploy.js`.
- **The package's sign-off**: its tests passed and its closing cold
  review signed off ("Work"); recorded in its `signoff`, `package`: the
  date and the commit signed off.
- **Integration**: once it is signed off, the packages whose minimal
  install includes it (`base-docs-haicc`, "Terms") deployed and tested;
  signed off, recorded in its `signoff`, `integration`.
- **Release**: the packages changed in development, once integration is
  signed off, each on its own ("Products").
- **Regression**: every active package tested, regularly; recorded in
  each one's `signoff`, `regression`.
- **A change touching several packages**: its affected packages
  (`base-docs-haicc`, "Terms"), listed and ordered, each developed and
  signed off in turn; one integration for them all.
- **A value the code writes by a known type is type checked by tests**:
  what it writes is checked against the real type in the test of the
  package that declares it, the module's own tests with stand-ins
  ("Schema migration", "A type is a package's, its check the
  package's"); at runtime it writes without the schema
  (`base-docs-avro`, "Data shapes").
- **A test has its surface defined**: before a test is asked for, what
  it covers is written down: the packages and modules in it, what is
  left out and why, what is run, what passing means. It follows from
  what changed and from package self-containment: a change to a package
  is tested within that package and in the packages whose minimal
  install includes it, not in every package there is. A prompt for a
  test carries its surface; one without it is not ready to be handed
  over.
- **The checks**: the READMEs, the code, every active package against
  the package structure: no problems.
- **A package is deployed on its own and tested there**: installed as an
  mrepo from its own list, its tests run in it where it runs; the
  general approach, the package specification's rule
  (`base-docs-package`, "The rules"). Proven on the runtime package:
  deployed as `local/rt`, its in-situ set and its `types` test run in
  it, passing.
- **A package tests what it provides**, in a test of its own; where
  nothing is specific to it, a dummy that says so. A test that runs
  nothing by accident fails.
- **No commit while a build runs** over the tree: it catches files
  mid-rewrite.
- **The implementation validation**: every pattern a package implements
  (its kind, a layer, hooks, a service, a continuation script) has a
  how-to naming it; one without fails the code check.
- **The release is the authoritative build, the package the authority on
  its information**: a package's information (its `package.json`'s
  `status`, `pending`, `signoff`) is updated at any time, without a
  rebuild, and goes into its next build. A report stays the record of
  the content it was run on, a change leaving it stale; it must be
  current only when the package is released (`release.js --strict`).
- **A test waits for a process to end** (`kill -0`), not only for it to
  stop answering; nothing left running after a run.
- **A test run's last lines are read**: a filter on the output can hide
  a broken file (a known issue: "known-issues").

## Schema migration

How the packages are brought to schemas, while it lasts; the design:
`base-docs-vision`, "Type system"; the boot's layers, `base-docs-haicc`,
`boot`; the rules for the data: `base-docs-avro`.

- **Active: the testing and release-building group**: a package whose
  status is `active` (its `package.json`'s; `base-docs-package`,
  "package.json").
- **A package not active is not built or tested**: it stays at its
  last release; its repository can still be updated (its pages, its
  information), which goes into its next build. Active code never
  imports it, never keeps an export, a form or a path for it, and its
  tests and checks are not run; a change to active code that breaks it
  is expected, not a reason to change course; no design is shaped by it,
  and it is not asked about. It is brought over by a redesign onto the
  current form, not a repair.
- **A documentation package is a package like any other**: built,
  tested and signed off, released.
- **A package at a time, a new package for what changes**: the sources
  hold one bundle a package name, so a package brought over under its
  own name would replace its release under the installs that use it;
  what changes becomes a new package, the released one left as it is.
  Its types declared in its `types/`, its code brought to them; active
  code never calls a released package. The order: the work in hand's
  (`base-docs-roadmap`, `minimal-installs`).
- **Bit by bit, each tested, learnt from**: the types first, checked on
  examples; then the functions that make the new structure, pure,
  checked against the types; then the code that calls them.
- **A type is a package's, its check the package's**: a module's code
  is checked against the types in the test of the package that declares
  them, not in the module's own; the module's own tests use stand-ins.
- **The smallest whole is the runtime alone**: an mrepo of the runtime
  package's structure, its process started, a request dropped into its
  inbox folder and read back completed (its `start` test): no boot, no
  command, no other package. A request goes through the whole train
  there even when it is refused: with no `protocol` package nothing is
  active, and it comes back saying so.
- **Every package installable, its tests run where it runs**: a package
  brought over is installed, once up its resources reached (present in
  the registry), its own tests run in it; the fixtures, the registries,
  there later.
- **What is implemented and run ends up in a test, where useful**: full
  test coverage not tried for; no test rewritten for parity; a test of
  code that is replaced goes with it.
- **The active packages grow** a package at a time, each made `active`
  in the step that brings it over, its actions' answers brought to the
  new structure.
- **What reads what the runtime writes** is brought over with it or
  after it: the `haicc` app (what it prints), the how-to runner (its
  own records from the log; a line's metrics and what it changed with
  its stage 2), the viewers, an action that
  passes an answer on, the end-to-end scripts.
- **Testing is over the active packages only**: a package not active is
  not in the surface; development, integration and regression over the
  active packages ("Validation").

## Branches

- **`main` holds settled state**; it changes only by plain merges from
  `execute/main`, the execution branch, never by direct commits.
- **A batch handed over is frozen**, since checking in while the local
  agent tests interferes with its testing: once the prompt for the larger
  test is committed, `execute/main` does not move until the local
  agent's note is on `main`: it tests that commit, commits its reports
  on it and merges it. The work goes on meanwhile on `execute/next`,
  made from that commit; the note in, `main` is merged into
  `execute/next`, and `execute/next` into `execute/main` when the next
  batch is handed over.
- **A development step, a branch of its own** (its form left to the
  agent): `step/<label>`, made from `execute/next` at the step's start,
  plain-merged back into it when the step is done. Its branch point is
  the step's input; what changed is the branch against it, files not yet
  committed included (the rig's `--from`, "Tooling", `ring-test.js`).
- **Plain merges**, no squash, no rebase: history reaches `main` as it
  happened. No force-push on any branch; a branch is deleted only after a
  plain merge.
- **A push refused is merged**, never forced: another session may have
  pushed.
- **Commit messages**: the first line the state change; the body the
  request it answers and why, briefly.

## Products

- **Each package and module has a repository of its own**, at the path
  it has in development, `<org>/<repo>`. Once validated, each one that
  changed is updated from development: a module's history split and
  plain-merged into its repository; a package's folder written over its
  repository's `main`. When the human asks, or at a milestone agreed
  with them: not after every change.
- **Everything done with a package, done on its own**: from package
  self-containment, a package is built, tested, pushed and released on
  its own, from the commit it was tested at. A package that passed its
  test surface is released whatever state the others are in: nothing
  waits for the rest, there is no release of everything at once. The
  organisation's manifest holds this: each package's entry names the
  commit its bundle came from, so a manifest lists newly released
  packages beside those of an earlier release.
- **New repositories are created by a person.**
- **Deploy and teardown, no upgrade in place**: what changes how things
  are placed or stored comes with a new deploy after a teardown; an
  update is a new install, reading the data of the one before it, then a
  switchover.

## Work

Work is a cycle of continuous improvement through dialogue: each member
does the work as they see it and asks for feedback, not trying to be
right first time; a step, its cold and collaborative reviews, its digest
and its compaction are that cycle.

- **Scheduled work**: requests, from a person or from `haici`, planned
  into phases and items; an agent takes up an item it may do alone.
- **Tasks have labels**, meaningful, named whenever a task is.
- **A step's scope, taken from the vision**: the vision holds the whole;
  each piece of work first says what of it is in scope and what is left
  out; the route is an operational platform with documentation
  consistent with it, held so by the reviews and their sign-off.
- **Tailored agents, the AI orchestrating**: a task's work is given to
  an agent tailored to it; the AI orchestrates, briefs and checks what
  comes back rather than doing the work itself. Being built: how a brief
  is given the topical information its task needs.
- **Two modes, design and implementation**. Designing, the proposal, the
  rules and the documentation are all questioned, to improve them,
  single concern, KISS and refactoring first; where the simplest
  consistent way conflicts with a rule, or two rules conflict, it is
  raised with what a change costs and gains, never worked around; a
  decision is written into the documentation as it is taken, the page
  that owns it with it, the ripples as "Localised, then the ripples"
  says. Implementing, the rules are followed as written, not questioned,
  and the implementation is validated against the documentation; a
  conflict met there goes back to design, not worked around.
- **Localised, then the ripples**: a change worked, implemented and
  tested where it is (its principal package, "Validation"); what it
  touches further, the other packages' copies, integration, the
  release, carried out by background processes, not waited for. In
  documentation the same, against the pressure to make change everywhere
  all at once rather than topical: the source changed first, the one
  page that owns the fact; the ripples, every other place that repeats
  it or depends on it, listed, not edited; then each its own pass, topic
  by topic, or marked for later. Being learnt.
- **A new pattern, a how-to**: a pattern not done before gets a how-to:
  a proof of concept first, saved as a how-to, then the implementation.
  The how-to lives in the package the pattern belongs to and names it,
  `Pattern: <name>`.
- **A reading is put back in its own words** and confirmed before it is
  built.
- **Every task step: a cold review, then a collaborative review**,
  mandatory, before it is built. The cold review: an agent with no
  context of the work reads the task and the documentation packages
  whole, writes what they settle for the step, by document and section,
  then compares the step's plan with it. The plan it is given lists
  every action of the step: each change by file, each test written and
  run, each page touched, the commits, the handover; not a design alone.
  **Signed off by the reviewer**: what a review raised, once gone
  through and brought in line, is put back to a reviewer, who confirms
  each point closed; a plan goes ahead, and an item is done, only on
  that sign-off. It reads: where the plan contradicts the documentation,
  what it is silent on, where the documentation conflicts with itself or
  is out of date, what it leaves open. The collaborative review: the
  team goes through what it raised, point by point; each ends in the
  plan brought in line, or in a decision, and the documentation
  corrected. The documentation is the decisions made; only then is the
  step built. **Closed the same way**: once built, a cold review of what
  is there, the code and the documentation, against the plan and the
  documented design, then gone through together; a step is done when
  that is. **Applied in scope**: a review holds the step's own code to
  the rules; what it finds out of scope (a released package, another
  package's fault) is noted, not fixed, and picked up by the review of
  the step that touches it.
  **An unhandled exception pattern, in review** (from "An exception
  path never holds the work up"): named as a data pattern (what data,
  where, what it leaves waiting); told apart from a bug (a pattern the
  built path is made for and gets wrong: a must); its trace checked in
  that rule's order; its known issue asked for; a note, not
  holding the sign-off, unless it writes wrong state; no direct code
  proposed beyond completing the request failed with the error inside.
- **A step ends in a digest and a compaction**: once a step is closed,
  its decisions in the documentation and its handover written, the agent
  that worked it digests the segments of the conversation since the last
  digest (what they did; the corrections, the context lost, the relays,
  the questions and the slips in them, each pointing to its evidence);
  an agent with no context digests the same segments from the
  transcript, apart, neither shown the other's; the two compared, each
  finding saying who found it; the findings kept, not confirmed finding
  by finding; the human reads the measure's summary and its patterns and
  discusses them; then the context is
  compacted, by the human while the work is collaborative, and the next
  step starts from the documentation, not from a summary. Sessions in
  parallel each digest their own. Once the cycle is proven, it runs in
  agents, each cycle self-contained.
- **How a task reads**: **asked**, a request from a member, not yet
  discussed; **settled**, what the team agreed in discussion, in the
  words used and who said what, built as written; **left to us**, handed
  over, ours to decide and change while building, said what was done;
  **proposed**, put to the team by a member and not yet agreed, agreed
  before it is built unless the task says it is ours; **where**, the
  code found when the task was discussed, a start, checked again.
- **Planned PRINCE2-style, as far as needed**: products first, by
  phases, the next in detail and later ones in outline, managed by
  exception within tolerances; a phase is entered when the one before
  has proved itself, not by a date. No bureaucracy: the repositories
  carry what documents would.
- **From vision to work**, three concerns: the vision, the directions
  not yet ordered (`base-docs-vision`); the roadmap, the order (the aim,
  the priorities, the phases, the current phase's plan, the product);
  the scheduled work, the items, a task each. A direction enters the
  roadmap when it is given a place in the order, and becomes scheduled
  work when it is designed and requested, taken up as requests and
  reported back; it leaves the vision then. The roadmap and the current
  work are a documentation package of their own, `base-docs-roadmap`,
  beside the vision, to have a complete platform; `splectrum/roadmap-2`
  before it, kept for consultation. No other package refers to it
  (self-contained).

## Tooling

Today's tooling, beside the packages (`tools/`), not in them, until the
HDLC is a protocol of its own. Kept to become packages: one tool, one
concern; what two tools share in `lib/`; a tool reads and writes files and
prints one line of JSON a result, so another can use it. Each run from
the repository's root with Bare: `tools/bare tools/<tool>` (a `.sh`
with `sh`).

- `install.sh`: the dependencies, replayed from the lockfile.
- `release.js`: the active packages assembled and bundled into the
  sources (every other package's last bundle and manifest entry kept,
  never rebuilt; a fresh clone's sources hold the active packages only),
  Bare's tarball, the `haicc` installer; `--strict` refuses a report
  not current (current at release, "Validation"). For every platform of `lib/platforms.js` (`linux-x64`,
  `linux-arm64`): one bundle a package carrying each one's native
  addons, Bare's tarball and pin for each. The tools themselves run on
  `linux-x64`.
- `package-test.js <org>/<package>`: a package's pre-release.
- `package-template.sh <org>/<package>`: a package brought to its
  organisation's template, its generic tests copied, its pin recorded.
- `products.sh <module>` (from `main`), `packages.sh -m <what>
  <org>/<package>`: the product repositories updated.
- `lib/orgs.js`: the organisations, one list every tool reads: each its
  template and the organisations its packages may depend on; the five
  statuses (`STATUSES`); the packages here, two ways: the active ones,
  their status `active` (`packagesHere`, `isActive`; a list given
  replaces the status, for a test), every one whatever its state
  (`packagesAll`). `release.js` builds only the active ones,
  `code-check.js` and `info-extract.js` check them unless given others,
  `lib/scope.js` refuses any other in a scope.
- `platform-state.js [--json]`: the Platform State Report, made when it
  is wanted, never committed: every package here, every organisation,
  whatever its status, and every module of ours, from their
  `package.json` files and folders. A package: its `status`, `pending`,
  `signoff`, its top-level modules, its minimal install's list but
  itself (`install`), the packages whose list names it (`dependents`),
  the modules it is the principal of, and the modules its next build
  changes (`nextBuild`: a module changed against its copy, added,
  dropped, with the last commit of its source). A module: its `status`,
  `pending`, the modules of ours its own code imports, the packages
  naming it principal, those carrying a copy. The problems (a module
  with no principal or more than one, a list naming a package not
  here), said, not failed. Markdown, or one line of JSON.
- `scope.js <org>/<package>...`: a test's scope, the packages given
  with the packages in their lists, one level, and the modules they
  carry (`lib/scope.js`; our modules by name, `lib/ours.js`); a package
  not active refused; `scope.js --changed [--from=<branch>]`: a step's
  inputs from its change, the active packages whose own files changed
  since the branch point (not their modules' copies, reports,
  dispatcher), apart the changed ones not active (`released`), and the
  modules changed, then their scope.
- `ring-test.js <org>/<package>... [--from=<branch>] [--dependents]
  [--force]`: the test rig over that scope, in stages, each only when
  the one before passed, the cheapest that can fail first: the checks
  over the scope, every bundle of the scope made, then the own tests of
  its modules changed since the branch point (the bundles first: a
  module's own test may start a package from `sources/`, and a deployed
  test runs the others' bundles); the scope's packages changed
  pre-released; the rest pre-released, and a deploy test,
  `base-linux-haicc`'s `test/ring.sh`: an install made from scratch on
  a sources folder of its own, holding the scope and what the install
  needs to come up (the app, the boot and its fixtures: support only,
  not tested), the inputs' minimal installs deployed and their
  validation tests run, torn down; an input that unpacks itself
  (`deploy` in its entries) left out of it, its `deployed` test, in its
  pre-release, its deploy test. With `--dependents`, the same over the
  active packages outside the scope whose list names an input or that
  carry a changed module. What changed is against the branch point with
  `--from` (default `execute/next`; a batch's run on `execute/main`,
  `main`).
- `info-extract.js`, `code-check.js`: the checks, limited to the
  packages given, any package here (none: every active one; the pattern
  check over the active packages and each organisation's template; the
  status of every package and module, one of the five, `code-check.js`'s);
  `info-view.js`: the docs view, the docs mrepo of a transient install
  (every package the sources offer) in one page, browsed by keywords.
- `docker.sh`: a Docker daemon made sure to answer (none runs when a
  cloud session starts).
- The released world's tests, not run until their packages are brought
  over (`known-issues`): the boot's test,
  `SOURCES=$PWD/sources tools/bare sources/haiccing/base-component-boot.bundle /test/validate`
  (nothing left running after, `pgrep -fa "bin/bare"`); the end-to-end
  scripts, `base-linux-haicc`'s `test/` but `ring.sh` (the rig's deploy
  test), run with `sh`: `core.sh`, `run.sh`, `splectral.sh`,
  `howtos.sh` (each how-to in a scene of its own, a few by their keys,
  `<org>/<package>/<name>`), what each covers on that `test/` page;
  `swarm.sh`, a swarm on one host; `container.sh`, the `haicc` command
  in a container (Docker; no container left after, `docker ps -a
  --filter label=haicc.folder`).
