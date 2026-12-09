# BucketFS Java 6.0.0, released 2026-12-09

Code name: Dependency security fixes

## Summary

This release fixes three dependency vulnerabilities.

## Breaking Change

This release requires Java 17 for building and running and no longer supports Exasol version 8.x.

## Security

* Fixed [CVE-2026-137408](https://guide.sonatype.com/vulnerability/CVE-2026-137408?component-type=maven&component-name=org.eclipse.yasson%2Fyasson&utm_source=ossindex-client&utm_medium=integration&utm_content=1.8.1) (CPU exhaustion when parsing large numbers; CWE-400, severity 8.7) in dependency `org.eclipse.yasson:yasson:jar:3.0.5:runtime`.
* #94: Fixed [CVE-2026-119078](https://guide.sonatype.com/vulnerability/CVE-2026-119078?component-type=maven&component-name=commons-codec%2Fcommons-codec&utm_source=ossindex-client&utm_medium=integration&utm_content=1.8.1) (incorrect Blake3 key derivation guidance; CWE-1068, CWE-684, severity 6.9) in dependency `commons-codec:commons-codec:jar:1.19.0:test`.
* #92: Fixed [CVE-2026-116486](https://guide.sonatype.com/vulnerability/CVE-2026-116486?component-type=maven&component-name=org.objenesis%2Fobjenesis&utm_source=ossindex-client&utm_medium=integration&utm_content=1.8.1) (class loader type confusion; CWE-386, severity 2.0) in dependency `org.objenesis:objenesis:jar:3.3:test`.

## Dependency Updates

### Compile Dependency Updates

* Updated `jakarta.json.bind:jakarta.json.bind-api:3.0.3` to `3.0.4`

### Runtime Dependency Updates

* Updated `org.eclipse.yasson:yasson:3.0.5` to `3.0.7`

### Test Dependency Updates

* Updated `com.exasol:exasol-testcontainers:8.0.2` to `9.0.1`
* Updated `org.junit.jupiter:junit-jupiter-params:5.14.4` to `6.1.3`
* Updated `org.mockito:mockito-junit-jupiter:5.23.0` to `5.25.0`
* Updated `org.slf4j:slf4j-jdk14:2.0.19` to `2.0.20`

### Plugin Dependency Updates

* Updated `com.exasol:error-code-crawler-maven-plugin:2.1.1` to `2.1.3`
* Updated `com.exasol:project-keeper-maven-plugin:5.7.5` to `5.8.2`
* Updated `org.apache.maven.plugins:maven-artifact-plugin:3.6.1` to `3.7.0`
* Updated `org.apache.maven.plugins:maven-compiler-plugin:3.15.0` to `3.16.0`
* Updated `org.apache.maven.plugins:maven-deploy-plugin:3.1.4` to `3.2.0`
* Updated `org.apache.maven.plugins:maven-failsafe-plugin:3.5.6` to `3.6.1`
* Updated `org.apache.maven.plugins:maven-install-plugin:3.1.4` to `3.2.0`
* Updated `org.apache.maven.plugins:maven-surefire-plugin:3.5.6` to `3.6.1`
* Updated `org.codehaus.mojo:build-helper-maven-plugin:3.6.1` to `3.6.2`
* Updated `org.codehaus.mojo:versions-maven-plugin:2.21.0` to `2.23.0`
* Updated `org.jacoco:jacoco-maven-plugin:0.8.15` to `0.8.16`
* Updated `org.sonarsource.scanner.maven:sonar-maven-plugin:5.7.0.6970` to `5.8.0.7211`
* Updated `org.sonatype.central:central-publishing-maven-plugin:0.11.0` to `0.12.0`
