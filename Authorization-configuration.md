Spring Boot Adapter security-constraints provides the way to set the login-method to KEYCLOAK and configure the security-constraints at startup time (among others).

From keycloak configuration page (https://www.keycloak.org/docs/3.2/securing_apps/topics/oidc/java/spring-boot-adapter.html) we can find an example configuration of _application.properties_ file:


`#Roles admin and user may access to /profile`
`keycloak.securityConstraints[0].authRoles[0] = admin`
`keycloak.securityConstraints[0].authRoles[1] = user`
`keycloak.securityConstraints[0].securityCollections[0].patterns[0] = /profile`

`#Only admin is allow to /admin `
`keycloak.securityConstraints[1].authRoles[0] = admin`
`keycloak.securityConstraints[1].securityCollections[0].patterns[0] = /admin`

