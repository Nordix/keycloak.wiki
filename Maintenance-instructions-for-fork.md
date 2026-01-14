# Maintenance instructions for fork

This page describes the general maintenance and release process for the Nordix Keycloak fork.

If you are performing a release and prefer exact, working example commands instead of placeholders, you can jump directly to [Example: Releasing 26.5.0-nordix-1](#example-releasing-2650-nordix-1-command-by-command)

## Creating new release track

Create new branch off from the base upstream tag

```
git checkout <upstream-version>
git checkout -b <upstream-version>-nordix
```

Check the list of patches that will be still needed based on the list of patches that were in previous branch 

```
git log <previous-upstream-version>-nordix
```

Start to apply them from oldest to the newest

```
git cherry-pick <hash>
```

Sort out merge conflicts by carefully comparing the changes in the new base branch and the old base branch vs the change being cherry-picked. Compile and try to run minimal tests to before completing each cherry-pick.

Depending on Keycloak version, pick older JDK version

```
sdk use java 17.x.y-tem
```

Run tests that cover some of the changes

```
./mvnw clean install -DskipExamples -DskipTests

# e2e test for LDAP federation and LDAP password policy
./mvnw test -Pauth-server-quarkus -pl testsuite/integration-arquillian/tests/base -Dkeycloak.logging.level=debug -Dtest=org.keycloak.testsuite.federation.ldap.**
./mvnw test -Pauth-server-quarkus -pl testsuite/integration-arquillian/tests/base -Dkeycloak.logging.level=debug -Dtest=org.keycloak.testsuite.federation.ldap.UserFederationLdapConnectionTest

# unit test for reloading Keystore 
./mvnw test -Pauth-server-quarkus -Dtest=org.keycloak.keystore.TestReloadingKeystore

# e2e test for Vault SPI support for client secrets
./mvnw test -f tests/pom.xml -Dtest=ClientVaultTest
```


## Create a release

1. Go to https://github.com/Nordix/keycloak/releases and click "Draft a new release".
2. Click "Choose a tag" and write a new tag, for example `26.0.0-nordix-1` and click "Create new tag" in the popup
3. Choose target branch for the tag, for example "26.0.0-nordix"
4. Click "Generate release notes" to get the commit/change link
Note that link like https://github.com/Nordix/keycloak/compare/26.0.0...26.0.0-nordix-1 will not work before tag `26.0.0-nordix-1` has been published, and before the Nordix clone is synchronized with new upstream commits and tags
5. Use release notes from some earlier release as template
6. Click "Publish release"


# Example: Releasing 26.5.0-nordix-1 (command-by-command)

This section provides a concrete, end-to-end example of releasing a Nordix Keycloak version based on an upstream Keycloak release.

While the steps above describe the general process, this example exists because release engineers often need exact, copy-pasteable commands for a real release rather than theoretical placeholders.

The commands below show how Keycloak 26.5.0 was taken as the upstream base and how Nordix-specific downstream commits were identified, cherry-picked, and released as 26.5.0-nordix-1, without modifying versions or producing build artifacts.

This example can be used as a reference template for future Nordix Keycloak releases by replacing the version numbers and commit SHAs accordingly.

## Clone Nordix fork
```
git clone https://github.com/Nordix/keycloak.git
cd keycloak
```

## Add upstream and fetch everything
```
git remote add upstream https://github.com/keycloak/keycloak.git
git fetch upstream --tags
git fetch origin --tags
```

## Find downstream-only commits from previous Nordix release
```
git checkout 26.2.12-nordix-1
git log upstream/26.5.0..26.2.12-nordix-1 --oneline
```

## Create new Nordix branch from upstream 26.5.0
```
git checkout -b 26.5.0-nordix upstream/26.5.0
```

## Cherry-pick downstream commits (example)
```
git cherry-pick <commit-sha-1>
git cherry-pick <commit-sha-2>
git cherry-pick <commit-sha-3>
```


If conflicts occur at cherry-pick, you will have to fix the conflicts and continue the cherry-pick using:
```
git add <files>
git cherry-pick --continue
```

In certain cases, cherry-picking the upstream rebased PRs may be more convenient than picking downstream commits from older releases.

## Push branch and create release tag
```
git push origin 26.5.0-nordix
git tag -a 26.5.0-nordix-1 -m "Nordix Keycloak 26.5.0 source release"
git push origin 26.5.0-nordix-1
```

## Publish GitHub release
```
https://github.com/Nordix/keycloak/releases/new
Tag: 26.5.0-nordix-1
Target: 26.5.0-nordix
```
