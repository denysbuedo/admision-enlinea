# Deploy - CONVOCA

## Corrección de dominio — 1 de diciembre de 2026

- Dominio actual: `https://convoca.reduniv.edu.cu`. Main de aplicación `3d5718270c3589ede48ffd17cd1cdabc3bed421e`; build `G8T7ozLys8skg4NHQ6jeI`.
- El dominio canónico para el guard de origen y los metadatos se define en `src/lib/site-config.ts`; actualizar ambos mediante esa constante al cambiar el dominio y repetir las pruebas de origen.
- Suite local/Linux 182/182, typecheck, lint focalizado y build Linux Bun 1.3.14 aprobados. Login público administrativo y consulta administrativa 200; sesión de comprobación cerrada. Nuevo Origin válido, antiguos/ajenos rechazados.
- Backup verificado: `/opt/convoca-backups/domain-20261201-3d57182`; snapshot/restauración y todos los registros/esquema coincidentes, builds anteriores, fuente/unidad/entorno. Servicio activo; SQLite íntegra, datos idénticos y nexouser:nexouser 660. Sin migraciones ni cambios de proxy o cuentas. Detalle en `docs/STABILITY-08.md`.

## Endurecimiento de login/registro — 13 de noviembre de 2026

- Desplegado desde `main` `ca1814a509286fb3d0a7e6f2b79ec94f73517dad` en `vm-nexo`; build aislado con Bun 1.3.14, igual que la VM.
- Login limita JSON a 8 KiB; registro a 16 KiB; ambos validan `Content-Type` y cuentan los bytes reales recibidos. Login aplica Zod.
- Suite Linux/Node 22: 175/175; typecheck y lint focalizado correctos; build Linux/Bun 1.3.14 correcto.
- Respaldo `/opt/convoca-backups/auth-body-20261113-ca1814a`: SQLite snapshot con integridad y ensayo de restauración correctos, código/configuración y `.next` previo verificado idéntico. Permisos de respaldo 700/600.
- Tras activar: `/login` y `/api/programs` públicos 200; cuerpo excesivo en login/registro 413; payload inválido 400; SQLite íntegra y esquema sin cambios; servicio activo; permisos `nexouser:nexouser`, modo `660`.
- No se ejecutaron migraciones ni se modificaron cuentas o solicitudes. SEG-006 continúa: rate limiting, CSRF/origen y configuración HAProxy/TLS requieren revisión aparte.


## Ajuste de scroll de login — 5 de noviembre de 2026

- Desplegado en `main` `f9fb506742e9e184bc4f2ca9551b753f386195b3` en `/opt/admision-enlinea` (`vm-nexo`, servicio `admision-enlinea`).
- La cabecera pública permanece dentro del flujo y mide 72 px en escritorio/64 px en móvil. El contenedor del login ahora usa el viewport disponible descontando la cabecera.
- Chrome headless antes: 1440×900 → documento 972 px; 390×844 → 908 px. Después: documento 900 y 844 px respectivamente; sin overflow vertical.
- Build y typecheck Linux correctos. Respaldo previo: `/opt/convoca-backups/login-scroll-20261105`, con snapshot SQLite, código/configuración y build anterior. La BD viva no se sustituyó ni migró; snapshot y producción tienen integridad y contenido lógico coincidente. Dueño/modo `nexouser:nexouser`, `660`.
- Verificación posterior: `/login` y `/api/programs` HTTP 200; servicio activo.


## Entrega de flujos de admisión — 5 de noviembre de 2026

