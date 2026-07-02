# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

SAP Testing Automation Framework: an Ansible-based orchestration tool that validates SAP deployments on Azure. It runs high availability functional tests (SAP HANA scale-up and SAP Central Services failover in two-node Pacemaker clusters on SLES/RHEL) and configuration checks against SAP-on-Azure best practices. Python 3.10+.

## Commands

```bash
# Setup (creates .venv, installs Azure CLI and dependencies)
./scripts/setup.sh

# Run all tests with coverage (CI enforces 85% minimum on src/)
pytest --cov=src/ --cov-fail-under=85 --cov-report=xml tests/

# Run a single test file / single test
pytest tests/modules/log_parser_test.py
pytest tests/modules/log_parser_test.py -k test_name

# Lint (CI requires score >= 9)
pylint --load-plugins=pylint.extensions.docparams --fail-under=9 --disable=R $(git ls-files '*.py') --rcfile=./pyproject.toml

# Format check (line length 100)
black --check src/ tests/ --config pyproject.toml

# Ansible lint
ansible-lint src/ -c .ansible-lint

# Run the framework against a real system (reads vars.yaml at repo root)
./scripts/sap_automation_qa.sh --test_groups=HA_DB_HANA --test_cases=[ha-config,primary-node-crash]
./scripts/sap_automation_qa.sh --test_groups=HA_DB_HANA --test_cases=[ha-config] --offline --extra-vars='{"ansible_os_family":"SUSE"}'
```

Test files are named `*_test.py` (suffix, not prefix) and mirror the `src/` layout.

## Architecture

### Execution flow

`scripts/sap_automation_qa.sh` is the entry point. It reads `vars.yaml` at the repo root (user-local config — never commit real values), picks a playbook in `src/` based on `TEST_TYPE` and `SAP_FUNCTIONAL_TEST_TYPE` (`playbook_00_ha_db_functional_tests.yml`, `playbook_00_ha_scs_functional_tests.yml`, `playbook_00_configuration_checks.yml`, or `playbook_01_ha_offline_tests.yml` for `--offline`), and runs it with the inventory from `WORKSPACES/SYSTEM/<SYSTEM_CONFIG_NAME>/hosts.yaml` (plus `sap-parameters.yaml` for system properties).

### Test case registry

`src/vars/input-api.yaml` is the single source of truth for test groups and test cases. Each test case's `task_name` (e.g. `primary-node-crash`) maps 1:1 to a task file in the matching role: `src/roles/ha_db_hana/tasks/<task_name>.yml` or `src/roles/ha_scs/tasks/<task_name>.yml`. Adding a test case means adding both the registry entry and the task file.

### Roles

- `src/roles/ha_db_hana/`, `src/roles/ha_scs/` — one task file per test case.
- `src/roles/misc/` — shared lifecycle tasks every test case uses: `test-case-setup.yml`, `pre-validations-*.yml`, `post-validations.yml`, `rescue.yml` (failure cleanup), `post-telemetry-data.yml`, `render-html-report.yml`.
- `src/roles/configuration_checks/` — the preview configuration-checks scenario.

Each functional test follows the pattern: setup → pre-validation (cluster healthy?) → inject failure / run action → post-validation (failover happened, cluster recovered) → telemetry + report.

### Custom Ansible modules

`src/modules/` contains custom modules (cluster status, Azure LB inspection, log parsing, HTML report rendering, telemetry). They share `src/module_utils/`, where `SapAutomationQA` (in `sap_automation_qa.py`) is the abstract base class providing logging, error handling, and a `Result` dict (`src/module_utils/enums.py` defines `TestStatus`/`Result`). Cluster-status modules extend `BaseClusterStatusChecker` from `module_utils/get_cluster_status.py`. OS commands live centrally in `module_utils/commands.py`.

Every module uses a dual-import pattern so it works both when Ansible ships it to a remote host and when pytest imports it locally:

```python
try:
    from ansible.module_utils.enums import ...
except ImportError:
    from src.module_utils.enums import ...
```

Preserve this pattern in new modules; `ANSIBLE_MODULE_UTILS` is pointed at `src/module_utils` by the entry script.

### Role tests

`tests/roles/` tests actual Ansible task files end-to-end using `ansible_runner`: `roles_testing_base.py` builds a temp playbook and mocks custom modules with canned outputs from `tests/roles/mock_data/*.txt`.

### Output

Results render to an HTML report via `src/templates/report.html` (`render_html_report` module) and can be sent to Azure Log Analytics, Azure Data Explorer, or Blob Storage (`send_telemetry_data` module), controlled by `telemetry_data_destination` in `vars.yaml`.

Offline mode validates HA configuration from exported CIB XML files under `WORKSPACES/SYSTEM/<config>/offline_validation/` instead of SSH-ing into the cluster.

## Code style

- Black, 100-char lines; pylint with `docparams` plugin: Sphinx-style docstrings are mandatory and must document params, types, returns, and raises (CI fails otherwise).
- snake_case functions/variables/modules, PascalCase classes; max 5 function args, max 3 nested blocks.
- Follow the existing module pattern (subclass `SapAutomationQA`, populate the result dict, call `module.exit_json(**result)`); keep commands in `commands.py` rather than inline strings.
- Maintain the 85% coverage bar — new `src/` code needs corresponding tests.
