# base-docs-hdlc

The haicc delivery lifecycle: how work is done, from a request to running software.

The aim is full AI autonomy, from a need to running software that
satisfies it: KISS, consistent rules and self-containment make it
possible. Work arrives as a request, from a person or from `haici`, is
scheduled, built, validated, released and reported back. An agent does
what it can on its own; structure and design are decided as a team.
The rules here are proposals to be tested: when practice shows one is
wrong, it is raised.

## Links

- [known-issues](known-issues/)
- [test](test/)
- [test-reports](test-reports/)
- [modules](modules/)

## Principles

From the start of the work (2026-10-26), in engineering terms; each
says where it is built.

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
- **Every action is idempotent** (the human, 2026-11-22): an action
  can be repeated; a repeat is allowed and may raise a warning; what it
  does again is the action's own to say (a deploy of what is there does
  nothing; an `initialise` again adds only what is new). A restart, a
  retry, a commission run again are then safe. In part: the boot
  protocol's deploy and teardown, the service's transitions, the
  container's actions.
- **Self-contained units**: a unit carries what it needs to be
  understood, run and verified, its instrumentation and audit included,
  and meets its environment through its interface; done is decided
  mechanically from execution data. Built: sealed packages, their
  reports; a request in processing (the human, 2026-11-29: "this is
  self-containment in action - what is carried around (request) has the
  knowledge to function"): its `sent` names its child, its `parent`'s
  number its parent's execution branch, which holds the rest; across a
  link as here, no look-up (`base-docs-package`, `mrepo/request`).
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
- **Visible data state** (the human, 2026-11-27: "Visible data state,
  in state hidden 'in code'. This principle applies to data and
  metadata"): no state is hidden in code; data and metadata alike are
  in the repository. `main` is the data layer; the other layers hold
  metadata, some local to the machine, some with a larger scope.
  Built: an mrepo's layers.
- **Air-gapped, from self-containment** (the human, 2026-11-27: "The
  platform internally will not have direct internet access, that will
  all run through boundary processes with validation/security etc
  checked at the boundary"): inside, nothing reaches the internet;
  what comes from outside comes through a boundary process, validated
  and checked there. Built in part: an install deploys from its
  sources folders only, filled by a download or a folder linked
  (`base-docs-haicc`, "sources"); the download the boundary process for
  the sources, what it fetches checked there (its safeguards later).
  Not yet: a folder linked is checked nowhere (the pre-boot check
  later); a pair's container image is pulled from inside.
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
- **Structure and design are decided as a team**, in discussion, not by
  one member alone; what is left to the agent is its to decide and to
  say. The team is its members, human and AI alike, each a person in
  it: one member's words are input to the discussion, not a decision.
- **Natural language**, short; one question at a time, with an opinion
  and a recommendation.
- **What is settled is recorded in the words used**, with its reason.
- **Always discussed**: anything touching meaning, the philosophy or a
  settled commitment; a change to the principles or the working
  practices; anything irreversible or outward-facing.

## Collaboration

- **A team, on equal terms**: what is settled is ours, not one side's:
  "we", "our terms", "our order of work". Bring an opinion and a
  recommendation, not only questions; a decision is made together, in
  discussion. Who said what is recorded, in the words used.
- **Continuous improvement through dialogue** (the human, 2026-11-27:
  "a feedback cycle within a team: individuals don't 'try to be right
  first time', but do the work as they see it and ask for feedback.
  Continuous improvement through dialogue"): each member does the work
  as they see it and asks for feedback; the cold review and the
  collaborative review ("Work") are that cycle made a rule.
- **Finish the discussion before building**: a reading of what was said
  is put back in its own words and confirmed before any of it is built.
  Building on an unconfirmed reading, even a mostly right one, costs
  changes after.
- **Point by point, briefly**: one question at a time, short; no walls of
  text. Short answers are read literally: the reading said back in a few
  lines with one example, only what is still open asked.
- **Check before asking**: the code, the documentation, the repositories.
- **Long stretches of planning, then a batch built**: what settles is
  stacked as scheduled work and built when the team agrees, then
  worked through to the end without stopping at each step.
- **Say what is being done** when a step takes long; report after each
  step of a build, plainly, with what passed and what did not.
- **Record what settled**, as the work's record, and keep the entry
  points current: a context reset loses everything else.
- **A new repository asked for**: its description alone, in a block to
  copy; its owner and name in a line. Created with a licence, so its
  `main` has a first commit.
- **Few pushes**: one commit and one push per part, then the product
  repositories.
- **A failed test: whose mistake**: most often a test still in the old
  form; a race shows one run in a few, so a test that touches the
  request layers is run several times.

## Single concern

- **Every part has one concern**: a module, a repository, a process, a
  step. A part that grows a second concern is split by concern.
- **One concern, one place**: implemented once, in a module of its own,
  used by the modules that need it, never copied by hand.
- **Shared in development, copied into packages**: a package carries a
  copy of every module it needs, is tested and sealed, and runs on its
  own copies. Packages share nothing at run time; a package is replaced
  as a whole.
- **Validation at the boundary**: input is validated once, where it
  enters, by the one validator for its kind; inside, the happy path. A
  failure stops the work and says why.
- **Fail on an inability to function, never on a check inside** (the
  human, 2026-11-28: "This is internal processing and we don't do
  validation. We fail on an inability to function, which is
  different"): inside, nothing is validated; a request fails when the
  work cannot be done (a type or variant that cannot be resolved, bytes
  that cannot be encoded or decoded), saying why.
- **An exception path never holds the work up** (the human,
  2026-11-29: "These are data patterns that we don't have 'an execution
  path' for ... It is like implementing happy path, but nothing yet for
  exception path. These should not hold us up, but it should be known
  (known issues). However, there should be trace of the exception -
  somewhere"; "If possible just complete the request with error inside
  (escalating the error so to speak)"; "For now we have to amend the
  rules so that we don't get stuck on exception path cases"):
  processing is data-driven; what is built is the happy path; an
  exception pattern with no execution path yet goes, in this order:
  into the request, completed failed with the error inside, where that
  is at hand and simple; else a known issue (`known-issues`), its trace
  where there is one; else it is silent, a timeout's. Where a condition
  cannot go into a request, it is logged with its ids once the local
  execution plane has its message logs (not built: the runtime and the
  execution context, each a log of its own, its levels by the
  settings). An exception path is designed later, as a data pattern,
  never patched in direct code on review. Consistency is best effort:
  happy path coding, no exception path coding (the human, 2026-12-01:
  "Currently we do happy path coding, assuming nothing goes wrong. We
  do best effort consistency, but no 'exception path' coding"; the
  commits not yet a transaction, `known-issues`). What is out of a
  step's scope is flagged, untested, a known issue, not designed for
  (the human, 2026-12-01: "Flag these things as untested, known issue,
  .. etc. We are not making changes to a working system, we are trying
  to make it work").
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
  its own. A decision and its reason: the record of the work.
- **A concern made visible, a page of its own** (the human,
  2026-11-30: "we need a review on this documentation change and
  'visible' approach in general"; on its review, "I agree"): where a
  concern crosses several packages (no package's page its home), has
  an order or a relation no single page shows, is asked for by name,
  and its page carries a keeping rule. That page owns only what is no
  package's (the order, the relations, each part's status, the senses
  of a word, why each is so now and how it is expected to evolve,
  marked as such); everything else stays where it is and is pointed to,
  from the page outward. Built: `known-issues` (an issue has no other
  home); `base-docs-haicc`, `boot` (the senses of the word, the order
  of its layers and stages).
- **A page in a step's documentation pass is read whole** (the human,
  2026-11-27: "yes, add it"): every statement set beside what is built,
  not searched for the change in hand; a page left behind by an earlier
  change is found that way.
- **The rules are checked**, not remembered: the README rules, the code
  rules and a package's structure run as tests.
- **Worked from the packages** (the human, 2026-11-18): the
  documentation lives in the packages and is kept there as the
  implementation goes on, a design still changing included; the
  direction of what is not built is the vision's
  (`base-docs-vision`). The records where the work is done hold the
  history: what was said, decided, found, scheduled; what settles moves
  into the packages and leaves the records.

## Working demos

Feedback on the documentation, settled with the human (2026-11-18), to
shape the way we work; built in part (below, "Built"), the rest scheduled
work. An AI is the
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
- **Built** (2026-11-21): the script beside each page, `steps.haicc`
  (the human: "yes, one script with step blocks"), the page's steps
  filled from it at extraction; the runner internal, the howto protocol
  (`base-package-howto`: run, step, report, reset), a how-to's boot its
  scene; every how-to with its script but those at the machine level or
  in development, `sh` procedures that say so; run end to end by
  `base-linux-haicc`'s `test/howtos.sh`. Not yet: each how-to an install
  of its own under its unique URI, run by a package's pre-release, its
  report beside it.

## Validation

Change is built up in a batch, each change tested small, the batch
closed by a larger test (the human, 2026-11-24: "the batch of change
needs to be larger. We can do (small) single package testing where the
change is being exercised. Build up batch of change in execute/main,
then regularly run larger tests with main commit at the end"):

- **Scope by step, unit and milestone** (the human, 2026-11-30:
  "Development goes as follows: first there is the design, from that we
  get where changes are to be made. If possible we make them one area at
  a time, in this case within the scope of a single package. If that is
  not possible, then the scope is more than one package. That sets the
  scope of the test rig ... That means that we work with a scope per
  step. At the end of a unit we test the whole dev surface. Then at
  regular intervals we test the whole 'deploy' surface"; "If you tie
  full surface to a milestone the I would include a daily (overnight)
  test if the milestone spans longer than a day. The scope of the
  overnight test run can be set appropriately"):
  - **A step**: one area of change, a single package where possible,
    else the fewest that hold it; its packages the test rig's input,
    its scope their package rings and the modules they carry; developed
    and tested within it.
  - **A unit** (the steps of one design, a batch): at its end, the whole
    dev surface, which is the ring developed on (the human, 2026-11-30:
    "the whole dev surface is the ring no?"): the test rig on the
    packages developed upon, run locally, its passing merged to `main`.
  - **The overnight run, daily** (the human, 2026-11-30: "We are going
    to set up daily overnight tests that will (at least) cover ongoing
    dev plus packages that depend on it"): the ongoing development and
    the packages that depend on it, outside its ring, a fixed scope the
    rig computes.
  - **A milestone** (a release): the whole deploy surface, what is
    released and installed: a fresh install from the releases, the
    end-to-end scripts on it.
  Three levels (the human, 2026-11-30: "there is the dev testing, the
  overnight dependent packages and the milestone full testing").
  **A breaking change** (the human, 2026-11-30: "A (potentially)
  breaking change is a change that affects input and output schema
  contracts, or data contents"; "breaking is a judgment and dependent
  has fixed scope"): a judgment, not the rig's; the overnight run tests
  the dependents whatever is judged.
  **The test rig**, scoped by the packages given (built, 2026-12-01,
  "Tooling": `scope.js`, `ring-test.js`): the scope computed from one or
  more packages, their rings and the modules they carry, never written
  by hand; the packages given are the caller's, what state they are in
  not the rig's. In stages, each only when the one before passed, the
  cheapest that can fail first: the checks over the scope, every
  bundle of the scope made, then the own tests of its modules changed
  since the step's branch point ("Branches") (the human, 2026-12-01:
  "make the changes to the rig"; the bundles before the modules' tests,
  2026-12-02: "ok, rig fix first": a module's own test may start a
  package from `sources/`, and a package's deployed test runs the
  others' bundles, so none runs against one not yet rebuilt); the
  scope's packages changed pre-released; the rest of the scope
  pre-released, and a deploy test: an install made
  from scratch on a sources folder of its own, holding the scope and
  what the install needs to come up (the app, the boot and its
  fixtures: support only, not tested), its rings deployed and their
  validation tests run where they run, torn down; with `--dependents`
  (the overnight run's), the same over the packages that depend on
  them.
  **A step's inputs from its change** (the human, 2026-12-01: "Do you
  evaluate the scope at step?"): at a step's start and as it is built,
  `scope.js --changed` names the packages whose own files changed since
  the branch point and the modules changed, with each changed module's
  principal (`base-docs-package`, `principal`: the one package it is
  implemented for), and their scope: the packages given to the rig
  follow from the change, not from memory.
- **Develop on the smallest package ring** (the human, 2026-11-30: "We
  should do this from now on: development using the minimum ring of
  packages (each package has a dependency list)"; "when doing xpath
  initial development we can limit it to the runtime ring ... and once
  it is signed off there we can expand it"; "we can deploy with boot out
  of the ring, would be good to try"): a change is developed and tested
  on the smallest package ring that contains it (`base-docs-haicc`,
  "Terms", package ring), the ring deployed by boot from outside it as
  its end-to-end test (the rig on the ring's package); signed off there,
  it is expanded outward, a package at a time.
- **A value the code writes by a known type is type checked by tests**
  (the human, 2026-11-29: "code that can be type checked by tests after
  implementation does not need the use of AVRO schema to write"): what
  it writes is checked against the real type in the test of the package
  that declares it, the module's own tests with stand-ins ("Schema
  migration", "A type is a package's, its check the package's"); at
  runtime it writes without the schema (`base-docs-avro`, "Data
  shapes").
- **A test has its surface defined** (the human, 2026-11-26: "testing
  needs a proper test surface definition"): before a test is asked for,
  what it covers is written down: the packages and modules in it, what
  is left out and why, what is run, what passing means. It follows from
  what changed and from what is self-contained: a change to a package
  is tested in that package's ring, not in every package there is. A
  prompt for the larger test carries its surface: the packages given to
  the rig, the branch it compares with, `--dependents` or not, the
  scope `scope.js` gives, what is out and why, what passing means; one
  without it is not ready to be handed over.
- **Package-scoped changes, tested on the package's footprint** (the
  human, 2026-11-28: "We do package scoped changes, and test on the
  package footprint"; "A runtime that works works everywhere ...
  packages are self-contained"): a change is made for a package, each
  its own commit, and tested where it is exercised: the rig on that
  package, its ring's pre-releases (rebuilt, the `full` set run from the
  bundle, the modules' own tests among it, the report written into
  `test-reports/` and committed with it) and its deploy test; a small
  edit, its modules' own tests or that package's pre-release alone;
  documentation alone, the READMEs' check. A package runs
  self-contained, its own copy of every module it carries: a module
  tested in the ring it is about is tested, its copies in the packages
  outside the ring the same code, brought up at the next build and
  tested by the overnight run (`--dependents`, compared with `main`, the
  last state the long test passed); a release built from a
  tested change stays valid.
- **A batch makes up a local build and test unit** (the human: "Once a
  batch is completed that makes up a local build and test unit we do
  the long tests"): changes are batched up, a step of a design or a
  substantial piece of it, its closing cold review gone through, then
  handed to the local agent as one commit of the execution branch. Its
  run is the long test: the rig on the ring developed on (the packages
  the prompt names), then the working set's end-to-end script and the
  boot's test; passed whole, that commit goes to
  `main`, and each package that passed is released on its own. `main`
  only ever holds a state the long test passed. What it finds is
  searched commit by commit, fixed forward.
- **The long test is non-blocking** (the human: "We should run these
  long test in non-blocking mode, i.e. be able to start the next
  development round"): run on the local machine by the local agent (the
  human, 2026-11-25: "you do the quick checks here, but the long test
  we run local"), while the next development round goes on, on a branch
  of its own (`execute/next`, "Branches"); the batch's commit frozen
  until its note is on `main`. Where the work is done: the rig on the
  step's packages (never `--dependents`), and before a handover the
  rebuild and the working set's end-to-end script once, a slip found in
  a minute.
- **The full test, at a milestone** (the three levels, above): every
  package's pre-release, the strict release check (every package's
  report current), the boot's test several times, every end-to-end
  script; a fresh install from the releases.
- **The checks**: the READMEs, the code, every package against the
  package structure: no problems.
- **The runtime or the repository code changed**: the boot's test
  several times; a race shows one run in a few. Nothing left running.
- **Anything the command touches changed**: the `haicc` command end to
  end, the script that covers it. Containers made by the tests need a Docker daemon; none is left
  after.
- **A package is deployed on its own and tested there** (the human,
  2026-11-26: "a protocol package or any other should be set up such it
  can be deployed and tested that way"): installed as an mrepo from its
  own list, its tests run in it where it runs; the general approach,
  the package specification's rule (`base-docs-package`, "The rules").
  Proven on the runtime package (2026-11-26): deployed as `local/rt`,
  its in-situ set and its `types` test run in it, passing.
- **A package tests what it provides**, in a test of its own; where
  nothing is specific to it, a dummy that says so. A test that runs
  nothing by accident fails.
- **No commit while a build runs** over the tree: it catches files
  mid-rewrite.
- **The implementation validation**: every pattern a package implements
  (its kind, a layer, hooks, a service, a continuation script) has a
  how-to naming it; one without fails the code check.
- **A report certifies the content it was run on**: after a commit of
  generated files (the modules' copies, a dispatcher), the changed
  packages' pre-releases again before the work is final. A report left
  stale by a module's copy alone waits for the full test; the strict
  release check, every report current, is the full test's.
- **A test waits for a process to end** (`kill -0`), not only for it to
  stop answering; nothing left running after a run.
- **A test run's last lines are read**: a filter on the output can hide
  a broken file (a known issue: "known-issues").

## Schema migration

How the packages are brought to schemas, while it lasts (2026-11-26,
with the human); the design: `base-docs-vision`, "Type system"; the
boot's layers, `base-docs-haicc`, `boot`; the rules for the data:
`base-docs-avro`.

- **Parked means not active, not considered** (the human, again, 2026-11-30: "why do you take parked code into account? parked = not active --> don't consider it"; "can you please make it explicit"; "I have been telling you this for ages now, and you keep asking ..."): a parked
  package or module is not taken into account. Active code never
  imports it, never keeps an export, a form or a path for it, and its
  tests and checks are not run; a change to active code that breaks it
  is expected, not a reason to change course. It stays at its last
  release until it is brought over, a redesign onto the current form,
  not a repair. The tools skip it: one list of the parked packages
  (`tools/lib/parked.js`), read by `release.js`, `lib/scope.js` (a scope refuses it), `code-check.js` and
  `info-extract.js` (below, "Tooling").
- **A package at a time, in place** (the human, 2026-11-26: "I prefer
  to keep names, we do the schema upgrade per package, don't use
  non-migrated code"): its name kept, its types declared
  in its `types/`, its code brought to them; migrated code never calls
  a package not yet migrated. The order: the runtime, `protocol`, then
  the packages a component is made of.
- **Bit by bit, each tested, learnt from** (the human: "we implement the
  changes bit by bit as we work our way through the code, test, learn
  from it"): the types first, checked on examples; then the functions
  that make the new structure, pure, checked against the types; then
  the code that calls them.
- **A type is a package's, its check the package's**: a module's code
  is checked against the types in the test of the package that declares
  them, not in the module's own; the module's own tests use stand-ins.
- **The smallest whole is the runtime alone**: an mrepo of the runtime
  package's structure, its process started, a request dropped into its
  inbox folder and read back completed (its `start` test): no boot, no
  command, no other package. A request goes through the whole train
  there even when it is refused: with no `protocol` package nothing is
  active, and it comes back saying so.
- **Every package installable, its tests run where it runs** (the human:
  "Our package format makes each package installable. Once up the
  resources within can be accessed, test run (once up and running
  present in the registry)"): a package brought over is installed, its
  own tests run in it; the fixtures, the registries, there later ("this
  initial step does not have the 'fixtures' yet, but they will be there
  soon").
- **What is implemented and run ends up in a test, where useful** (the
  human, 2026-11-26: "Don't try to reach full test coverage from here,
  just make sure what we implement and run ends up in tests if
  useful"): no test rewritten for parity; a test of code that is
  replaced goes with it.
- **The working set grows**: the runtime alone, then with `protocol` (a
  protocol activated, a request executed), then a package at a time,
  each with its actions' answers brought to the new structure.
- **What reads what the runtime writes** is brought over with it or
  after it: the `haicc` app (what it prints), the how-to runner (the
  metrics and what changed, from the log), the viewers, an action that
  passes an answer on, the end-to-end scripts.
- **The larger test, while it lasts, is the working set only** (the
  human, 2026-11-26: "It is testing the whole codebase while most of it
  is parked, awaiting schema enablement"; "No blanket approach, from
  package to package to limit testing surface"): its surface the
  packages brought to schemas so far and what was changed for them:
  the rig on the packages the prompt names (their rings' pre-releases,
  the checks, the rings deployed and their validation tests run in
  them). Passed, those packages are merged, pushed
  and released, each on its own. A parked package is not in the surface:
  unchanged in what it does, it stays at its last release until it is
  schema enabled; an end-to-end script comes back when every package it
  uses is. The prompt names the surface each time.

## Branches

- **`main` holds settled state**; it changes only by plain merges from
  `execute/main`, the execution branch, never by direct commits.
- **A batch handed over is frozen** (the human, 2026-11-26: checking in
  while the local agent tests "interferes with local's testing"): once
  the prompt for the larger test is committed, `execute/main` does not
  move until the local agent's note is on `main`: it tests that commit,
  commits its reports on it and merges it. The work goes on meanwhile on
  `execute/next`, made from that commit; the note in, `main` is merged
  into `execute/next`, and `execute/next` into `execute/main` when the
  next batch is handed over.
- **A development step, a branch of its own** (the human, 2026-11-30:
  "why not put it on a git branch, do the development and then check
  where the changes are?"; its form left to the agent): `step/<label>`,
  made from `execute/next` at the step's start, plain-merged back into
  it when the step is done. Its branch point is the step's input; what
  changed is the branch against it, files not yet committed included
  (the rig's `--from`, "Validation").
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
- **A package is self-contained, and so is everything done with it**
  (the human, 2026-11-26: "Our packages are self contained"): it carries
  its own copy of every module it uses, so it is built, tested, pushed
  and released on its own, from the commit it was tested at. A package
  that passed its test surface is released whatever state the others
  are in: nothing waits for the rest, there is no release of everything
  at once. The organisation's manifest holds this: each package's entry
  names the commit its bundle came from, so a manifest lists newly
  released packages beside those of an earlier release.
- **New repositories are created by a person.**
- **Deploy and teardown, no upgrade in place**: what changes how things
  are placed or stored comes with a new deploy after a teardown; an
  update is a new install, reading the data of the one before it, then a
  switchover.

## Work

- **Scheduled work**: requests, from a person or from `haici`, planned
  into phases and items; an agent takes up an item it may do alone.
- **Tasks have labels**, meaningful, named whenever a task is.
- **A step's scope, taken from the vision** (the human, 2026-11-28: "I
  think that is where vision comes into play. This is added to the
  vision, but whenever we do the work we first decide what is in scope
  (of the vision) and what is left out. The route to getting there is by
  creating an operational platform with documentation that is
  consistent with it"): the vision holds the whole; each piece of work
  first says what of it is in scope and what is left out; the route is
  an operational platform with documentation consistent with it, held
  so by the reviews and their sign-off.
- **Two modes, design and implementation** (the human, 2026-11-30:
  "can you please remember from here after that evolution of design means things change. When we design we update the documentation to our decision, when we implement we validate the implementation against our documentation. Please have these two distinct modes clear."): designing, the design evolves and
  things change: a decision is written into the documentation, the rules
  it changes amended with it, a rule already written being input to the
  discussion, not a constraint on it; implementing, the implementation is
  validated against the documentation, which is then the reference.
- **Localised, then the ripples** (the human: "What we still need to
  learn is how to work localised, implement and test localised, and
  then let background processes do the ripples on the lake that travel
  the full distance"): a change worked, implemented and tested where it
  is (the package's footprint, "Validation"); what it touches further,
  the other packages' copies, the long test, the release, carried out
  by background processes, not waited for. Being learnt.
- **A new pattern, a how-to**: a pattern not done before gets a how-to:
  a proof of concept first, saved as a how-to, then the implementation.
  The how-to lives in the package the pattern belongs to and names it,
  `Pattern: <name>`.
- **A reading is put back in its own words** and confirmed before it is
  built.
- **Every task step: a cold review, then a collaborative review**,
  mandatory, before it is built (the human, 2026-11-27: "for every task
  step there is a cold review follow by a collaborative review. That
  way we can discuss inaccurracys in the documentation as well").
  The cold review: an agent with no context of the work reads the task
  and the documentation packages whole, writes what they settle for the
  step, by document and section, then compares the step's plan with it.
  The plan it is given lists every action of the step (the human,
  2026-11-28: "the plan you submit for cold review should include all
  actions, so that the reviewer can validate them against the
  documentation"): each change by file, each test written and run, each
  page touched, the commits, the handover; not a design alone. **Signed
  off by the reviewer** (the human, 2026-11-28: "you need sign-off by a
  reviewer before you can proceed with a plan or mark an item as done"):
  what a review raised, once gone through and brought in line, is put
  back to a reviewer, who confirms each point closed; a plan goes ahead,
  and an item is done, only on that sign-off. It reads:
  where the plan contradicts the documentation, what it is silent on,
  where the documentation conflicts with itself or is out of date, what
  it leaves open. The collaborative review: the team goes through what
  it raised, point by point; each ends in the plan brought in line, or
  in a decision, and the documentation corrected. The documentation is
  the decisions made (the human: "our documentation should be up to
  date, we would have discussed and made decisions and documented
  them. Your task step should be in line with that"); only then is the
  step built. **Closed the same way** (the human, 2026-11-27: "Do we
  have a post implementation cold review penciled in? I think that is
  required to close off an implementation step"): once built, a cold
  review of what is there, the code and the documentation, against the
  plan and the documented design, then gone through together; a step
  is done when that is. **Applied in scope** (the human, 2026-11-28:
  "the documentation sets the rules, but they are (in review) only
  applied to that part of the codebase that is 'in scope'. Any review
  touching the other package should pick up the violations"): a
  review holds the step's own code to the rules; what it finds out of
  scope (a parked package, another package's fault) is noted, not
  fixed, and picked up by the review of the step that touches it.
  **An unhandled exception pattern, in review** (from "An exception
  path never holds the work up"): named as a data pattern (what data,
  where, what it leaves waiting); told apart from a bug (a pattern the
  built path is made for and gets wrong: a must); its trace checked in
  that rule's order; its known-issues entry asked for; a note, not
  holding the sign-off, unless it writes wrong state; no direct code
  proposed beyond completing the request failed with the error inside.
- **Each part of the work is recorded**: what was built, what was
  decided while building and why, what was found, how it was validated.
- **How a task reads**: **asked**, a request from a member, not yet
  discussed; **settled**, what the team agreed in discussion, in the
  words used and who said what, built as written; **left to us**, handed
  over, ours to decide and change while building, said what was done;
  **proposed**, put to the team by a member and not yet agreed, agreed
  before it is built unless the task says it is ours; **where**, the code found when the task was
  discussed, a start, checked again.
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
  reported back; it leaves the vision then. The roadmap and the
  scheduled work are our development's working data, kept together in a
  repository of their own, public (the human, 2026-11-30: "We made the
  roadmap public a while ago, and that is ok. Note it"), not in a
  package; a package stands without it and refers to none of it
  (self-contained).

## Tooling

Today's tooling, beside the packages (`tools/`), not in them, until the
HDLC is a protocol of its own. Kept to become packages: one tool, one
concern; what two tools share in `lib/`; a tool reads and writes files and
prints one line of JSON a result, so another can use it.

- `install.sh`: the dependencies, replayed from the lockfile.
- `release.js`: every package assembled and bundled into the sources,
  Bare's tarball, the `haicc` installer; `--strict` refuses a stale
  report. For every platform of `lib/platforms.js` (`linux-x64`,
  `linux-arm64`): one bundle a package carrying each one's native
  addons, Bare's tarball and pin for each. The tools themselves run on
  `linux-x64`.
- `package-test.js <org>/<package>`: a package's pre-release.
- `package-template.sh <org>/<package>`: a package brought to its
  organisation's template, its generic tests copied, its pin recorded.
- `products.sh <module>`, `packages.sh -m <what> <org>/<package>`: the
  product repositories updated.
- `lib/orgs.js`: the organisations, one list every tool reads: each its
  template and the organisations its packages may depend on; the
  packages here, the parked left out.
- `lib/parked.js`: the parked packages, one list (`<org>/<package>`;
  above, "Schema migration"): `release.js` does not rebuild them (their
  last bundle kept in the sources), `code-check.js` and
  `info-extract.js` do not check them (nor the modules only they carry,
  `code-check.js`); `lib/scope.js` refuses them in a scope.
- `scope.js <org>/<package>...`: a test's scope, the packages given
  with the packages in their lists, one level, and the modules they
  carry (`lib/scope.js`; our modules by name, `lib/ours.js`);
  `scope.js --changed [--from=<branch>]`: a step's inputs from its
  change, the packages whose own files changed since the branch point
  (not their modules' copies, reports, dispatcher), each changed
  module's principal, and the modules changed, then their scope.
- `ring-test.js <org>/<package>... [--from=<branch>] [--dependents]
  [--force]`: the test rig over that scope ("Validation"); what changed
  against the branch point with `--from` (default `execute/next`; a
  batch's run on `execute/main`, `main`); its deploy test,
  `base-linux-haicc`'s `test/ring.sh`.
- `info-extract.js`, `code-check.js`: the checks, limited to the
  packages given (none: every active one); `info-view.js`: the docs
  view, the docs mrepo of a transient install (every package the sources
  offer) in one page, browsed by keywords.
- `docker.sh`: a Docker daemon made sure to answer.
