# known-issues

Issues known: odd behaviour and bugs, kept in one place so none is lost.

A known issue is an issue, odd behaviour or a bug, not work: it may
never be fixed (the human, 2026-11-29: "known issues is not 'open
work', they may never be fixed. I think it should be kept in hdlc";
"a known issue, is 'odd' behaviour or bugs - it is an issue"). What is
not built yet is its page's own, not an issue here.

## Exception patterns

Processing is driven by data patterns; what is built is the happy
path, and an exception pattern with no execution path yet is a known
issue, not a reason to stop (the human, 2026-11-29: "These are data
patterns that we don't have 'an execution path' for. And on review
there is pressure to resolve them in 'direct code'. However, our
processing is data driven - by data patterns. It is like implementing
happy path, but nothing yet for exception path. These should not hold
us up, but it should be known (known issues). However, there should be
trace of the exception - somewhere. Then log analysis can reveal it on
error investigation"; "if it is a real 'silent error' then it will be
caught by timeouts. However, we encountered error conditions that
couldn't be added to the request but are known and not logged. These
should be logged (with ids etc). Then analysis can link timeouts to
errors").

- **A silent error** is caught by a timeout (not built).
- **A known error condition that cannot be added to a request** is
  logged, with its ids (the mrepo, the record's offset, the request's
  name and number, its `parent`), so analysis links a timed-out
  request to it. Not built: the runtime log.
- **Its execution path** is designed later, as a data pattern, not
  patched in direct code on review.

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
  are the entries below that wait or hang: a subrequest or continuation
  refused by types, a request waiting on a job after a restart, a boot
  hook line that sends a command on.

- **A runtime's own errors are discarded** (seen 2026-11-29): said on
  stderr (`mrepo-base-runtime`), which a deployed runtime's start sends
  to nothing; only a stall is kept, beside the mrepo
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
- **A subrequest refused by types at the mrepo it was sent to never
  comes back**, and **a continuation refused by types here is pushed
  again every pass** (2026-11-29): both from the inbox's type check;
  gone when that check is removed. Not reached on one release (one set
  of types).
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
