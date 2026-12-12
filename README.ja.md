<p align="center">
  <a href="README.md">English</a> |
  <a href="README.ko.md">한국어</a> |
  <strong>日本語</strong>
</p>

<p align="center"><img src="./assets/mascot.png" alt="xzawed マスコットボット" width="180"></p>

<h1 align="center">Seungho Lee</h1>

<p align="center">
  <a href="https://github.com/xzawed"><code>xzawed</code></a>
  · ソウル、大韓民国
</p>

こんにちは。Seungho Lee（イ・スンホ）です。開発者向けのオープンソースツールを公開しています。

<p align="center">🇺🇸🇰🇷 MAGA · MKGA · 🖤💙🖤 Back the Blue</p>

## 作っているもの

オープンソースの開発ツールを作っています。AIコーディングプラグイン、認証 SDK、コード品質の自動化です。

- **AIコーディングプラグイン** — 選んだ作業を別のコーディングエージェントに渡す Claude Code プラグインです。
- **認証 SDK** — 複数の言語で同じ API の形を持つ Keycloak クライアントです。
- **コード品質の自動化** — 変更を採点し、その点数に応じて動けるセルフホストのレビューです。

## 技術スタック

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

## プロジェクト

### AIコーディングツール

<table>
  <thead>
    <tr>
      <th align="left">プロジェクト</th>
      <th align="left">言語</th>
      <th align="left">ライセンス</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <a href="https://github.com/xzawed/claude-grok-build-plugin"><strong>claude-grok-build-plugin</strong></a><br>
        Claude Code からコーディング作業を xAI の Grok Build CLI に渡すプラグインです。料金は従量課金の API ではなく xAI のサブスクリプションに請求され、プラグインが変更を代わりにコミットすることはありません。
      </td>
      <td>TypeScript</td>
      <td>MIT</td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/xzawed/claude-antigravity-plugin"><strong>claude-antigravity-plugin</strong></a><br>
        Claude Code のフロントエンド UI、複数ファイルにまたがる作業、ブラウザでのエンドツーエンド確認を Antigravity に任せる MCP プラグインです。サブスクリプションの CLI またはアプリ、あるいは Gemini API で接続します。
      </td>
      <td>TypeScript</td>
      <td>Apache-2.0</td>
    </tr>
  </tbody>
</table>

### 認証 / SDK

<table>
  <thead>
    <tr>
      <th align="left">プロジェクト</th>
      <th align="left">言語</th>
      <th align="left">ライセンス</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <a href="https://github.com/xzawed/KeyCloakSDK"><strong>KeyCloakSDK</strong></a><br>
        OIDC/OAuth2 と Admin REST API を、九つの言語で同じ API の形として扱う Keycloak クライアントです。トークン検証は各言語のライブラリの既定ではなく、SDK 自身の検査を使います。
      </td>
      <td>Java, Python, Node.js, Go, C#, PHP, Rust, Ruby, Kotlin</td>
      <td>Apache-2.0</td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/xzawed/keycloak-sdk-php"><strong>keycloak-sdk-php</strong></a><br>
        <a href="https://github.com/xzawed/KeyCloakSDK">KeyCloakSDK</a> に含まれる PHP SDK の読み取り専用ミラーで、<a href="https://packagist.org/packages/xzawed/keycloak-sdk">Packagist</a> には <code>xzawed/keycloak-sdk</code> として公開しています。変更は KeyCloakSDK で行い、このリポジトリには直接コミットしません。
      </td>
      <td>PHP</td>
      <td>Apache-2.0</td>
    </tr>
  </tbody>
</table>

### コード品質

<table>
  <thead>
    <tr>
      <th align="left">プロジェクト</th>
      <th align="left">言語</th>
      <th align="left">ライセンス</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <a href="https://github.com/xzawed/SCAManager"><strong>SCAManager</strong></a><br>
        自分で運用する、GitHub 向けのコード品質サービスです。push とプルリクエストのたびに静的解析と Claude による差分レビューを 0 から 100 の点数にまとめ、希望すればその点数で承認やマージを行い、チャット、メール、Webhook、GitHub に通知します。
      </td>
      <td>Python</td>
      <td>Apache-2.0</td>
    </tr>
  </tbody>
</table>

### 言語

<table>
  <thead>
    <tr>
      <th align="left">プロジェクト</th>
      <th align="left">言語</th>
      <th align="left">ライセンス</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <a href="https://github.com/xzawed/Mathless"><strong>Mathless</strong></a><br>
        変わりやすいルールを書くための、小さな静的型付け言語です。コンパイラは C ABI でホストが読み込むネイティブモジュールを生成するので、ソースは配布せず、ホストをビルドし直す必要もありません。
      </td>
      <td>Rust</td>
      <td>Apache-2.0 OR MIT</td>
    </tr>
  </tbody>
</table>

### アーカイブ

これらのリポジトリはアーカイブ済みです。

<table>
  <thead>
    <tr>
      <th align="left">プロジェクト</th>
      <th align="left">言語</th>
      <th align="left">ライセンス</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <a href="https://github.com/xzawed/CustomWebService"><strong>CustomWebService</strong></a> · アーカイブ<br>
        アーカイブされたノーコードのプラットフォームで、無料の公開 API を選び、作りたいサービスを文章で説明すると HTML・CSS・JavaScript のサイトを生成して専用のサブドメインに公開していました。サービスは 2026年8月31日に終了しています。
      </td>
      <td>TypeScript</td>
      <td>Proprietary</td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/xzawed/ArcanaInsight"><strong>ArcanaInsight</strong></a> · アーカイブ<br>
        アーカイブされた占いサイトで、アニメ調のキャラクターと会話しながら、タロット、四柱推命、神占いの相談を韓国語・英語・日本語で受けられました。サービスは 2026年8月31日に終了しています。
      </td>
      <td>TypeScript</td>
      <td>MIT</td>
    </tr>
  </tbody>
</table>

## リンク

- GitHub: [github.com/xzawed](https://github.com/xzawed)
- DEV.to: [dev.to/xzawed](https://dev.to/xzawed)
- ソウル、大韓民国
