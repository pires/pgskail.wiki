[`<< Home`](https://github.com/pires/pgskail/wiki)

Credit is due where credit is deserved, and while this has been on my mind for some time now, [Compose.io Governor](https://github.com/compose/governor) has been a true inspiration. Kudos to them for making it open-source!

## Failover

PostgreSQL follows a [master-slave pattern](http://en.wikipedia.org/wiki/Master/slave_(technology)). Meaning we have one `primary` node, the _master_, that handles read/write operations, and multiple `standby` nodes, the _slaves_, which are replicas of the _primary_ node.
[`standby` nodes can be used for scaling **read-only** operations](http://bajis-postgres.blogspot.pt/2014/04/difference-between-warm-hot-standby-and.html).

When a `primary` node fails, one can no longer write to PostgreSQL and while one can still read from hot-`standby` nodes, a new `primary` must be elected in order to regain write capabilities. This is known as [**failover**](http://www.postgresql.org/docs/9.4/static/warm-standby-failover.html).
> PostgreSQL does not provide the system software required to identify a failure on the primary and notify the standby database server.

## How we do it

**TODO**
Shamelessly steal [this](https://github.com/compose/governor/blob/master/postgres-ha.pdf).

# Detect `primary` failure
# Healthiest - the more up-to-date - `standby` runs for `primary`
# When a new `primary` gets elected, all replicas should follow it
# Spawn a new `standby` to replace new `primary`
# If the old `primary` returns, [STONITH](http://en.wikipedia.org/wiki/STONITH) because it may have writes that weren't propagated to the cluster
# TODO..

[`<< Home`](https://github.com/pires/pgskail/wiki)