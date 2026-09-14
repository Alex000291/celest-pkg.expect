# expect

Assertions for values, bytes, widths, objects, exceptions, async rejection, and approximate numeric comparison.

```text
cpm install expect@1.0.0
```

```celest
import "expect" as expect;
expect.equal(2 + 2, 4);
expect.throws(function() { throw "failure"; });
```

All assertion functions return normally on success and throw an assertion failure on mismatch. `equal`/`notEqual` compare values, `bytes` compares exact byte sequences, and `width` checks exposed byte width. `object`, `released`, `functionAbi`, `generation`, `hirVerified`, and `ssaVerified` inspect the corresponding runtime contract rather than formatting values as text. `results2` and `results3` validate multiple-return sequences. `approximately` requires the caller to supply the accepted numeric tolerance.

`throws` calls a synchronous Function and requires an exception. `rejects` observes an asynchronous failure and closes only the internal observation state; ownership of application resources remains with the caller. The package is platform-neutral and uses the runtime inspection APIs available in the target Celest build.
