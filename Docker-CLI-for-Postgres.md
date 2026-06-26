### Pull the lastest image
```
docker pull postgres
```

### Run with default user (postgres)
```
docker run -d --name my-postgres \
  -e POSTGRES_PASSWORD=my-password \
  -v /path/to/local/volume:/var/lib/postgresql \
  -p 5432:5432 \
  postgres
```

### Docker Compose with yaml file
docker-compose.yaml
```
docker compose up -d
```