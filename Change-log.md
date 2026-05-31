# Portalkit Change log

## Current 4.2.6 - SNAPSHOT 
* https://github.com/anotheria/portalkit/issues/66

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
