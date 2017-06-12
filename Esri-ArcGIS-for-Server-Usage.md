
# Token Authentication
## Non-Session Based: 
```python
import requests
from requests_arcgis_auth import ArcGISServerTokenAuth
r = requests.get(r'https://host/arcgis/rest/services?f=json', auth = ArcGISServerTokenAuth(username,password))
```

## Session Based:
```python
import requests
from requests_arcgis_auth import ArcGISServerTokenAuth
s = requests.Session()
s.auth = ArcGISServerTokenAuth(username,password)
r = s.get(r'https://host/arcgis/rest/services?f=json')
```

# Token OR Web-tier (Kerberos/NTLM) Authentication Example ("General Handler")
The following will attempt to acquire a token and in the event of an HTTP Status Code 401 (un-authorized) it will inspect HTTP www-authenticate response headers for Kerberos and/or NTLM support.  If the server supports Kerberos or NTLM the auth handler will attempt authentication with the appropriate security provider.  
```python
from requests_arcgis_auth import ArcGISServerAuth
auth = ArcGISServerAuth(username,password)
```

# Kerberos Web-Tier Authentication Example
The users logged in identity can be leverated if the client, server, and underlying domain all support Kerberos single-sign-on.  The advantage of this approach is that the user credentials do not need to be stored in memory.  The example can be used if the underlying site is known to support Kerberos.  
```python
from requests_arcgis_auth import ArcGISServerAuth
auth = ArcGISServerAuth()
```
