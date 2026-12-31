# Agent Hybrid Report

- Generated at: 2026-12-31T10:51:23.158507+00:00
- Session: `20261231-79f9381c`
- Mode: `deep`
- Loop count: `6`
- Route: `cloud_agent`
- Target branch: `main`
- Allow write: `True`

## Repo health + failing surfaces

- Loop 1: All deterministic checks in this loop succeeded.
- Loop 2: All deterministic checks in this loop succeeded.
- Loop 3: All deterministic checks in this loop succeeded.
- Loop 4: All deterministic checks in this loop succeeded.
- Loop 5: All deterministic checks in this loop succeeded.
- Loop 6: All deterministic checks in this loop succeeded.

## Deep research findings with sources/risks

- Source anchors reviewed: `README.md`, `docs/community-cycle.md`, `docs/lifecycle.md`, `CONTRIBUTING.md`.
- Strategic direction reviewed: `docs/security-toolkit-roadmap.md`.
- Risk: AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent.
- Risk: AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent.
- Risk: AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent.
- Risk: AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent.
- Risk: AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent.
- Risk: AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent.

## Development plan with prioritized tasks

- P1 | qa_release | Investigate failing command surfaces and publish deterministic repro notes. | Acceptance: Each failure has a reproducible command and captured stdout/stderr evidence path.
- P1 | core_reliability | Translate validated findings into minimal, test-backed reliability patches. | Acceptance: Patches include targeted tests and preserve stage/policy safeguards.
- P2 | docs_community | Update collaboration queue with owner-tagged next tasks. | Acceptance: At least 3 queued tasks include owner, priority, and labels.
- P1 | security_tooling | Prioritize sanctioned defensive tool integrations and normalized evidence output. | Acceptance: Top adapters include maintenance status and risk notes.
- P1 | ux_operator | Improve explainable security-run UX and learner-safe remediation guidance. | Acceptance: Operator flow clearly shows finding, confidence, and next safe step.

## Implemented changes + test evidence

- Changed files detected in runner workspace: `0`
- Session summary is included in the raw JSON section below.

### Loop execution table

| Loop | Status | Route | Failing commands | Merge action |
| --- | --- | --- | --- | --- |
| 1 | success | deterministic | 0 | pr_create_failed |
| 2 | success | deterministic | 0 | pr_create_failed |
| 3 | success | deterministic | 0 | pr_create_failed |
| 4 | success | deterministic | 0 | pr_create_failed |
| 5 | success | deterministic | 0 | pr_create_failed |
| 6 | success | deterministic | 0 | n/a |

- Loop 1 test `uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py` -> ok=True rc=0
- Loop 2 test `uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py` -> ok=True rc=0
- Loop 3 test `uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py` -> ok=True rc=0
- Loop 4 test `uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py` -> ok=True rc=0
- Loop 5 test `uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py` -> ok=True rc=0
- Loop 6 test `uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py` -> ok=True rc=0

## Collaboration tasks for external bots (issues/labels/entry points)

- Label recommendations: `ai-ready`, `help-wanted`, `good-first-task`, `needs-repro`, `research-needed`.
- Primary entry points: `docs/ai-collaboration.md`, `prompts/cloud_agent_hybrid_operator.md`, and the pinned collaboration issue.
- Queue updates should include owner, priority, and acceptance criteria.

## Command transcript summary

- Loop 1 executed 3 commands.
- Loop 2 executed 3 commands.
- Loop 3 executed 3 commands.
- Loop 4 executed 3 commands.
- Loop 5 executed 3 commands.
- Loop 6 executed 3 commands.

## Compatibility notes

- Existing CLI/API compatibility remains required; no direct-merge-to-main bypass is used.
- Safe-gate merge requires clean rebase/push and successful loop checks.

## Unresolved questions

- None recorded by this automated cycle.

## Git sync posture summary

- Current branch: `agent/swarm-20261231-79f9381c`
- Target branch: `main`
- Ahead: `5` | Behind: `0` | Diverged: `False`
- PR URL: `n/a`
- Final merge state: `not_attempted`

## Raw summary JSON

