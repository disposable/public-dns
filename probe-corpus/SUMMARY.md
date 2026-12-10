# Probe Corpus Summary

- Corpus version: `dev`
- Schema version: `2`
- Generator version: `0.1.1`
- Generated at: `2026-12-10T16:53:42Z`
- Candidates seen: `53`
- Accepted probes: `48`
- Rejected probes: `5`

## Accepted Counts

- `negative_generated`: 6
- `positive_consensus`: 7
- `positive_exact`: 35

## Rejected By Reason

- `exact_rrset_mismatch`: 4
- `insufficient_baseline_consensus`: 1

## Baseline Resolvers

- `1.1.1.1`
- `9.9.9.9`
- `8.8.8.8`

## Consensus Metadata

- `expected_nameservers` is generation metadata captured from the accepted baseline
  quorum.
- Runtime validation for `consensus_match` still uses live baseline comparison.

## Dropped Seeds

- `z.nic.de.` -> `exact_rrset_mismatch`
- `z.nic.de.` -> `exact_rrset_mismatch`
- `b.dns.jp.` -> `exact_rrset_mismatch`
- `h.dns.jp.` -> `exact_rrset_mismatch`
- `org.` -> `insufficient_baseline_consensus`

## Sources

- https://www.iana.org/domains/root/servers
- https://www.iana.org/domains/root/db/de.html
- https://www.iana.org/domains/root/db/uk.html
- https://www.iana.org/domains/root/db/jp.html
- https://www.iana.org/domains/root/db/fr.html
- https://www.iana.org/domains/root/db/nl.html
- https://www.iana.org/domains/root/db/br.html
- https://www.iana.org/domains/root/db/au.html
