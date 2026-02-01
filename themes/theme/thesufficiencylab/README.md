# Keycloak Custom Theme: The Sufficiency Lab

This theme is inspired by [thesufficiencylab.org](https://www.thesufficiencylab.org/).

## Structure

- `login/`: Contains the login page customization.
- `login/resources/css/styles.css`: Custom CSS with brand colors.
- `login/messages/messages_en.properties`: Custom text labels.

## Installation

1. Copy the `thesufficiencylab` folder to your Keycloak `themes/` directory.
2. In the Keycloak Admin Console, go to **Realm Settings** > **Themes**.
3. Select `thesufficiencylab` for the **Login Theme**.
4. Save the changes.

## Customization

- To add a logo, place your logo file (e.g., `logo.svg`) in `login/resources/img/` and update `login/resources/css/styles.css` to use it in the `#kc-header-wrapper::after` block.
- Brand colors are defined in `:root` variables in `styles.css`.
