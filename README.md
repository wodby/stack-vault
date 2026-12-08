# Vault application stack for Kubernetes on Wodby

Deploy HashiCorp Vault, the secrets manager, on Kubernetes with Wodby.

This repository defines the Wodby stack manifests and default service
composition for Vault.

<!-- wodby:generated:start -->

## Stack contract

- [Vault stack on Wodby](https://wodby.com/stacks/vault)
- [Vault stack guide](https://wodby.com/docs/2.0/stacks/catalog/vault/)
- [Browse Wodby application stacks](https://wodby.com/stacks)
- [Wodby stack documentation](https://wodby.com/docs/2.0/stacks/)
- [Stack manifest reference](https://wodby.com/docs/2.0/stacks/template/)

## Service definitions

- [Vault service](https://github.com/wodby/service-vault)

## What's included

| Component / service | Default configuration |
| --- | --- |
| Vault<br>`vault` | required; enabled by default; volumes: `data` 5 GB |

Enabled optional services are selected by default but can be excluded when an
app is created. Disabled optional services are available but not selected by
default. Required services cannot be excluded.

## Validate the stack manifest

```bash
wodby stack validate-manifest stack.yml --org <org-id>
```

<!-- wodby:generated:end -->

## Sign in to Vault

Set the **Admin password** when you create the app. Vault initializes and unseals itself on the first deployment;
sign in to the web UI at the `vault` service's HTTPS domain with the **Username** method, user `admin`. A KV version 2
secrets engine is ready at `secret/`. See the [Vault stack guide](https://wodby.com/docs/2.0/stacks/catalog/vault/).

Vault unseals itself with a key Wodby keeps for the service, so it starts without manual unsealing. Wodby doesn't back
up Vault: save Raft snapshots with `vault operator raft snapshot save`.

HashiCorp Vault is licensed under the [Business Source License 1.1](https://github.com/hashicorp/vault/blob/main/LICENSE).
