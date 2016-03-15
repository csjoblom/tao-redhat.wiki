# API:

A restful API is in place to communicate with the mobile application as well as provide an expandable way to provide the data to other developers or the community in general. WordPress core has the framework for the API as such WP version 4.4 or higher is required.

Authentication:
An API key is required to connect to the API. This is located inside the Wordpress plugin and should not be shared with anyone outside of the project.

Endpoints:
All endpoints will use the root domain of the WordPress install. Followed by WP-json and finally the route.
Example:
/wp-json/wp_red_caps/v1/incident 
POST - Report and add a new incident.

Should the API key need to be reset, this can be done in the options page. However by default the button to generate a new API key is hidden. This was on purpose as currently all install of the mobile app will use the same key. Thus any resets to the API key would mean all mobile app users would need an update to connect again.

If you need to reset the API key you will need to unhide the reset button or open an issue here on GitHub so one of the contributors can help.

