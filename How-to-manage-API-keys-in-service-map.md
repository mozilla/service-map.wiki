If you want to manage API keys, here's some help on how to do that in service-map.

service-map uses an RDS database to manage API keys, you can obtain the necessary credentials from logging into the service-map instance and cat'ing /etc/serviceapienv and using psql to connect to the `servicemap` database.

**How to list API keys in service-map?**

`SELECT * FROM apikey;`

**How to add API keys in service-map?**

Generate a new random key

`ruby -rsecurerandom -e "puts SecureRandom.hex(30)"`

Insert it into the apikeys table with a keyid + 1 of the highest key

`INSERT INTO apikey VALUES  (INSERT_KEYID, 'INSERT_USERNAME', crypt('INSERT_API_TOKEN', gen_salt('bf', 8)), 't', 'f', 'f', 'f');`

**How to delete API key in service-map?**

`DELETE FROM apikey WHERE keyid=INSERT_USER_KEYID;`
