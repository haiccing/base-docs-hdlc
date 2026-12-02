# known-issues

Issues known: odd behaviour and bugs, kept in one place so none is lost.

A known issue is an issue, odd behaviour or a bug, not work: it may
never be fixed (the human, 2026-11-29: "known issues is not 'open
work', they may never be fixed. I think it should be kept in hdlc";
"a known issue, is 'odd' behaviour or bugs - it is an issue"). What is
not built yet is its page's own, not an issue here.

## Exception patterns

An exception pattern with no execution path yet is handled by
`base-docs-hdlc`'s rule, "Single concern", "An exception path never
holds the work up": it goes here, its trace where there is one. The
issue is the behaviour that results (a request waits, saying nothing);
the path not built is the rule's and the vision's, not an issue.

## Keeping it

- **An entry**: what it is; where it shows, and since when; what it
  affects.
- **Once**: an issue is said here; another page that needs it points
  here, a line.
- **Kept current**: a step that touches an entry says so in its plan;
  an entry fixed is removed (the history is git's); one seen again is
  updated, not added twice.
- **Plain words only**: an entry names what is affected, never a
  private planning item.

## Issues

- **Lack of error handling** (the human, 2026-11-29: "what you raise is
  lack of error handling. If we don't have it yet, do nothing and let
  the request time out. Put 'lack of error handling' on the known issues
  list. If possible just complete the request with error inside
  (escalating the error so to speak)"): where an error has no handling
  yet, a request waits instead of failing, and nothing times it out yet.
  Where it is simple, a request is completed failed with the error
  inside, so the error goes on to whoever waits for it. The cases known
  are the entries below that wait or hang: a request waiting on a job
  after a restart, a boot hook line that sends a command on, a file in
  an inbox folder that does not read, a record not shaped as a request.

- **A request's commits are checkpoints, not a transaction** (the
  human, 2026-12-01: "we have not yet worked on 'transaction commits',
  currently we commit for checkpoint reasons and that may break
  consistency when failures occur. That is a known issue and we should
  not try to deal with it here"): what an action commits on the way is
  kept at once, and what an internal handler writes (the `avro` layer,
  `exec.runtime.link`, a link's structure) is committed outside the
  request altogether; a request that fails after one is undone only in
  part, so the mrepo can be left inconsistent (a link's folder and index
  entry without its variant, or the reverse). Consistency is best
  effort, the happy path built; affects every action that commits more
  than once or calls an internal handler (`boot/deploy`,
  `boot/redeploy`, `boot/teardown`).
- **`boot/redeploy` reads in one execution what it changed** (seen in
  the links step's design, 2026-12-01; `mrepo-base-boot`, `redeploy`;
  the human, 2026-12-01: "redeploy is not in scope, and redeploy means
  teardown, means all removed. Flag these things as untested, known
  issue"; "if redeploy breaks then redeploy is badly implemented, not
  that other implementation should change"): it runs a teardown and
  then a deploy in one execution, and the deploy reads the position the
  teardown changed. XPath reads an mrepo's structure (the variants,
  and with the links step the shortcuts, in the `avro` layer) once an
  execution, by design (`mrepo-base-xpath`, `query`), so the deploy can
  read a link torn down as still there. Latent (2026-12-02, the links
  step's closing review; the node-structure step, 2026-12-02): the
  deploy reads the structure only where its position's folder is still
  there (`child.js`; a position is a folder, kept by `.keep`), and the
  teardown has removed it, so redeploy passes (the boot test, the boot
  module's tests); it would show where a folder were left at the
  position. Were it to show, redeploy leaves the tests' surface,
  flagged, untested (the human, 2026-12-02: "(a), flag redeploy as
  known issue"), and is fixed in its own right when taken up. A
  teardown and a deploy as two requests are not affected.
- **Structure is registered and read for `main` only** (2026-12-02;
  `mrepo-base-xpath`, `query`, `linkAt`; the human: "we need structure
  registration and such for other layers as well"; "You leave the rules
  as they are - known issues"): the walk recognises a link (its variant
  `link`, its shortcut) only at a position in `main`, and a node's
  structure is registered for `main`'s positions only, though the
  `avro` layer keys structure by position across every layer. Affects
  a link or a node's kind in any other layer: not recognised.
- **A runtime's own errors are discarded** (seen 2026-11-29): said on
  stderr (`mrepo-base-runtime`), which its start sends to nothing
  (`mrepo-base-runtime`, `start`; a package's program the same); only a stall is kept, beside the mrepo
  (`runtime-stall.json`). No trace of a known error condition outside a
  request.
- **The runtime package's deployed test failed once, saying nothing**
  (2026-11-28, the pre-release of `haiccing/base-package-runtime`,
  `/test/deployed`): the registry's deploy in the boot hook, "Failed,
  nothing of it kept"; the rerun passed whole. Seen again (2026-12-01,
  the cloud session, the runtime ring's first step, `ring-test.js`'s
  stage 1): the same line, the same assertions; rerun with `--force` on
  the same content, passed whole. Seen more often since (2026-12-01,
  the switch-over to logical XPath: two of three full pre-releases),
  only inside the
  full set, after its other units ran: the deployed test alone passed
  whole each time (twice), so a state left by an earlier unit, or the
  load, is the likelier cause; not looked into further yet. Its failing
  line, the boot hook's registry deploy, reads the deploying mrepo's
  manifest through XPath since 2026-12-01 (`boot/deploy` an action): to
  watch. Seen again with the readers switched over (2026-12-01, the
  readers step: the registry's deployed test, twice in four full runs,
  the boot hook's registry deploy failing; the same content passed twice
  alone, `--force`): more often under load, the cause still unknown. Seen at a
  boot too (2026-12-01, an install by hand from the full sources: the
  boot hook's registry deploy, "Failed, nothing of it kept", the
  commission failed; the second install booted). Seen again
  (2026-12-02, the node-structure step's rig, stage 1, the boot
  component's `/test/boot`): its case of a type file that is no
  contract failed at "and why, to the type file" (the boot failed at
  the registry's deploy as expected, its reason not the registry's
  load); the same content passed alone (`--force`). A failure that says nothing is itself one
  ("Single concern": a failure says why).
- **A command from outside can be taken in before an mrepo's
  commission is finished** (2026-11-27; every mrepo with a `commission`
  hook, at each start of its runtime, `mrepo-base-runtime`): a runtime
  opens its inbox once its `boot` hook is done, its protocols active by
  then, and runs its commission after, the inbox open. Not the boot
  mrepo's case: it has no commission, the registry's deploy is in its
  `boot` hook. Noted, not changed (the human, 2026-11-27: "take note of
  it as known issue"). Affects a command that arrives while the
  commission runs: what the commission does is not all done yet.
- **An apostrophe in a test's title or message breaks its file**: the
  parser of a test run's output; a filter on the output hides it.
  `base-docs-hdlc`, "Validation", reads a run's last lines for it.
- **The `request` type's `processing` default names `path`**, a field
  it does not have (seen 2026-11-29); harmless, a default.
- **A request waiting on a job waits for ever after a restart, saying
  nothing** (2026-11-29; a job waited for, `exec.wait`,
  `mrepo-base-execute`, its output admitted by the runtime,
  `mrepo-base-runtime`): a job runs in the runtime's memory, and its
  output stays queued there until it is admitted into
  `request/pending/default`; a stop admits nothing queued, so after a
  restart the parent stays waiting, with nothing to complete it.
  Nothing times a waiting request out (the `execute` layer's
  housekeeping, not built). Affects an action that waits on a job when
  its runtime is stopped meanwhile.
- **A boot hook line that sends a command on hangs the boot, saying
  nothing** (2026-11-29; an mrepo's `boot` hook, its hooks record's `boot`,
  and the runtime's way back, `mrepo-base-runtime`): the way back runs
  only while the inbox is open, and the boot hook's lines run before it
  opens, so a request one of them sends a command on from waits and is
  never continued. A commission hook's lines run with the inbox open.
  No boot hook does it today.
- **A file in an inbox folder that does not read stops the mrepo,
  saying nothing to its sender** (seen 2026-11-30, in the request
  module's tests; `mrepo-base-request`, `lib/boxes.js`, `checkpoint`;
  the runtime's pass, `mrepo-base-runtime`): an mrepo's inbox folder
  (`<dir>/haicc/inbox/`) is committed into its inbox layer at the start
  of each of its runtime's passes, each record read as JSON first; a
  file there that is not JSON fails that commit, so every pass fails at
  it: nothing is taken in, executed or continued after it. Its only
  trace is on stderr, which an install discards (the entry above). The
  intake itself completes a record that does not read failed, the error
  inside; the folder's commit before it does not. Not seen from a
  sender: `drop` writes whole, renamed into place.
- **A record with a readable command but not shaped as a request stalls
  the mrepo, saying nothing** (seen 2026-11-30, in the closing review of
  the inbox check's removal; `mrepo-base-request`, the intake): the
  intake admits a record whose value has a command it can read, whatever
  else it holds; one not shaped as a request then fails every pass,
  recording nothing, and the mrepo takes nothing more in. Writers into
  the inbox are trusted (`base-docs-avro`, "Internal is trusted"), and
  the working set's own writers always write a whole request: not seen
  from them.
- **An mrepo's first service state is laid by several packages, the
  last one counting** (seen 2026-11-30, in a review; the service state
  topic's first record, `runtime/service-state/first.json`, laid by
  `base-package-runtime`, `base-package-service` and, once brought
  over, the packages that define a service-managed mrepo; `mrepo-base-boot`,
  `lay`, runtime config from the last package only): the same first
  state in each, so one copy is enough; harmless today. The parked
  packages that define one (the haicc, peer and docs components, the
  workbench, `base-package-splectral`, `base-package-howto`) still lay
  `runtime/service.json`, and get no service state under the new
  modules until brought over. Its variant,
  `avro/variants/runtime/service-state`, is laid by the runtime package
  in every mrepo, those with no service too (the boot mrepo, the schema
  registry): a variant at a position nothing writes; read through XPath
  such a position is a topic with no record (2026-12-01, the walk
  through absent folders), none. Noted for review (the human,
  2026-11-30: "Put on backlog for review. Known issue").
- **Pending is read in commit order, as a folder** (seen 2026-11-30, in
  a review; `mrepo-base-request`, `request`, the queue read by the
  layer's `arrived()`): `request/pending/default` declares no structure
  (a folder, no declared constraints), so its requests are taken in the
  order the layer's commits added them, not by an order a declaration
  says; the same order today, one writer and one commit a request.
- **An XPath query over a topic reads all its records, not its latest**
  (2026-11-30, the variants' second step; `mrepo-base-xpath`, `query`):
  a document topic (the links' index, the active protocols, the types
  held) is a folder of records, each the whole document as it was; a
  query over it (`links */value/links[uri='local/host']`) selects from
  every record, so a link removed since is still found in an earlier
  one. The code reads the latest (`mycelium-topic-folder`'s `latest`);
  a query reads the latest when the logical XPath reads variants (not
  built). Affects an mrepo's own lookups by query. In part resolved
  (2026-12-01, the switch-over to logical XPath): a topic is read logically by its variant,
  flat or bucketed, from the latest back, so `take(1)` there is its
  latest; the actions' readers take the latest so (2026-12-01,
  `latestOf`); a filter over its records still selects from every
  record.
- **A pass that fails loses the XPath log of the requests in it**
  (2026-12-01; `mrepo-base-execute`, the XPath log): an execution
  writes its request's completed `XPathRequest`s as the request ends; a
  runtime's pass that fails before (`failed`) drops what it held, so
  those queries are in no record. The request's own log still has its
  `batch` entries at `verbose`. More at stake since the readers switched
  over (2026-12-01): every action-side read is a record; since the
  links step (2026-12-02), the deploy's and the teardown's reads and
  every `goto`'s too.
- **The registry link's variant is laid in every mrepo, the registry's
  too** (2026-11-30; `base-package-runtime`, `mrepo/avro/variants/avro/registry/link.json`),
  as the service state's is: the schema registry has no registry link,
  so its variant names a topic nothing writes there. Harmless: read
  through XPath such a position is a topic with no record (2026-12-01,
  the walk through absent folders), none.
- **Parked code imports what moved or went** (2026-11-30, the variants'
  second step; `mycelium-topic-folder` took the record helpers and the
  streaming folder, `mrepo-base-request` offering none of them; no
  export is kept for parked code): `mrepo-base-howto` (`nameOf`),
  `splectral-server` (`nameOf`), `mrepo-base-container` (`linkPath`,
  gone with the link a file), and, since the links step (2026-12-02),
  those that imported `shortcutOf`, `shortcutsAt`, `SHORTCUTS` (now the
  `avro` layer's folder), `linked`, `links`, `relink` from
  `mrepo-base-xpath` (`mrepo-base-swarm`, `mrepo-base-container`,
  `splectral-server`), import names that are
  no longer there, so their packages'
  bundles built from today's modules do not load (the how-to, SPLectral
  and container packages, the workbench and the components that carry
  them); and parked code reads the forms of before
  (`/packages/manifest.json`, `/protocols/<name>.json`,
  `/links/<key>.json`: the container replica, `splectral-server`; a
  node's hidden `.shortcuts.json`, a link's key: `mrepo-base-swarm`,
  `mrepo-base-container`; since
  the node-structure step (2026-12-02), a node's kind written in its
  document, `{"kind":"swarm"}`, `{"kind":"howtos"}`, read now as the
  variant at its position: `mrepo-base-swarm`, the how-to packages;
  and the how-tos that make a node or a kind with `crud/create`, which
  since crud was brought over (2026-12-02) adds a record to a topic
  that exists and makes no node (`base-package-boot`'s `swarm-peer`,
  `howtos-node`; the examples in `base-docs-package`'s
  `howto/continuation-script` and `base-package-haicc`'s `howto/script`
  and `howto/hop`)). Each stays at its last release until it is
  brought over; the code check reads the how-to script by its reader
  alone (`tools/code-check.js`).
- **A node with a kind and data: one variant a position** (found
  2026-12-02, bringing crud over; for the structure discussion): the
  documentation has a node's kind as the
  variant at its position (a swarm's, `haiccing/base-package-swarm/swarm`)
  and a node's data as a topic in its folder, a topic known by its
  variant, a record type (`<type>/record`); one position has one
  variant, so a node with both is not expressed. Today none has both:
  crud adds to topics that have no kind.
- **Parked packages lay the registry link of before** (2026-11-30):
  the packages that define a parked mrepo (the haicc, peer and docs
  components, the workbench, `base-package-splectral`,
  `base-package-howto`, ...) lay `mrepo/avro/registry/link.json`, not
  the laid record `avro/registry/link/first.json`, and no links' index:
  under today's modules their mrepos have no registry link (a type not
  held cannot be requested there) and an empty links' index until a
  deploy adds to it.
- **`mycelium-container-document`'s `documents` is misnamed** (2026-11-30):
  the module keeps a folder of documents, a file each, not a container
  document (a document that contains records); it is to be moved when
  its users (`mrepo-base-request`'s side queues, `mycelium-value-avro`,
  `splectral-server`) are brought over.
- **A request's elapsed time can be negative** (seen 2026-11-30, once,
  in the local run of `b7d3f00`, `base-component-avro-registry`'s
  pre-release; `mrepo-base-execute`, `processing.metrics.ms`,
  `Date.now() - began`): measured by the wall clock, so a clock step
  backward during an action (the local machine is WSL2, its clock
  adjusted) gives a negative time and fails the test asserting `ms >= 0`;
  not reproduced in five re-runs. Fixed by a monotonic clock, not yet
  done.
