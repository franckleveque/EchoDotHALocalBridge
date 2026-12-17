Here is the complete setup in one place. Create these exact files in your repository root, then run the prompt inside the OpenCode interface.

### 1. Directory Structure to Create

```text
.opencode/
  opencode.json
  mode/
    arch-runner.md
  skills/
    verify-ddd-role/
      SKILL.md
    fix-ddd-role/
      SKILL.md
    verify-hexagonal-role/
      SKILL.md
    fix-hexagonal-role/
      SKILL.md
    verify-solid-principle/
      SKILL.md
    fix-solid-principle/
      SKILL.md
    verify-demeter-law/
      SKILL.md
    fix-demeter-law/
      SKILL.md
    verify-unit-tests/
      SKILL.md
    fix-unit-tests/
      SKILL.md

```

### 2. Primary Agent File: `.opencode/mode/arch-runner.md`

```markdown
---
description: Primary coordinator that runs single-goal checkers and fixers across the full repository
tools:
  write: false
  edit: false
  bash: true
---

Find all Python files under src/ (ignoring tests, build, and virtualenvs).
For each file, run these agents one at a time:
1. ddd-role-checker -> on Misclassified, run ddd-role-fixer, then re-run ddd-role-checker once.
2. hexagonal-role-checker -> on Misclassified, run hexagonal-role-fixer, then re-run hexagonal-role-checker once.
3. solid-checker -> on Fail, run solid-fixer, then re-run solid-checker once.
4. demeter-checker -> on Fail, run demeter-fixer, then re-run demeter-checker once.

For unit test files under tests/, run:
5. unit-test-verifier -> on Fail, run unit-test-fixer, then re-run unit-test-verifier once.

```

### 3. Config File: `.opencode/opencode.json`

```json
{
  "$schema": "https://opencode.ai/config.json",
  "agent": {
    "ddd-role-checker": {
      "description": "Classifies a Python class by DDD construct and checks whether it matches its claimed role using line numbers",
      "tools": {
        "write": false,
        "edit": false,
        "bash": false
      },
      "prompt": "Read .opencode/skills/verify-ddd-role/SKILL.md and follow it strictly."
    },
    "ddd-role-fixer": {
      "description": "Applies only the change needed so a Python class matches its DDD classification",
      "tools": {
        "write": true,
        "edit": true,
        "bash": false
      },
      "prompt": "Read .opencode/skills/fix-ddd-role/SKILL.md and follow it strictly."
    },
    "hexagonal-role-checker": {
      "description": "Classifies a Python symbol by Hexagonal role and checks whether it matches its claimed role using line numbers",
      "tools": {
        "write": false,
        "edit": false,
        "bash": false
      },
      "prompt": "Read .opencode/skills/verify-hexagonal-role/SKILL.md and follow it strictly."
    },
    "hexagonal-role-fixer": {
      "description": "Applies only the change or move needed so a Python symbol matches its Hexagonal role",
      "tools": {
        "write": true,
        "edit": true,
        "bash": true
      },
      "prompt": "Read .opencode/skills/fix-hexagonal-role/SKILL.md and follow it strictly."
    },
    "solid-checker": {
      "description": "Checks only one requested SOLID principle on a target symbol using line numbers",
      "tools": {
        "write": false,
        "edit": false,
        "bash": false
      },
      "prompt": "Read .opencode/skills/verify-solid-principle/SKILL.md and follow it strictly."
    },
    "solid-fixer": {
      "description": "Applies only the minimal refactor for one reported SOLID violation on a target symbol",
      "tools": {
        "write": true,
        "edit": true,
        "bash": false
      },
      "prompt": "Read .opencode/skills/fix-solid-principle/SKILL.md and follow it strictly."
    },
    "demeter-checker": {
      "description": "Checks only Law of Demeter attribute and call chains using line numbers",
      "tools": {
        "write": false,
        "edit": false,
        "bash": false
      },
      "prompt": "Read .opencode/skills/verify-demeter-law/SKILL.md and follow it strictly."
    },
    "demeter-fixer": {
      "description": "Rewrites only the reported Law of Demeter chain on the target line",
      "tools": {
        "write": true,
        "edit": true,
        "bash": false
      },
      "prompt": "Read .opencode/skills/fix-demeter-law/SKILL.md and follow it strictly."
    },
    "unit-test-verifier": {
      "description": "Checks whether unit tests target real behavior, avoid tautologies or mocks of target code, assert outcomes/errors, and follow BDD style",
      "tools": {
        "write": false,
        "edit": false,
        "bash": false
      },
      "prompt": "Read .opencode/skills/verify-unit-tests/SKILL.md and follow it strictly."
    },
    "unit-test-fixer": {
      "description": "Removes tautological or mocked-away tests and rewrites tests in BDD style asserting behavior and errors",
      "tools": {
        "write": true,
        "edit": true,
        "bash": false
      },
      "prompt": "Read .opencode/skills/fix-unit-tests/SKILL.md and follow it strictly."
    }
  }
}

```

