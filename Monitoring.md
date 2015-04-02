[`<< Home`](https://github.com/pires/pgskail/wiki)

Credit is due where credit is deserved, and while this has been on my mind for some time now, [Cybertec pgwatch](http://www.cybertec.at/en/products/pgwatch-cybertec-enterprise-postgresql-monitor) has been a true inspiration. Kudos to them for making it open-source!

## Monitoring

[PostgreSQL already collects lots of data](https://wiki.postgresql.org/wiki/Monitoring) on its own and offers it via the [`pg_stat(io)_` system views](http://www.postgresql.org/docs/current/static/monitoring-stats.html). A nice guide on understanding such data can be found [here](http://www.varlena.com/GeneralBits/107.php).

## How we do it

* Gather monitoring data on every nod
* Upload and centrally store monitored data
* Aggregate and expose said data as understandable metrics through a REST API

[`<< Home`](https://github.com/pires/pgskail/wiki)