# OpenCloud en Docker

Este repositorio contiene una configuración básica para desplegar **OpenCloud** utilizando Docker.

## 📦 Requisitos

- Docker
- Docker Compose
- Dominio público (opcional pero recomendado)

## 🚀 Despliegue rápido

1. Clona el repositorio:

```bash
git clone https://github.com/tuusuario/opencloud-docker.git
cd opencloud-docker
```

2. Ejecuta el contenedor:

```bash
docker compose up -d
```

3. Accede a OpenCloud:

```
https://opencloud.genbyte.duckdns.org:9200
```

---

## 🐳 docker-compose.yml

```yaml
services:
  opencloud:
    image: opencloudeu/opencloud:latest
    container_name: opencloud
    entrypoint:
      - /bin/sh
    command: ["-c", "opencloud init || true; opencloud server"]
    environment:
      OC_URL: https://opencloud.genbyte.duckdns.org
      OC_LOG_LEVEL: info
      PROXY_TLS: "true"
      OC_INSECURE: "false"
      PROXY_ENABLE_BASIC_AUTH: "true"
      IDM_ADMIN_PASSWORD: "admin"
    volumes:
      - opencloud-config:/etc/opencloud
      - opencloud-data:/var/lib/opencloud
    ports:
      - "9200:9200"
    logging:
      driver: local
    restart: unless-stopped

volumes:
  opencloud-config:
  opencloud-data:
```

---

## ⚙️ Variables importantes

| Variable | Descripción |
|----------|------------|
| `OC_URL` | URL pública del servicio |
| `OC_LOG_LEVEL` | Nivel de logs |
| `PROXY_TLS` | Habilita TLS entre proxy y servicio |
| `OC_INSECURE` | Permite certificados no confiables |
| `PROXY_ENABLE_BASIC_AUTH` | Habilita autenticación básica |
| `IDM_ADMIN_PASSWORD` | Contraseña del usuario admin |

---

## 📁 Persistencia de datos

Los datos se almacenan en:

- `opencloud-config`
- `opencloud-data`

---

## 🔐 Seguridad

⚠️ Recomendaciones:

- Cambiar la contraseña de admin
- Usar HTTPS con certificados válidos
- Desactivar `PROXY_ENABLE_BASIC_AUTH` si no es necesario

---

## 📚 Documentación oficial

https://docs.opencloud.eu/docs/admin/getting-started/container/docker/

---

## 🧩 Notas

- Este setup usa `opencloud init` automáticamente al arrancar
- Preparado para producción básica con volúmenes persistentes
- Compatible con reverse proxy (NGINX, Traefik, etc.)

---