### 4. Skill Files (`SKILL.md`)

#### `.opencode/skills/verify-ddd-role/SKILL.md`

```markdown
---
name: verify-ddd-role
description: Classify a Python class by its actual DDD construct and check whether it matches its claimed role using line evidence.
---

# Classify and Verify DDD Role Only

1. Read the target class with line numbers.
2. Assign one Classification based on observed code:
   - Value Object: immutable fields (such as frozen=True on a dataclass with no mutable list, dict, or set fields), equality by value, and validation in __post_init__ or __init__.
   - Entity: explicit identity attribute or key, state changes via methods, and not relying on object memory identity alone.
   - Aggregate Root: consistency boundary, invariant enforcement on state transitions, and no exposed mutable internal collections for outside mutation.
   - Domain Service: stateless domain operation coordinating multiple domain objects.
   - Other / Non-DDD: data bag/DTO, CRUD wrapper, or anemic model lacking DDD traits.
3. Compare Classification against the class's claimed role and output only:
   - Symbol: ClassName (file.py:line)
   - Classification: [Value Object | Entity | Aggregate Root | Domain Service | Other / Non-DDD]
   - Verdict: [Verified | Misclassified]
   - Proof: exact line numbers for the checked traits or missing checks.

```

#### `.opencode/skills/fix-ddd-role/SKILL.md`

```markdown
---
name: fix-ddd-role
description: Apply only the change needed so a Python class matches its DDD classification.
---

# Fix DDD Role Only

1. Edit only the target class based on its DDD classification and reported mismatch.
2. Apply only the DDD structural fix:
   - Value Object: enforce immutability (such as frozen=True on a dataclass without mutable collections) and validate values on construction.
   - Entity: ensure explicit identity and state changes through methods rather than external mutation.
   - Aggregate Root: enforce consistency invariants on state transitions and protect internal collections from external mutation.
   - Domain Service: keep stateless domain logic without mutating instance state across calls.
   - Other / Non-DDD: remove false DDD claims or extract real domain behavior.
3. Output only:
   - Symbol: ClassName (file.py:line)
   - DDD Role: [Value Object | Entity | Aggregate Root | Domain Service | Other / Non-DDD]
   - Change: exact edit applied.

```

#### `.opencode/skills/verify-hexagonal-role/SKILL.md`

```markdown
---
name: verify-hexagonal-role
description: Classify a Python class or module by its actual Hexagonal role and check whether it matches its claimed role using line evidence.
---

# Classify and Verify Hexagonal Role Only

1. Read the target class or module with line numbers.
2. Assign one Classification based on observed code:
   - Domain Core: business rules and domain models with no framework, database, HTTP, or transport dependencies.
   - Application Service: coordinates use cases and ports without embedding transport protocol details or raw external I/O.
   - Port: abstract interface (typing.Protocol or abc.ABC) defining a boundary contract used by adapters or application code.
   - Adapter: concrete implementation translating between external systems (HTTP, CLI, DB, queue, SDK) and ports or domain logic.
   - Other / Non-Hexagonal: unscoped helper, glue code, or mixed module lacking a clear Hexagonal role.
3. Compare Classification against the symbol's claimed role and output only:
   - Symbol: SymbolName (file.py:line)
   - Classification: [Domain Core | Application Service | Port | Adapter | Other / Non-Hexagonal]
   - Verdict: [Verified | Misclassified]
   - Proof: exact line numbers for the checked traits or missing checks.

```

#### `.opencode/skills/fix-hexagonal-role/SKILL.md`

