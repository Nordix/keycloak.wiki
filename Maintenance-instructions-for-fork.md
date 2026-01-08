# Maintenance instructions for fork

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
