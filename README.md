<p align="center">
  <strong>English</strong> |
  <a href="README.ko.md">한국어</a> |
  <a href="README.ja.md">日本語</a>
</p>

<p align="center"><img src="./assets/mascot.png" alt="xzawed mascot bot" width="180"></p>

<h1 align="center">Seungho Lee</h1>

<p align="center">
  <a href="https://github.com/xzawed"><code>xzawed</code></a>
  · Seoul, Republic of Korea
</p>

Hi, I'm Seungho Lee. I publish open-source tools for developers.

<p align="center">🇺🇸🇰🇷 MAGA · MKGA · 🖤💙🖤 Back the Blue</p>

## What I build

Open-source developer tools: AI coding plugins, auth SDKs, and code-quality automation.

- **AI coding plugins** — Claude Code plugins that hand selected tasks to another coding agent.
- **Auth SDKs** — a Keycloak client with the same API shape in several languages.
- **Code-quality automation** — a self-hosted review that scores a change and can act on that score.

## Tech stack

<p align="center">
  <img alt="Delphi" src="https://img.shields.io/badge/Delphi-B22222?style=flat-square">
  <img alt="C#" src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white">
  <img alt="Java" src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white">
  <img alt="REST API" src="https://img.shields.io/badge/REST%20API-005571?style=flat-square">
  <img alt="SOAP" src="https://img.shields.io/badge/SOAP-02569B?style=flat-square">
  <img alt="IPC" src="https://img.shields.io/badge/IPC-555555?style=flat-square">
  <img alt="Tomcat" src="https://img.shields.io/badge/Tomcat-F8DC75?style=flat-square&logo=apachetomcat&logoColor=black">
  <img alt="Oracle" src="https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white">
  <img alt="Sybase" src="https://img.shields.io/badge/Sybase-1A1A1A?style=flat-square">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
</p>

## Projects

### AI coding tools

<table>
  <thead>
    <tr>
      <th align="left">Project</th>
      <th align="left">Language</th>
      <th align="left">License</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <a href="https://github.com/xzawed/claude-grok-build-plugin"><strong>claude-grok-build-plugin</strong></a><br>
        A Claude Code plugin that lets Claude delegate coding tasks to xAI's Grok Build CLI. Usage is billed to an xAI subscription rather than a metered API, and the plugin does not commit changes for you.
      </td>
      <td>TypeScript</td>
      <td>MIT</td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/xzawed/claude-antigravity-plugin"><strong>claude-antigravity-plugin</strong></a><br>
        An MCP plugin that delegates frontend UI work, multi-file tasks, and browser end-to-end checks from Claude Code to Antigravity. It connects through the subscription CLI or app, or through the Gemini API.
      </td>
      <td>TypeScript</td>
      <td>Apache-2.0</td>
    </tr>
  </tbody>
</table>

### Auth / SDK

<table>
  <thead>
    <tr>
      <th align="left">Project</th>
      <th align="left">Language</th>
      <th align="left">License</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <a href="https://github.com/xzawed/KeyCloakSDK"><strong>KeyCloakSDK</strong></a><br>
        A Keycloak client for OIDC/OAuth2 and the Admin REST API, with the same API shape in nine languages. Token checks use the SDK's own validation rather than each language library's defaults.
      </td>
      <td>Java, Python, Node.js, Go, C#, PHP, Rust, Ruby, Kotlin</td>
      <td>Apache-2.0</td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/xzawed/keycloak-sdk-php"><strong>keycloak-sdk-php</strong></a><br>
        A read-only mirror of the PHP SDK in <a href="https://github.com/xzawed/KeyCloakSDK">KeyCloakSDK</a>, published on <a href="https://packagist.org/packages/xzawed/keycloak-sdk">Packagist</a> as <code>xzawed/keycloak-sdk</code>. Changes are made in KeyCloakSDK; this repository is not committed to directly.
      </td>
      <td>PHP</td>
      <td>Apache-2.0</td>
    </tr>
  </tbody>
</table>

### Code quality

<table>
  <thead>
    <tr>
      <th align="left">Project</th>
      <th align="left">Language</th>
      <th align="left">License</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <a href="https://github.com/xzawed/SCAManager"><strong>SCAManager</strong></a><br>
        A self-hosted code-quality service for GitHub. On every push and pull request it runs static analysis and a Claude review of the diff, turns both into a score from 0 to 100, and can optionally approve or merge from that score, with notices through chat, email, webhooks, and GitHub.
      </td>
      <td>Python</td>
      <td>Apache-2.0</td>
    </tr>
  </tbody>
</table>

### Languages

<table>
  <thead>
    <tr>
      <th align="left">Project</th>
      <th align="left">Language</th>
      <th align="left">License</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <a href="https://github.com/xzawed/Mathless"><strong>Mathless</strong></a><br>
        A small statically typed language for rules that change often. The compiler produces a native module a host loads over a C ABI, so the source is not shipped and the host does not have to be rebuilt.
      </td>
      <td>Rust</td>
      <td>Apache-2.0 OR MIT</td>
    </tr>
  </tbody>
</table>

### Archived

These repositories are archived.

<table>
  <thead>
    <tr>
      <th align="left">Project</th>
      <th align="left">Language</th>
      <th align="left">License</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <a href="https://github.com/xzawed/CustomWebService"><strong>CustomWebService</strong></a> · Archived<br>
        An archived no-code platform that turned a choice of free public APIs and a plain-language description into an HTML, CSS, and JavaScript site on its own subdomain. The service closed on 31 August 2026.
      </td>
      <td>TypeScript</td>
      <td>Proprietary</td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/xzawed/ArcanaInsight"><strong>ArcanaInsight</strong></a> · Archived<br>
        An archived fortune-telling site where people talked with anime-style characters for tarot readings, Four Pillars analysis, and spiritual consultations, in Korean, English, and Japanese. The service closed on 31 August 2026.
      </td>
      <td>TypeScript</td>
      <td>MIT</td>
    </tr>
  </tbody>
</table>

## Links

- GitHub: [github.com/xzawed](https://github.com/xzawed)
- DEV.to: [dev.to/xzawed](https://dev.to/xzawed)
- Seoul, Republic of Korea
