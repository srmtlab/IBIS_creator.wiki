How to deploy the IBIS CREATOR
===
### Build the app
```bash
git clone https://github.com/srmtlab/IBIS_creator.git
cd IBIS_creator
pip install -r requirements/production.txt
python3 SetUp.py
```

Open `local_settings.json` and modify below variable
- ALLOWED_HOSTS : the host/domain names that IBIS CREATOR can serve
```json
"ALLOWED_HOSTS": ["example.com","example.jp"],
```
- STATIC_ROOT : The absolute path to the directory where will locate static files for deployment.
- If you publish data in IBIS CREATOR as Linked Open Data, you should set below variable
    - LOD : true
    - LOD_RESOURCE : IBIS CREATOR concept namespace to append app's element ID (Theme, node, ...)
    - LOD_GRAPH_URI : URI to identify RDF graph
    - VIRTUOSO_USER : user which has the permission to edit Virtuoso RDF store
    - VIRTUOSO_PASSWORD : password for VIRTUOSO_USER
    - VIRTUOSO_UPDATE_ENDPOINT : endpoint to renew RDF store

Collects the static files into STATIC_ROOT.
```bash
python3 manage.py collectstatic --settings config.settings.production
```

### migrate database
```bash
python3 manage.py migrate --settings config.settings.production
python3 manage.py makemigrations IBIS_creator --settings config.settings.production
python3 manage.py migrate --settings config.settings.production
```