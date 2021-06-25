Welcome to the slavkaone! 

Following list contains setup instructions for server deployment.

* create file: **slavkaone/backend/src/constants.py** containing following
  * PK = [private key of your account with founds for contract deployment]
  * PROVIDER = [http/s link to your node/provider]
    * If your provider is not POA based remove middleware injection in **/slavkaone/backend/ethereum.py**
  * FLASK_ENV = 'production'
  * TESTING = False
  * DEBUG = False
  * HOST = 'postgres'
    * if running locally to [yourIP]:5432
  * DATABASE = [psql db name, initialy 'postgres']
  * USER = [psql user name, initialy 'postgres']
  * PASSWORD = [psql password, initialy 'postgres']
  * SECRET_KEY = [your sqlalchemy password]

* in **slavkaone/frontend/src/constants.js**
  * set your own provider
  * set serverAddr, if running locally to [yourIP]:5000 otherwise to ''

* in **slavkaone/docker-compose.yml**
  * change all slavka.one for your domain name
  * change **staging** to **--force-renew**
* run **slavkaone/ssl_renew.sh**

* run **docker-compose build**

* run **docker-compose -d up**
