📊 WEEKLY SUMMARY  
2026-11-27 to 2026-12-04  

This week in the Plone organization, significant efforts were focused on addressing deprecation warnings, enhancing documentation, and preparing for upcoming releases across multiple repositories. Notably, contributions centered around migrating projects to support new package structures and ensuring compatibility with the latest dependencies.

📦 plone/plone.app.multilingual  
[16 files changed, +20/-18 lines, 1 pull request merged]  
Ale-rt addressed some deprecated warnings, improving code quality and reducing potential issues for future integrations.

📦 plone/plone.tiles  
[8 files changed, +25/-10 lines, 1 pull request merged]  
Ale-rt fixed a deprecation warning affecting the use of PersistentDict, ensuring compliance with the latest library standards.

📦 plone/plone.app.standardtiles  
[11 files changed, +110/-88 lines, 1 pull request merged]  
Gil Forcada Codinachs configured the repository with plone.meta version 2.13.1, enhancing metadata definitions.

📦 plone/plone.testing  
[24 files changed, +122/-52 lines, 2 pull requests merged]  
Ale-rt improved the test suite by restoring the security freeze state after WSGI server teardown and refactoring configurations with plone.meta.

📦 plone/plone.protect  
[4 files changed, +12/-4 lines, 1 pull request merged]  
Maurits van Rees updated the version for ongoing maintenance and development.

📦 plone/Products.CMFPlone  
[99 files changed, +621/-572 lines, 5 pull requests merged]  
Multiple contributors worked on enhancing the project by updating dependencies and configurations, particularly emphasizing the need for Python 3.11 support.

📦 plone/plone.memoize  
[14 files changed, +86/-64 lines, 1 pull request merged]  
Gil Forcada Codinachs configured this project with plone.meta version 2.13.1.

📦 plone/Products.MimetypesRegistry  
[13 files changed, +32/-36 lines, 1 pull request merged]  
Gil Forcada Codinachs also improved the configuration with plone.meta, ensuring clarity in metadata handling.

📦 plone/plone.api  
[39 files changed, +218/-135 lines, 2 pull requests merged]  
Significant enhancements were made to the API methods, including corrections to the object moving feature to return the correct object under various circumstances.

📦 plone/volto  
[22 files changed, +354/-62 lines, 2 pull requests merged]  
Several UI improvements and fixes were shipped, ensuring better user interactions and component behavior.

📦 plone/demo.plone.org  
[67 files changed, +6240/-9443 lines, 3 pull requests merged]  
Victor Fernandez de Alba updated the frontend with new themes and features aligned with the latest Aurora updates.

📦 plone/plone.releaser  
[7 files changed, +47/-8 lines, 2 pull requests merged]  
Maurits van Rees enhanced the changelog functionality to ensure more stable releases and better reporting.

📦 plone/plone.base  
[18 files changed, +174/-142 lines, 1 pull request merged]  
Gil Forcada Codinachs moved metadata into pyproject.toml enhancing compatibility with the latest standards.

📦 plone/plone.autoinclude  
[4 files changed, +12/-4 lines, 2 commits]  
Maurits van Rees updated versioning and ongoing development workflow.

📦 plone/repoplone  
[56 files changed, +10186/-5 lines, 2 pull requests merged]  
Érico Andrei added critical features for publishing static sites to Cloudflare, addressing CI issues effectively.

📦 plone/cookieplone  
[14 files changed, +216/-44 lines, 1 pull request merged]  
Érico Andrei required zpretty version 5.0.0 for formatting consistency.

📦 plone/xmas-theme  
[107 files changed, +17264/-1434 lines, 1 pull request merged]  
Victor Fernandez de Alba updated the theme to align with Aurora 1.0.0-alpha.32 and improved documentation significantly.

All contributors this week include:  
- ale-rt (Alessandro Pisa)  
- mauritsvanrees (Maurits van Rees)  
- gforcada (Gil Forcada Codinachs)  
- terapyon (Manabu TERADA)  
- frapell (Francesco Repellino)  
- dependabot[bot]  
- sneridagh (Victor Fernandez de Alba)  
- ericof (Érico Andrei)  
- tkimnguyen (T. Kim Nguyen)  
- giuliaghisini (Giulia Ghisini)  
- giulio-red-turtle (Giulio Malaguti)  
- humanaice (Matheus Santana)  
- deodorhunter (Martina Bustacchini)  
- Wagner3UB (Wagner Trezub)  
- upptime-bot  

Automatically generated from 43 active repositories.
