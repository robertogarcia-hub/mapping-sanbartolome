# Proyecto Mapping San Bartolomé – Fase 2

Despliegue e implementación de un portal web informativo sobre puntos de interés (POI) de San Bartolomé utilizando **WordPress**, **MariaDB** y **phpMyAdmin** orquestados con **Docker Compose**.

## Estructura del proyecto

- `docker-compose.yml`: Definición de los servicios (`wordpress`, `db`, `phpmyadmin`) y volúmenes persistentes.
- `.env` / `backup.env`: Variables de entorno para la configuración de la base de datos (`.env` excluido mediante `.gitignore`).
- `capturas/`: Evidencias gráficas del despliegue, páginas y persistencia.
- `backup/`: Copias de seguridad de la base de datos (`wordpress.sql`) y de los archivos multimedia/plugins (`wp-content.zip`).

## Despliegue

1. Clonar el repositorio y copiar `backup.env` a `.env` configurando las contraseñas:
   ```bash
   cp backup.env .env