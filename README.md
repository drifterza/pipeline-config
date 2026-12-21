# Genesys Cloud Configuration

This repository holds the Genesys Cloud configuration for the UK contact centre. Support and configuration owners edit the YAML files here. The platform pipeline validates pull requests, plans the affected stacks and applies changes after approval and merge.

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

The `dev`, `test` and `prod` directories match the three Genesys Cloud orgs. Changes under `config/<env>/` only affect that environment. Shared `flows/` changes affect every environment whose flow metadata references them, and a change to `azure-pipelines.yml` plans every stack.

## Logical view

```mermaid
graph TB
  devYaml["config/dev YAML"] --> pipeline["Config pipeline"]
  testYaml["config/test YAML"] --> pipeline
  prodYaml["config/prod YAML"] --> pipeline
  flows["flows/ shared Archy YAML"] --> pipeline
  pin["azure-pipelines.yml platform pin"] --> pipeline
  pipeline -->|"dev"| devOrg["Genesys Cloud dev org"]
  pipeline -->|"test"| testOrg["Genesys Cloud test org"]
  pipeline -->|"prod"| prodOrg["Genesys Cloud prod org"]
  data["data/ sanitised row snapshots"] --> rows["Row sync pipeline"]
  rows --> selectedOrg["Selected Genesys Cloud org"]
```

## Making a change

```mermaid
graph LR
  edit["Edit YAML for dev, test or prod"] --> pr["Open pull request"]
  pr --> check["Validate YAML and flows"]
  check --> plan["Plan affected stacks"]
  plan --> review["Review redacted plan"]
  review --> merge["Merge to main"]
  merge --> apply["Apply enabled environments"]
  apply --> verify["Post-apply empty plan"]
```

1. Create a branch and edit or add YAML files under `config/<env>/` for `dev`, `test` or `prod`.
2. Use one YAML file per object. The filename without `.yaml` is the object slug and should stay stable.
3. Open a pull request. The pipeline validates the changed YAML, runs Archy validation on changed flow YAML when it is available, and posts a redacted plan for each affected stack.
4. Ask a configuration owner to review the pull request.
5. Merge to `main` after approval. The pipeline applies the affected stacks when apply is enabled and verifies that each stack finishes with an empty plan.
6. For data table rows, use the separate manual pull or publish pipeline. Row snapshots should only be committed under `data/` as sanitised non-prod seed files.

Removing an object can plan a delete. Divisions, roles, data table schemas, data table properties and flows fail the plan with `prevent_destroy` until the platform team approves a migration. Ask the platform team before renaming a slug or moving an object between scopes.

## YAML rules

- Use names, slugs and substitution keys only. Genesys Cloud GUIDs should never appear in YAML.
- Values must match the schema for the target domain. Unknown fields fail validation before Terraform runs.
- Defaults belong in the platform modules. Only include values that differ from the defaults.
- Data table schemas belong under `data-tables/` and need a `key` property of type `string`. Properties can be added but not removed once a schema has been applied.
- Architect flow YAML lives once under `flows/<division>/<flow-slug>/flow.yaml`. Environment-specific names and substitutions belong in `config/<env>/<division>/flows/<flow-slug>.yaml`.
- Queue names come from `queue_name_prefix` in `config/<env>/settings.yaml` plus the queue `queue` value. Substitution values that match a queue slug resolve to the derived queue name, and values that match a data table slug resolve to the configured table name.
- Use `division: home` or a division name.

## Examples

The files under `config/dev/` are the reference examples for settings, queues, locations, routing skills and wrap-up codes: `config/dev/settings.yaml`, `config/dev/home/routing-queues/support.yaml`, `config/dev/shared/locations/leeds.yaml`, `config/dev/shared/routing-skills/support.yaml` and `config/dev/shared/routing-wrapupcodes/resolved.yaml`.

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

## Workflow notes

Nightly drift checks every stack and fails when a stack differs from YAML. Data table row publish defaults to a dry run with no pruning, and pruning needs explicit manual approval in the row pull or publish pipeline.

## Support

For schema details, validation errors, access requests or flow publishing help, raise an issue with the platform team. Do not add Terraform, pipeline logic, secrets or personal data to this repository.
