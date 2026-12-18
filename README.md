# Genesys Cloud Configuration

This repository holds the Genesys Cloud configuration for the UK contact centre. Support and configuration owners edit YAML files here. The platform pipeline validates pull requests, plans the affected stacks and applies changes after approval and merge.

## Repository layout

```text
config/
  dev/
    settings.yaml
    shared/
      divisions/*.yaml
      roles/*.yaml
      locations/*.yaml
      routing-skills/*.yaml
      routing-wrapupcodes/*.yaml
      data-tables/*.yaml
    <division>/
      routing-queues/*.yaml
      routing-skills/*.yaml
      routing-wrapupcodes/*.yaml
      data-tables/*.yaml
      flows/*.yaml
  test/
  prod/
data/
  dev/
    <division>/
      <table-slug>.json
flows/
  <division>/
    <flow-slug>/
      flow.yaml
```

Current enabled environment is `dev` only. `test` and `prod` directories are reserved for later rollout.

## How to make a change

1. Create a branch and edit or add YAML files under `config/dev/`.
2. Use one YAML file per object. The filename without `.yaml` is the stable object slug.
3. Open a pull request. The pipeline validates the YAML and posts a redacted plan for the affected stacks.
4. Ask a configuration owner to review and approve the pull request.
5. Merge to `main` after approval. The pipeline applies only the affected stacks.

Do not rename or delete an object file unless the change is intended. Removing an object can plan a delete and protected objects fail plan until a platform migration is approved. Ask the platform team before renaming a slug or moving an object between scopes.

## YAML rules

- Use names, slugs and substitution keys only. Never put Genesys Cloud GUIDs in YAML.
- Values follow the schema for the target domain. Unknown fields fail validation.
- Defaults live in the platform modules. Include only values that differ from defaults.
- Data table schemas belong under `data-tables/`. Data table rows and seed snapshots belong under `data/` for non-prod only. Production rows and personal data never go in Git.
- Architect flow YAML lives once under `flows/<division>/<flow-slug>/flow.yaml`. Environment names and substitutions belong in `config/<env>/<division>/flows/<flow-slug>.yaml`.
- Queue names are derived from `queue_name_prefix` in `config/<env>/settings.yaml` plus the queue slug or `queue` value.

## Examples

Queue `config/dev/home/routing-queues/support.yaml`:

```yaml
queue: support
division: home
description: Example routing queue managed by Terraform (dev).
media_settings:
  call:
    alerting_timeout_sec: 15
```

Location `config/dev/shared/locations/leeds.yaml`:

```yaml
name: Leeds Contact Centre
notes: Example location managed by Terraform (dev).
address:
  street1: 1 Example Way
  city: Leeds
  country: GB
  zip_code: LS1 1AA
emergency_number:
  number: "+441134960000"
  type: default
```

Routing skill `config/dev/shared/routing-skills/support.yaml`:

```yaml
name: Support
```

Wrap-up code `config/dev/shared/routing-wrapupcodes/resolved.yaml`:

```yaml
name: Resolved
description: Example wrap-up code managed by Terraform (dev).
```

## Support

For schema details, validation errors or flow publishing help, raise an issue with the platform team. Do not add Terraform, pipeline logic or secrets to this repository.
