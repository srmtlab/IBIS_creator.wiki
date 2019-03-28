How to set up the development environment
===
To work on this app locally, please follow the instructions below.

### Build the app
```bash
git clone https://github.com/srmtlab/IBIS_creator.git
cd IBIS_creator
pip install -r requirements/local.txt
python3 SetUp.py
```

Open `local_settings.json` and add `localhost` and `127.0.0.1` in "ALLOWED_HOSTS"

### migrate database
```bash
python3 manage.py migrate --settings config.settings.local
python3 manage.py makemigrations IBIS_creator --settings config.settings.local
python3 manage.py migrate --settings config.settings.local
```

### run the app
```bash
python3 manage.py runserver --settings config.settings.local
```