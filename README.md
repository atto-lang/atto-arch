# atto-arch

Canonical Architecture IR, schema, graph representation and deterministic normalization for AttoLang. The independent [atto-arch-verifier](https://github.com/atto-lang/atto-arch-verifier) owns graph analysis, constraint verification and proof certificates. Approved declaration heads: `define architecture`, `define arch` (alias), `define deployment`, `define topic`. Exact body grammar belongs to atto-spec. Distinguish communication, build and rollout dependency edges; reject malformed or unsupported IR. Record extraction completeness explicitly.

## Integration

Normative language semantics: [atto-spec](https://github.com/atto-lang/atto-spec), [Theater](https://github.com/atto-lang/atto-spec/blob/main/architecture/atto-theater-v1.md), [workspace deployment](https://github.com/atto-lang/atto-spec/blob/main/architecture/theater-workspace-deployment-v1.md) and [actor upgrades](https://github.com/atto-lang/atto-spec/blob/main/architecture/actor-deployment-api-v1.md). Follow [organization governance](https://github.com/atto-lang/.github/blob/main/AGENTS.md).

Status: initial repository scope only; no compiler or deployment support claimed.
