
# "Token Authentication"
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

