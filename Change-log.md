# Portalkit Change log

## 4.3.1 - 2026-09-03
* AuthenticationService (all three variants: classic, spring-mongo, spring-psql) got two additional auth token encryption algorithms: AES-GCM (shortcut "A") and ChaCha20-Poly1305 (shortcut "C"). Both are authenticated, so a manipulated token is rejected instead of being decrypted into something arbitrary, both use a fresh random nonce per token, so the same token encrypts to a different string every time, and both encode their output with base64url, which is link safe and roughly half as long as the blowfish hex form.
* The phrase configured for one of the two new algorithms is stretched into a full entropy 256 bit key with PBKDF2WithHmacSHA256, so a human chosen phrase does not end up as the raw cipher key. Blowfish is unchanged. For a new setup generate the phrase randomly, e.g. with `openssl rand -base64 32`.
* Nothing changes on upgrade. The default algorithm remains whatever the application configures in pk-auth.json, and every algorithm listed there stays available for decryption regardless of which one is the default. Switching "authenticationAlgorithm" to "A" therefore only affects newly issued tokens, already issued blowfish tokens keep validating as long as their entry stays in the config - no migration, nobody gets logged out.
* Fixed the count method of the jdbc AuthTokenDAO and ForeignIdDAO, which counted a column "id" that does not exist in those tables, it is "accid".
* MatchService uses three distinct cache configurations (owners, targets, matched) instead of pointing all three caches at the same config name.
* Dependency updates: jackson-databind 2.15.3 -> 2.18.9, postgresql driver 42.7.11 -> 42.7.12 (https://github.com/anotheria/portalkit/pull/68).

## 4.3.0 - 2026-07-24
* MongoDB driver upgrade from 4.1.1/4.1.2 to 5.9.0, morphia from 2.4.3 to 2.5.0. The org.mongodb artifacts (core, sync, bson, reactivestreams, ...) are managed by mongodb-driver-bom now, so they always resolve to one consistent version, mongodb-driver-legacy is pinned to the same version separately because it is not part of the bom. Depending projects which pinned mongo driver artifacts on their side should drop those pins.
* Added accountservice-spring-psql, the spring-data-with-postgres variant of AccountService, for integration into spring-boot projects.
* Added convenience methods for attribute handling to AccountSettingsAPI.

## 4.2.8 - 2026-06-04
* Version upgrade for ano-util to 4.0.5
* ano-util 4.0.4 introduced security update for bcprov library. Unfortunately this upgrade broke PersonalDataService which uses blowfish with keys longer then 448 bits. ano-util 4.0.5 solves this, it uses forked BlowfishEngine without the limit.

## 4.2.7 
* https://github.com/anotheria/portalkit/issues/66 - gRPC channel leak fix

## 4.2.6
  - d4652046 — PostgreSQL JDBC driver upgrade to 42.7.11 (CVE fix, Dependabot #63)
  - b8b5e2aa — Remove H2 dependency and H2-backed tests from all services
  - 7f7ce4ef — Add AGENTS.md with project conventions and CLAUDE.md pointer
  - e4f67e07 — kafka-clients upgrade to 3.9.2 (CVE fix, Dependabot #61/#62)

## 4.2.5 - 2026-02-25
* Add NullRelation cache to Relation Service to speed up RelationService.


## 4.2.4 - 2026-02-19
* Bugfix release for 4.2.3 

## 4.2.3 - 2026-02-13
* https://github.com/anotheria/portalkit/issues/60
* Broken release, do not use

## 4.2.2 - 2026-01-02
* Updated broken dependency in pom which prevented depending projects from building.

## 4.2.1 - 2026-01-01
* This release contains for the first time spring-data variations of services based on mongo-db.
* Added option to force NO-SSL in mongo connections (AccountSettingsService and StorageService)
* https://github.com/anotheria/portalkit/issues/50 - Port AuthenticationService to Spring-Data-with-Mongo
* Port Accountservice to Spring-Data-with-Mongo
* https://github.com/anotheria/portalkit/pull/47
* https://github.com/anotheria/portalkit/issues/56 - Port ForeignIdService to Spring-Data-with-Mongo

## 4.1.0 - 2024-08-24
* https://github.com/anotheria/portalkit/pull/38
* https://github.com/anotheria/portalkit/pull/39
* https://github.com/anotheria/portalkit/issues/44

## 4.0.6 - 2024-08-12
* https://github.com/anotheria/portalkit/issues/37

## 4.0.5 - abandoned.

## 4.0.2 - 2024-04-16
* Minor improvements in Async-Brokers, Better handling of NOOP Packets.

## 4.0.1 - 2024-02-19
* Fix in AsyncExecutor, that would stop current thread in case of an error and run out of threads eventually.

## 4.0.0 - 2023-12-29
* Migration to Java11+
* Dependency updates for all relevant dependencies (for JDK update)

## 3.1.0 - 2023-09-15
* Added PhoneVerification Service to perform mobile phone verification via Twilio Verification Service.

## 3.0.1 - 2023-09-11
* Minor changes in dependencies (alerts, updates).
