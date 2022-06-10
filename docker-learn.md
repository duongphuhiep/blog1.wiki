# Attach shell to container

```
docker exec -it a32dfbf5e5ece26a1afcfb10ea1bbe820fa669ea4f25139ff9770bb1bcf26816 bash
```

# Run SQL Server

```
docker run -d --name sql1 --hostname sql1 \
    -e "ACCEPT_EULA=Y" \
    -e "SA_PASSWORD=Passw0rd!" \
    -p 1433:1433 \
    mcr.microsoft.com/mssql/server:2019-latest
```