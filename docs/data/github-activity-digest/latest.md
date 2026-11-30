📊 WEEKLY SUMMARY  
2026-11-23 to 2026-11-30  

This week, the Plone organization saw significant activity across multiple repositories, highlighting ongoing improvements in configuration, metadata handling, and support for Python updates as well as enhancements to integration and UI components. Contributions focused on stabilizing dependencies and addressing various bugs to enhance overall system reliability.

📦 plone/plone.formwidget.recurrence  
[16 files changed, +82/-60 lines, 2 pull requests merged]  
Enhanced configuration with `plone.meta 2.13.1` and updated dependency to `astral-sh/setup-uv 10.4.0`. This includes addressing minor issues to improve functionality.

📦 plone/plone.reload  
[22 files changed, +218/-170 lines, 1 pull request merged]  
Moved metadata from `setup.py` to `pyproject.toml`, facilitating better package management and aligning with modern Python practices. Updates also included use of `plone.meta`.

📦 plone/plone.app.event  
[23 files changed, +111/-83 lines, 3 pull requests merged]  
Updated pre-commit configuration and ensured alignment with `plone.meta 2.13.1`. Bumped actions dependencies to improve CI workflow reliability.

📦 plone/plone.app.multilingual  
[20 files changed, +244/-240 lines, 1 pull request merged]  
Aligned configurations with `plone.meta 2.13.1`, enhancing multi-language support and overall settings coherence across the project.

📦 plone/plone.app.testing  
[18 files changed, +86/-58 lines, 1 pull request merged]  
Updated settings to include current metadata configurations, improving testing reliability and setup guidance.

📦 plone/plone.app.layout  
[14 files changed, +54/-48 lines, 1 pull request merged]  
Config updates now follow the `plone.meta 2.13.1` structure, improving compatibility and maintaining consistency across layouts in Plone projects.

📦 plone/plone.rest  
[22 files changed, +225/-205 lines, 1 pull request merged]  
Moved metadata management to `pyproject.toml` from `setup.py`, facilitating easier future updates and enhancements in the API layer.

📦 plone/Products.CMFPlone  
[38 files changed, +408/-390 lines, 2 pull requests merged]  
Significant refactoring to integrate `pyproject.toml`, improving project setup and simplifying future maintenance. Pivotal adjustments were made to dependency handling.

📦 plone/helm-charts  
[287 files changed, +6769/-611 lines, 1 pull request merged]  
Major enhancements for Kubernetes support were implemented to improve deployment strategies, including adjustments for CloudNativePG and its integration with the Plone infrastructure.

📦 plone/mockup  
[160 files changed, +6027/-511 lines, 1 pull request merged]  
Introduced new components and refined existing ones to streamline UI behavior and improve user interaction within the Plone framework.

Various repositories also focused on technical debt reduction through deprecation updates, improved configuration practices, and testing enhancements.  

**Contributors:**  
Gil Forcada Codinachs, Maurits van Rees, Érico Andrei, Ramon Navarro Bosch, Jean-Paul Ladage, Peter Mathis, Xavier, Somil Gupta, and several dependabot contributions.  

Automatically generated from 102 active repositories.  

**END OF FORMAT**
