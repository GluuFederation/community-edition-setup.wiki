3.1.1 to 3.1.3:

1. Update OpenDJ/OpenLDAP schema files
2. Add new configuration properties to oxAuth configuration in LDAP:
    - “umaResourceLifetime”:2592000,
    - “authorizationRequestCustomAllowedParameters” : [
    ],
    - “legacyDynamicRegistrationScopeParam”: false,
    - “useCacheForAllImplicitFlowObjects”:false,
    - "umaGrantAccessIfNoPolicies":true,
3. Add new userCertificate atribute metadata.
4. Fix some attributes type: string –> boolean/generalizedTime/binary (emailVerified, phoneNumberVerified, updatedAt, picture). For both oxTrustMetaVersion and oxTrustExternalId change equality and substr to caseExactMatch and caseExactSubStringsMatch
5. Add missing oxAuthClainname: member_of to inum: %(inumOrg)s!0005!D2E0
6. Change RDN in all records:
```
   inum=<id>,ou=sector_identifiers,o=<org_inum>,o=gluu
   -->
   oxId=<id>,ou=sector_identifiers,o=<org_inum>,o=gluu
```
7. Create folder `/opt/gluu/jetty/oxauth/custom/i18n` if needed with "drwxr-xr-x 2 jetty jetty"
8. Create folder `/opt/gluu/jetty/identity/custom/i18n` if needed with "drwxr-xr-x 2 jetty jetty"
9. Copy file `oxauth_web_resources.xml` from `/install/community-edition-setup/output/jetty` to `/opt/gluu/jetty/oxauth/webapps`
10. Copy file `identity_web_resources.xml` from `/install/community-edition-setup/output/jetty` to `/opt/gluu/jetty/identity/webapps`
11. Backup/update war files.
12. Make sure `ce.gluu.info` is replaced with proper hostname of idp. See [3fec650](https://github.com/GluuFederation/community-edition-setup/commit/3fec650a062612f1a39593dbfd7b6b4cb0f95616)
