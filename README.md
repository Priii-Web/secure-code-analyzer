# Secure Code Analyzer - V1

## Project Overview

Secure Code Analyzer is a Python-based Static Application Security Testing (SAST) tool designed to detect potentially insecure TLS certificate validation patterns in Python source code.

The tool generates structured security findings and Markdown reports. It integrates with GitHub Actions and implements an automated Security Gate that fails the CI pipeline when security findings are detected.

## Problem Statement

Disabling TLS certificate validation in HTTPS requests can expose applications to Man-in-the-Middle (MITM) attacks by compromising server identity verification.

This security weakness is classified as CWE-295 (Improper Certificate Validation).

## Project Objectives

- Detect potentially insecure TLS certificate validation patterns.
- Generate structured security findings.
- Produce Markdown security reports.
- Validate scanner behavior through automated tests.
- Integrate automated security controls into the CI pipeline.

## Architecture

The project follows a modular architecture based on the separation of concerns principle. Each component has a specific responsibility, improving maintainability, testability, and extensibility.

### Project Structure

```text
secure-code-analyzer/
├── .github/
│   └── workflows/
│       └── tests.yml
├── models/
│   ├── __init__.py
│   └── finding.py
├── rules/
│   ├── __init__.py
│   └── verify_false.py
├── report/
│   ├── __init__.py
│   └── report.py
├── tests/
│   ├── test_finding.py
│   ├── test_report.py
│   ├── test_scanner.py
│   └── test_verify_false.py
├── evidencias/
├── .gitignore
├── app.py
├── scanner.py
├── relatorio.md
├── requirements-dev.txt
└── README.md
```

### Component Responsibilities

| Component | Responsibility |
| --- | --- |
| `app.py` | Source code used as the analysis target. |
| `scanner.py` | Coordinates the analysis, collects findings, and applies the Security Gate. | 
| `rules/verify_false.py` | Implements the security detection rule. |
| `models/finding.py` | Defines the structure of security findings. |
| `report/report.py` | Generates and saves security reports. | 
| `tests/` | Contains automated tests. | 
| `.github/workflows/tests.yml` | Configures the CI workflow. |
| `relatorio.md` | Stores the generated security report. |

### Architecture Diagram


```mermaid
flowchart TD
    A[Source code] --> B[Scanner] --> R
    R[Security Rule - PY-TLS-001] 
    R --> C[Findings] --> 
    G[Generate Report] --> H[Save Report] 
    H --> D{Any findings?}
    D -->|Yes| E[Security Gate Blocked]
    D -->|No| F[Security Gate Passed]
    style D fill:#FEF3C7,stroke:#D97706,color:#92400E
    style E fill:#FDE2E2,stroke:#DC2626,color:#991B1B
    style F fill:#DCFCE7,stroke:#16A34A,color:#166534
```

### CI Pipeline Workflow

The project integrates automated testing and static security analysis into a Continuous Integration (CI) pipeline using GitHub Actions.

This approach supports Shift Left Security by identifying potentially insecure code patterns early in the software development lifecycle. 

```mermaid 
flowchart TD
    A[Git Push/ Pull Request] --> B[GitHub Actions] -->C
    C[Checkout Code] --> D[Setup Python] -->E
    E[Install Dependencies] --> F[Run Pytest] --> 
    G{Tests Passed?} 
    G --> |Yes|  H[Run SAST Scanner] --> 
    J{Any findings?}
    J --> |No| K[Security Gate Passed]
    J --> |Yes| L[Security Gate Blocked] 
    G --> |No|  I[Pipeline Failed]
    style G fill:#FEF3C7,stroke:#D97706,color:#92400E
    style J fill:#FEF3C7,stroke:#D97706,color:#92400E
    style I fill:#FEE2E2,stroke:#DC2626,color:#991B1B
    style L fill:#FEE2E2,stroke:#DC2626,color:#991B1B
    style K fill:#DCFCE7,stroke:#16A34A,color:#166534
    
```
## Security Detection Rule

### PY-TLS-001 - Improper Certificate Validation

