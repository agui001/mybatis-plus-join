# AGENTS.md

Guidance for coding agents working in this repository.

## Project Overview

- **Project**: `mybatis-plus-join` (Maven multi-module)
- **Primary language**: Java
- **Build tool**: Maven
- **Baseline compatibility**: Java 8 for core modules (`<maven.compiler.source>`/`target` = 1.8)

This repository provides MyBatis-Plus join/query extensions, with compatibility handled through dedicated adapter modules.

## Repository Structure

- `pom.xml`: root aggregator/parent POM
- `mybatis-plus-join-core`: core implementation
- `mybatis-plus-join-extension`: extension features
- `mybatis-plus-join-annotation`: annotation definitions
- `mybatis-plus-join-boot-starter`: Spring Boot starter integration
- `mybatis-plus-join-solon-plugin`: Solon plugin integration
- `mybatis-plus-join-adapter/*`: adapter variants for different MyBatis-Plus versions
- `mybatis-plus-join-test/*`: test modules (including Spring Boot 3 + JDK17 scenario)

## Common Commands

Run from repository root unless noted otherwise:

- Build all modules:
  - `mvn clean install`
- Fast compile without tests:
  - `mvn -DskipTests clean install`
- Run tests for a specific module and required dependencies:
  - `mvn -pl mybatis-plus-join-core -am test`
  - `mvn -pl mybatis-plus-join-test/test-join -am test`

## Change Guidelines

1. **Keep compatibility in mind**
   - Avoid breaking behavior shared across adapter modules.
   - If changing SQL/wrapper behavior, check for impacts in tests under `mybatis-plus-join-test`.

2. **Respect Java baselines**
   - Main modules should remain Java 8 compatible unless there is a strong, explicit reason.
   - `test-springboot3-jdk17` is a special test module and may use newer runtime/tooling.

3. **Prefer minimal, targeted edits**
   - Keep public API and method signatures stable unless required.
   - Avoid broad refactors when fixing a localized issue.

4. **Tests**
   - Add or update tests for behavioral changes.
   - Prefer running only affected modules first, then broader validation if needed.

5. **Generated/build artifacts**
   - Do not commit transient build output or IDE files.
   - Verify `git status` before finalizing changes.

## Commit/PR Expectations

- Use clear commit messages describing the behavior change.
- In PR descriptions, include:
  - what changed,
  - why it changed,
  - how it was validated (tests/modules run).

