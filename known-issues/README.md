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

- **A runtime's own errors are discarded** (seen 2026-11-29): said on
  stderr (`mrepo-base-runtime`), which its start sends to nothing
  (`mrepo-base-runtime`, `start`; a package's program the same); only a stall is kept, beside the mrepo
  (`runtime-stall.json`). No trace of a known error condition outside a
  request.
- **The runtime package's deployed test failed once, saying nothing**
  (2026-11-28, the pre-release of `haiccing/base-package-runtime`,
  `/test/deployed`): the registry's deploy in the boot hook, "Failed,
  nothing of it kept"; the rerun passed whole. Not seen since, in
  several local runs. A failure that says nothing is itself one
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
  nothing** (2026-11-29; an mrepo's `boot` hook, `/runtime/hooks/boot.haicc`,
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
  registry): a variant at a position nothing writes. Noted for review
  (the human, 2026-11-30: "Put on backlog for review. Known issue").
- **Pending is read in commit order, as a folder** (seen 2026-11-30, in
  a review; `mrepo-base-request`, `request`, the queue read by the
  layer's `arrived()`): `request/pending/default` declares no structure
  (a folder, no declared constraints), so its requests are taken in the
  order the layer's commits added them, not by an order a declaration
  says; the same order today, one writer and one commit a request.
