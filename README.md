# jpms-httpcore4

JPMS module wrapper for [`org.apache.httpcomponents:httpcore`](https://hc.apache.org/httpcomponents-core-4.4.x/) 4.x.

Upstream `httpcore` ships only an `Automatic-Module-Name` manifest entry, not a real
`module-info.class`. This repo repackages the unmodified upstream jar with a real
module descriptor (via `moditect-maven-plugin`), matching the convention used by the
other `dev.ikm.jpms:*` wrappers in this org (e.g. `jgit`, `jna`, `rocksdbjni`).

Published as `dev.ikm.jpms:httpcore4` (an explicit `4` suffix distinguishes it from
any future `httpclient5`/`httpcore5`-line wrapper, since those live under a
different upstream package namespace, `org.apache.hc.*`).

Note: an earlier, unrelated attempt at wrapping this same legacy HttpCore 4.x line
exists as `ikmdev/jpms-httpcore` — archived, with zero releases ever published.
This is a fresh start using the current moditect-based wrapper template.

Needed as a transitive runtime dependency of `org.apache.maven.resolver:maven-resolver-transport-http`,
part of the JPMS-modularization work for embedding Maven artifact resolution in Komet
(tracks [IKE-Network/ike-issues#881](https://github.com/IKE-Network/ike-issues/issues/881)).
