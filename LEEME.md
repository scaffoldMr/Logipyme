# LogiPyme WMS v1

## Tecnología
PWA: un solo código para Android y iPhone, sin tiendas ni pagos. Expo y Flutter exigen más herramientas, y publicar en iPhone requiere cuenta pagada de Apple.

## Instalar desde el teléfono
Requiere HTTPS (o localhost); abrir index.html como archivo no funciona.
1. Descomprime el ZIP.
2. En github.com crea un repositorio público y sube todos los archivos (Add file > Upload files).
3. Settings > Pages > Deploy from a branch > main > Save.
4. Abre la dirección https que entrega GitHub.
5. Android (Chrome): menú > Instalar aplicación. iPhone (Safari): Compartir > Agregar a inicio.
6. Ábrela una vez con Internet; después funciona sin conexión.

El repositorio publica solo el código, no tus datos. Al actualizar archivos, cambia `logipyme-v1` en sw.js.

## Seguridad y límites
- Cada cuenta se cifra con AES-GCM y una clave derivada de la contraseña (PBKDF2). No se guarda la contraseña. Usuario, nombre y empresa quedan visibles.
- Sin recuperación de contraseña. La sesión se cierra al recargar o cerrar la app.
- Quien use el teléfono puede borrar los datos. Un código malicioso en el mismo sitio o un equipo infectado podrían leerlos con la sesión abierta.
- El navegador puede borrar el almacenamiento, y la app instalada en iPhone puede no compartirlo con Safari: exporta respaldos con frecuencia.
- No hay sincronización entre teléfonos.
- El respaldo está cifrado; los CSV no.

## Cálculo
Combustible = km / rendimiento x precio (se corrigió la suma indicada en el requerimiento).
Total = directos x (1 + indirectos) + administrativos.
Precio mínimo = costo / (1 - margen).

## Pendiente
Exportación .xlsx nativa (el CSV abre en Excel), tarifas estructuradas por cliente y eliminación de bodegas o servicios.
