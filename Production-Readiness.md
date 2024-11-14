These notes are considerations for customers to modify the deployed Azure resources to a "production" state. This can be done by modifying the parameters or resource definitions in Bicep (preferred), or by making manual changes in the Azure Portal (in which case further IaC deployments might fail).
 
> These are preliminary notes. Additional production readiness notes may be added at a later date.

# Spokes

* Lock Recovery Services Vault immutability.
* Lock Recovery Services Vault soft delete.