---
slug: eclipse-theia-theia
name: theia
tagline: Eclipse Theia is an open-source platform for building custom IDEs and
  tools for browser and desktop. It includes Theia AI, the vendor-neutral AI
  harne
summary: Cloud & Desktop IDE Framework
categories:
  - agent-frameworks
tags:
  - agent-skills
  - agentic-ai
  - ai-agents
  - ai-harness
status: active
quality_percentile: 93
selection_reason: quality_percentile
first_seen: 2026-11-23
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: eclipse-theia/theia
  official_vendor: false
  license: EPL-2.0
signals:
  stars: 21826
  last_commit: 2026-12-14T14:07:39Z
  stars_delta_7d: 18
  stars_growth_pct: 0.1
  trending_score: 18.01
  rank_current: 100
  rank_delta: 16
  velocity_source: snapshot_delta
  sparkline_4w:
    - 21783
    - 21801
    - 21808
    - 21826
language: en
needs_keys: false
prerequisites:
  - node
readme_source:
  repo: eclipse-theia/theia
  path: README.md
  branch: master
  fetched_at: 2026-12-14T17:04:03.164Z
  truncated: false
type: agent_tool
tool:
  subcategory: desktop_ui
  install_command: git clone https://github.com/eclipse-theia/theia.git
  runtime: node
  execution_mode: hybrid
  has_mcp_support: false
---

<br/>
<div id="theia-logo" align="center">
    <br />
    <img src="https://raw.githubusercontent.com/eclipse-theia/theia/master/logo/theia-logo-gray.svg?sanitize=true" alt="Theia Logo" width="300"/>
    <h3>Cloud & Desktop IDE Framework</h3>
</div>

