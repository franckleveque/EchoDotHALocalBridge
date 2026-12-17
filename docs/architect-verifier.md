Here is the complete OpenCode v1 multi-agent harness using one single-goal skill and one single-goal agent per concern, with `.opencode/opencode.json` (no em-dashes, no v2-only keys).

### 1. Complete File Layout

```text
.opencode/
  opencode.json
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

```

---

### 2. `.opencode/opencode.json`

```json
{
  "$schema": "https://opencode.ai/config.json",
  "agent": {
    "arch-runner": {
      "description": "Runs one single-goal checker at a time and calls the matching single-goal fixer on failures",
      "tools": {
        "write": false,
        "edit": false,
        "bash": true
      },
      "prompt": "Run one checker at a time on the target symbol or file. When a check fails or is misclassified, call only the matching fixer on that exact target, then re-run the checker once to confirm."
    },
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
    }
  }
}

```

---

### 3. Single-Goal Skills (`SKILL.md`)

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

---

### 4. Setup & Verification Steps

1. **Write Config and Skill Files:** 1 min.
Create `.opencode/opencode.json` and the eight `.opencode/skills/<name>/SKILL.md` files listed above, and remove `.opencode/opencode.jsonc` if present.
*Verification:* Each of the eight skill folders contains a `SKILL.md` file and `.opencode/opencode.json` exists.


2. **Validate JSON Syntax:** 1 min.
Run `python3 -m json.tool .opencode/opencode.json` from the repository root.
*Verification:* The command exits with status `0` and outputs valid JSON without syntax or trailing-comma errors.


3. **Test One Checker and Fixer Cycle:** 2 min.
Run `ddd-role-checker` on one class, invoke `ddd-role-fixer` if it returns `Misclassified`, and run `ddd-role-checker` again.
*Verification:* The fixer edits only the target class and the second checker run reports `Verified` with line proof.

### 5. Launch full audit.
use the arch-runner agent and prompt
Scan all Python files in src/ (ignoring tests, build, and virtualenvs). Process one file at a time through ddd-role-checker, hexagonal-role-checker, solid-checker, and demeter-checker, invoking only the matching fixer on each failure and re-running that checker once before moving to the next file.
