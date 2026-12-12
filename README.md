# Kustomize Configuration Management on AWS

A guided project exploring Kustomize configuration patterns, AWS-hosted Kubernetes, and CI/CD integration concepts.

## Scope

The walkthrough covers environment-specific configuration, Kustomize composition, and examples of integrating manifest validation or deployment into a pipeline. Review the README examples and current repository files to confirm which steps are implemented.

## Suggested review workflow

1. Inspect the base and overlay manifests.
2. Render the target environment with Kustomize.
3. Review the output for image tags, namespaces, permissions, and secret references.
4. Apply only to a disposable EKS environment after checking the AWS and Kubernetes contexts.

## Cost and security

EKS and related AWS resources can incur charges. Use short-lived credentials, keep secrets out of Git, and remove test resources after the exercise.

## Project context

A learning project, not a claim of production deployment or commercial outcomes.
