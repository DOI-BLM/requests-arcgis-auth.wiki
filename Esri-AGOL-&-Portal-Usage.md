# Token Authentication Examples
## Non-Session Based:
```python
import requests
from requests_arcgis_auth import ArcGISPortalTokenAuth
r = requests.get(r'https://host/sharing/rest?f=json', auth = ArcGISPortalTokenAuth(username,password))
```

## Session Based:
```python
import requests
from requests_arcgis_auth import ArcGISPortalTokenAuth
s=requests.Session()
s.auth = ArcGISPortalTokenAuth(username,password)
r = s.get(r'https://host/sharing/rest?f=json')
```

# Token OR Web-tier (Kerberos/NTLM) Authentication Example ("General Handler")
The following will attempt to acquire a token and in the event of an HTTP Status Code 401 (un-authorized) it will inspect HTTP www-authenticate response headers for Kerberos and/or NTLM support.  If the server supports Kerberos or NTLM the auth handler will attempt authentication with the appropriate security provider.  
```python
from requests_arcgis_auth import ArcGISPortalAuth
auth = ArcGISPortalAuth(username,password)
```

# Kerberos Web-Tier Authentication Example
The users logged in identity can be leveraged if the client, server, and underlying domain all support Kerberos single-sign-on.  The advantage of this approach is that the user credentials do not need to be stored in memory.  The example can be used if the underlying site is known to support Kerberos.  
```python
from requests_arcgis_auth import ArcGISPortalAuth
auth = ArcGISPortalAuth()
```

# Enterprise Logins via SAML Example
The **ArcGISPortalSAMLAuth** authentication handler was developed to work with Portal and ArcGIS Online (AGOL) solutions (refereed to an 'Esri portal' from here on) that are federated to the Department of Interior (DOI) Security Assertion Markup Language (SAML) service.  This is an implementation of the Esri "Enterprise Logins" feature of an Esri portal solution.  The authentication to the DOI SAML service is setup to use requests-kerberos authentication with OPTIONAL Mutual Authentication.  This handler could theoretically support other 3rd party SAML services, but has not been developed or tested for that purpose.  

The authentication handler was developed as an *Authorization Code Grant* 'User Login' and will require a "Client ID" of an Esri portal registered application.  Further information of this login workflow can be found at http://resources.arcgis.com/en/help/arcgis-rest-api/index.html#/Authentication/02r30000009z000000/

```python
import requests
from requests_arcgis_auth import ArcGISPortalSAMLAuth
auth = ArcGISPortalSAMLAuth(client_id)
s = requests.session()
s.auth = auth
s.get("https://org.maps.arcgis.com/sharing/rest/portals/self?f=json")
```

*** Note: The ArcGISPortalSAMLAuth handler requires the requests_kerberos, requests_ntlm and BeautifulSoup4 modules.  