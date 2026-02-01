https://docs.mattermost.com/administration-guide/configure/authentication-configuration-settings.html#email

CC_DOCKER_EXPOSED_HTTP_PORT="8065"

MM_EMAILSETTINGS_ENABLESIGNINWITHEMAIL="false"
MM_EMAILSETTINGS_ENABLESIGNINWITHUSERNAME="false"
MM_EMAILSETTINGS_ENABLESIGNUPWITHEMAIL="false"

MM_OPENIDSETTINGS_DISCOVERYENDPOINT="https://auth.thesufficiencylab.org/realms/wsl-prod/.well-known/openid-configuration"
MM_OPENIDSETTINGS_ENABLE="true"
MM_OPENIDSETTINGS_ID="mattermost"
MM_OPENIDSETTINGS_SECRET="********"
MM_SERVICESETTINGS_SITEURL="https://community.thesufficiencylab.org"
MM_CONFIG= idem as the postgresql url

https://docs.mattermost.com/administration-guide/configure/site-configuration-settings.html
https://docs.mattermost.com/administration-guide/configure/environment-variables.html

themes: https://docs.mattermost.com/end-user-guide/preferences/customize-your-theme.html#itab--Web-desktop--0_1-Web-desktop
theme custom https://docs.plusserver.com/en/security/keycloak/tutorials/create_custom_theme/