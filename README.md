# claude-skill-laravel-tdd-plus

![hero](assets/hero.png)

![License: MIT](https://img.shields.io/badge/license-MIT-blue) ![Works with Claude Code](https://img.shields.io/badge/works%20with-Claude%20Code-orange) ![Skill v1.0](https://img.shields.io/badge/skill-v1.0-blue) ![Laravel](https://img.shields.io/badge/Laravel-TDD-orange)

> **Built on [affaan-m/ECC](https://github.com/affaan-m/ECC)** by @affaan-m (239,016 stars, MIT). All credit for the original idea to them. This fork improves and repackages it; upstream license preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).

**A Claude Code skill that makes Laravel changes through a disciplined red, green, refactor TDD workflow.**

## 🎯 Why

For Laravel developers using Claude Code on features, bugs, endpoints, Artisan commands, Eloquent models, events, mails, HTTP integrations, and Inertia responses.

It keeps tests focused on observable behavior instead of internal implementation.

It guides PHPUnit or Pest consistently, with factories, database isolation, fakes, authorization, validation, and side-effect checks.

It fits into an existing Laravel workflow. Install it once, then let Claude Code apply the same testing discipline to each relevant change.

## ⚡ Install

```bash
mkdir -p ~/.claude/skills/laravel-tdd-plus && curl -fsSL https://raw.githubusercontent.com/YOUR_GITHUB_USERNAME/claude-skill-laravel-tdd-plus/main/skill/SKILL.md -o ~/.claude/skills/laravel-tdd-plus/SKILL.md
```

Restart Claude Code, or begin a new session after installing.

## 🧪 Usage

Ask Claude Code to build a Laravel behavior using TDD:

```text
Add an authenticated POST /api/projects endpoint. Use the laravel-tdd-plus skill.
Guests must receive 401. Persist the project and return 201 with its name.
```

Expected result:

```text
1. Claude identifies success, guest, validation, and persistence cases.
2. It writes a failing feature test first.
3. It runs the targeted test:
   php artisan test --filter=StoreProjectTest
4. It implements the minimum route, validation, and controller behavior.
5. It reruns the affected test and relevant suite.
```

The skill chooses Pest for new tests when the project already uses Pest, and follows PHPUnit where that is the established convention. It does not mix both styles in one file.

## 🔁 Core rules

1. Start with observable behavior and edge cases.
2. Make the test fail for the correct reason.
3. Run the smallest relevant test before and after implementation.
4. Implement only enough to pass.
5. Refactor without changing behavior.
6. Test authorization, validation, persistence, and side effects when applicable.
7. Keep tests deterministic, independent, and isolated from development or production databases.

For database work, the skill defaults to `RefreshDatabase` and recommends an isolated `testing` environment, including SQLite in memory where appropriate. External services stay fake in tests.

## 🛠️ What we changed vs upstream

- Añade crédito explícito a ECC y reformula el objetivo de cobertura como configurable por proyecto.
- Amplía el alcance a comandos Artisan, eventos, mails, integraciones HTTP, persistencia e Inertia.
- Convierte el ciclo TDD en un flujo obligatorio más detallado, incluyendo casos límite, ejecución selectiva y efectos secundarios.
- Incorpora pautas de calidad: no mezclar Pest/PHPUnit por archivo, pruebas deterministas e independencia de implementación interna.
- Refuerza pruebas de BD y seguridad con configuración `testing` aislada, ejemplo `phpunit.xml` y una guía TDD completa de endpoint.

## 📄 License

MIT. The original ECC license is preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).