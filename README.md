# meshguard-cli

Consolidated operator CLI for MeshGuard policy-as-code, AGT binding, audit verification, and tenant operations.

The current production CLI still lives in `meshguard`. This repo is the public extraction target for WS-04.

## Target Commands

```bash
meshguard policy lint
meshguard policy test --against last-7d
meshguard policy diff current staged
meshguard policy plan
meshguard policy apply
meshguard policy rollback <version>
meshguard policy bundle
meshguard policy sign
```

