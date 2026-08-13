# GLPI

Infraestrutura de produção do GLPI usando a imagem oficial [`glpi/glpi`](https://hub.docker.com/r/glpi/glpi), sem depender do código-fonte do GLPI em outro repositório.

## 📦 Instalação

1. Clone o repositório:

```bash
git clone https://github.com/listados/glpi-prod.git
cd glpi-prod
```

2. Crie uma copia do .env.example:

```bash
cp .env.example .env
```

3. Rode o comando docker para iniciar o projeto:

```bash
docker compose up -d
```

O GLPI instala/atualiza o schema do banco automaticamente no primeiro start (usa as variáveis `GLPI_DB_*`).

## Volumes

- `/home/volumes/glpi/mysql` — dados do MySQL
- `/home/volumes/glpi/data` — config, files, marketplace e demais dados do GLPI (monta em `/var/glpi` no container)