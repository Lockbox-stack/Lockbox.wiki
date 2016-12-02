Lockbox API is available at the Docker Hub registry as the image named [Lockbox.Server](https://hub.docker.com/r/lockbox/lockbox.server).

```
docker pull lockbox/lockbox.server
docker run -p 5000:5000 lockbox.server
```

You can also use the _docker-compose_:

```
git clone https://github.com/Lockbox-stack/Lockbox.Server
docker-compose up
```