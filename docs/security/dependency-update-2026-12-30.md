# 依存関係の脆弱性対応記録（2026-12-30）

## 調査結果と対応

| 対象 | 更新前の調査結果 | 対応 | 更新後の調査結果 |
| --- | --- | --- | --- |
| Frontend | `npm audit` で 27 件（critical 5、high 14、moderate 8） | Axios、Vue、Vite、Vitest、Tailwind、TypeScript ESLint と間接依存を更新 | Node 22.13.0 で `npm ci` 後、0 件 |
| Backend | Spring Boot 3.5.7 が OSS サポート終了。解決済み Spring Framework 6.2.12 は [CVE-2026-41848](https://spring.io/security/cve-2026-41848/) の影響バージョン | Spring Boot 4.1.4 へ更新し、スターター構成と Actuator の import を移行 | `runtimeClasspath` の Maven 依存 113 件を OSV に照合し、該当 0 件 |

Frontend では直接依存の最小バージョンを修正版へ上げ、`package-lock.json` も再生成した。主な修正対象は [Axios](https://github.com/advisories/GHSA-43fc-jf86-j433)、[Vue server renderer](https://github.com/advisories/GHSA-g2v6-rqmx-r4w6)、[Vite](https://github.com/advisories/GHSA-p4f5-76q4-ffq7)、[Vitest](https://github.com/advisories/GHSA-5xrq-8626-4rwp) など。Tailwind の更新により、古い `@tailwindcss/oxide` 経由の脆弱な `tar` も依存ツリーから外れた。

Backend は [Spring Boot 3.5 系の OSS サポート終了](https://github.com/spring-projects/spring-boot/milestone/346) と、[Spring Boot 4.1.4 の依存関係更新](https://github.com/spring-projects/spring-boot/releases/tag/v4.1.4) を踏まえて移行した。4.1.4 は Spring Framework 7.0.12、Spring Security 7.1.4、Tomcat 11.0.30、PostgreSQL JDBC 42.7.15 を管理する。Spring Boot 4 の [移行ガイド](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide) に従い、Web MVC と Flyway のスターターを使用する。

既存コードと HTTP JSON 契約は Jackson 2 に依存するため、Spring Boot 4 の `spring-boot-jackson2` と `spring.http.converters.preferred-json-mapper=jackson2` を使用している。これは [Spring Boot が移行用に提供する非推奨の互換モジュール](https://docs.spring.io/spring-boot/4.1/reference/features/json.html#features.json.jackson2) であり、将来の 4.x 更新前に Jackson 3 への移行を検討する。

Dockerfile の JAR 選択パターンも修正した。以前は `plain.jar` が選ばれ、実行用 JAR の代わりに配布される可能性があった。

## 検証

- Frontend: Node 22.13.0 で `npm ci`、`npm run lint`、`npm run test:run`（111 件）、`npm run build` が成功。`npm ci` の監査結果は 0 件。
- Backend: `./gradlew test`（87 件）、`./gradlew spotlessCheck bootJar` が成功。テスト用 PostgreSQL に接続して配布 JAR を通常設定と `prod` プロファイルで起動。`/actuator/health/liveness` とリスト作成・snapshot の JSON 応答、`prod` での `/actuator/info` の未認証 401・認証済み 200 を確認。
- Docker: `docker build -t otsukailist-backend:security-2026-12-30 backend` が成功。
- OSV: `./gradlew dependencies --configuration runtimeClasspath` で得た解決済み Maven 座標を [OSV API](https://osv.dev/docs/#tag/api/operation/OSV_QueryAffectedBatch) の `querybatch` に送信して照合。これは実行時依存の既知アドバイザリの調査であり、Gradle のビルドプラグインや Docker ベースイメージのスキャンは含まない。