- Release `6664d6ea3dfe3ef198a0f0818c62de25b1dbc701` (`main`), desplegado en `vm-nexo` (`10.46.6.74`), aplicación `/opt/admision-enlinea`, servicio `admision-enlinea`.
- Build Linux aislado y `typecheck` correctos en `/opt/convoca-build-6664d6e`; el servicio se activó después de compilar.
- Respaldo previo en `/opt/convoca-backups/convoca-6664d6e-20261105`: snapshot SQLite consistente `sqlite-before.db`, código/configuración `source-config-before.tar.gz` y build anterior `next-before/`.
- La BD viva no se reemplazó ni migró. Integridad antes/después correcta, volcado lógico igual al snapshot y permisos de producción preservados (`nexouser:nexouser`, modo `660`).
- Verificación posterior: servicio activo; inicio y `/api/programs` responden 200; `/api/auth/me` sin sesión responde 401. El sitio público devuelve 200 en inicio, catálogo, login y registro.
- El checkout remoto quedó en `main`, commit desplegado y árbol limpio. Los flujos de postulación y revisión no se modificaron manualmente sobre datos reales.


## Despliegue verificado de CONVOCA — 28 de octubre de 2026

- Sitio activo: `https://convoca.reduniv.edu.cu/`.
- Aplicación: `/opt/admision-enlinea`; servicio `admision-enlinea`; usuario `nexouser`.
- Ejecutable Bun: `/home/nexouser/.bun/bin/bun`.
- Código del rediseño compilado: `7844d18`. Las revisiones posteriores exclusivamente documentales no requieren recompilar.
- Antes de desplegar se verificó la copia `/opt/convoca-backups/pre-convoca-20261028.tar.gz`. El build anterior está en `/opt/convoca-backups/next-pre-convoca` y la copia exacta de la BD previa al cambio en `/opt/convoca-backups/sqlite-pre-deploy.db`.
- La compilación Linux se preparó en `/opt/convoca-build-20261028` mientras producción seguía activa. Se detuvo el servicio solo para actualizar código y sustituir `.next`, se restauró la misma BD y se verificó HTTP 200 antes de finalizar.
- `sqlite.db` y `.env.production` son datos/configuración operativa, excluidos de Git. No reemplazarlos con archivos de un checkout ni publicar copias en GitHub. En instalaciones nuevas, ejecutar migraciones; en actualizaciones, conservar los datos existentes.
- Para consultar la aplicación desde la VM, usar `curl --noproxy '*' http://127.0.0.1:3000/`; el proxy del entorno puede devolver 503 si no se excluye localhost.
- Se verificaron públicamente `/`, `/programs`, `/login` y `/register`, además del logotipo, fuente local y metadatos sociales. No se ejecutaron escrituras ni flujos completos de admisión sobre producción.

La guía siguiente describe la instalación base. Para futuras actualizaciones se recomienda repetir la preparación en un directorio separado y conservar una versión recuperable antes de reiniciar.

Guia paso a paso para desplegar en Ubuntu 22.04.

Escenario de produccion:

- URL publica: `https://convoca.reduniv.edu.cu`
- El certificado TLS lo termina un HAProxy remoto.
- Este servidor solo expone la aplicacion Next.js por un puerto TCP.
- Puerto recomendado de la app: `3000`.

---

## 1. Conectarse al servidor

```bash
ssh root@<IP_DEL_SERVIDOR>
```

---

## 2. Actualizar sistema e instalar dependencias base

```bash
apt update && apt upgrade -y
apt install -y curl git build-essential python3 make g++ ufw
```

---

