# CHANGELOG

## 1.3.0

**CHANGES**

* Refresh API credentials between API requests to prevent expiration during the execution of a Terraform command.
* Read `endpoint` and `role_arn` from the stack set in `api_stack_name` when they are not known at plan time.
  Set `api_stack_name` to prevent `terraform plan` from failing when the ParallelCluster API stack has pending changes.

**BUG FIX**

* Improve the error returned when the ParallelCluster API endpoint is not known at plan time, e.g. because the API stack has pending changes:
  the misleading `unsupported protocol scheme ""` is replaced by an error that explains the cause and how to fix it.
* Retry failed ParallelCluster API calls, to reduce the risk of clusters and images being tainted by transient failures.

## 1.2.0

**BUG FIX**

* Fix the `aws-parallelcluster_cluster` data source failing when CloudWatch logging is disabled on the cluster.

**CHANGES**

* Upgrade Go minimum version to 1.23.0 (from 1.21).
* Upgrade aws-sdk-go-v2 to v1.36.3 (from v1.32.7).
* Upgrade aws-sdk-go-v2/config to v1.29.13 (from v1.28.7).
* Upgrade aws-sdk-go-v2/service/apigateway to v1.30.1 (from v1.28.2).
* Upgrade aws-sdk-go-v2/service/cloudformation to v1.59.1 (from v1.56.2).
* Upgrade aws-sdk-go-v2/service/sts to v1.33.18 (from v1.33.3).
* Upgrade terraform-plugin-framework to v1.14.1 (from v1.9.0).
* Upgrade terraform-plugin-go to v0.26.0 (from v0.23.0).
* Upgrade terraform-plugin-sdk/v2 to v2.36.1 (from v2.34.0).

## 1.1.0

**BUG FIX**

* Fix an issue that was causing terraform-apply failure when ParallelCluster API 3.11.x is used to deploy clusters with login nodes.

## 1.0.0

**CHANGES**

First official release of the AWS ParallelCluster Provider for Terraform, with support for ParallelCluster 3.8.0+.
With this release the user can deploy ParallelCluster clusters and build custom AMIs through an existing ParallelCluster API.
