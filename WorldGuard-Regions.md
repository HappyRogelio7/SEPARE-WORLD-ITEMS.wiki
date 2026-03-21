# WorldGuard Regions

WorldGuard support is optional and considered **BETA**.

## Enable

```yml
integrations:
  worldguard:
    enabled: true
```

## Behavior

- Inside a configured WorldGuard region, SepareWorldItems uses the region group.
- Outside configured regions, it uses the normal world group.
- `__global__` is ignored.

If multiple regions apply, the region with the highest WorldGuard priority is used.

## Configuration

Define region-group names:

```yml
worldguard-regions:
  groups:
    - defaultregiongroup
    - otherregiongroup
```

Map regions to groups (per-world recommended):

```yml
worldguard-regions:
  regions:
    world:
      spawn: defaultregiongroup
    world_nether:
      spawn: otherregiongroup
```
