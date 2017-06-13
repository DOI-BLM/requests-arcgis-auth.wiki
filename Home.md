Welcome to the requests-arcgis-auth wiki!

# Overview
This module provides python requests authentication handlers for the Esri ArcGIS Server and Portal products.  This supports the current deployment models: 
* Proprietary Esri ArcGIS for Server and Portal Token Authentication. 
* 'Web-tier' authentication using Kerberos or NTLM (Microsoft Integrated Windows Authentication)
* Portal for ArcGIS Enterprise Logins (OAuth2 with SAML)

# References
Information about the Esri ArcGIS for Server Token authentication can be found at: http://server.arcgis.com/en/server/latest/administer/windows/about-arcgis-tokens.htm

Information about the Esri Portal for ArcGIS Token Authentication can be found at: http://resources.arcgis.com/en/help/arcgis-rest-api/index.html#/Generate_Token/02r3000000m5000000/

Information on python requests can be found at: http://docs.python-requests.org/en/master/

OAuth2 via SAML authentication was developed based on https://www.prowestgis.com/there-and-back-again/

The authentication handlers were developed and tested using the standard python installation bundled with Esri ArcGIS for Desktop 10.3.1 (2.7.8) and the requests API.  