## 3. Instalar Node.js 20 LTS

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
apt install -y nodejs
node --version
# Debe mostrar v20.x.x
```

### Instalar Bun

```bash
curl -fsSL https://bun.sh/install | bash
source ~/.bashrc
bun --version
```

Si el servicio systemd no encontrara `bun`, confirma su ruta:

```bash
which bun
```

Y usa esa ruta absoluta en `ExecStart`.

---

## 4. Crear usuario no root

```bash
useradd -m -s /bin/bash nexouser
mkdir -p /opt/admision-enlinea
chown nexouser:nexouser /opt/admision-enlinea
```

---

## 5. Clonar repositorio (rama main)

```bash
su - nexouser
git clone https://github.com/denysbuedo/admision-enlinea.git /opt/admision-enlinea
cd /opt/admision-enlinea
git checkout main
```

---

## 6. Instalar dependencias

```bash
bun install
```

---

## 7. Crear archivo de variables de entorno

```bash
nano /opt/admision-enlinea/.env.production
```

Contenido:

```env
NODE_ENV=production
PORT=3000
HOSTNAME=0.0.0.0
DB_URL=file:sqlite.db
JWT_SECRET=<CAMBIAR_POR_UN_SECRETO_REAL>
```

Para generar secretos seguros:

```bash
openssl rand -hex 32
```

Configura JWT_SECRET con el secreto aleatorio generado. Las contraseñas administrativas se suministran solo al comando operativo, no al servidor web.

---

## 8. Esquema e inicialización administrativa

Solo en una instalación nueva, preparar el esquema con `bun run db:migrate`. En producción existente, no aplicar migraciones sin revisar y reconciliar primero el ledger; actualmente se ha observado vacío pese a existir tablas.

La creación del primer administrador se realiza por `bun run db:admin-init`, exclusivamente desde el servidor, sobre el archivo SQLite existente identificado por DB_URL absoluto. La recuperación conserva `bun run db:admin-password` y no modifica roles ni reactiva cuentas.

Seguir [ADMIN-OPERATIONS.md](docs/ADMIN-OPERATIONS.md) para respaldar, seleccionar el correo y leer la contraseña sin historial. No ejecutar estos comandos en cada despliegue. `/api/admin/seed` está retirado (410) y `/setup` lleva a login.

---

## 9. Construir la app

```bash
bun run build
```

Verifica que no haya errores.

---

## 10. Configurar systemd para auto-arranque

Volver a root:

```bash
exit
```

Crear el servicio:

```bash
nano /etc/systemd/system/admision-enlinea.service
```

Contenido:

```ini
[Unit]
Description=Admision en Linea (Next.js)
After=network.target

[Service]
Type=simple
User=nexouser
Group=nexouser
WorkingDirectory=/opt/admision-enlinea
EnvironmentFile=/opt/admision-enlinea/.env.production
ExecStart=/usr/bin/env bun run start -- -H 0.0.0.0 -p 3000
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Levantar el servicio:

```bash
systemctl daemon-reload
systemctl enable --now admision-enlinea
systemctl status admision-enlinea
```

Ver logs en tiempo real:

```bash
journalctl -u admision-enlinea -f
```

Presiona `Ctrl+C` para salir.

---

## 11. Configurar firewall

Como el TLS y el dominio publico estan delante en un HAProxy remoto, este servidor no necesita abrir `80` ni `443` salvo que tambien vaya a recibir trafico directo.

Configuracion recomendada, restringiendo el puerto de la app a la IP del HAProxy:

```bash
ufw allow 22/tcp
ufw allow from <IP_HAPROXY> to any port 3000 proto tcp
ufw enable
ufw status
```

Si aun no se conoce la IP del HAProxy y necesitas una prueba temporal:

```bash
ufw allow 3000/tcp
ufw status
```

Cuando se conozca la IP del HAProxy, elimina la regla abierta y deja solo la regla restringida:

```bash
ufw delete allow 3000/tcp
ufw allow from <IP_HAPROXY> to any port 3000 proto tcp
ufw status
```

---

## 12. Configuracion esperada en el HAProxy remoto

El HAProxy remoto debe:

- Terminar TLS para `convoca.reduniv.edu.cu`.
- Enviar el trafico hacia `http://<IP_DEL_SERVIDOR>:3000`.
- Preservar el encabezado `Host: convoca.reduniv.edu.cu`.
- Enviar `X-Forwarded-Proto: https`.
- Enviar `X-Forwarded-For` con la IP real del cliente.

Ejemplo orientativo de backend:

