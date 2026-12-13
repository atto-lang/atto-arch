# atto-arch

Canonical Architecture IR and graph/constraint verifier in one repository. Approved declaration heads: `define architecture`, `define arch` (alias), `define deployment`, `define topic`. Exact body grammar belongs to atto-spec. Consume normalized compiler-derived edges, reject unknown endpoints and unsupported claims; distinguish communication from build and rollout dependencies. Static graph proofs concern the supplied graph, not completeness of compiler extraction or runtime enforcement.

## Integration

Normative language semantics: [atto-spec](https://github.com/atto-lang/atto-spec), including [Theater](https://github.com/atto-lang/atto-spec/blob/main/architecture/atto-theater-v1.md), [workspace deployment](https://github.com/atto-lang/atto-spec/blob/main/architecture/theater-workspace-deployment-v1.md) and [actor upgrades](https://github.com/atto-lang/atto-spec/blob/main/architecture/actor-deployment-api-v1.md). Follow [organization governance](https://github.com/atto-lang/.github/blob/main/AGENTS.md).

Status: initial repository scope only; no compiler, provider or production deployment support claimed.
