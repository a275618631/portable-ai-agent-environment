# Technical Map

This map records the implementation boundary visible in this public companion repository. It helps a reviewer distinguish reusable engineering evidence from the private environment it describes.

## System shape

```text
human scope and approval
        |
        v
portable policy + synthetic examples ----> staged-blob scanner ----> pre-commit gate
        |                                             |
        +--> architecture / case study                +--> targeted regression
```

The repository is a Bash and Git reference implementation. The private cross-platform environment is context and is not part of this source tree.

## Technology and tool map

| Layer | Technology or tool | Evidence in this repository | Responsibility |
| --- | --- | --- | --- |
| Source control | Git | `.githooks/pre-commit`, `tests/run-targeted-regression.sh` | Stage and inspect the exact content that will be committed |
| Automation | Bash | `.githooks/pre-commit`, `scripts/scan-staged-secrets.sh`, `tests/run-targeted-regression.sh` | Run fail-closed checks with portable shell primitives |
| Content safety | Git raw staged blobs, UTF-8 checks, control-byte checks | `scripts/scan-staged-secrets.sh` | Detect secret-like content without echoing sensitive values |
| Policy | Markdown examples and references | `examples/`, `docs/` | Explain portable versus machine-local material and approval boundaries |
| Validation | Ephemeral Git fixtures | `tests/run-targeted-regression.sh` | Exercise clean content, credentials, encodings, binary data, renames and hook behavior |
| Publication | GitHub public repository | `README.md`, `SECURITY.md`, `docs/publication-boundary.md` | Publish reusable architecture without private settings or credentials |

## Planning and delivery model

1. Identify the source-of-truth boundary before copying configuration.
2. Classify each category as portable, machine-local, or prohibited.
3. Keep the public surface synthetic and reviewable.
4. Scan staged blobs before commit and fail closed on unsupported or unsafe content.
5. Run the targeted regression after changes to the scanner, hook, or policy.
6. Review the publication boundary before external sharing.

## Verification boundary

The targeted regression creates temporary repositories at runtime. It does not prove that every host shell, Git version, or private environment is compatible. The hook protects staged content and does not replace credential rotation, repository access controls, or hosted secret scanning.

## Portfolio reading order

Start with [publication-boundary.md](publication-boundary.md), then [architecture.md](architecture.md), [case-study.md](case-study.md), and finally the scanner and regression script.
