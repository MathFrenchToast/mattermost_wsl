# WSl

Mattermost docker image for Clever Cloud deployment

We (WSL) use Mattermost for the community.
As we deploy on Clever Cloud, we need to sync a github repo to the application

see: https://www.youtube.com/watch?v=Y41CTcGsF_c

## Keycloak Custom Theme

We use a custom theme for Keycloak to match the World Sufficiency Lab branding.

### Theme Structure
The theme is located in `themes/theme/thesufficiencylab`. It includes:
- Custom CSS with brand colors (Yellow #ffcc33 and Green #008c4a).
- Logo image.
- Custom English translations for the login page.

### Bundling for Deployment
Keycloak requires themes to be packaged as JAR files for deployment in many environments (like Clever Cloud).

To bundle the theme:
1. Ensure the `META-INF/keycloak-themes.json` correctly describes the theme.
2. Package the contents of the `themes/` directory into a JAR:
   ```bash
   cd themes
   zip -r ../thesufficiencylab-theme.jar META-INF theme
   ```
3. The resulting `thesufficiencylab-theme.jar` should be placed in the Keycloak `providers/` directory.

