# Copilot Instructions for AI Coding Agents

## Project Overview
This repo uses a Spec-Driven Development workflow for WordPress plugin features. Each feature is managed in its own branch and tracked in `/specs/<feature>/` with:
- `spec.md`: Feature specification (user/business requirements)
- `plan.md`: Technical plan (architecture, structure, constraints)
- `tasks.md`: Numbered, dependency-ordered implementation tasks
- Other docs: `research.md`, `data-model.md`, `contracts/`, `quickstart.md`

## Plugin Structure
- Each plugin lives in its own directory (e.g., `my-city-plugin/`)
- Boilerplate: `admin/`, `public/`, `includes/`, `public/css/`, `tests/`
- Main file: `my-city-plugin.php` (WordPress header, loads components)
- Shortcodes: Register via `add_shortcode()` in `includes/`
- Assets: Enqueue CSS/JS via `wp_enqueue_style()`/`wp_enqueue_script()` in `public/`
- No user data is stored (privacy by design)

## Workflows
- **Start a feature:** Use `/specs/<feature>/spec.md` and `/plan.md` as the source of truth
- **Implement:** Follow `tasks.md` strictly; do not skip tests-first (TDD)
- **Testing:** Place test stubs in `tests/` (PHPUnit or similar)
- **Manual steps:** See `README.md` in each plugin for install/use
- **Uninstall:** Use `uninstall.php` for cleanup (if needed)

## Conventions & Patterns
- Use WordPress best practices for plugin structure and hooks
- Keep admin and public logic separate
- All code must be safe for both logged-in and anonymous users
- Fallback gracefully if geolocation or other features are unavailable
- Do not introduce persistent storage unless explicitly required in the spec
- Use clear, actionable commit messages referencing task IDs (e.g., `T009: Implement shortcode logic`)

## Example: Shortcode Registration
```php
// In includes/class-my-city-plugin-shortcode.php
add_shortcode('my_city', [__CLASS__, 'shortcode_callback']);
```

## Key Files/Dirs
- `.github/prompts/`: SDD prompt instructions for Copilot/AI
- `my-city-plugin/`: Example plugin (see structure)
- `specs/`: Feature specs, plans, and tasks

---
If you are unsure about a workflow or pattern, check the relevant `spec.md`, `plan.md`, or `README.md` before proceeding.
