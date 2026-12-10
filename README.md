# renovate-sbt-osv-repro

Minimal reproduction: `osvVulnerabilityAlerts` does not cover sbt dependencies.

## Current behavior

`build.sbt` uses versions with known vulnerabilities, but Renovate reports no OSV vulnerability for them.
The updates are proposed as regular updates.

## Expected behavior

Renovate finds the OSV advisories (e.g. GHSA-jfh8-c2jp-5v3q for `log4j-core`, GHSA-3hw2-h67c-wq66 for `akka-http-core_2.13`) and raises security updates.
