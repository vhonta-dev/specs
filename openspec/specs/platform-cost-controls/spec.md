# platform-cost-controls Specification

## Purpose

Keep the shared platform affordable and give maintainers enough time to react to material changes in recurring or variable costs.

## Requirements

### Requirement: Track shared budget consumption

The platform SHALL monitor agreed paid-project spending against a monthly target of 2,300 CZK and the shared infrastructure project against a target of 1,700 CZK. The spending view SHALL exclude promotional trial credits so the underlying cost remains visible. Maintainers SHALL reconcile estimates with actual invoices.

#### Scenario: Spending approaches a budget

- **WHEN** actual spend reaches 50%, 75%, 90% or 100% of either configured budget, or forecast spend reaches 100%
- **THEN** configured maintainers receive the corresponding budget notification

#### Scenario: Promotional credits cover infrastructure

- **WHEN** free-trial credits offset usage
- **THEN** maintainers can still see the underlying recurring cost and compare it with the agreed budget

### Requirement: Review cost increases

The platform SHALL use an explicitly bounded initial resource allocation. Changes that increase recurring cost, introduce additional metered services, expand capacity or add paid projects SHALL include an updated estimate and explicit maintainer review before apply.

#### Scenario: A larger machine or replica is proposed

- **WHEN** an infrastructure plan increases compute or database capacity
- **THEN** reviewers can see the incremental monthly cost and remaining budget margin before approving it

### Requirement: Bound variable consumption

Shared services SHALL use appropriate quotas, bounded storage growth, retention policies and per-application resource limits. Maintainers SHALL receive capacity and unexpected-spend signals before routine growth compromises service or budget expectations.

#### Scenario: A service approaches its allocated capacity

- **WHEN** storage, compute, connection usage or monthly expenditure approaches a configured threshold
- **THEN** operators can inspect the particular resource or project and take action

#### Scenario: A budget alert fires

- **WHEN** observed spend exceeds a threshold
- **THEN** alerts support human intervention and optional workloads can be paused while stateful services remain recoverable

### Requirement: Isolate billing decisions for external projects

The platform SHALL require an explicit onboarding decision before linking an existing application's cloud project to shared billing or enabling new metered AI services.

#### Scenario: A project uses a free Firebase plan

- **WHEN** an independent project continues to operate within its current free service plan
- **THEN** its billing configuration and existing AI entitlement remain independently managed
