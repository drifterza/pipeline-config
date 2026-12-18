# Genesys Cloud Configuration

This repository (`genesyscloud-config-scripts`) holds the Genesys Cloud configuration for the UK contact centre. Support and configuration owners edit YAML files here. The platform pipeline validates pull requests, plans the affected stacks and applies changes after approval and merge.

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
    <division-or-shared>/
      routing-queues/*.yaml
      routing-skills/*.yaml
      routing-wrapupcodes/*.yaml
      data-tables/*.yaml
      flows/<flow-slug>.yaml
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
azure-pipelines.yml
```

Environments `dev`, `test` and `prod` map to the Genesys Cloud dev, test and prod orgs. Each environment only plans and applies stacks changed under its own `config/<env>/` directory. Apply remains disabled per environment until the platform team enables it after import acceptance and approvals are configured.

## How to make a change

1. Create a branch and edit or add YAML files under `config/<env>/` (`dev`, `test` or `prod`).
2. Use one YAML file per object. The filename without `.yaml` is the stable object slug.
3. Open a pull request. The pipeline validates the changed YAML, runs Archy validation on changed flow YAML when available, and posts a redacted plan for each affected stack.
4. Ask a configuration owner to review the pull request. Plan and apply only run for stacks that changed.
5. Merge to `main` after approval. The pipeline applies the affected stacks when apply is enabled and verifies each stack finishes with an empty plan.
6. For data table rows, use the separate manual row pull or publish pipeline. Never put row snapshots in Git except sanitised non-prod seed files under `data/`.

Removing an object can plan a delete. Divisions, roles, data table schemas, data table properties and flows fail plan with `prevent_destroy` until the platform team approves a migration. Ask the platform team before renaming a slug or moving an object between scopes.

## YAML rules

- Use names, slugs and substitution keys only. Never put Genesys Cloud GUIDs in YAML.
- Values follow the schema for the target domain. Unknown fields fail validation before Terraform runs.
- Defaults live in the platform modules. Include only values that differ from defaults.
- Data table schemas belong under `data-tables/` and must include a property named `key` of type `string`. Properties are additive and cannot be removed from a schema once added.
- Architect flow YAML lives once under `flows/<division>/<flow-slug>/flow.yaml`. Environment names and substitutions belong in `config/<env>/<division>/flows/<flow-slug>.yaml`.
- Queue names are derived from `queue_name_prefix` in `config/<env>/settings.yaml` plus the queue `queue` value. Substitution values that match a queue slug resolve to the derived queue name, and values that match a data table slug resolve to the configured table name.
- Use `division: home` or a division name. Do not use a division ID.

## Examples

The repository files are the canonical examples for settings, queues, locations, routing skills and wrap-up codes: `config/dev/settings.yaml`, `config/dev/home/routing-queues/support.yaml`, `config/dev/shared/locations/leeds.yaml`, `config/dev/shared/routing-skills/support.yaml` and `config/dev/shared/routing-wrapupcodes/resolved.yaml`.

Division `config/dev/shared/divisions/emea.yaml`:

```yaml
name: EMEA
description: EMEA contact centre division
```

Role `config/dev/shared/roles/supervisor.yaml`:

```yaml
name: Contact Centre Supervisor
description: Supervisor permissions
permission_policies:
  - action_set:
      - view
      - add
    domain: routing
    entity_name: queue
```

Data table schema `config/dev/emea/data-tables/customers.yaml`:

```yaml
name: Customers
description: Customer lookup table
division: EMEA
properties:
  - name: key
    type: string
  - name: segment
    type: string
    title: Customer segment
    default: standard
```

Flow metadata `config/dev/emea/flows/support-inbound.yaml`:

```yaml
name: support-inbound-dev
type: inboundcall
filepath: flows/emea/support-inbound/flow.yaml
create_stubs: false
force_unlock: false
substitutions:
  QUEUE_SUPPORT: support
  DATA_TABLE_CUSTOMERS: customers
```

## Workflow

- Nightly drift checks every stack and fails when a stack differs from YAML.
- Data table row publish defaults to dry run with no prune. Prune requires explicit manual approval in the row pull or publish pipeline.

## Support

For schema details, validation errors, access requests or flow publishing help, raise an issue with the platform team. Do not add Terraform, pipeline logic, secrets or personal data to this repository.
