# Maltego Transform
## Supported DNSDB Endpoints
All DNSDB endpoints (as of 10 June 2015) are supported that are applicable to Maltego Entities and includes the following:

1. [RRset, including \*. and .\* wildcards](https://api.dnsdb.info/)

1. [Rdata, both `name` and `ip` endpoints including *. and .* wildcards](https://api.dnsdb.info/)

1. [DNSDB API Rate Limit](https://api.dnsdb.info/)

## Maltego Configuration File
The Maltego Configuration File is available on GitHub as [`Maltego-Configuration-dnsdb.mtz`](https://raw.githubusercontent.com/cmlh/Maltego-dnsdb/master/Maltego-Configuration-dnsdb.mtz).

### Maltego Transform Seed
The Maltego Transform Seed is hosted at [`https://cetas.paterva.com/TDS/runner/showseed/dnsdb`](https://cetas.paterva.com/TDS/runner/showseed/dnsdb).

This Seed is shared with other Maltego CE end users.

### Maltego Transforms
All DNSDB endpoints (as of 10 June 2015) are supported that are applicable to Maltego Entities and include the following:

1. From "_Domain_" `maltego.Domain` To [`Rdata`](https://api.dnsdb.info/)
1. From "_IPv4_" `maltego.IPv4Address` To [`Rdata`](https://api.dnsdb.info/)
1. From "_MX Record_" `maltego.MXRecord` To [`Rdata`](https://api.dnsdb.info/)
1. From "_NS Record_" `maltego.NSRecord` To [`Rdata`](https://api.dnsdb.info/)
1. From "_Domain_" `maltego.Domain` Inserting *. Wildcard  To [`Rdata`](https://api.dnsdb.info/)
1. From "_Domain_" `maltego.Domain` Appending .* Wildcard  To [`Rdata`](https://api.dnsdb.info/)
1. From "_Domain_" `maltego.Domain` To [`RRset`](https://api.dnsdb.info/)
1. From "_Domain_" `maltego.Domain` Inserting *. Wildcard  To [`RRset`](https://api.dnsdb.info/)
1. From "_Domain_" `maltego.Domain` Appending .* Wildcard  To [`RRset`](https://api.dnsdb.info/)

### Maltego Transform Set
The Maltego Transforms for DNSDB belong to the `DNSDB` Transform Set.  This Transform Set allows concurrent execution of the `RRdata` and `RRset` Maltego Transforms.