### references

- [build a webform a docker container locally](https://developer.hashicorp.com/terraform/tutorials/azure-get-started/install-cli#quick-start-tutorial)
- [build on Azure](https://developer.hashicorp.com/terraform/tutorials/azure-get-started/azure-build)

### Deploying Bastion

- started with the bcgov [azure-ls-samples](https://github.com/bcgov/azure-lz-samples/tree/main/tools/bastion)
- modify for our environment and use of Developer SKU - see [commit](https://github.com/bcgov/az-tools/commit/5df96099905618938d30d963e1ef77f68d765744)
- A new Resource Group, Storage Account (and Container) `aif1` needed to be set up manually via the Azure Portal.
- Resource ID for Resource Group `aif1` needed to be [imported](https://build5nines.com/terraform-import-existing-azure-resource-group/) into terraform:
```sh
$ terraform import "azurerm_resource_group.bastion_rg" "/subscriptions/32abe758-215c-4136-95fa-5f1f3963eee6/resourceGroups/aif1"
```
