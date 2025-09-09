# Tasks: Display User's City and Country via Shortcode

**Input**: Design documents from `/specs/001-build-a-simple/`
**Prerequisites**: plan.md (required)

## Execution Flow (main)
```
1. Load plan.md from feature directory
2. Generate tasks by category:
   → Setup: plugin structure, dependencies
   → Tests: shortcode output, fallback, no data storage
   → Core: shortcode logic, geolocation, fallback
   → Polish: docs, performance, manual test
3. Apply task rules:
   → Different files = mark [P] for parallel
   → Same file = sequential (no [P])
   → Tests before implementation (TDD)
4. Number tasks sequentially (T001, T002...)
5. Create parallel execution examples
6. Validate task completeness
7. Return: SUCCESS (tasks ready for execution)
```

## Phase 3.1: Setup
- [ ] T001 Create plugin directory structure in `my-city-plugin/` with `/admin`, `/public`, `/includes`, and main file `my-city-plugin.php`
- [ ] T002 [P] Add plugin header and version to `my-city-plugin/my-city-plugin.php`
- [ ] T003 [P] Add `class-my-city-plugin-admin.php` in `my-city-plugin/admin/` and `class-my-city-plugin-public.php` in `my-city-plugin/public/`
- [ ] T004 [P] Add `class-my-city-plugin-shortcode.php` in `my-city-plugin/includes/`
- [ ] T005 [P] Add `my-city-plugin-public.css` in `my-city-plugin/public/css/`

## Phase 3.2: Tests First (TDD)
- [ ] T006 Create `tests/shortcode-output.test.php` to test that [my_city] outputs city/country when available
- [ ] T007 [P] Create `tests/shortcode-fallback.test.php` to test fallback message when location is unavailable
- [ ] T008 [P] Create `tests/no-data-storage.test.php` to test that no user location data is stored

## Phase 3.3: Core Implementation
- [ ] T009 Implement `add_shortcode()` for [my_city] in `my-city-plugin/includes/class-my-city-plugin-shortcode.php`
- [ ] T010 Implement geolocation logic (browser API, fallback to IP) in `my-city-plugin/public/class-my-city-plugin-public.php`
- [ ] T011 Implement fallback message logic in `my-city-plugin/includes/class-my-city-plugin-shortcode.php`
- [ ] T012 [P] Enqueue CSS with `wp_enqueue_style()` in `my-city-plugin/public/class-my-city-plugin-public.php`
- [ ] T013 [P] Ensure no user location data is stored anywhere in the plugin

## Phase 3.4: Polish
- [ ] T014 [P] Add documentation to `my-city-plugin/README.md` and update plugin header
- [ ] T015 [P] Manual browser test for geolocation and fallback
- [ ] T016 [P] Performance check: ensure no noticeable page load impact

## Dependencies
- Setup (T001-T005) before tests (T006-T008)
- Tests (T006-T008) before implementation (T009-T013)
- Implementation before polish (T014-T016)
- [P] tasks can be run in parallel if in different files

## Parallel Example
```
# Launch T002-T005 together after T001:
Task: "Add plugin header and version to my-city-plugin/my-city-plugin.php"
Task: "Add class-my-city-plugin-admin.php in my-city-plugin/admin/ and class-my-city-plugin-public.php in my-city-plugin/public/"
Task: "Add class-my-city-plugin-shortcode.php in my-city-plugin/includes/"
Task: "Add my-city-plugin-public.css in my-city-plugin/public/css/"

# Launch T007-T008 together after T006:
Task: "Create tests/shortcode-fallback.test.php"
Task: "Create tests/no-data-storage.test.php"
```

## Validation Checklist
- [ ] All tests come before implementation
- [ ] Parallel tasks are independent
- [ ] Each task specifies exact file path
- [ ] No [P] task modifies the same file as another [P] task
