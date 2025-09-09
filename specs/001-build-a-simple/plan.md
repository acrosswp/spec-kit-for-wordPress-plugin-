
# Implementation Plan: Display User's City and Country via Shortcode

**Branch**: `001-build-a-simple` | **Date**: 9 September 2025 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-build-a-simple/spec.md`

## Execution Flow (/plan command scope)
```
1. Load feature spec from Input path
   → If not found: ERROR "No feature spec at {path}"
2. Fill Technical Context (scan for NEEDS CLARIFICATION)
   → Detect Project Type from context (web=frontend+backend, mobile=app+api)
   → Set Structure Decision based on project type
3. Evaluate Constitution Check section below
   → If violations exist: Document in Complexity Tracking
   → If no justification possible: ERROR "Simplify approach first"
   → Update Progress Tracking: Initial Constitution Check
4. Execute Phase 0 → research.md
   → If NEEDS CLARIFICATION remain: ERROR "Resolve unknowns"
5. Execute Phase 1 → contracts, data-model.md, quickstart.md, agent-specific template file (e.g., `CLAUDE.md` for Claude Code, `.github/copilot-instructions.md` for GitHub Copilot, or `GEMINI.md` for Gemini CLI).
6. Re-evaluate Constitution Check section
   → If new violations: Refactor design, return to Phase 1
   → Update Progress Tracking: Post-Design Constitution Check
