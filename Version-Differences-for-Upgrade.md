3.1.1 to 3.1.3:

1) Update OpenDJ/OpenLDAP schema files
1) Add new configuration properties to oxAuth configuration in LDAP:
    - “umaResourceLifetime”:2592000,
    - “authorizationRequestCustomAllowedParameters” : [
    “customParam1”,
    “customParam2”,
    “customParam3”
    ],
    - “legacyDynamicRegistrationScopeParam”: false,
    - “useCacheForAllImplicitFlowObjects”:false
1) Add new userCertificate atribute metadata.
1) Fix some attributes type: string –> boolean/generalizedTime/binary (emailVerified, phoneNumberVerified, updatedAt, picture).
1) Add missing oxAuthClainname: member_of to inum: %(inumOrg)s!0005!D2E0
1) Backup/update war files.