# Backup do banco de dados

Para criar um backup do banco de dados:

```bash
# sem compressão
docker compose exec db pg_dump -U ${PGUSER} ${PGDATABASE} > backup_$(date +%Y%m%d_%H%M%S).sql

# comprimido
docker compose exec db pg_dump -U ${PGUSER} ${PGDATABASE} | gzip > backup_$(date +%Y%m%d_%H%M%S).sql.gz
```

# Restauração do banco de dados

Para restaurar o banco de dados:

```bash
# sem compressão
cat backup_file.sql | docker compose exec -T db psql -U ${PGUSER} ${PGDATABASE}

# comprimido
gunzip -c backup_file.sql.gz | docker compose exec -T db psql -U ${PGUSER} ${PGDATABASE}
```

# Backup das fotos enviadas

Para fazer backup das imagens enviadas:

```bash
zip -r uploads_backup_$(date +%Y%m%d_%H%M%S).zip ./public/images/upload/
```