```markdown
---
name: fix-hexagonal-role
description: Apply only the change or move needed so a Python symbol matches its Hexagonal role.
---

# Fix Hexagonal Role Only

1. Edit or move only the target symbol based on its Hexagonal classification and reported mismatch.
2. Apply only the Hexagonal placement or dependency fix:
   - Domain Core: remove framework, DB, HTTP, or transport imports/calls so only pure domain logic remains.
   - Application Service: keep workflow orchestration and port calls without raw transport or persistence details.
   - Port: keep only abstract contract definitions (Protocol or ABC) with domain types.
   - Adapter: isolate external I/O, serialization, or framework translation behind a port.
   - Other / Non-Hexagonal: separate mixed concerns or relocate non-hexagonal glue out of core layers.
3. Output only:
   - Symbol: SymbolName (file.py:line)
   - Target Role: [Domain Core | Application Service | Port | Adapter | Other / Non-Hexagonal]
   - Change: exact edit or move applied.

```

#### `.opencode/skills/verify-solid-principle/SKILL.md`

```markdown
---
name: verify-solid-principle
description: Verify only one specified SOLID principle (SRP, OCP, LSP, ISP, or DIP) on a target Python class, function, or interface.
---

# Verify One SOLID Principle Only

1. Identify the single SOLID principle requested (SRP, OCP, LSP, ISP, or DIP) and read the target symbol with line numbers.
2. Check only that single principle against the symbol's actual code.
3. Output only:
   - Principle: [SRP | OCP | LSP | ISP | DIP]
   - Symbol: SymbolName (file.py:line)
   - Verdict: [Pass | Fail]
   - Proof: exact line numbers and observed code behavior.

```

#### `.opencode/skills/fix-solid-principle/SKILL.md`

```markdown
---
name: fix-solid-principle
description: Apply only the minimal refactor to fix one reported SOLID violation (SRP, OCP, LSP, ISP, or DIP) on a target Python symbol.
---

# Fix One SOLID Principle Only

1. Edit only the target symbol for the single SOLID principle named in the finding (SRP, OCP, LSP, ISP, or DIP).
2. Apply only that specific refactor:
   - SRP: extract cohesive unit or separate mixed responsibilities.
   - OCP: replace concrete type branching with polymorphic dispatch or a port/strategy.
   - LSP: preserve base contract, exceptions, and pre/postconditions.
   - ISP: split oversized Protocol or ABC into narrow interfaces.
   - DIP: inject abstractions instead of instantiating concrete dependencies inside business logic.
3. Output only:
   - Principle: [SRP | OCP | LSP | ISP | DIP]
   - Symbol: SymbolName (file.py:line)
   - Change: exact refactor applied.

```

#### `.opencode/skills/verify-demeter-law/SKILL.md`

```markdown
---
name: verify-demeter-law
description: Verify only whether expressions in a target Python file or function respect the Law of Demeter without reaching through collaborators.
---

# Verify Law of Demeter Only

1. Inspect expressions in the target scope and record exact line numbers for attribute and call chains.
2. Flag only expressions that reach through an intermediate object to access attributes or call methods on nested objects (a.b.c or a.b().c()), excluding direct self/local calls.
3. Output only:
   - Location: file.py:line
   - Chain: exact expression
   - Verdict: [Pass | Fail]
   - Proof: why the chain crosses beyond an immediate collaborator.

```

#### `.opencode/skills/fix-demeter-law/SKILL.md`

```markdown
---
name: fix-demeter-law
description: Rewrite only a single Law of Demeter call or attribute chain in Python so code talks only to immediate collaborators.
---

# Fix Law of Demeter Only

1. Edit only the reported line or expression in the target file.
2. Replace nested reach-through chains (a.b.c or a.b().c()) with a method or property on the immediate collaborator, keeping edits strictly scoped to that chain.
3. Output only:
   - Location: file.py:line
   - Change: before and after expression.

```

#### `.opencode/skills/verify-unit-tests/SKILL.md`

```markdown
---
name: verify-unit-tests
description: Verify whether Python unit tests cover real target behavior and edge cases, assert outcomes or errors instead of implementation details, and use BDD style.
---

# Verify Unit Tests Only

1. Read the target test file and the corresponding production code with line numbers.
2. Check only these unit test criteria:
   - Behavior and Functional Need: test corresponds to real behavior and edge cases in the target code (flag tautological tests, over-mocked tests that mock away the target under test, or tests for unrelated code).
   - Outcome and Error Assertions: assertions verify return values, state outcomes, or raised exceptions rather than internal call counts, private attributes, or implementation details.
   - BDD Structure: tests express clear Given / When / Then (or describe / it style) setup, action, and expected outcome or error.
3. Output only:
   - Symbol: test function or block name (test_file.py:line)
   - Verdict: [Pass | Fail]
   - Proof: exact line numbers and observed test behavior.

```

