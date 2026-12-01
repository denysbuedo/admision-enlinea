# Estabilización 08 — Límite de solicitudes de autenticación

## Corrección por cambio de dominio — 2026-12-01

El sitio pasó a `https://convoca.reduniv.edu.cu`, pero el guard de origen conservaba el dominio anterior. Reproducción pública: login GET 200 y POST con Origin del dominio nuevo 403. Una regresión unitaria reproduce el rechazo del dominio nuevo y la aceptación incorrecta del retirado.

Desarrollado en dev y desplegado desde main `3d5718270c3589ede48ffd17cd1cdabc3bed421e`: dominio canónico compartido en `src/lib/site-config.ts` para el guard y los metadatos de página; el nuevo HTTPS se admite y el dominio anterior, HTTP y orígenes ajenos se rechazan. Se mantienen el rechazo de Fetch Metadata cruzado y la compatibilidad de clientes sin Origin. Instrucciones operativas de DEPLOY actualizadas.

- Validación: 182/182 pruebas locales y Linux (12 archivos), typecheck, lint focalizado y build aprobados. Build Linux del merge exacto con Bun 1.3.14 y Node 20 para tests, sin variables ni datos productivos en el candidato. Build activo `G8T7ozLys8skg4NHQ6jeI`.
- Backup `/opt/convoca-backups/domain-20261201-3d57182`: snapshot SQLite, restauración con integridad y todos los registros/esquema iguales, fuente anterior, build anterior verificado, unidad y entorno. Directorio 700, archivos de snapshot/configuración 600. Build intercambiado atómicamente, reversión preparada; activación 1,366 s.
- Verificación: login y catálogo 200; POST vacío del dominio nuevo 400 (llega a la validación del formulario), antiguo/ajeno/Fetch Metadata cruzado 403. Login administrativo y lectura administrativa públicos en el dominio nuevo 200; sesión de comprobación cerrada. Metadatos sociales apuntan al dominio nuevo.
- SQLite conserva exactamente todos los registros del snapshot, esquema e integridad; dueño/modo nexouser:nexouser 660. Servicio activo, sin migraciones, cambios de cuentas ni cambios de HAProxy/firewall. La contraseña temporal restablecida anteriormente sigue funcionando.

Fecha: 2026-11-13. SEG-006, primer alcance. Desarrollo en `dev`, integración y despliegue desde `main` `ca1814a509286fb3d0a7e6f2b79ec94f73517dad`.

## Cambio preparado

- Login: exige `application/json`, limita el cuerpo a 8 KiB antes de acumularlo en memoria y valida email/contraseña con `loginSchema`.
- Registro: exige `application/json` y limita el cuerpo a 16 KiB antes de analizarlo. La validación de registro existente sigue aplicándose después de parsear.
- El límite cuenta bytes realmente recibidos y no depende de que `Content-Length` esté presente o sea correcto. JSON mal formado devuelve 400, tipo no admitido 415 y exceso 413.
- No se cambian cookies, contraseñas, cuentas, esquema de datos ni configuración de producción.

## Validación

- Linux aislado: `bun install --frozen-lockfile`, typecheck y lint focalizado pasaron; Next informa que omite typecheck en build, por lo que se ejecutó aparte.
- Se añadieron cinco pruebas del lector: límite exacto, exceso sin `Content-Length`, longitud declarada excesiva, bytes UTF-8 y JSON mal formado. Las cinco pasan en Linux.
- Suite Linux con Node 22: 11 archivos y 175 pruebas aprobadas. Se actualizaron pruebas para declarar `Content-Type` y respetar las transiciones vigentes; el test de transacción usa SQLite temporal en disco.
- El servidor usa Bun 1.3.14. El build del candidato pasó en un worktree aislado de la VM con esa versión y dependencias congeladas. Vitest ejecutado con Bun 1.3.14 falla al importar Zod; por ello las pruebas de release se ejecutaron con Node 22. Fijar runtime y ejecutor continúa en CAL-001.
- Desplegado el 13/11/2026. El backup `/opt/convoca-backups/auth-body-20261113-ca1814a` contiene snapshot SQLite, código/configuración y build previo. La copia de BD y el ensayo de restauración pasaron `integrity_check`; el esquema y conteos del snapshot/restauración coincidieron. Backup protegido con directorio 700 y archivos 600.
- Verificación tras activar: servicio activo, cero reinicios adicionales; `/login` y `/api/programs` públicos 200; login/registro con cuerpo excesivo 413 y payload inválido 400. SQLite conservó integridad, esquema, dueño `nexouser` y modo `660`. Sin migraciones ni modificación de cuentas/datos de producción.