| Attribute | Description |
| --- | --- |
| Rule ID | PY-TLS-001 |
| CWE | CWE-295 - Improper Certificate Validation |
|Related OWASP Category | A04:2025 - Cryptographic Failures |
|Detection Pattern | `verify=False` |
|Detection Strategy | Text-based pattern matching |
|Language | Python |

#### Technical Description

This rule identifies the use of `verify=False` in Python source code, which may indicate that TLS certificate validation has been disabled.

#### Security Impact

Disabling TLS certificate validation compromises server identity verification and may expose sensitive data to Man-in-the-Middle (MITM) attacks.

This weakness can affect the confidentiality and integrity of data transmitted over HTTPS connections. 

#### Vulnerable Example

```python
import requests

response = requests.get("https://example.com", verify=False)
```

#### Secure Example

 ```python
 import requests

 response = requests.get("https://example.com", verify=True)
 ```

 #### Remediation

 Keep TLS certificate validation enabled for HTTPS requests.

 Avoid using `verify=False`. Use trusted Certificate
 Authorities (CAs) and properly configured certificate trust chains.

 If a private or internal CA is required, configure a trusted CA bundle instead of disabling certificate validation.

### Clone the Repository

```bash
git clone https://github.com/Priii-Web/secure-code-analyzer.git
cd secure-code-analyzer
```

### Virtual Environment and Dependencies

Create and activate a virtual environment (Linux/WSL):

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the development dependencies:

```bash
python -m pip install -r requirements-dev.txt
```

### Running the Scanner

Run the scanner from the project root directory:

```bash
python scanner.py
```
The scanner analyzes the `app.py` file, identifies potentially insecure TLS certificate validation patterns, displays structured security findings, and generates a Markdown report (`relatorio.md`).

### Expected Output

When no findings are detected:

```text
=== SECURITY SCAN RESULTS ===
Findings detected: 0

Security Gate: PASSED
```

When potentially insecure code patterns are detected, the scanner displays detailed security findings and blocks the pipeline according to the implemented security policy.

#### Finding Example

Example of a security finding detected by the scanner:

```text
=== SECURITY SCAN RESULTS ===
Findings detected: 1 

Rule: PY-TLS-001
Title: Validação de certificado TLS desabilitada
CWE: CWE-295
File: app.py
Line: 9
Message: Foi identificado uso de verify=False.
Impact: A validação inadequada do certificado pode facilitar ataques MITM em determinadas condições.
Recommendation: Mantenha a validação do certificado habilitada e evite verify=False.
Snippet: # requests.get(url, verify=False)

Security Gate: BLOCKED
```


Note: This example demonstrates a known false positive caused by the curent text-based detection strategy.


## Automated Tests

The project uses Pytest to validate the behavior of its core components and verify the effectiveness of the implemented detection rule.

### Running the Tests

Run the automated tests from the project root directory:

```bash
python -m pytest
```

### Test Results

The V1 test suite contains 10 test cases:

| Result | Total |
| --- | --- |
| Passed | 8 |
| Expected failures (xfail) | 2 |
| Total | 10 |

The expected failures document known limitations of the current text-based detection strategy, including false positives and false negatives.

## Security Gate 
The project implements an automated Security Gate integrated into the GitHub Actions CI pipeline.

The Security Gate evaluates the scanner findings and determines whether the pipeline should pass or fail according to the implemented security policy.

### Security Policy

In V1, any detected security finding causes the Security Gate to fail.

| Condition | Exit Code | Result |
| --- | --- | --- |
| No findings detected | 0 | PASSED |
| One or more findings detected | 1 | BLOCKED |

The scanner uses Python exit codes to communicate the security validation result to the CI pipeline.

## Security by Desingn and Shift Left Security

The project demonstrates fundamental Application Security (AppSec) and DevSecOps practices by incorporating security requirements and automated security controls into the software development lifecycle.

| Principle | Application in the Project |
|--- | --- |
| Security by Desingn | Definition of TLS certificate validation as a security requirement. |
| Secure Coding | Detection of potentially insecure configurations and recommendation of secure alternatives. |
| Shift Left Security | Early detection of security weaknesses through static code analysis. |
| DevSecOps | Integration of automated testing and security controls into the CI pipeline. |