<div id="badges" align="center">

  [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-curved)](https://github.com/eclipse-theia/theia/labels/help%20wanted)
  [![Build Status](https://github.com/eclipse-theia/theia/actions/workflows/ci-cd.yml/badge.svg?branch=master)](https://github.com/eclipse-theia/theia/actions/workflows/ci-cd.yml?query=branch%3Amaster)
  [![Publish VS Code Built-in Extensions](https://github.com/eclipse-theia/vscode-builtin-extensions/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/eclipse-theia/vscode-builtin-extensions/actions/workflows/build.yml?query=branch%3Amaster)
  [![Open questions](https://img.shields.io/badge/Open-questions-blue.svg?style=flat-curved)](https://github.com/eclipse-theia/theia/discussions/categories/q-a)
  [![Open bugs](https://img.shields.io/badge/Open-bugs-red.svg?style=flat-curved)](https://github.com/eclipse-theia/theia/labels/bug)

Eclipse Theia is an extensible framework to develop full-fledged multi-language Cloud & Desktop IDEs and tools with state-of-the-art web technologies.

</div>

- [Website](#website)
- [Repositories](#repositories)
- [Releases](#releases)
- [Scope](#scope)
- [Roadmap](#roadmap)
- [Getting Started](#getting-started)
- [Contributing](#contributing)
- [Feedback](#feedback)
- [Documentation](#documentation)
- [License](#license)
- [Trademark](#trademark)

<div style='margin:0 auto;width:60%;'>

![Theia](https://raw.githubusercontent.com/eclipse-theia/theia/master/doc/images/theia-screenshot.png)

</div>

## Website

[Visit the Eclipse Theia website](http://www.theia-ide.org) for more information and [the Theia documentation](http://www.theia-ide.org/docs).

## Repositories

This is the main repository for the Eclipse Theia project, containing the sources of the Theia Platform. Please open generic discussions, bug reports and feature requests about Theia on this repository. The Theia project also includes additional repositories, e.g. for the [artifacts building the Theia IDE](https://github.com/eclipse-theia/theia-blueprint) and the [Theia website](https://github.com/eclipse-theia/theia-website). Please also see the [overview of all Theia project repositories](https://github.com/eclipse-theia).

## Releases

- [All available releases](https://github.com/eclipse-theia/theia/releases) are available on GitHub including changelogs.
- [Detailed release announcements](https://theia-ide.org/resources/) are linked on the Theia website.
- [Community Releases](https://theia-ide.org/releases/) are listed on the Theia website.
- [Visit the release website](https://theia-ide.org/releases/) for more information.

## Scope

- Support building browser-based and desktop IDEs and tools
- Provide a highly flexible architecture for adopters
- Support VS Code Extension protocol
- Develop under vendor-neutral open-source governance

[More details on the project goals](https://theia-ide.org/docs/project_goals/) are available on the Theia website.

## Roadmap

See [our roadmap](https://github.com/eclipse-theia/theia/wiki/Eclipse-Theia-Roadmap) for an overview about the current project goals and the upcoming releases.

## Getting Started

Here you can find guides and examples for common scenarios to adopt Theia:

- [Get an overview of how to get started](https://theia-ide.org/#gettingstarted) on the Theia website
- [Develop a Theia application - your own IDE/Tool](https://theia-ide.org/docs/composing_applications/)
- [Learn about Theia's extension mechanisms](https://theia-ide.org/docs/extensions/)
- [Develop a VS Code like extension](https://theia-ide.org/docs/authoring_vscode_extensions/)
- [Develop a Theia extension](https://theia-ide.org/docs/authoring_extensions/)
- [Test a VS Code extension in Theia](https://github.com/eclipse-theia/theia/wiki/Testing-VS-Code-extensions)
- [Package a desktop Theia application with Electron](https://theia-ide.org/docs/blueprint_documentation/)

## Contributing

Read below to learn how to take part in improving Theia:

- Fork the repository and [run the examples from source](https://raw.githubusercontent.com/eclipse-theia/theia/master/doc/Developing.md#quick-start)
- Get familiar with [the development workflow](https://github.com/eclipse-theia/theia/blob/master/doc/Developing.md), [Coding Guidelines](https://github.com/eclipse-theia/theia/blob/master/doc/coding-guidelines.md), [Code of Conduct](https://github.com/eclipse-theia/theia/blob/master/CODE_OF_CONDUCT.md) and [sign the Eclipse contributor agreement](https://github.com/eclipse-theia/theia/blob/master/CONTRIBUTING.md#eclipse-contributor-agreement)
- Find an issue to work on and submit a pull request
  - First time contributing to open source? Pick a [good first issue](https://github.com/eclipse-theia/theia/labels/good%20first%20issue) to get you familiar with GitHub contributing process.
  - First time contributing to Theia? Pick a [beginner friendly issue](https://github.com/eclipse-theia/theia/labels/beginners) to get you familiar with codebase and our contributing process.
  - Want to become a Committer? Solve an issue showing that you understand Theia objectives and architecture. [Here](https://github.com/eclipse-theia/theia/labels/help%20wanted) is a good list to start. Further, have a look at our [roadmap](https://github.com/eclipse-theia/theia/wiki/Eclipse-Theia-Roadmap) to align your contributions with the current project goals.
- Could not find an issue? Look for bugs, typos, and missing features.

## Feedback

Read below how to engage with Theia community:

- Join the discussion on [GitHub](https://github.com/eclipse-theia/theia/discussions).
- Ask a question, request a new feature and file a bug with [GitHub issues](https://github.com/eclipse-theia/theia/issues/new/choose).
- Vote on existing GitHub issues by reacting with a 👍. We regularly check issues with votes!
- Star the repository to show your support.
- Follow Theia on [X](https://x.com/theia_ide).
- Join the [weekly developer call](https://github.com/eclipse-theia/theia/wiki/Dev-Meetings)

## Documentation

- [API Documentation](https://eclipse-theia.github.io/theia/docs/next/index.html)
- [General Documentation](https://theia-ide.org/docs/)
- [VS Code API Compatibility Report](https://eclipse-theia.github.io/vscode-theia-comparator/status.html)
- Useful Links:
  - [Developing](https://github.com/eclipse-theia/theia/blob/master/doc/Developing.md)
  - [Testing](https://github.com/eclipse-theia/theia/blob/master/doc/Testing.md)
  - [Migration Guide](https://github.com/eclipse-theia/theia/blob/master/doc/Migration.md)
  - [API Integration Testing](https://github.com/eclipse-theia/theia/blob/master/doc/api-testing.md)
  - [Coding Guidelines](https://github.com/eclipse-theia/theia/blob/master/doc/coding-guidelines.md)
  - [Code Organization](https://github.com/eclipse-theia/theia/blob/master/doc/code-organization.md)
  - [Plugin and VSCode API](https://github.com/eclipse-theia/theia/blob/master/doc/Plugin-API.md)

## SBOM

To enhance supply chain security and offer users clear insight into project  components, Eclipse Theia now generates a Software Bill of Materials (SBOM) for every release. These are published to the Eclipse Foundation SBOM registry, with access instructions and usage details available in this [documentation](https://eclipse-csi.github.io/security-handbook/sbom/registry.html).

## License

- [Eclipse Public License 2.0](https://github.com/eclipse-theia/theia/blob/master/LICENSE-EPL)
- [一 (Secondary) GNU General Public License, version 2 with the GNU Classpath Exception](https://github.com/eclipse-theia/theia/blob/master/LICENSE-GPL-2.0-ONLY-CLASSPATH-EXCEPTION)

## Trademark

"Theia" is a **trademark of the Eclipse Foundation**. [Learn More](https://www.eclipse.org/theia)
