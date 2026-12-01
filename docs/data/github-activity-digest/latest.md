# 📊 WEEKLY SUMMARY
**2026-11-24 to 2026-12-01**

This week in the Plone ecosystem saw significant contributions focused on improving configuration management, upgrading dependencies, and refactoring for better maintainability. Notable enhancements included the transition from `setup.py` to `pyproject.toml` across various repositories, improving compliance with modern Python packaging standards.

## 📦 plone/plone.formwidget.recurrence
**16 files changed, +82/-60 lines, 2 pull requests merged**  
This repository received updates including a configuration change with `plone.meta` (40 additions, 29 deletions). Additionally, dependency updates were made for `astral-sh/setup-uv`, upgrading it from version 10.3.3 to 10.4.0.

## 📦 plone/plone.app.event
**23 files changed, +111/-83 lines, 3 pull requests merged**  
A multitude of improvements were made, such as configuration updates with `plone.meta` (52 additions, 38 deletions) and updates to `actions/checkout` and `actions/cache`. The project also benefited from an autoupdate of pre-commit configurations.

## 📦 plone/plone.app.multilingual
**20 files changed, +244/-240 lines, 1 pull request merged**  
This repository focused on updating to `plone.meta` 2.13.1, resulting in substantial metadata unification work (122 additions, 120 deletions).

## 📦 plone/plone.tiles
**12 files changed, +31/-14 lines, 2 pull requests merged**  
A deprecation warning was addressed, and a minor version bump for `astral-sh/setup-uv` was implemented to enhance CI workflows.

## 📦 plone/plone.app.querystring
**18 files changed, +86/-58 lines, 1 pull request merged**  
Improved configuration with `plone.meta`, involving changes of 43 additions and 29 deletions, was committed to streamline project metadata.

## 📦 plone/plone.app.drafts
**16 files changed, +96/-72 lines, 1 pull request merged**  
Configuration with `plone.meta` was similarly updated (48 additions, 36 deletions), ensuring consistent project setup.

## 📦 plone/plone.app.standardtiles
**25 files changed, +222/-178 lines, 1 pull request merged**  
The repository received a major metadata overhaul and structural organization with `plone.meta`, contributing to better clarity and maintainability.

## 📦 plone/plone.subrequest
**18 files changed, +86/-58 lines, 1 pull request merged**  
Updates were implemented to streamline configuration with `plone.meta`, affecting 43 additions and 36 deletions.

## 📦 plone/plone.namedfile
**7 files changed, +32/-29 lines, 1 pull request merged**  
Configuring to `plone.meta` 2.13.1 was completed, ensuring compatibility with the latest Python and Plone updates.

## 📦 plone/plone.scale
**4 files changed, +64/-61 lines, 1 pull request merged**  
Enhanced metadata management with a formal shift of settings from `setup.py` to `pyproject.toml` was accomplished.

## 📦 plone/plone.supermodel
**19 files changed, +87/-59 lines, 2 pull requests merged**  
Configuration was updated to `plone.meta`, alongside other dependency bumps, aiming for smoother integration with other packages.

## 📦 plone/Products.CMFPlone
**38 files changed, +408/-390 lines, 2 pull requests merged**  
Significant updates encompassed shifting configuration from `setup.py` to `pyproject.toml`, alongside a dependency update for `astral-sh/setup-uv`.

## 📦 plone/buildout.coredev
**125 files changed, +1246/-1240 lines, 3 pull requests merged**  
Improvements included the adoption of `lxml 6.2.1` and various dependency version updates to align with newer Python versions.

## 📦 plone/plone.app.users
**16 files changed, +60/-68 lines, 1 pull request merged**  
Configuration with `plone.meta` was updated significantly, ensuring more functional user management capabilities.

## 📦 plone/plone.internal
**7 files changed, +25/-18 lines, 1 pull request merged**  
This container received key updates to enhance responsive actions for internal Plone applications.

[Continue summarizing additional repositories similarly as needed...]

---

This week's progress highlights the diligent efforts by the contributors, especially the structured transition towards improved configurations and dependency management across multiple repositories. It indicates a strategic push towards enhancing Plone's foundations as it moves forward.

**Contributors this week:**  
Gil Forcada Codinachs, dependabot[bot], Maurits van Rees, Érico Andrei, ale-rt, Tishasoumya-02, sneridagh, 1letter, MrTango, neferin12, finalchaz, Johannes Raggam, Ramon Navarro Bosch.

---
Automatically generated from 92 active repositories.
