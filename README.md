# rego-policies-gcp

Automated policy-as-code evaluation for GCP infrastructure. OPA checks Terraform plans against NIST 800-53 controls before deployment.

## Purpose

Policy-as-code shifts compliance validation left to the planning phase, eliminating approval bottlenecks and human reviewer subjectivity. Developers receive immediate feedback on violations, fix them iteratively, and submit only compliant infrastructure to apply. No human gatekeeper required.

## Architecture

```
Terraform workspace        OPA evaluation           Compliance decision
────────────────          ──────────────           ────────────────
main.tf                      policies/
variables.tf        ──▶     ac3_no_public.rego  ──▶   deny: []  (pass)
                             cm6_required_tags.rego    or
terraform plan.json          sc28_encryption.rego      deny: [
  (read as input)                                        "AC-3 bucket allows public",
                                                         "CM-6 missing labels",
                            opa eval -d policies    "SC-28 missing CMEK"
                                -b input -d input   ]
                              plan.json                (fail -> fix -> retry)
```

## Policies

Three policies enforce NIST 800-53 controls on GCP resources:

### SC-28: Encryption at Rest

NIST 800-53 SC-28(1) requires encryption of information at rest using cryptographic mechanisms.

Policy rule: Every `google_storage_bucket` must have a customer-managed encryption key (CMEK) in the `encryption.default_kms_key_name` field. Empty strings and null values fail.

Severity: HIGH

Remediation: Add an `encryption` block with a valid `google_kms_crypto_key` reference.

### AC-3: Access Enforcement

NIST 800-53 AC-3 requires enforcement of approved authorizations.

Policy rules:
- GCS buckets must set `uniform_bucket_level_access = true` AND `public_access_prevention = "enforced"`
- Firewall rules must not allow ingress on ports 22 or 3389 from 0.0.0.0/0 or *

Severity: CRITICAL

Remediation: Set bucket access controls or narrow firewall source ranges to specific CIDRs.

### CM-6: Configuration Settings

NIST 800-53 CM-6(1) requires baseline configurations for information systems.

Policy rule: Taggable resources (GCS buckets, Compute instances, disks) must carry four required labels: `project`, `environment`, `managed_by`, `compliance_scope`.

Severity: MEDIUM

Remediation: Add all four labels to the resource definition.

## Prerequisites

- OPA 0.59+: Install from https://www.openpolicyagent.org/docs/latest/#running-opa
- Terraform >= 1.6
- Google Cloud provider plugin ~> 5.0 (auto-installed by terraform init)
- GCP project with billing enabled
- gcloud configured with Application Default Credentials (run `gcloud auth application-default login`)

## Usage

### 1. Generate Terraform plan

Change to the terraform directory and generate a plan in JSON format:

```sh
cd terraform
terraform init
terraform plan -var gcp_project=YOUR-PROJECT-ID -out tfplan
terraform show -json tfplan > plan.json
```

`plan.json` contains all planned resource changes. OPA uses this as input to evaluate policies.

### 2. Run policy evaluation

From the repository root, evaluate all three policies against the plan:

```sh
# Test SC-28 (encryption)
opa eval -d policies -b input.plan_json -d input data.compliance.sc28

# Test AC-3 (access control)
opa eval -d policies -b input.plan_json -d input data.compliance.ac3

# Test CM-6 (tags)
opa eval -d policies -b input.plan_json -d input data.compliance.cm6
```

OPA loads all `.rego` files from `policies/`, evaluates each against the input, and prints the `deny` set.

### 3. Interpret output

- Empty `deny` set: all resources pass the policy.
- Populated `deny` set: violation detected. Output contains the control ID, resource address, and remediation action.

Example output:

```json
{
  "result": [
    {
      "expressions": [
        {
          "value": {
            "deny": [
              "[SC-28] google_storage_bucket.bad_no_cmek: missing customer-managed encryption key. Remediation: add encryption { default_kms_key_name = ... }.",
              "[CM-6] google_storage_bucket.bad_no_labels: missing required labels [\"compliance_scope\", \"environment\", \"managed_by\", \"project\"]. Remediation: add the missing labels to the resource."
            ]
          }
        }
      ]
    }
  ]
}
```

## Developer workflow: fixing violations

1. Run policy evaluation and capture the `deny` output.
2. For each violation, edit the Terraform config and add the required fields.
3. Regenerate the plan and re-evaluate.
4. Repeat until `deny` is empty.

Example: To fix SC-28 on `google_storage_bucket.bad_no_cmek`, add or populate the `encryption` block:

```hcl
resource "google_storage_bucket" "bad_no_cmek" {
  name                        = "${var.gcp_project}-lab33-bad-no-cmek"
  uniform_bucket_level_access = true
  public_access_prevention    = "enforced"
  encryption { default_kms_key_name = google_kms_crypto_key.key.id }  # Add this
  labels = {
    project          = "lab33"
    environment      = "dev"
    managed_by       = "terraform"
    compliance_scope = "cge-p-lab"
  }
}
```

Regenerate plan and re-evaluate:

```sh
cd terraform
terraform plan -var gcp_project=YOUR-PROJECT-ID -out tfplan
terraform show -json tfplan > plan.json
cd ..
opa eval -d policies -b input.plan_json -d input data.compliance.sc28
```

## Testing policies

Unit tests are colocated in `policies/tests/`. Each policy has a corresponding `_test.rego` file with positive and negative test cases.

Run all tests:

```sh
opa test policies -v
```

OPA executes tests and reports pass/fail per test function.

## Directory structure

```
rego-policies-gcp/
  terraform/                 # Terraform configuration demonstrating compliant and non-compliant resources
    main.tf                  # GCS buckets, KMS keys, firewall rules
    variables.tf             # gcp_project input
    plan.json                # Serialized Terraform plan (generated, not committed)
    tfplan                   # Terraform binary plan (generated, not committed)
    .terraform/              # Provider plugins (generated, not committed)
    .terraform.lock.hcl      # Provider version lock (committed)
  policies/                  # OPA policy rules
    sc28_encryption.rego     # Encryption at rest checks
    ac3_no_public.rego       # Access control checks
    cm6_required_tags.rego   # Configuration settings checks
    tests/                   # Policy unit tests
      sc28_encryption_test.rego
      ac3_no_public_test.rego
      cm6_required_tags_test.rego
  README.md                  # This file
```