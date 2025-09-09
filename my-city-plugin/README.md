# My City Plugin

Provides a shortcode [my_city] to display the user's city and country using browser geolocation (with fallback). No user data is stored.

## Installation
1. Upload the `my-city-plugin` folder to your WordPress plugins directory.
2. Activate the plugin from the Plugins menu.

## Usage
Add the `[my_city]` shortcode to any post or page. The user's city and country will be displayed if available, or a fallback message if not.

## Structure
- `my-city-plugin.php`: Main plugin file
- `admin/`: Admin logic (not used in this version)
- `public/`: Frontend logic and assets
- `includes/`: Shortcode logic
- `tests/`: Test files

## Privacy
- No user location data is stored or transmitted to third parties.