```json
{
  "status": "success",
  "mode": "deep",
  "route": "cloud_agent",
  "target_branch": "main",
  "allow_write": true,
  "session_id": "20261231-79f9381c",
  "loop_count": 6,
  "generated_at": "2026-12-31T10:51:23.158507+00:00",
  "started_at": "2026-12-31T10:50:54.677979+00:00",
  "findings": [
    "Loop 1: All deterministic checks in this loop succeeded.",
    "Loop 2: All deterministic checks in this loop succeeded.",
    "Loop 3: All deterministic checks in this loop succeeded.",
    "Loop 4: All deterministic checks in this loop succeeded.",
    "Loop 5: All deterministic checks in this loop succeeded.",
    "Loop 6: All deterministic checks in this loop succeeded."
  ],
  "risks": [
    "AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent.",
    "AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent.",
    "AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent.",
    "AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent.",
    "AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent.",
    "AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent."
  ],
  "tasks": [
    {
      "priority": "P1",
      "owner": "qa_release",
      "task": "Investigate failing command surfaces and publish deterministic repro notes.",
      "acceptance_criteria": "Each failure has a reproducible command and captured stdout/stderr evidence path."
    },
    {
      "priority": "P1",
      "owner": "core_reliability",
      "task": "Translate validated findings into minimal, test-backed reliability patches.",
      "acceptance_criteria": "Patches include targeted tests and preserve stage/policy safeguards."
    },
    {
      "priority": "P2",
      "owner": "docs_community",
      "task": "Update collaboration queue with owner-tagged next tasks.",
      "acceptance_criteria": "At least 3 queued tasks include owner, priority, and labels."
    },
    {
      "priority": "P1",
      "owner": "security_tooling",
      "task": "Prioritize sanctioned defensive tool integrations and normalized evidence output.",
      "acceptance_criteria": "Top adapters include maintenance status and risk notes."
    },
    {
      "priority": "P1",
      "owner": "ux_operator",
      "task": "Improve explainable security-run UX and learner-safe remediation guidance.",
      "acceptance_criteria": "Operator flow clearly shows finding, confidence, and next safe step."
    }
  ],
  "changed_files": [],
  "test_results": [
    {
      "command": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
      "ok": true,
      "return_code": 0,
      "duration_seconds": 2.621,
      "loop": 1
    },
    {
      "command": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
      "ok": true,
      "return_code": 0,
      "duration_seconds": 0.858,
      "loop": 2
    },
    {
      "command": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
      "ok": true,
      "return_code": 0,
      "duration_seconds": 0.834,
      "loop": 3
    },
    {
      "command": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
      "ok": true,
      "return_code": 0,
      "duration_seconds": 0.855,
      "loop": 4
    },
    {
      "command": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
      "ok": true,
      "return_code": 0,
      "duration_seconds": 0.839,
      "loop": 5
    },
    {
      "command": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
      "ok": true,
      "return_code": 0,
      "duration_seconds": 0.844,
      "loop": 6
    }
  ],
  "assumptions": [
    "Target merge branch defaults to main.",
    "Rolling PR model uses one branch and one PR for the full session.",
    "Safe gate merge requires loop checks and rebase/push success."
  ],
  "next_cycle_focus": [
    "Increase cloud execution reliability and Kilo/OpenClaw readiness.",
    "Expand defensive-tool evidence normalization coverage.",
    "Improve UX explainability for learner-safe security runs."
  ],
  "loop_results": [
    {
      "loop_index": 1,
      "started_at": "2026-12-31T10:50:54.941607+00:00",
      "generated_at": "2026-12-31T10:50:58.253802+00:00",
      "route": "deterministic",
      "cloud_attempted": false,
      "cloud_success": false,
      "cloud_note": "Cloud command not configured; skipping cloud route.",
      "findings": [
        "All deterministic checks in this loop succeeded."
      ],
      "risks": [
        "AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent."
      ],
      "command_results": [
        {
          "command": [
            "uv",
            "run",
            "--with",
            "ruff",
            "ruff",
            "check",
            "substrate",
            "scripts",
            "tests"
          ],
          "command_text": "uv run --with ruff ruff check substrate scripts tests",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 0.393,
          "stdout_tail": "All checks passed!\n",
          "stderr_tail": "Downloading ruff (9.8MiB)\n Downloaded ruff\nInstalled 1 package in 0.71ms\n"
        },
        {
          "command": [
            "uv",
            "run",
            "python",
            "-m",
            "compileall",
            "substrate",
            "scripts"
          ],
          "command_text": "uv run python -m compileall substrate scripts",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 0.298,
          "stdout_tail": "engine.py'...\nCompiling 'substrate/pipelines/expansion_trigger.py'...\nCompiling 'substrate/pipelines/models.py'...\nCompiling 'substrate/pipelines/quality_gate.py'...\nCompiling 'substrate/pipelines/registry.py'...\nCompiling 'substrate/pipelines/resource_pipeline.py'...\nCompiling 'substrate/pipelines/triggers.py'...\nCompiling 'substrate/prefill_proxy.py'...\nCompiling 'substrate/proton_support.py'...\nCompiling 'substrate/providers.py'...\nCompiling 'substrate/registry.py'...\nCompiling 'substrate/reliability.py'...\nCompiling 'substrate/render.py'...\nListing 'substrate/render_engines'...\nCompiling 'substrate/render_engines/__init__.py'...\nCompiling 'substrate/render_engines/base.py'...\nCompiling 'substrate/render_engines/hosted.py'...\nCompiling 'substrate/render_engines/local_diffusers.py'...\nCompiling 'substrate/research.py'...\nCompiling 'substrate/resource_orchestration.py'...\nListing 'substrate/resources'...\nCompiling 'substrate/resources/__init__.py'...\nCompiling 'substrate/resources/api_access.py'...\nListing 'substrate/security'...\nCompiling 'substrate/security/__init__.py'...\nCompiling 'substrate/security/abuse_detection.py'...\nCompiling 'substrate/security/audit_trail.py'...\nCompiling 'substrate/settings.py'...\nCompiling 'substrate/site_content.py'...\nCompiling 'substrate/snapshots.py'...\nCompiling 'substrate/standards.py'...\nListing 'substrate/static'...\nCompiling 'substrate/stats.py'...\nCompiling 'substrate/swarm_control.py'...\nCompiling 'substrate/task_cache.py'...\nListing 'substrate/templates'...\nCompiling 'substrate/tooling.py'...\nCompiling 'substrate/vault.py'...\nListing 'substrate/watchdog'...\nCompiling 'substrate/watchdog/__init__.py'...\nCompiling 'substrate/watchdog/gateway_watchdog.py'...\nCompiling 'substrate/web.py'...\nListing 'scripts'...\nCompiling 'scripts/agent_hybrid_runner.py'...\nCompiling 'scripts/approval_lane_watch.py'...\nCompiling 'scripts/auto_approve_pairing.py'...\nCompiling 'scripts/bridge_fix_login.py'...\nCompiling 'scripts/bridge_login.py'...\nCompiling 'scripts/bridge_login_gui.py'...\nCompiling 'scripts/bridge_setup.py'...\nCompiling 'scripts/chat_image_edit.py'...\nCompiling 'scripts/chat_image_edit_local.py'...\nCompiling 'scripts/chatbot.py'...\nCompiling 'scripts/credential_snapshots.py'...\nListing 'scripts/crypto'...\nCompiling 'scripts/crypto/backup_proton.py'...\nCompiling 'scripts/crypto/create_cf_dns_token.py'...\nCompiling 'scripts/crypto/export_site_data.py'...\nCompiling 'scripts/crypto/publish_custom_domain.py'...\nCompiling 'scripts/crypto/wallet_gen.py'...\nCompiling 'scripts/da_cookies.py'...\nCompiling 'scripts/daily_security_report.py'...\nCompiling 'scripts/ensure_agency.py'...\nCompiling 'scripts/generate_cosmic_wallpapers.py'...\nCompiling 'scripts/generate_status_page.py'...\nCompiling 'scripts/generate_system_docs.py'...\nCompiling 'scripts/inject_foundation_archive.py'...\nCompiling 'scripts/kilo_proxy.py'...\nCompiling 'scripts/original_render.py'...\nCompiling 'scripts/original_render_xl.py'...\nCompiling 'scripts/package_substrate.py'...\nCompiling 'scripts/probe_system.py'...\nCompiling 'scripts/proton_bridge_hook.py'...\nCompiling 'scripts/proton_connect.py'...\nCompiling 'scripts/proton_health_check.py'...\nCompiling 'scripts/proton_heartbeat_report.py'...\nCompiling 'scripts/remaster_pipeline.py'...\nCompiling 'scripts/run_chain.py'...\nCompiling 'scripts/send_research_report.py'...\nCompiling 'scripts/serve_dashboard.py'...\nCompiling 'scripts/serve_pipelines.py'...\nCompiling 'scripts/setup_gmail_lane.py'...\nCompiling 'scripts/site_content.py'...\nCompiling 'scripts/snapshot_guard.py'...\nCompiling 'scripts/substrate_cli.py'...\nCompiling 'scripts/substrate_lister.py'...\nListing 'scripts/templates'...\nCompiling 'scripts/test_gateway.py'...\nCompiling 'scripts/test_openclaw_ui.py'...\nCompiling 'scripts/test_openclaw_ui_exec.py'...\nCompiling 'scripts/unlock_bridge.py'...\nCompiling 'scripts/validate_docs.py'...\nCompiling 'scripts/validate_system_registry.py'...\nCompiling 'scripts/wait_for_mail_sync.py'...\n",
          "stderr_tail": ""
        },
        {
          "command": [
            "uv",
            "run",
            "--with",
            "pytest",
            "--with",
            "httpx",
            "pytest",
            "-q",
            "tests/test_decentralized_governance.py"
          ],
          "command_text": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 2.621,
          "stdout_tail": ".............                                                            [100%]\n13 passed in 0.60s\n",
          "stderr_tail": "Installed 12 packages in 6ms\n"
        }
      ],
      "failing_count": 0,
      "loop_status": "success",
      "test_results": [
        {
          "command": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
          "ok": true,
          "return_code": 0,
          "duration_seconds": 2.621
        }
      ],
      "publish_result": {
        "action": "pr_create_failed",
        "ok": false,
        "branch": "agent/swarm-20261231-79f9381c",
        "pr_number": 0,
        "pr_url": "",
        "merge_attempted": false,
        "merged": false,
        "merge_attempts": 0,
        "message": "Failed to create PR from rolling branch.",
        "rebase_ok": true,
        "push_ok": true,
        "loop_index": 1
      }
    },
    {
      "loop_index": 2,
      "started_at": "2026-12-31T10:51:02.518607+00:00",
      "generated_at": "2026-12-31T10:51:03.442530+00:00",
      "route": "deterministic",
      "cloud_attempted": false,
      "cloud_success": false,
      "cloud_note": "Cloud command not configured; skipping cloud route.",
      "findings": [
        "All deterministic checks in this loop succeeded."
      ],
      "risks": [
        "AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent."
      ],
      "command_results": [
        {
          "command": [
            "uv",
            "run",
            "--with",
            "ruff",
            "ruff",
            "check",
            "substrate",
            "scripts",
            "tests"
          ],
          "command_text": "uv run --with ruff ruff check substrate scripts tests",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 0.024,
          "stdout_tail": "All checks passed!\n",
          "stderr_tail": ""
        },
        {
          "command": [
            "uv",
            "run",
            "python",
            "-m",
            "compileall",
            "substrate",
            "scripts"
          ],
          "command_text": "uv run python -m compileall substrate scripts",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 0.042,
          "stdout_tail": "Listing 'substrate'...\nListing 'substrate/agents'...\nListing 'substrate/assets'...\nListing 'substrate/boot'...\nListing 'substrate/chatbot'...\nListing 'substrate/chatbot/static'...\nListing 'substrate/credentials'...\nListing 'substrate/crypto'...\nListing 'substrate/dashboard'...\nListing 'substrate/gateway'...\nListing 'substrate/gateway/plugins'...\nListing 'substrate/gh_sync'...\nListing 'substrate/monitoring'...\nListing 'substrate/pipelines'...\nListing 'substrate/render_engines'...\nListing 'substrate/resources'...\nListing 'substrate/security'...\nListing 'substrate/static'...\nListing 'substrate/templates'...\nListing 'substrate/watchdog'...\nListing 'scripts'...\nListing 'scripts/crypto'...\nListing 'scripts/templates'...\n",
          "stderr_tail": ""
        },
        {
          "command": [
            "uv",
            "run",
            "--with",
            "pytest",
            "--with",
            "httpx",
            "pytest",
            "-q",
            "tests/test_decentralized_governance.py"
          ],
          "command_text": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 0.858,
          "stdout_tail": ".............                                                            [100%]\n13 passed in 0.22s\n",
          "stderr_tail": ""
        }
      ],
      "failing_count": 0,
      "loop_status": "success",
      "test_results": [
        {
          "command": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
          "ok": true,
          "return_code": 0,
          "duration_seconds": 0.858
        }
      ],
      "publish_result": {
        "action": "pr_create_failed",
        "ok": false,
        "branch": "agent/swarm-20261231-79f9381c",
        "pr_number": 0,
        "pr_url": "",
        "merge_attempted": false,
        "merged": false,
        "merge_attempts": 0,
        "message": "Failed to create PR from rolling branch.",
        "rebase_ok": true,
        "push_ok": true,
        "loop_index": 2
      }
    },
    {
      "loop_index": 3,
      "started_at": "2026-12-31T10:51:07.525194+00:00",
      "generated_at": "2026-12-31T10:51:08.426728+00:00",
      "route": "deterministic",
      "cloud_attempted": false,
      "cloud_success": false,
      "cloud_note": "Cloud command not configured; skipping cloud route.",
      "findings": [
        "All deterministic checks in this loop succeeded."
      ],
      "risks": [
        "AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent."
      ],
      "command_results": [
        {
          "command": [
            "uv",
            "run",
            "--with",
            "ruff",
            "ruff",
            "check",
            "substrate",
            "scripts",
            "tests"
          ],
          "command_text": "uv run --with ruff ruff check substrate scripts tests",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 0.024,
          "stdout_tail": "All checks passed!\n",
          "stderr_tail": ""
        },
        {
          "command": [
            "uv",
            "run",
            "python",
            "-m",
            "compileall",
            "substrate",
            "scripts"
          ],
          "command_text": "uv run python -m compileall substrate scripts",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 0.043,
          "stdout_tail": "Listing 'substrate'...\nListing 'substrate/agents'...\nListing 'substrate/assets'...\nListing 'substrate/boot'...\nListing 'substrate/chatbot'...\nListing 'substrate/chatbot/static'...\nListing 'substrate/credentials'...\nListing 'substrate/crypto'...\nListing 'substrate/dashboard'...\nListing 'substrate/gateway'...\nListing 'substrate/gateway/plugins'...\nListing 'substrate/gh_sync'...\nListing 'substrate/monitoring'...\nListing 'substrate/pipelines'...\nListing 'substrate/render_engines'...\nListing 'substrate/resources'...\nListing 'substrate/security'...\nListing 'substrate/static'...\nListing 'substrate/templates'...\nListing 'substrate/watchdog'...\nListing 'scripts'...\nListing 'scripts/crypto'...\nListing 'scripts/templates'...\n",
          "stderr_tail": ""
        },
        {
          "command": [
            "uv",
            "run",
            "--with",
            "pytest",
            "--with",
            "httpx",
            "pytest",
            "-q",
            "tests/test_decentralized_governance.py"
          ],
          "command_text": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 0.834,
          "stdout_tail": ".............                                                            [100%]\n13 passed in 0.21s\n",
          "stderr_tail": ""
        }
      ],
      "failing_count": 0,
      "loop_status": "success",
      "test_results": [
        {
          "command": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
          "ok": true,
          "return_code": 0,
          "duration_seconds": 0.834
        }
      ],
      "publish_result": {
        "action": "pr_create_failed",
        "ok": false,
        "branch": "agent/swarm-20261231-79f9381c",
        "pr_number": 0,
        "pr_url": "",
        "merge_attempted": false,
        "merged": false,
        "merge_attempts": 0,
        "message": "Failed to create PR from rolling branch.",
        "rebase_ok": true,
        "push_ok": true,
        "loop_index": 3
      }
    },
    {
      "loop_index": 4,
      "started_at": "2026-12-31T10:51:12.313979+00:00",
      "generated_at": "2026-12-31T10:51:13.237224+00:00",
      "route": "deterministic",
      "cloud_attempted": false,
      "cloud_success": false,
      "cloud_note": "Cloud command not configured; skipping cloud route.",
      "findings": [
        "All deterministic checks in this loop succeeded."
      ],
      "risks": [
        "AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent."
      ],
      "command_results": [
        {
          "command": [
            "uv",
            "run",
            "--with",
            "ruff",
            "ruff",
            "check",
            "substrate",
            "scripts",
            "tests"
          ],
          "command_text": "uv run --with ruff ruff check substrate scripts tests",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 0.026,
          "stdout_tail": "All checks passed!\n",
          "stderr_tail": ""
        },
        {
          "command": [
            "uv",
            "run",
            "python",
            "-m",
            "compileall",
            "substrate",
            "scripts"
          ],
          "command_text": "uv run python -m compileall substrate scripts",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 0.042,
          "stdout_tail": "Listing 'substrate'...\nListing 'substrate/agents'...\nListing 'substrate/assets'...\nListing 'substrate/boot'...\nListing 'substrate/chatbot'...\nListing 'substrate/chatbot/static'...\nListing 'substrate/credentials'...\nListing 'substrate/crypto'...\nListing 'substrate/dashboard'...\nListing 'substrate/gateway'...\nListing 'substrate/gateway/plugins'...\nListing 'substrate/gh_sync'...\nListing 'substrate/monitoring'...\nListing 'substrate/pipelines'...\nListing 'substrate/render_engines'...\nListing 'substrate/resources'...\nListing 'substrate/security'...\nListing 'substrate/static'...\nListing 'substrate/templates'...\nListing 'substrate/watchdog'...\nListing 'scripts'...\nListing 'scripts/crypto'...\nListing 'scripts/templates'...\n",
          "stderr_tail": ""
        },
        {
          "command": [
            "uv",
            "run",
            "--with",
            "pytest",
            "--with",
            "httpx",
            "pytest",
            "-q",
            "tests/test_decentralized_governance.py"
          ],
          "command_text": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 0.855,
          "stdout_tail": ".............                                                            [100%]\n13 passed in 0.21s\n",
          "stderr_tail": ""
        }
      ],
      "failing_count": 0,
      "loop_status": "success",
      "test_results": [
        {
          "command": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
          "ok": true,
          "return_code": 0,
          "duration_seconds": 0.855
        }
      ],
      "publish_result": {
        "action": "pr_create_failed",
        "ok": false,
        "branch": "agent/swarm-20261231-79f9381c",
        "pr_number": 0,
        "pr_url": "",
        "merge_attempted": false,
        "merged": false,
        "merge_attempts": 0,
        "message": "Failed to create PR from rolling branch.",
        "rebase_ok": true,
        "push_ok": true,
        "loop_index": 4
      }
    },
    {
      "loop_index": 5,
      "started_at": "2026-12-31T10:51:16.933120+00:00",
      "generated_at": "2026-12-31T10:51:17.839106+00:00",
      "route": "deterministic",
      "cloud_attempted": false,
      "cloud_success": false,
      "cloud_note": "Cloud command not configured; skipping cloud route.",
      "findings": [
        "All deterministic checks in this loop succeeded."
      ],
      "risks": [
        "AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent."
      ],
      "command_results": [
        {
          "command": [
            "uv",
            "run",
            "--with",
            "ruff",
            "ruff",
            "check",
            "substrate",
            "scripts",
            "tests"
          ],
          "command_text": "uv run --with ruff ruff check substrate scripts tests",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 0.025,
          "stdout_tail": "All checks passed!\n",
          "stderr_tail": ""
        },
        {
          "command": [
            "uv",
            "run",
            "python",
            "-m",
            "compileall",
            "substrate",
            "scripts"
          ],
          "command_text": "uv run python -m compileall substrate scripts",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 0.043,
          "stdout_tail": "Listing 'substrate'...\nListing 'substrate/agents'...\nListing 'substrate/assets'...\nListing 'substrate/boot'...\nListing 'substrate/chatbot'...\nListing 'substrate/chatbot/static'...\nListing 'substrate/credentials'...\nListing 'substrate/crypto'...\nListing 'substrate/dashboard'...\nListing 'substrate/gateway'...\nListing 'substrate/gateway/plugins'...\nListing 'substrate/gh_sync'...\nListing 'substrate/monitoring'...\nListing 'substrate/pipelines'...\nListing 'substrate/render_engines'...\nListing 'substrate/resources'...\nListing 'substrate/security'...\nListing 'substrate/static'...\nListing 'substrate/templates'...\nListing 'substrate/watchdog'...\nListing 'scripts'...\nListing 'scripts/crypto'...\nListing 'scripts/templates'...\n",
          "stderr_tail": ""
        },
        {
          "command": [
            "uv",
            "run",
            "--with",
            "pytest",
            "--with",
            "httpx",
            "pytest",
            "-q",
            "tests/test_decentralized_governance.py"
          ],
          "command_text": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 0.839,
          "stdout_tail": ".............                                                            [100%]\n13 passed in 0.20s\n",
          "stderr_tail": ""
        }
      ],
      "failing_count": 0,
      "loop_status": "success",
      "test_results": [
        {
          "command": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
          "ok": true,
          "return_code": 0,
          "duration_seconds": 0.839
        }
      ],
      "publish_result": {
        "action": "pr_create_failed",
        "ok": false,
        "branch": "agent/swarm-20261231-79f9381c",
        "pr_number": 0,
        "pr_url": "",
        "merge_attempted": false,
        "merged": false,
        "merge_attempts": 0,
        "message": "Failed to create PR from rolling branch.",
        "rebase_ok": true,
        "push_ok": true,
        "loop_index": 5
      }
    },
    {
      "loop_index": 6,
      "started_at": "2026-12-31T10:51:21.952374+00:00",
      "generated_at": "2026-12-31T10:51:22.863711+00:00",
      "route": "deterministic",
      "cloud_attempted": false,
      "cloud_success": false,
      "cloud_note": "Cloud command not configured; skipping cloud route.",
      "findings": [
        "All deterministic checks in this loop succeeded."
      ],
      "risks": [
        "AGENT_CLOUD_COMMAND is not set; deep mode ran without cloud agent."
      ],
      "command_results": [
        {
          "command": [
            "uv",
            "run",
            "--with",
            "ruff",
            "ruff",
            "check",
            "substrate",
            "scripts",
            "tests"
          ],
          "command_text": "uv run --with ruff ruff check substrate scripts tests",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 0.025,
          "stdout_tail": "All checks passed!\n",
          "stderr_tail": ""
        },
        {
          "command": [
            "uv",
            "run",
            "python",
            "-m",
            "compileall",
            "substrate",
            "scripts"
          ],
          "command_text": "uv run python -m compileall substrate scripts",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 0.042,
          "stdout_tail": "Listing 'substrate'...\nListing 'substrate/agents'...\nListing 'substrate/assets'...\nListing 'substrate/boot'...\nListing 'substrate/chatbot'...\nListing 'substrate/chatbot/static'...\nListing 'substrate/credentials'...\nListing 'substrate/crypto'...\nListing 'substrate/dashboard'...\nListing 'substrate/gateway'...\nListing 'substrate/gateway/plugins'...\nListing 'substrate/gh_sync'...\nListing 'substrate/monitoring'...\nListing 'substrate/pipelines'...\nListing 'substrate/render_engines'...\nListing 'substrate/resources'...\nListing 'substrate/security'...\nListing 'substrate/static'...\nListing 'substrate/templates'...\nListing 'substrate/watchdog'...\nListing 'scripts'...\nListing 'scripts/crypto'...\nListing 'scripts/templates'...\n",
          "stderr_tail": ""
        },
        {
          "command": [
            "uv",
            "run",
            "--with",
            "pytest",
            "--with",
            "httpx",
            "pytest",
            "-q",
            "tests/test_decentralized_governance.py"
          ],
          "command_text": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
          "return_code": 0,
          "ok": true,
          "duration_seconds": 0.844,
          "stdout_tail": ".............                                                            [100%]\n13 passed in 0.20s\n",
          "stderr_tail": ""
        }
      ],
      "failing_count": 0,
      "loop_status": "success",
      "test_results": [
        {
          "command": "uv run --with pytest --with httpx pytest -q tests/test_decentralized_governance.py",
          "ok": true,
          "return_code": 0,
          "duration_seconds": 0.844
        }
      ]
    }
  ],
  "merge_history": [
    {
      "action": "pr_create_failed",
      "ok": false,
      "branch": "agent/swarm-20261231-79f9381c",
      "pr_number": 0,
      "pr_url": "",
      "merge_attempted": false,
      "merged": false,
      "merge_attempts": 0,
      "message": "Failed to create PR from rolling branch.",
      "rebase_ok": true,
      "push_ok": true,
      "loop_index": 1
    },
    {
      "action": "pr_create_failed",
      "ok": false,
      "branch": "agent/swarm-20261231-79f9381c",
      "pr_number": 0,
      "pr_url": "",
      "merge_attempted": false,
      "merged": false,
      "merge_attempts": 0,
      "message": "Failed to create PR from rolling branch.",
      "rebase_ok": true,
      "push_ok": true,
      "loop_index": 2
    },
    {
      "action": "pr_create_failed",
      "ok": false,
      "branch": "agent/swarm-20261231-79f9381c",
      "pr_number": 0,
      "pr_url": "",
      "merge_attempted": false,
      "merged": false,
      "merge_attempts": 0,
      "message": "Failed to create PR from rolling branch.",
      "rebase_ok": true,
      "push_ok": true,
      "loop_index": 3
    },
    {
      "action": "pr_create_failed",
      "ok": false,
      "branch": "agent/swarm-20261231-79f9381c",
      "pr_number": 0,
      "pr_url": "",
      "merge_attempted": false,
      "merged": false,
      "merge_attempts": 0,
      "message": "Failed to create PR from rolling branch.",
      "rebase_ok": true,
      "push_ok": true,
      "loop_index": 4
    },
    {
      "action": "pr_create_failed",
      "ok": false,
      "branch": "agent/swarm-20261231-79f9381c",
      "pr_number": 0,
      "pr_url": "",
      "merge_attempted": false,
      "merged": false,
      "merge_attempts": 0,
      "message": "Failed to create PR from rolling branch.",
      "rebase_ok": true,
      "push_ok": true,
      "loop_index": 5
    }
  ],
  "final_pr_url": "",
  "final_merge_state": "not_attempted",
  "git_context": {
    "current_branch": "agent/swarm-20261231-79f9381c",
    "target_branch": "main",
    "head_sha": "8584e6e6d5807f90c452d9f0d825c747c7073f57",
    "target_sha": "79f9381cc0b52edbe53c30a87d2e4f90ca51b1fb",
    "ahead_count": 5,
    "behind_count": 0,
    "diverged": false,
    "working_tree_clean_start": true,
    "working_tree_clean_end": true
  },
  "git_actions": [
    {
      "command": [
        "git",
        "rev-parse",
        "--is-inside-work-tree"
      ],
      "command_text": "git rev-parse --is-inside-work-tree",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "true\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "fetch",
        "--all",
        "--prune"
      ],
      "command_text": "git fetch --all --prune",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.226,
      "stdout_tail": "",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "branch",
        "--show-current"
      ],
      "command_text": "git branch --show-current",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "main\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-parse",
        "HEAD"
      ],
      "command_text": "git rev-parse HEAD",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "79f9381cc0b52edbe53c30a87d2e4f90ca51b1fb\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-parse",
        "origin/main"
      ],
      "command_text": "git rev-parse origin/main",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "79f9381cc0b52edbe53c30a87d2e4f90ca51b1fb\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-list",
        "--left-right",
        "--count",
        "HEAD...origin/main"
      ],
      "command_text": "git rev-list --left-right --count HEAD...origin/main",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "0\t0\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "status",
        "--porcelain"
      ],
      "command_text": "git status --porcelain",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.032,
      "stdout_tail": "",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-parse",
        "--is-inside-work-tree"
      ],
      "command_text": "git rev-parse --is-inside-work-tree",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "true\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "fetch",
        "--all",
        "--prune"
      ],
      "command_text": "git fetch --all --prune",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.215,
      "stdout_tail": "",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "branch",
        "--show-current"
      ],
      "command_text": "git branch --show-current",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "main\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-parse",
        "HEAD"
      ],
      "command_text": "git rev-parse HEAD",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "79f9381cc0b52edbe53c30a87d2e4f90ca51b1fb\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-parse",
        "origin/main"
      ],
      "command_text": "git rev-parse origin/main",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "79f9381cc0b52edbe53c30a87d2e4f90ca51b1fb\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-list",
        "--left-right",
        "--count",
        "HEAD...origin/main"
      ],
      "command_text": "git rev-list --left-right --count HEAD...origin/main",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "0\t0\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "status",
        "--porcelain"
      ],
      "command_text": "git status --porcelain",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.003,
      "stdout_tail": "",
      "stderr_tail": ""
    },
    {
      "command": [
        "bash",
        "scripts/agent_hybrid_publish.sh",
        "true",
        "main",
        "/home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_summary.json",
        "/home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_report.md",
        "1",
        "6",
        "20261231-79f9381c",
        "safe_gate",
        "1",
        "true"
      ],
      "command_text": "bash scripts/agent_hybrid_publish.sh true main /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_summary.json /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_report.md 1 6 20261231-79f9381c safe_gate 1 true",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 4.037,
      "stdout_tail": "[agent/swarm-20261231-79f9381c 6b2f8c08] chore(agent): swarm loop 1/6 session 20261231-79f9381c\n 2 files changed, 739 insertions(+), 130 deletions(-)\nCurrent branch agent/swarm-20261231-79f9381c is up to date.\nbranch 'agent/swarm-20261231-79f9381c' set up to track 'origin/agent/swarm-20261231-79f9381c'.\nAGENT_PUBLISH_ACTION=pr_create_failed\nAGENT_PUBLISH_OK=false\nAGENT_PUBLISH_BRANCH=agent/swarm-20261231-79f9381c\nAGENT_PUBLISH_PR_NUMBER=\nAGENT_PUBLISH_PR_URL=\nAGENT_PUBLISH_MERGE_ATTEMPTED=false\nAGENT_PUBLISH_MERGED=false\nAGENT_PUBLISH_MERGE_ATTEMPTS=0\nAGENT_PUBLISH_REBASE_OK=true\nAGENT_PUBLISH_PUSH_OK=true\nAGENT_PUBLISH_MESSAGE=Failed to create PR from rolling branch.\n",
      "stderr_tail": "From https://github.com/55515-code/orchestrator\n * branch              main       -> FETCH_HEAD\nSwitched to a new branch 'agent/swarm-20261231-79f9381c'\nremote: \nremote: Create a pull request for 'agent/swarm-20261231-79f9381c' on GitHub by visiting:        \nremote:      https://github.com/55515-code/orchestrator/pull/new/agent/swarm-20261231-79f9381c        \nremote: \nTo https://github.com/55515-code/orchestrator\n * [new branch]        agent/swarm-20261231-79f9381c -> agent/swarm-20261231-79f9381c\nscripts/agent_hybrid_publish.sh: line 63: /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_summary.json\\: No such file or directory\nscripts/agent_hybrid_publish.sh: line 64: /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_report.md\\: No such file or directory\npull request create failed: GraphQL: GitHub Actions is not permitted to create or approve pull requests (createPullRequest)\n"
    },
    {
      "command": [
        "git",
        "rev-parse",
        "--is-inside-work-tree"
      ],
      "command_text": "git rev-parse --is-inside-work-tree",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "true\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "fetch",
        "--all",
        "--prune"
      ],
      "command_text": "git fetch --all --prune",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.225,
      "stdout_tail": "",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "branch",
        "--show-current"
      ],
      "command_text": "git branch --show-current",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "agent/swarm-20261231-79f9381c\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-parse",
        "HEAD"
      ],
      "command_text": "git rev-parse HEAD",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "6b2f8c0823b5b020c125f0821a5cf0dea8b5f0c3\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-parse",
        "origin/main"
      ],
      "command_text": "git rev-parse origin/main",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "79f9381cc0b52edbe53c30a87d2e4f90ca51b1fb\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-list",
        "--left-right",
        "--count",
        "HEAD...origin/main"
      ],
      "command_text": "git rev-list --left-right --count HEAD...origin/main",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "1\t0\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "status",
        "--porcelain"
      ],
      "command_text": "git status --porcelain",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.004,
      "stdout_tail": "",
      "stderr_tail": ""
    },
    {
      "command": [
        "bash",
        "scripts/agent_hybrid_publish.sh",
        "true",
        "main",
        "/home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_summary.json",
        "/home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_report.md",
        "2",
        "6",
        "20261231-79f9381c",
        "safe_gate",
        "1",
        "true"
      ],
      "command_text": "bash scripts/agent_hybrid_publish.sh true main /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_summary.json /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_report.md 2 6 20261231-79f9381c safe_gate 1 true",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 3.844,
      "stdout_tail": "M\tartifacts/agent-hybrid/agent_report.md\nM\tartifacts/agent-hybrid/agent_summary.json\nYour branch is up to date with 'origin/agent/swarm-20261231-79f9381c'.\n[agent/swarm-20261231-79f9381c e6e5e022] chore(agent): swarm loop 2/6 session 20261231-79f9381c\n 2 files changed, 495 insertions(+), 18 deletions(-)\nCurrent branch agent/swarm-20261231-79f9381c is up to date.\nbranch 'agent/swarm-20261231-79f9381c' set up to track 'origin/agent/swarm-20261231-79f9381c'.\nAGENT_PUBLISH_ACTION=pr_create_failed\nAGENT_PUBLISH_OK=false\nAGENT_PUBLISH_BRANCH=agent/swarm-20261231-79f9381c\nAGENT_PUBLISH_PR_NUMBER=\nAGENT_PUBLISH_PR_URL=\nAGENT_PUBLISH_MERGE_ATTEMPTED=false\nAGENT_PUBLISH_MERGED=false\nAGENT_PUBLISH_MERGE_ATTEMPTS=0\nAGENT_PUBLISH_REBASE_OK=true\nAGENT_PUBLISH_PUSH_OK=true\nAGENT_PUBLISH_MESSAGE=Failed to create PR from rolling branch.\n",
      "stderr_tail": "From https://github.com/55515-code/orchestrator\n * branch              main       -> FETCH_HEAD\nAlready on 'agent/swarm-20261231-79f9381c'\nTo https://github.com/55515-code/orchestrator\n   6b2f8c08..e6e5e022  agent/swarm-20261231-79f9381c -> agent/swarm-20261231-79f9381c\nscripts/agent_hybrid_publish.sh: line 63: /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_summary.json\\: No such file or directory\nscripts/agent_hybrid_publish.sh: line 64: /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_report.md\\: No such file or directory\npull request create failed: GraphQL: GitHub Actions is not permitted to create or approve pull requests (createPullRequest)\n"
    },
    {
      "command": [
        "git",
        "rev-parse",
        "--is-inside-work-tree"
      ],
      "command_text": "git rev-parse --is-inside-work-tree",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "true\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "fetch",
        "--all",
        "--prune"
      ],
      "command_text": "git fetch --all --prune",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.172,
      "stdout_tail": "",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "branch",
        "--show-current"
      ],
      "command_text": "git branch --show-current",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "agent/swarm-20261231-79f9381c\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-parse",
        "HEAD"
      ],
      "command_text": "git rev-parse HEAD",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "e6e5e02253bf842c663ae6a84843e7c91a938168\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-parse",
        "origin/main"
      ],
      "command_text": "git rev-parse origin/main",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "79f9381cc0b52edbe53c30a87d2e4f90ca51b1fb\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-list",
        "--left-right",
        "--count",
        "HEAD...origin/main"
      ],
      "command_text": "git rev-list --left-right --count HEAD...origin/main",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "2\t0\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "status",
        "--porcelain"
      ],
      "command_text": "git status --porcelain",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.004,
      "stdout_tail": "",
      "stderr_tail": ""
    },
    {
      "command": [
        "bash",
        "scripts/agent_hybrid_publish.sh",
        "true",
        "main",
        "/home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_summary.json",
        "/home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_report.md",
        "3",
        "6",
        "20261231-79f9381c",
        "safe_gate",
        "1",
        "true"
      ],
      "command_text": "bash scripts/agent_hybrid_publish.sh true main /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_summary.json /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_report.md 3 6 20261231-79f9381c safe_gate 1 true",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 3.701,
      "stdout_tail": "M\tartifacts/agent-hybrid/agent_report.md\nM\tartifacts/agent-hybrid/agent_summary.json\nYour branch is up to date with 'origin/agent/swarm-20261231-79f9381c'.\n[agent/swarm-20261231-79f9381c c8a09059] chore(agent): swarm loop 3/6 session 20261231-79f9381c\n 2 files changed, 486 insertions(+), 11 deletions(-)\nCurrent branch agent/swarm-20261231-79f9381c is up to date.\nbranch 'agent/swarm-20261231-79f9381c' set up to track 'origin/agent/swarm-20261231-79f9381c'.\nAGENT_PUBLISH_ACTION=pr_create_failed\nAGENT_PUBLISH_OK=false\nAGENT_PUBLISH_BRANCH=agent/swarm-20261231-79f9381c\nAGENT_PUBLISH_PR_NUMBER=\nAGENT_PUBLISH_PR_URL=\nAGENT_PUBLISH_MERGE_ATTEMPTED=false\nAGENT_PUBLISH_MERGED=false\nAGENT_PUBLISH_MERGE_ATTEMPTS=0\nAGENT_PUBLISH_REBASE_OK=true\nAGENT_PUBLISH_PUSH_OK=true\nAGENT_PUBLISH_MESSAGE=Failed to create PR from rolling branch.\n",
      "stderr_tail": "From https://github.com/55515-code/orchestrator\n * branch              main       -> FETCH_HEAD\nAlready on 'agent/swarm-20261231-79f9381c'\nTo https://github.com/55515-code/orchestrator\n   e6e5e022..c8a09059  agent/swarm-20261231-79f9381c -> agent/swarm-20261231-79f9381c\nscripts/agent_hybrid_publish.sh: line 63: /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_summary.json\\: No such file or directory\nscripts/agent_hybrid_publish.sh: line 64: /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_report.md\\: No such file or directory\npull request create failed: GraphQL: GitHub Actions is not permitted to create or approve pull requests (createPullRequest)\n"
    },
    {
      "command": [
        "git",
        "rev-parse",
        "--is-inside-work-tree"
      ],
      "command_text": "git rev-parse --is-inside-work-tree",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "true\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "fetch",
        "--all",
        "--prune"
      ],
      "command_text": "git fetch --all --prune",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.205,
      "stdout_tail": "",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "branch",
        "--show-current"
      ],
      "command_text": "git branch --show-current",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "agent/swarm-20261231-79f9381c\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-parse",
        "HEAD"
      ],
      "command_text": "git rev-parse HEAD",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "c8a09059a129d458e00f90c611e5df418fcadcba\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-parse",
        "origin/main"
      ],
      "command_text": "git rev-parse origin/main",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "79f9381cc0b52edbe53c30a87d2e4f90ca51b1fb\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-list",
        "--left-right",
        "--count",
        "HEAD...origin/main"
      ],
      "command_text": "git rev-list --left-right --count HEAD...origin/main",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "3\t0\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "status",
        "--porcelain"
      ],
      "command_text": "git status --porcelain",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.004,
      "stdout_tail": "",
      "stderr_tail": ""
    },
    {
      "command": [
        "bash",
        "scripts/agent_hybrid_publish.sh",
        "true",
        "main",
        "/home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_summary.json",
        "/home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_report.md",
        "4",
        "6",
        "20261231-79f9381c",
        "safe_gate",
        "1",
        "true"
      ],
      "command_text": "bash scripts/agent_hybrid_publish.sh true main /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_summary.json /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_report.md 4 6 20261231-79f9381c safe_gate 1 true",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 3.477,
      "stdout_tail": "M\tartifacts/agent-hybrid/agent_report.md\nM\tartifacts/agent-hybrid/agent_summary.json\nYour branch is up to date with 'origin/agent/swarm-20261231-79f9381c'.\n[agent/swarm-20261231-79f9381c 879b64cb] chore(agent): swarm loop 4/6 session 20261231-79f9381c\n 2 files changed, 486 insertions(+), 11 deletions(-)\nCurrent branch agent/swarm-20261231-79f9381c is up to date.\nbranch 'agent/swarm-20261231-79f9381c' set up to track 'origin/agent/swarm-20261231-79f9381c'.\nAGENT_PUBLISH_ACTION=pr_create_failed\nAGENT_PUBLISH_OK=false\nAGENT_PUBLISH_BRANCH=agent/swarm-20261231-79f9381c\nAGENT_PUBLISH_PR_NUMBER=\nAGENT_PUBLISH_PR_URL=\nAGENT_PUBLISH_MERGE_ATTEMPTED=false\nAGENT_PUBLISH_MERGED=false\nAGENT_PUBLISH_MERGE_ATTEMPTS=0\nAGENT_PUBLISH_REBASE_OK=true\nAGENT_PUBLISH_PUSH_OK=true\nAGENT_PUBLISH_MESSAGE=Failed to create PR from rolling branch.\n",
      "stderr_tail": "From https://github.com/55515-code/orchestrator\n * branch              main       -> FETCH_HEAD\nAlready on 'agent/swarm-20261231-79f9381c'\nTo https://github.com/55515-code/orchestrator\n   c8a09059..879b64cb  agent/swarm-20261231-79f9381c -> agent/swarm-20261231-79f9381c\nscripts/agent_hybrid_publish.sh: line 63: /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_summary.json\\: No such file or directory\nscripts/agent_hybrid_publish.sh: line 64: /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_report.md\\: No such file or directory\npull request create failed: GraphQL: GitHub Actions is not permitted to create or approve pull requests (createPullRequest)\n"
    },
    {
      "command": [
        "git",
        "rev-parse",
        "--is-inside-work-tree"
      ],
      "command_text": "git rev-parse --is-inside-work-tree",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "true\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "fetch",
        "--all",
        "--prune"
      ],
      "command_text": "git fetch --all --prune",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.203,
      "stdout_tail": "",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "branch",
        "--show-current"
      ],
      "command_text": "git branch --show-current",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "agent/swarm-20261231-79f9381c\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-parse",
        "HEAD"
      ],
      "command_text": "git rev-parse HEAD",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "879b64cba9ca722e16fc19e90404f71d334c9eaa\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-parse",
        "origin/main"
      ],
      "command_text": "git rev-parse origin/main",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "79f9381cc0b52edbe53c30a87d2e4f90ca51b1fb\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-list",
        "--left-right",
        "--count",
        "HEAD...origin/main"
      ],
      "command_text": "git rev-list --left-right --count HEAD...origin/main",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "4\t0\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "status",
        "--porcelain"
      ],
      "command_text": "git status --porcelain",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.004,
      "stdout_tail": "",
      "stderr_tail": ""
    },
    {
      "command": [
        "bash",
        "scripts/agent_hybrid_publish.sh",
        "true",
        "main",
        "/home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_summary.json",
        "/home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_report.md",
        "5",
        "6",
        "20261231-79f9381c",
        "safe_gate",
        "1",
        "true"
      ],
      "command_text": "bash scripts/agent_hybrid_publish.sh true main /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_summary.json /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_report.md 5 6 20261231-79f9381c safe_gate 1 true",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 3.895,
      "stdout_tail": "M\tartifacts/agent-hybrid/agent_report.md\nM\tartifacts/agent-hybrid/agent_summary.json\nYour branch is up to date with 'origin/agent/swarm-20261231-79f9381c'.\n[agent/swarm-20261231-79f9381c 8584e6e6] chore(agent): swarm loop 5/6 session 20261231-79f9381c\n 2 files changed, 486 insertions(+), 11 deletions(-)\nCurrent branch agent/swarm-20261231-79f9381c is up to date.\nbranch 'agent/swarm-20261231-79f9381c' set up to track 'origin/agent/swarm-20261231-79f9381c'.\nAGENT_PUBLISH_ACTION=pr_create_failed\nAGENT_PUBLISH_OK=false\nAGENT_PUBLISH_BRANCH=agent/swarm-20261231-79f9381c\nAGENT_PUBLISH_PR_NUMBER=\nAGENT_PUBLISH_PR_URL=\nAGENT_PUBLISH_MERGE_ATTEMPTED=false\nAGENT_PUBLISH_MERGED=false\nAGENT_PUBLISH_MERGE_ATTEMPTS=0\nAGENT_PUBLISH_REBASE_OK=true\nAGENT_PUBLISH_PUSH_OK=true\nAGENT_PUBLISH_MESSAGE=Failed to create PR from rolling branch.\n",
      "stderr_tail": "From https://github.com/55515-code/orchestrator\n * branch              main       -> FETCH_HEAD\nAlready on 'agent/swarm-20261231-79f9381c'\nTo https://github.com/55515-code/orchestrator\n   879b64cb..8584e6e6  agent/swarm-20261231-79f9381c -> agent/swarm-20261231-79f9381c\nscripts/agent_hybrid_publish.sh: line 63: /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_summary.json\\: No such file or directory\nscripts/agent_hybrid_publish.sh: line 64: /home/runner/work/orchestrator/orchestrator/artifacts/agent-hybrid/agent_report.md\\: No such file or directory\npull request create failed: GraphQL: GitHub Actions is not permitted to create or approve pull requests (createPullRequest)\n"
    },
    {
      "command": [
        "git",
        "rev-parse",
        "--is-inside-work-tree"
      ],
      "command_text": "git rev-parse --is-inside-work-tree",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "true\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "fetch",
        "--all",
        "--prune"
      ],
      "command_text": "git fetch --all --prune",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.281,
      "stdout_tail": "",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "branch",
        "--show-current"
      ],
      "command_text": "git branch --show-current",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "agent/swarm-20261231-79f9381c\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-parse",
        "HEAD"
      ],
      "command_text": "git rev-parse HEAD",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "8584e6e6d5807f90c452d9f0d825c747c7073f57\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-parse",
        "origin/main"
      ],
      "command_text": "git rev-parse origin/main",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.001,
      "stdout_tail": "79f9381cc0b52edbe53c30a87d2e4f90ca51b1fb\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "rev-list",
        "--left-right",
        "--count",
        "HEAD...origin/main"
      ],
      "command_text": "git rev-list --left-right --count HEAD...origin/main",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.002,
      "stdout_tail": "5\t0\n",
      "stderr_tail": ""
    },
    {
      "command": [
        "git",
        "status",
        "--porcelain"
      ],
      "command_text": "git status --porcelain",
      "return_code": 0,
      "ok": true,
      "duration_seconds": 0.004,
      "stdout_tail": "",
      "stderr_tail": ""
    }
  ]
}
```
