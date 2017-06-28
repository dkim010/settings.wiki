* docker에 권한을 추가하면 sudo는 필요 없다.
* /var/lib/docker를 미리 다른 디스크로 마운트해놓자.

```
git clone https://github.com/getsentry/onpremise.git
cd onpremise
sudo make build
```

```
docker run --detach --name sentry-redis redis:3.2-alpine
docker run --detach --name sentry-postgres --env POSTGRES_PASSWORD=secret --env POSTGRES_USER=sentry postgres:9.5
docker run --detach --name sentry-smtp tianon/exim4
```

```
sudo docker run --detach --link sentry-redis:redis --link sentry-postgres:postgres \
    --link sentry-smtp:smtp --env SENTRY_SECRET_KEY=secret \
    --name sentry-web --publish 11900:11900 sentry-onpremise run web
sudo docker run --detach --link sentry-redis:redis --link sentry-postgres:postgres \
    --link sentry-smtp:smtp --env SENTRY_SECRET_KEY=secret \
    --name sentry-worker sentry-onpremise run worker
sudo docker run --detach --link sentry-redis:redis --link sentry-postgres:postgres \
    --link sentry-smtp:smtp --env SENTRY_SECRET_KEY=secret \
    --name sentry-cron sentry-onpremise run cron
```