Welcome to the trober wiki!

## Deployment

Create the postgres database on heroku
```bash
heroku addons:create heroku-postgresql:hobby-dev -a app-name
```

This create a database url.

Add the service account secret for firebase

```bash
heroku config:set -a app-name FIREBASE_SERVICE_ACCOUNT_JSON_ENCODED=$(cat ~/serviceaccount.json | base64)
```

Seed the database with the first user

```bash
heroku run -a app-name /bin/trober task db:seed
```


## Troubleshooting

```bash
heroku run -a app-name /bin/trober migrate down
heroku run -a app-name /bin/trober migrate up
```

## Database connectivity

1. Install https://postgresapp.com/
1. heroku pg:psql --app app-name