```haproxy
backend nexo_backend
    option httpchk GET /
    http-request set-header X-Forwarded-Proto https
    server nexo1 <IP_DEL_SERVIDOR>:3000 check
```

La configuracion final del HAProxy puede variar segun como este definido el frontend compartido y la gestion de certificados.

---

## 13. Verificar funcionamiento

Desde el propio servidor:

```bash
curl -I http://127.0.0.1:3000
```

Desde el servidor HAProxy o desde una maquina con acceso al puerto:

```bash
curl -I http://<IP_DEL_SERVIDOR>:3000 -H "Host: convoca.reduniv.edu.cu" -H "X-Forwarded-Proto: https"
```

Cuando el HAProxy este apuntando al servidor, abrir:

```text
https://convoca.reduniv.edu.cu
```

---

## 14. Actualizaciones futuras

```bash
# Conectarse al servidor
ssh nexouser@<IP_DEL_SERVIDOR>

cd /opt/admision-enlinea

# Actualizar codigo
git pull origin main

# Actualizar dependencias si cambiaron
bun install

# Ejecutar migraciones si hubo cambios de base de datos
bun run db:migrate

# Reconstruir
bun run build

# Reiniciar servicio
sudo systemctl restart admision-enlinea

# Ver logs
sudo journalctl -u admision-enlinea -f
```

Si el usuario `nexouser` no tiene `sudo`, reinicia el servicio como `root`.

### Restaurar la base SQLite desde un respaldo

Si el respaldo se creó como `root`, después de copiarlo al directorio de la aplicación restaura la propiedad y permisos del servicio antes de arrancarlo:

```bash
chown nexouser:nexouser /opt/admision-enlinea/sqlite.db
chmod 660 /opt/admision-enlinea/sqlite.db
for file in /opt/admision-enlinea/sqlite.db-wal /opt/admision-enlinea/sqlite.db-shm; do
  if [ -e "$file" ]; then chown nexouser:nexouser "$file"; chmod 660 "$file"; fi
done
sudo -u nexouser test -r /opt/admision-enlinea/sqlite.db
sudo -u nexouser test -w /opt/admision-enlinea/sqlite.db
```

No conserves en el archivo activo la propiedad `root:root` ni modo `600`: el servicio corre como `nexouser` y no podrá abrir la base.

---

## 15. Comandos utiles

| Accion | Comando |
|--------|---------|
| Ver estado del servicio | `systemctl status admision-enlinea` |
| Detener | `systemctl stop admision-enlinea` |
| Iniciar | `systemctl start admision-enlinea` |
| Reiniciar | `systemctl restart admision-enlinea` |
| Ver logs | `journalctl -u admision-enlinea -f` |
| Ver logs ultimas 100 lineas | `journalctl -u admision-enlinea -n 100` |
| Ver puertos abiertos | `ss -tlnp` |
| Probar app local | `curl -I http://127.0.0.1:3000` |
| Probar app como HAProxy | `curl -I http://<IP_DEL_SERVIDOR>:3000 -H "Host: convoca.reduniv.edu.cu" -H "X-Forwarded-Proto: https"` |

---

## Estructura de archivos en el servidor

```text
/opt/admision-enlinea/
├── .env.production          # Variables de entorno
├── sqlite.db                # Base de datos SQLite
├── src/                     # Codigo fuente
├── .next/                   # Build de Next.js generado
├── node_modules/            # Dependencias
└── package.json

/etc/systemd/system/
└── admision-enlinea.service
```

---

## Resumen de URLs

| URL | Descripcion |
|-----|-------------|
| `https://convoca.reduniv.edu.cu` | URL publica via HAProxy remoto |
| `http://<IP_DEL_SERVIDOR>:3000` | App expuesta para el HAProxy |
| `http://127.0.0.1:3000` | App local en el servidor |
| `bun run db:admin-init` | Inicialización local según docs/ADMIN-OPERATIONS.md |
