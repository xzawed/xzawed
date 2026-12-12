<p align="center">
  <a href="README.md">English</a> |
  <strong>한국어</strong> |
  <a href="README.ja.md">日本語</a>
</p>

<p align="center"><img src="./assets/mascot.png" alt="xzawed 마스코트 봇" width="180"></p>

<h1 align="center">이승호</h1>

<p align="center">
  <a href="https://github.com/xzawed"><code>xzawed</code></a>
  · 서울, 대한민국
</p>

안녕하세요. 이승호입니다. 개발자를 위한 오픈소스 도구를 만들어 공개하고 있습니다.

<p align="center">🇺🇸🇰🇷 MAGA · MKGA · 🖤💙🖤 Back the Blue</p>

## 만드는 것

오픈소스 개발 도구를 만듭니다. AI 코딩 플러그인, 인증 SDK, 코드 품질 자동화입니다.

- **AI 코딩 플러그인** — 고른 작업을 다른 코딩 에이전트에 맡기는 Claude Code 플러그인입니다.
- **인증 SDK** — 여러 언어에서 같은 API 형태를 쓰는 Keycloak 클라이언트입니다.
- **코드 품질 자동화** — 변경을 점수로 매기고, 그 점수에 따라 동작할 수 있는 자체 호스팅 리뷰입니다.

## 기술 스택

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

## 프로젝트

### AI 코딩 도구

<table>
  <thead>
    <tr>
      <th align="left">프로젝트</th>
      <th align="left">언어</th>
      <th align="left">라이선스</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <a href="https://github.com/xzawed/claude-grok-build-plugin"><strong>claude-grok-build-plugin</strong></a><br>
        Claude Code에서 코딩 작업을 xAI의 Grok Build CLI에 맡기는 플러그인입니다. 요금은 종량제 API가 아니라 xAI 구독으로 청구되며, 플러그인이 변경을 대신 커밋하지는 않습니다.
      </td>
      <td>TypeScript</td>
      <td>MIT</td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/xzawed/claude-antigravity-plugin"><strong>claude-antigravity-plugin</strong></a><br>
        Claude Code의 프론트엔드 UI, 여러 파일에 걸친 작업, 브라우저 종단 간 확인을 Antigravity에 맡기는 MCP 플러그인입니다. 구독용 CLI나 앱, 또는 Gemini API로 연결합니다.
      </td>
      <td>TypeScript</td>
      <td>Apache-2.0</td>
    </tr>
  </tbody>
</table>

### 인증 / SDK

<table>
  <thead>
    <tr>
      <th align="left">프로젝트</th>
      <th align="left">언어</th>
      <th align="left">라이선스</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <a href="https://github.com/xzawed/KeyCloakSDK"><strong>KeyCloakSDK</strong></a><br>
        OIDC/OAuth2와 Admin REST API를 아홉 개 언어에서 같은 API 형태로 다루는 Keycloak 클라이언트입니다. 토큰 검증은 언어별 라이브러리의 기본 동작이 아니라, SDK가 직접 수행하는 검사를 사용합니다.
      </td>
      <td>Java, Python, Node.js, Go, C#, PHP, Rust, Ruby, Kotlin</td>
      <td>Apache-2.0</td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/xzawed/keycloak-sdk-php"><strong>keycloak-sdk-php</strong></a><br>
        <a href="https://github.com/xzawed/KeyCloakSDK">KeyCloakSDK</a>의 PHP SDK를 읽기 전용으로 미러한 저장소이며, <a href="https://packagist.org/packages/xzawed/keycloak-sdk">Packagist</a>에는 <code>xzawed/keycloak-sdk</code>로 게시되어 있습니다. 수정은 KeyCloakSDK에서 하고, 이 저장소에는 직접 커밋하지 않습니다.
      </td>
      <td>PHP</td>
      <td>Apache-2.0</td>
    </tr>
  </tbody>
</table>

### 코드 품질

<table>
  <thead>
    <tr>
      <th align="left">프로젝트</th>
      <th align="left">언어</th>
      <th align="left">라이선스</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <a href="https://github.com/xzawed/SCAManager"><strong>SCAManager</strong></a><br>
        GitHub 저장소를 대상으로 직접 운영하는 코드 품질 서비스입니다. 푸시와 풀 리퀘스트마다 정적 분석과 Claude의 diff 리뷰를 0부터 100까지의 점수로 만들고, 원하면 그 점수로 승인하거나 머지하며, 채팅·이메일·웹훅·GitHub로 알립니다.
      </td>
      <td>Python</td>
      <td>Apache-2.0</td>
    </tr>
  </tbody>
</table>

### 언어

<table>
  <thead>
    <tr>
      <th align="left">프로젝트</th>
      <th align="left">언어</th>
      <th align="left">라이선스</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <a href="https://github.com/xzawed/Mathless"><strong>Mathless</strong></a><br>
        자주 바뀌는 규칙을 적기 위한 작은 정적 타입 언어입니다. 컴파일러가 C ABI로 호스트가 불러오는 네이티브 모듈을 만들므로, 소스를 함께 배포하지 않아도 되고 호스트를 다시 빌드하지 않아도 됩니다.
      </td>
      <td>Rust</td>
      <td>Apache-2.0 OR MIT</td>
    </tr>
  </tbody>
</table>

### 아카이브

이 저장소들은 아카이브되어 있습니다.

<table>
  <thead>
    <tr>
      <th align="left">프로젝트</th>
      <th align="left">언어</th>
      <th align="left">라이선스</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <a href="https://github.com/xzawed/CustomWebService"><strong>CustomWebService</strong></a> · 아카이브<br>
        아카이브된 노코드 플랫폼으로, 무료 공개 API를 고르고 원하는 서비스를 글로 설명하면 HTML·CSS·JavaScript 사이트를 만들어 전용 서브도메인에 올렸습니다. 서비스는 2026년 8월 31일에 종료되었습니다.
      </td>
      <td>TypeScript</td>
      <td>Proprietary</td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/xzawed/ArcanaInsight"><strong>ArcanaInsight</strong></a> · 아카이브<br>
        아카이브된 운세 사이트로, 애니메이션풍 캐릭터와 대화하며 타로, 사주, 신점 상담을 한국어·영어·일본어로 받을 수 있었습니다. 서비스는 2026년 8월 31일에 종료되었습니다.
      </td>
      <td>TypeScript</td>
      <td>MIT</td>
    </tr>
  </tbody>
</table>

## 링크

- GitHub: [github.com/xzawed](https://github.com/xzawed)
- DEV.to: [dev.to/xzawed](https://dev.to/xzawed)
- 서울, 대한민국
