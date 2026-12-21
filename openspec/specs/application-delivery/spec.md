# application-delivery Specification

## Purpose

Provide a traceable, secure delivery contract for independently built applications using one shared Kubernetes platform.

## Requirements

### Requirement: Publish immutable application artifacts

Each enrolled application SHALL be able to publish tested container images to an assigned private registry allocation using short-lived credentials. A deployment revision SHALL identify the immutable image digest and its source revision.

#### Scenario: An application build passes its checks

- **WHEN** a trusted application workflow builds and publishes a release candidate
- **THEN** the assigned registry contains the image, its digest is available for deployment review, and the build can be traced to source

#### Scenario: An application tries to publish for another project

- **WHEN** an app workflow uses its publishing identity to write into an unrelated project's registry allocation
- **THEN** access is denied

### Requirement: Review and reconcile application deployments

The platform SHALL reconcile deployments from reviewed version-controlled desired state. The application-specific deployment authority SHALL be limited to its approved namespace and permitted resource types. Application build pipelines SHALL be able to request deployment changes without receiving cluster administrator access.

#### Scenario: A reviewed image version is merged

- **WHEN** an approved deployment manifest changes an application's image digest
- **THEN** the reconciler deploys that digest to the authorized namespace and reports its sync and health status

#### Scenario: An unauthorized destination is requested

- **WHEN** a project's deployment attempts to modify another namespace, the control plane or a forbidden cluster resource
- **THEN** reconciliation refuses the unauthorized operation

### Requirement: Verify releases and recover failed deployments

Application deployments SHALL define readiness and health signals, and retain sufficient previous image versions and deployment history for recovery. Operators SHALL verify the compatibility of data and schema changes before reverting application images.

#### Scenario: An application fails its readiness check

- **WHEN** a newly reconciled release remains unhealthy
- **THEN** operators can identify the failed revision and reconcile a reviewed, compatible prior revision without rebuilding its image

#### Scenario: An image needs to be pulled after credential expiry

- **WHEN** a workload restarts and the required private image is absent from the node cache
- **THEN** the runtime can retrieve the image using renewed authorized credentials

### Requirement: Restrict deployment operational visibility

The platform SHALL restrict Argo CD UI, API, health details, live resource diffs, events and workload logs to authenticated and authorized operators through its private administrative access path. Public CI SHALL expose only approved build and deployment status and exclude detailed cluster diagnostics.

#### Scenario: An external reader probes the deployment control plane

- **WHEN** an unauthenticated internet client attempts to reach the Argo CD UI/API or retrieve application events or logs
- **THEN** the request is denied

#### Scenario: An authorized operator investigates an unhealthy workload

- **WHEN** an operator uses the private administration path and assigned role to diagnose a failed reconciliation
- **THEN** the operator can access the permitted status and logs while private deployment diagnostics remain absent from public workflow logs and artifacts

### Requirement: Clean up unused artifacts

The registry SHALL remove unused artifacts according to a bounded retention policy while preserving currently deployed and designated rollback digests.

#### Scenario: A cleanup policy evaluates old images

- **WHEN** an image is outside the retention window
- **THEN** it is eligible for cleanup only if it is outside the protected active and rollback set
