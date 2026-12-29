# vamp_hemocortex

An opt-in [Vampiric Web](https://github.com/maplepreneur/vampiric-web) database extension for Blood 0.0.24. Use one `sql.Db` interface with an embedded [Hemocortex](https://github.com/maplepreneur/hemocortex) journal or an independent server on IPv4 loopback. Both paths use the same Blood engine. This package is experimental. Keep the current Vampiric default and use a fresh data directory.

## Add to an existing project

Pick a tested 40-character commit of this repository. From the application root, set `REV` to that commit and run the following.

```sh
blood pkg add "github:maplepreneur/vamp_hemocortex@${REV}" --caps Clock,Fs,Net
```

A generated Vampiric app already depends on `sql`. If the engine and client are transitive dependencies, add these entries to the existing `grants` list in `workspace.blood`.

```blood
Grant { via: ["vamp_hemocortex", "hemocortex"], caps: [.Clock, .Fs] },
Grant { via: ["vamp_hemocortex", "hc_client"], caps: [.Clock, .Net] },
```

Omit a grant for any package already declared as a direct workspace dependency. Run `blood pkg lock`, review the lock and run `blood check --frozen`. Installation leaves application boot and migration policy in your hands.


## Choose a provider

| Server-owned configuration | Lifetime |
| --- | --- |
| `tmp/garden.hcx` | Open once per process. Route worker tasks through this layer so they share the file owner. |
| `hc://127.0.0.1:4949` | Open one client per database worker. The server alone selects the file path. |

Use `vamp_hemocortex.selected(path)` to route a target, validate it with `target(path)`, then provide the layer. Keep credentials and user input out of the path. The server has no authentication. Only run it on a trusted host.

```blood
priv fn story_count(path: str) -> i64
    needs { std.sys.Fs, std.sys.Net, std.sys.Poll, std.sys.Clock } fails { sql.Error } {
    provide { vamp_hemocortex.Open(path) } {
        sql"SELECT COUNT(*) FROM stories".scalar<i64>()?
    }
}
```

The package grants filesystem, network and clock access. Its [manifest](package.blood) pins the engine and client to a single commit. Consumers need the Blood `sql` package. See the [Nightwire](https://github.com/maplepreneur/nightwire), [Coven](https://github.com/maplepreneur/coven) and [Fangmates](https://github.com/maplepreneur/fangmates) apps for complete wiring.

## Check the extension

On Linux with Blood 0.0.24 and the native compiler, run from this repository root.

```sh
blood check --frozen
blood lint
blood test
blood test --engine native
mkdir -p tmp
blood build demo_db.main --release -o tmp/demo_db
tmp/demo_db tmp/garden.hcx 4949
```

The [process test](server_tests.blood) builds a server, applies migrations, checks unique and foreign key failures, rolls back a savepoint, stops the server, then opens the same files locally. The small launcher calls the upstream listener and owns the journal until shutdown. Neither the launcher nor the server package is a runtime dependency of the extension.

## Contract and limits

An immediate writer can wait once for admission. If the engine returns `Busy` before issuing a transaction ID, the adapter releases its lock, sleeps for 8 ms and requests admission once more. The second refusal reaches the caller. This time counts toward request latency. No callback, statement, commit, timeout or uncertain reply is retried.

- Typed parameters, records, error categories and transaction handles pass through unchanged. Statements are uncached. The Postgres dialect selects placeholder syntax. Review the [SQL subset](https://github.com/maplepreneur/hemocortex/blob/main/engine/sql_engine_tests.blood) before porting schema or queries. The extension cannot open SQLite files or convert an existing database.
- The server accepts 32 clients, one outstanding command per connection and at most 1 MiB per body. See the [transport limits](https://github.com/maplepreneur/hemocortex/blob/main/server/README.md). Embedded operations do not incur that framing limit.
- Roll back failed transactions. A dropped write confirmation can mean the transaction committed. Reopen and reconcile by a stable application ID before retrying. Keep both the journal and its `.head` file together and never copy a live store.
- Use a single migrator before starting workers. SQL support, upgrades, throughput, crash recovery and capacity are still under test.

Contributions should include a focused Blood test with fictional data and results from the commands above. This repository uses the [MIT license](LICENSE).
