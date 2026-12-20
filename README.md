# jimmybuildings.com

Sitio de Jimmy Buildings LLC: una sola página bilingüe (ES/EN) contada como historia en 6 capítulos
(tarjeta virtual, obra 3D guiada por scroll, servicios, obra real, videos y cotizador por WhatsApp/correo).

- `html/` — la página estática (index.html + assets). three.js va incluido en `html/assets/js`.
- `docker-compose.yml` — nginx:alpine con etiquetas para el Traefik del VPS (entrypoint `websecure`, resolver `letsencrypt`).
- `nginx.conf` — servidor estático con caché para `/assets`.

## Desplegar en el VPS (primera vez)
```
cd /opt && git clone https://github.com/Nicaragua2018/jimmybuildings-web.git
cd /opt/jimmybuildings-web && docker compose up -d
```

## Actualizar
```
cd /opt/jimmybuildings-web && git pull
```
nginx sirve los archivos directo desde `html/`, así que no hace falta reiniciar.

## DNS
`A @ → 179.236.66.237` y `CNAME www → jimmybuildings.com`. No tocar los registros MX/TXT (correo Google Workspace).
