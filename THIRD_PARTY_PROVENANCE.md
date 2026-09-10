# Third-Party Provenance — LineageOS Android fork

Status: THIRD_PARTY_UPSTREAM_WITH_LOCAL_DELTAS / claim_allowed=false for whole-repository authorship.

## Upstream authority
- Source/parent: `LineageOS/android`
- Destination: `rafaelmeloreisnovo/androidRom`
- Relationship: GitHub fork.
- Repository-level license: no single license asserted by GitHub.

## Authorship boundary
The inherited LineageOS/Android manifest and related metadata remain third-party. Repository ownership, branch naming, ROM assembly, rebasing or local edits do not transfer copyright in inherited material.

RAFAELIA authorship is limited to independently added deltas proven by path/commit/blob provenance. Unknown lineage remains `TOKEN_VAZIO`; whole-repository authorship claim is not allowed.

## License control
A ROM build is a multi-repository distribution surface. Each fetched project/component keeps its own copyright and license obligations; this manifest-level repository cannot be treated as a single-author work.

Required record: `manifest project -> upstream repo/ref -> fetched path -> local override/delta -> license -> attribution/NOTICE/source obligations -> evidence -> release gate`.