#### `.opencode/skills/fix-unit-tests/SKILL.md`

```markdown
---
name: fix-unit-tests
description: Remove tautological, over-mocked, or unrelated tests and rewrite remaining tests in BDD style asserting outcomes and error handling.
---

# Fix Unit Tests Only

1. Edit only the reported test file for the failed test items.
2. Apply only these fixes:
   - Remove tests that are tautological, mock away the target code's actual logic, or cover unrelated behavior.
   - Keep and rewrite tests in BDD style (clear Given / When / Then comments or blocks) covering real functional behavior and edge cases.
   - Assert actual outcomes and error handling rather than implementation details.
3. Output only a brief summary of what was removed or fixed, followed by the updated test code.

```

### 5. Setup and Execution Steps in the OpenCode Interface

1. **Create All Files and Validate JSON:** 2 min.
Create `.opencode/opencode.json`, `.opencode/mode/arch-runner.md`, and all ten `SKILL.md` files above, then run `python3 -m json.tool .opencode/opencode.json` in your shell to verify valid JSON.
*Verification:* `python3 -m json.tool .opencode/opencode.json` exits with status 0 and prints formatted JSON with no errors.


2. **Select arch-runner via Tab in the OpenCode Interface:** 15 sec.
In the OpenCode interface, press **Tab** until `arch-runner` is active in the prompt bar.
*Verification:* The prompt bar shows `arch-runner` as the active agent.


3. **Paste and Send the Full Repository Prompt:** 10 sec.
Paste this prompt into the OpenCode input box and press **Enter**:

```text
Scan all Python files in src/ (ignoring tests, build, and virtualenvs). Process one file at a time through ddd-role-checker, hexagonal-role-checker, solid-checker, and demeter-checker, invoking only the matching fixer on each failure and re-running that checker once before moving to the next file. Then scan all Python test files in tests/ one file at a time through unit-test-verifier, invoking unit-test-fixer on each Fail and re-running unit-test-verifier once.

```

*Verification:* OpenCode begins listing files in `src/` and invoking the checker and fixer subagents one file at a time.


### Sources

* OpenCode Configuration Reference: [https://opencode.ai/docs/config/](https://opencode.ai/docs/config/)
* OpenCode Skills Documentation: [https://opencode.ai/docs/skills/](https://opencode.ai/docs/skills/)
* OpenCode Migrate from V1 Documentation: [https://opencode.ai/docs/migrate-v1/](https://opencode.ai/docs/migrate-v1/)
* OpenCode TUI Documentation: [https://opencode.ai/docs/cli/tui/](https://opencode.ai/docs/cli/tui/)

In the OpenCode interface with **`arch-runner`** selected via **Tab**, paste and send this exact prompt to verify and fix your unit tests:

```text
Find all Python test files under tests/ (excluding virtualenvs and build folders). Process one test file at a time against its target code in src/ using unit-test-verifier. For each Fail, invoke unit-test-fixer on that test file to remove tautological, over-mocked, or unrelated tests and rewrite remaining tests in BDD style asserting outcomes and errors, then re-run unit-test-verifier once before moving to the next test file.

```

### Steps Inside the OpenCode Interface

1. **Select arch-runner:** 10 sec.
Press **Tab** in the OpenCode prompt bar until `arch-runner` is active.
*Verification:* The prompt bar displays `arch-runner` as the active agent.


2. **Send the Test Audit Prompt:** 10 sec.
Paste the prompt above into the OpenCode input box and press **Enter**.
*Verification:* OpenCode reads files under `tests/` and calls `unit-test-verifier` and `unit-test-fixer` one file at a time.


3. **Review the Output and Diff:** 1 min.
Check each fixer output summary and rewritten test block, then run `git diff tests/` in your shell if needed.
*Verification:* Failed tests are cleaned up or rewritten in BDD style with assertions on behavior and errors.


### Sources

* OpenCode TUI Documentation: [https://opencode.ai/docs/cli/tui/](https://opencode.ai/docs/cli/tui/)
* OpenCode Skills Documentation: [https://opencode.ai/docs/skills/](https://opencode.ai/docs/skills/)
* Pytest Documentation: [https://docs.pytest.org/en/stable/](https://docs.pytest.org/en/stable/)
