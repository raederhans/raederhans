# Hi, I'm Ryan Yu

**I build AI workflows that keep people in the loop, and interactive maps that make complex data explorable.**

Applied AI student at **NTU Singapore** · Previously at the University of Pennsylvania and UCL, with a background in urban planning.<br>
中文：我做以人工复核为核心的 AI 工作流，以及让复杂数据可以被探索的交互地图。

[LinkedIn](https://www.linkedin.com/in/qiushi-yu-ryan/) · [All repositories](https://github.com/raederhans?tab=repositories)

> **Now building · October 2026**
> - **LawAI** is now organised around the case: chat sessions bind to a matter, AI usage and soft budgets are tracked per matter, and evidence catalogues export to CSV and Word.
> - **Scenario Forge** shipped **HGO Atlas**, a second editor for the HGO mod's native pixel map, and a scroll-driven landing page.
> - **Job Apply Pilot** released v0.7.0; v0.8 is in preparation.

## 🤖 AI workflows

### [Job Apply Pilot](https://github.com/raederhans/AutoJobApply)

[![Release](https://img.shields.io/github/v/release/raederhans/AutoJobApply?label=release&color=175CD3)](https://github.com/raederhans/AutoJobApply/releases/latest)
[![Stars](https://img.shields.io/github/stars/raederhans/AutoJobApply?color=20B486)](https://github.com/raederhans/AutoJobApply/stargazers)

A local-first job-search assistant: discover and rank roles, tailor resumes and cover letters, and let Codex or Claude browser agents prepare applications while you review every step. CLI plus a bilingual browser workbench; an independent continuation of [ApplyPilot](https://github.com/Pickle-Pixel/ApplyPilot).

<img src="assets/projects/jap-materials.gif" alt="Job Apply Pilot workbench walking through a role's resume and material checklist">

[Get started →](https://github.com/raederhans/AutoJobApply#get-started) · `Python` `SQLite` `Playwright` `Typer`

### LawAI <sub>· private repository</sub>

A case-centred workspace for legal teams. Every finding links back to the paragraph that supports it; reviewers record decisions, track missing evidence and export the work.

<img src="assets/projects/lawai-evidence.webp" alt="LawAI review screen: pending findings on the left, the cited source paragraph highlighted on the right">

<table>
  <tr>
    <td width="50%"><img src="assets/projects/lawai-matter.webp" alt="Matter detail with the case to-do list grouped by status"></td>
    <td width="50%"><img src="assets/projects/lawai-research.webp" alt="Legal research brief with source counts and review status"></td>
  </tr>
  <tr>
    <td>Each matter collects its to-dos: evidence to supply, findings to review.</td>
    <td>Research briefs say which sources were confirmed and which still need checking.</td>
  </tr>
</table>

Shown with a fictional sample case and public case summaries. Built on an existing document-audit engine whose original authorship is retained. [Case overview →](docs/cases/lawai.md) · `Python` `FastAPI` `React` `TypeScript` `SQLite`

**Team project:** [StashSeek](https://github.com/deequoique/stashseek) organises and searches saved videos. I worked on the frontend, account linking, AI search and the browser companion ([PR #21](https://github.com/deequoique/stashseek/pull/21)).

## 🗺️ Maps & spatial data

### [Scenario Forge](https://github.com/raederhans/scenario-forge)

[![Stars](https://img.shields.io/github/stars/raederhans/scenario-forge?color=20B486)](https://github.com/raederhans/scenario-forge/stargazers)
[![Open the editor](https://img.shields.io/badge/open-editor-175CD3)](https://raederhans.github.io/scenario-forge/app/?view=guide)
[![Open HGO Atlas](https://img.shields.io/badge/open-HGO_Atlas-D17B55)](https://raederhans.github.io/scenario-forge/hgo/)
[![Website](https://img.shields.io/badge/website-scenario_forge-5B6B7A)](https://raederhans.github.io/scenario-forge/)

A scenario-first map workbench for alternate history and strategy modding. Pick a starting world, paint it province by province, and turn it into a finished political map, all in the browser with nothing to install. Six scenarios ship with it: **Blank Map**, **Modern World**, **HOI4 1936**, **HOI4 1939**, **TNO 1962** and the regional **Russian Civil War 1919**, each with a sample project that opens ready to edit.

<a href="https://raederhans.github.io/scenario-forge/app/?view=guide"><img src="assets/projects/sf-workspace.webp" alt="Scenario Forge editor: TNO 1962 Europe with Germany selected and the inspector open"></a>

- **Paint and own territory.** Paint regions one by one or quick-fill whole areas; register new countries, move capitals, and draw releasable countries from their preset borders.
- **Change the view, not the map.** Switch between country, faction and government-type map modes, and show modern place names next to the historical ones.
- **Front lines and strategic annotation.** Country names follow the territory you actually paint. Draw editable front lines, attack arrows and curved map text, or drop in each scenario's preset defensive lines, front lines and unit deployments.
- **Read the scenario's own data.** Shade historical scenarios by starting population, resources, core territory or factories, and add roads, rail, terrain, rivers, night lights and ocean depth.
- **Keep and share your work.** Projects autosave and save as files; export PNG or JPG at up to 4×, or share an editable project by link. English and Chinese interface.

<table>
  <tr>
    <td colspan="2"><img src="assets/projects/sf-map-modes.webp" alt="HOI4 1939 Europe twice: coloured by country, and coloured by faction"></td>
  </tr>
  <tr>
    <td colspan="2">One map, two questions: HOI4 1939 by country and by faction.</td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/projects/sf-labels-lines.webp" alt="HOI4 1939 Europe with the Maginot and Stalin lines and curved map lettering"></td>
    <td width="50%"><img src="assets/projects/sf-scenario-data.webp" alt="HOI4 1936 Europe shaded by starting factory count, with a legend"></td>
  </tr>
  <tr>
    <td>Preset defensive lines and curved map text.</td>
    <td>Starting factories in HOI4 1936, from the scenario's own data.</td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/projects/sf-rcw-1919.webp" alt="Russian Civil War 1919: the former Russian Empire split between Red, White and regional governments"></td>
    <td width="50%"><img src="assets/projects/sf-hgo-atlas.webp" alt="HGO Atlas showing the 1936 world pixel map with Chinese labels"></td>
  </tr>
  <tr>
    <td>Russian Civil War 1919, the newest regional scenario.</td>
    <td>HGO Atlas, a second editor for the HGO mod's native pixel map: 11,894 states, 20,782 provinces.</td>
  </tr>
</table>

`JavaScript` `Python` `D3.js` `Canvas` `WebGL` `TopoJSON`

### [Philadelphia Urban Evidence Lab](https://github.com/raederhans/engagement-project)

<table>
  <tr>
    <td width="58%"><a href="https://raederhans.github.io/engagement-project/"><img src="assets/projects/phl-explorer.webp" alt="Philadelphia police districts shaded by a year of reported incidents"></a></td>
    <td valign="top">
      Explore nearly 3.6 million historical incident records by police district, Census tract or around a point, then compare areas. Coverage and uncertainty are shown next to each result.
      <br><br>
      <a href="https://raederhans.github.io/engagement-project/">Explore the app →</a>
      <br><br>
      <code>MapLibre GL JS</code> <code>Turf.js</code> <code>Chart.js</code> <code>Python</code>
    </td>
  </tr>
</table>

<details>
<summary><b>More projects</b>: data analysis, creative tools and product case studies</summary>

- **[NYPD Temporal Analysis](https://github.com/raederhans/ca6002-nypd-temporal-analysis)**: source audit, conservative cleaning and temporal exploration of public arrest data.
- **[Bank Marketing Prediction](https://github.com/raederhans/6001)**: coursework with a pinned UCI source, fixed splits and reproducible models ([data governance](https://github.com/raederhans/ca6003-bank-marketing)).
- **[Nightlight Disaster Observatory](https://github.com/raederhans/nightlight-disaster-dashboard)**: aggregate research on disaster recovery, nighttime lights and electricity outages.
- **[KARDS Card Forge](https://github.com/raederhans/KARDS-DIY-GENERATOR)**: a browser card designer built on Canvas rendering. Unofficial fan project.
- **[Harbour Lights](https://github.com/raederhans/harbour-lights-mvp)**: a donor-management MVP case study with fictional data.

</details>

## Toolbox

**AI & automation:** Python · OpenAI Agents SDK · Playwright · Typer<br>
**Applications:** React · TypeScript · FastAPI · SQLite<br>
**Maps & visualisation:** D3.js · Canvas · MapLibre GL JS · Turf.js · Chart.js<br>
**Data & reliability:** pandas · Jupyter · pytest · GitHub Actions

<sub>Last updated December 2026.</sub>