## Pendiente dentro de SEG-006

Actualización 14/11: el operador aplicó el cambio en `convoca_backend` y confirmó recarga exitosa. Dos consultas controladas verificaron sustitución de cabeceras falsas, una sola IP válida coincidente en XFF/X-Real-IP y origen TCP del proxy esperado. El puerto 3000 escucha en todas las interfaces sin reglas locales de firewall; falta acreditar el filtro de nube/red antes de confiar en esa IP para cuotas. El diseño y criterios de la siguiente entrega están en [LOGIN-RATE-LIMIT-PLAN](LOGIN-RATE-LIMIT-PLAN.md). Las observaciones del 13/11 siguientes describen el estado anterior del proxy.

- Revisión de solo lectura de HAProxy (13/11/2026): versión 2.9.10, servicio activo en `proxyinversoapp`. El frontend global usa `option forwardfor`; `nexo_backend` apunta a `10.46.6.74:3000`, pero no contiene reglas visibles para eliminar un `X-Forwarded-For` recibido ni establecer `X-Real-IP`. Otros backends sí eliminan el XFF entrante y establecen la IP fuente. No se hallaron reglas HAProxy de rate limiting. Tratar XFF como no confiable hasta corregir y verificar el backend CONVOCA.
- Desplegado en `main` `7414a27` un guard de origen para todas las rutas API mutables: login, registro, logout, administración de usuarios/universidades, notificaciones, programas y postulaciones. Rechaza `Sec-Fetch-Site: cross-site`, `Origin: null`, orígenes mal formados y cualquier origen distinto del dominio canónico en producción. Permite clientes sin `Origin` para conservar integraciones no navegador; la cookie `auth_token` continúa usando `HttpOnly`, `SameSite=Lax` y `Secure` en producción. `/api/admin/seed` sigue inerte con 410.
- Validación Linux aislada: instalación congelada con Bun 1.3.14, typecheck, lint focalizado, suite Node 20 (12 archivos, 181 pruebas) y build de producción aprobados. La base de pruebas quedó aislada en `/tmp/convoca-test-393bd73.db` y se eliminó al cerrar. El lint global local mantiene dos errores preexistentes ajenos al cambio (`programs/page.tsx`, `useAuth.ts`). El merge `7414a27` solo añade documentación sobre el commit validado; los archivos de aplicación y manifests de dependencias son idénticos.
- Despliegue verificado: checkout de producción limpio en `main` `7414a27`, servicio activo y build `U8Szu1zmVXTgy4XYnfgPc`. Respuestas directas y públicas: `/login` 200, `/api/programs` 200, mutación con Origin ajeno 403 y con Origin canónico inválido 400; solicitudes sin Origin conservan la validación normal. `Sec-Fetch-Site: cross-site` devuelve 403.
- Backup previo en `/opt/convoca-backups/same-origin-20261113-7414a27`: snapshot SQLite con integridad correcta y ensayo de restauración (9 tablas; esquema y conteos coincidentes), fuente previa, build previo, unidad systemd y `/opt/admision-enlinea/.env.production`. Directorio 700 y archivos 600. Tras activar: SQLite mantiene integridad, esquema, propietario `nexouser:nexouser` y modo `660`; no hubo migraciones ni cambios de cuentas/datos. Un primer intento revirtió automáticamente porque `curl` dirigió localhost al proxy Squid; se corrigió el healthcheck con bypass de proxy y la activación posterior pasó sin incidencias.
- No se modificó ni recargó HAProxy en esta entrega. Antes de usar IP para límites, hacer un cambio acotado en `nexo_backend`: eliminar XFF entrante y propagar una IP fuente confiable; respaldar configuración, validar con `haproxy -c`, recargar y comprobar rutas. Después decidir el limitador considerando un único proceso/reinicios y redes institucionales compartidas.
- Al cierre del 13/11 estaban pendientes el rate limiting y el saneamiento de cabeceras. El saneamiento quedó comprobado el 14/11 según la actualización anterior; persisten el prerrequisito de aislamiento del puerto y la implementación del limitador. El guard de origen/CSRF está desplegado desde `main` `7414a27`.

## Reversión

Para revertir esta parte, reactivar el build previo guardado en `next-before` y reiniciar el servicio; no restaurar ni sustituir SQLite. Clientes no navegador sin `Origin` siguen admitidos. Si una integración legítima envía un `Origin` distinto del dominio canónico, registrar su origen y revisar el caso antes de ampliar la lista. Los límites de cuerpo de login/registro ya desplegados se ajustan solo con evidencia y validación en `dev`.
