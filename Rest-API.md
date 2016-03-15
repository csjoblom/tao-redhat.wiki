# API:

A restful API is in place to communicate with the mobile application as well as provide an expandable way to provide the data to other developers or the community in general. WordPress core has the framework for the API as such WP version 4.4 or higher is required.

Authentication:
An API key is required to connect to the API. This is located inside the Wordpress plugin and should not be shared with anyone outside of the project.

Endpoints:
All endpoints will use the root domain of the WordPress install. Followed by WP-json and finally the route.
Example:
/wp-json/wp_red_caps/v1/incident 
POST - Report and add a new incident.


