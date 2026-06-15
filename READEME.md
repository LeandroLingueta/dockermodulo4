# Ambiente Docker

## Copiar o arquivo de configuração

```bash
cp .env.example .env
```

## Subir o ambiente

```bash
docker compose up --build
```

## Visualizar logs

```bash
docker compose logs -f api
```

## Executar teste

```bash
docker compose exec api python -m pytest
```

## Encerrar os containers

```bash
docker compose down
```

## Remover volumes (quando necessário)

```bash
docker compose down -v
```

![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)