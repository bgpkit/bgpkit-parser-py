# Changelog

All notable changes to this project will be documented in this file.

## v0.26.0 - 2026-12-23

### Highlights

* Update `bgpkit-parser` to v0.26.0. The 0.26 line adds the RFC conformance validation warnings (RFC 7606/7607/7911/9234/4760/8950), zero-length attribute and typed attribute flag validation, RFC 10093 NHC attribute, RFC 9687 Send Hold Timer error, RFC 10085 FlowSpec redirect-to-IP and the corrected RFC 8955 FlowSpec encodings, RFC 7854 BMP framing fixes, and jiff-based timestamp parsing. The Python API is unchanged.

## v0.25.0 - 2026-11-30

### Highlights

* Update `bgpkit-parser` to v0.25.0. The release replaces the record-framing core: a full-table
  element count on an rrc00 RIB drops from 39.8 s to 2.3 s, and borrowed element views remove the
  per-record attribute copies on the RIB path. Python callers see the same API and the same
  elements, faster.
* The element fixes from the 0.25 line are included: duplicate path attributes resolve first-wins on
  every element path exactly as the accessors do, `AGGREGATOR` and `AS4_AGGREGATOR` decode at their
  own width, TABLE_DUMP v1 elements merge `AS4_PATH` while keeping the confederation segments RFC
  6793 requires, and a truncated attribute no longer satisfies the mandatory-attribute check.
* BMP version 4 peers keep their ADD-PATH state, and the BMP session key includes the peer type.

## v0.24.0 - 2026-11-06

### Highlights

* Update `bgpkit-parser` to v0.24.0.
* Withdrawals are no longer lost when an NLRI list starts with a default route: the parser read the
  leading `/0` as an ADD-PATH path identifier, so a message whose withdrawn list began with
  `0.0.0.0/0` or `::/0` dropped prefixes, sometimes all of them. Python callers see the missing
  withdrawals appear in `Parser` output; no API change.
* The underlying parser also decodes EVPN NLRI (AFI 25 / SAFI 70) and carries the new `Afi`/`Safi`
  families. The Python surface is unchanged.

## v0.18.0 - 2026-07-02

### Highlights

* Update `bgpkit-parser` to v0.18.0.

## v0.7.0 - 2026-06-09

### Highlights

* Update `bgpkit-parser` to v0.17.0.
* Update PyO3 to v0.28 and enable ABI3 wheels for Python 3.9+.
* Add `peer_bgp_id` and `only_to_customer` fields to `Elem`.
* Add reusable `Filter` class and `Parser.from_filters(...)` constructor.
* Add Rust-like `Elem` utility methods: `is_announcement`, `is_withdrawal`, `get_origin_asn`, `get_origin_asns`, `has_as_path`, `as_dict`, `to_json`, `to_psv`, and `get_psv_header`.
* Add `Elem.origin_asn` property and module constants `ELEM_TYPE_ANNOUNCE`, `ELEM_TYPE_WITHDRAW`, and `PSV_HEADER`.
* Add Python-native filter helper constructors: `Filter.peer_ip`, `Filter.peer_ips`, `Filter.origin_asn`, `Filter.prefix`, and `Filter.elem_type`.
* Add stream-consuming `Parser.count()` and `Parser.iter_batches(batch_size)` helpers.
* Add `RouteElem` and `RouteParser` for upstream route-level parsing (`BgpRouteElem`) and faster route identity scans.
* Add high-performance projected tuple iteration: `iter_tuples(fields)` and `iter_tuple_batches(fields, batch_size)` for `Parser` and `RouteParser`.
* Add field presets `BASIC_FIELDS`, `ROUTE_FIELDS`, and `NEXT_HOP_FIELDS`.
* Optimize `Parser.parse_all()` and batch iteration by parsing while detached from the Python interpreter before converting results into Python objects.
* Add Rust and Python benchmark scaffolding.
* Automate wheel builds and PyPI publishing via GitHub Actions.

## 0.6.2 - 2025-06-06

### Fix regressions

* Fix a regression in the `Elem` class that the default string representation was missing
* Fix a regression that the `Parser` class requires `filters` and `cache_dir` to be passed in the constructor,
  which should be and was optional priority to `v0.6.0`.

## 0.6.1 - 2025-06-06

### Highlights

* Update `bgpkit-parser` to v0.11.1, which includes a fix on parsing for `next_hop` for IPv6 peers.

## 0.6.0 - 2025-06-04

### Highlights

* Update `bgpkit-parser` to v0.11.0, which includes several bug fixes and performance improvements.
* Add support for Python 3.13.

### Breaking changes

* The `Elem` class's fields can only be access by their getter methods now. Direct access to fields is no longer
  allowed. This change improves encapsulation and ensures that the internal state of `Elem` is managed correctly.

## 0.5.1 - 2024-02-28

### Highlights

* update `bgpkit-parser` to v0.10.1, which fixes a performance regression introduced in 0.10.0.