## Evidence
The following evidence documents  the development, testing, security analysis, and CI pipeline validation performed throughout V1.

### Static Analysis and Local Testing

| Evidence | Description |
| --- | --- |
| [03 - FindingDetection](evidencias/03_finding_detectado.png) | Detection of a potentially insecure TLS configuration. |
| [04 - Report Generation](evidencias/04_relatorio_gerado.png) | Generation of a Markdown security report. |
| [05 - False Negative](evidencias/05_falso_negativo_v1.png) | Identification of a known detection limitation. |
| [06 - False Positive](evidencias/06_falso_positivo_v1.png) | Identification of an incorrect security finding. |
| [07 - Local Pytest](evidencias/07_pytest_local.png) | Local execution of automated tests. |


### CI Pipeline and Security Gate

| Evidence | Description |
| --- | --- |
| [08 - First Pipeline Execution](evidencias/08_pipeline_primeira_execucao.png) | Initial CI workflow execution. |
| [09 - GitHub Actions Tests](evidencias/09_pytest_github_actions.png) | Automated tests executed by GitHub Actions. |
| [10 - Local Security Gate Blocked](evidencias/10_security_gate_bloqueio_local.png) | Local security policy enforcement. |
| [11 - Local Security Gate Passed](evidencias/11_security_gate_aprovado_local.png) | Successful local security validation. |
| [12 - Pipeline Passed](evidencias/12_security_gate_pipeline_aprovado.png) | Successful pipeline security validation. |
| [13 - Pipeline Blocked](evidencias/13_security_gate_pipeline_bloqueado.png) | Pipeline failure caused by a security finding. |
| [14 - Remediation Validated](evidencias/14_security_gate_pipeline_corrigido.png) | Successful execution after correction. |
| [15 - Pipeline Findings](evidencias/15_findings_na_pipeline.png) | Detailed security findings in pipeline logs. |
| [16 - Final Security Gate Validation](evidencias/16_security_gate_validacao_final.png) | Final security control validation. |
| [17 - Pipeline History](evidencias/17_historico_final_pipeline.png) | Historical CI pipeline executions. |

## Known Limitations

  The current version (V1) is a proof of concept focused on detecting potentially insecure TLS certificate validation patterns in Python source code.

  The following limitations have been identified:

  - Text-based pattern matching without contextual analysis.
  - False positives caused by matching patterns inside comments or strings.
  - False negatives caused by unsupported variations of insecure configurations.
  - Analysis limited to a predefined target file (`app.py`).
  - Support for a single security detection rule.
  - No severity or confidence classification.
  - No recursive directory scanning.
  - No SARIF report generation.

  The absence of findings does not guarantee that the analyzed code is free of security vulnerabilities.

  ## Future Improvements

  The project will evolve incrementally, focusing on detection accuracy, scalability, extensibility, and automated security integration.

  ### V1.5 - Containerization 

  - Docker containerization.
  - Reproducible execution environments.
  - Container security and least privilege.
  - Persistent security report using volumes.


### V2 - Advanced Static Analysis

- Extensible rule-based analysis engine.
- Multiple TLS security detection rules.
- HSTS security configuration analysis.
- YAML-based rule configuration.
- Abstract Syntax Tree (AST) analysis.
- Regular expression (Regex) pattern matching.
- Recursive directory scanning.
- Severity and confidence classification.
- Configurable Security Gate policies.
- Baseline management.
- Reduction of false positives and false negatives.
- SARIF report generation.
- GitHub Code Scanning integration.
- Expanded automated test coverage.

## References

- [MITRE CWE-295 - Improper Certificate Validation](https://cwe.mitre.org/data/definitions/295.html)
- [OWASP Top 10:2025 - A04 Cryptographic Failures](https://top10.owasp.org/2025/A04_2025-Cryptographic_Failures/)
- [Python Requests - SSL Certificate Verification](https://requests.readthedocs.io/en/latest/user/advanced/#ssl-cert-verification)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Pytest Documentation](https://docs.pytest.org/)