7. Plan Phase 2 → Describe task generation approach (DO NOT create tasks.md)
8. STOP - Ready for /tasks command
```

**IMPORTANT**: The /plan command STOPS at step 7. Phases 2-4 are executed by other commands:
- Phase 2: /tasks command creates tasks.md
- Phase 3-4: Implementation execution (manual or via tools)

## Summary
This feature delivers a WordPress plugin that provides a shortcode, [my_city], which displays the user's city and country on any post or page. The plugin will use WordPress best practices, including a boilerplate structure with `/admin` and `/public` directories, and will utilize the `add_shortcode()` and `wp_enqueue_style()` functions for extensibility and maintainability. User location will be determined via browser geolocation (with fallback to IP-based lookup if needed), and no location data will be stored.

## Technical Context
**Language/Version**: PHP 7.4+ (WordPress standard)
**Primary Dependencies**: WordPress core, browser geolocation API, optional IP geolocation service (for fallback)
**Storage**: N/A (no persistent storage of user location)
**Testing**: WordPress unit/integration tests, manual browser testing
**Target Platform**: WordPress 5.0+, all major browsers
**Project Type**: single (WordPress plugin)
**Performance Goals**: No noticeable impact on page load; geolocation lookup < 1s typical
**Constraints**: No user data storage; must work for logged-in and anonymous users; must degrade gracefully if location unavailable
**Scale/Scope**: Any WordPress site, any number of users

## Constitution Check
*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*


**Simplicity**:
- Projects: 1 (plugin only)
- Using WordPress core APIs directly (add_shortcode, wp_enqueue_style)
- No custom data models or unnecessary patterns

**Architecture**:
- Plugin is self-contained, no external libraries required
- Follows WordPress plugin boilerplate: `/admin` for admin logic, `/public` for frontend logic

**Testing (NON-NEGOTIABLE)**:
- RED-GREEN-Refactor cycle enforced (tests before implementation)
- WordPress test suite for plugin
- Manual browser testing for geolocation

**Observability**:
- Error handling for geolocation failures
- No logging of user data

**Versioning**:
- Version number in plugin header (semantic versioning)
- BUILD increments on every change
- No breaking changes expected

## Project Structure

### Documentation (this feature)
```
specs/[###-feature]/
├── plan.md              # This file (/plan command output)
├── research.md          # Phase 0 output (/plan command)
├── data-model.md        # Phase 1 output (/plan command)
├── quickstart.md        # Phase 1 output (/plan command)
├── contracts/           # Phase 1 output (/plan command)
└── tasks.md             # Phase 2 output (/tasks command - NOT created by /plan)
```

tests/
ios/ or android/

### Source Code (plugin root)
```
my-city-plugin/
├── my-city-plugin.php         # Main plugin file
├── admin/
│   └── class-my-city-plugin-admin.php
├── public/
│   ├── class-my-city-plugin-public.php
│   └── css/
│       └── my-city-plugin-public.css
├── includes/
│   └── class-my-city-plugin-shortcode.php
└── uninstall.php
```

**Structure Decision**: WordPress plugin boilerplate with /admin and /public directories


## Phase 0: Outline & Research
**Unknowns/Clarifications:**
- What message should be shown if user denies location access? (Fallback message recommended)
- How to handle users behind VPNs/proxies? (Show fallback if city/country cannot be determined)
- Expected behavior for bots/crawlers? (Show fallback or nothing)

**Research Tasks:**
- Research best practices for WordPress shortcodes and geolocation
- Research privacy and security for displaying user location
- Research graceful degradation for geolocation failures

**Findings (to be consolidated in research.md):**
- Use `add_shortcode()` for shortcode registration
- Use `wp_enqueue_style()` for CSS
- Use browser geolocation API with fallback to IP-based lookup
- Never store user location data
- Always show a clear fallback message if location is unavailable


## Phase 1: Design & Contracts
*Prerequisites: research.md complete*

1. **Extract entities from feature spec** → `data-model.md`:
   - Entity: User Location (city, country, accuracy, availability)
   - No persistent storage or relationships

2. **Generate contracts**:
   - Shortcode contract: [my_city] outputs city and country or fallback message
   - CSS contract: Styles for output must be enqueued via `wp_enqueue_style()`

3. **Generate contract tests**:
   - Test: Shortcode outputs correct city/country when available
   - Test: Shortcode outputs fallback when unavailable
   - Test: No user data is stored

4. **Extract test scenarios** from user stories:
   - User sees city/country if available
   - User sees fallback if not available
   - No data stored

5. **Update agent file incrementally** (O(1) operation):
   - Run `/scripts/update-agent-context.sh copilot`

**Output**: data-model.md, /contracts/*, failing tests, quickstart.md, agent-specific file

## Phase 2: Task Planning Approach
*This section describes what the /tasks command will do - DO NOT execute during /plan*


**Task Generation Strategy**:
- Load `/templates/tasks-template.md` as base
- Generate tasks from Phase 1 design docs (contracts, data model, quickstart)
- Each contract → contract test task [P]
- Each entity → model creation task [P]
- Each user story → integration test task
- Implementation tasks to make tests pass

**Ordering Strategy**:
- TDD order: Tests before implementation
- Dependency order: Shortcode logic before UI before admin
- Mark [P] for parallel execution (independent files)

**Estimated Output**: 20-30 numbered, ordered tasks in tasks.md

**IMPORTANT**: This phase is executed by the /tasks command, NOT by /plan

## Phase 3+: Future Implementation
*These phases are beyond the scope of the /plan command*

**Phase 3**: Task execution (/tasks command creates tasks.md)
**Phase 4**: Implementation (execute tasks.md following constitutional principles)
**Phase 5**: Validation (run tests, execute quickstart.md, performance validation)

## Complexity Tracking
*Fill ONLY if Constitution Check has violations that must be justified*

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |


## Progress Tracking
*This checklist is updated during execution flow*


**Phase Status**:
- [ ] Phase 0: Research complete (/plan command)
- [ ] Phase 1: Design complete (/plan command)
- [ ] Phase 2: Task planning complete (/plan command - describe approach only)
- [ ] Phase 3: Tasks generated (/tasks command)
- [ ] Phase 4: Implementation complete
- [ ] Phase 5: Validation passed

**Gate Status**:
- [ ] Initial Constitution Check: PASS
- [ ] Post-Design Constitution Check: PASS
- [ ] All NEEDS CLARIFICATION resolved
- [ ] Complexity deviations documented

---
*Based on Constitution v2.1.1 - See `/memory/constitution.md`*
