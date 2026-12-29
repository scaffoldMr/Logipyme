# LogiPyme WMS — MVP local

## Ejecutar
1. Descomprime el ZIP.
2. Publica la carpeta completa en un hosting estático HTTPS (por ejemplo GitHub Pages) o ejecútala en `localhost`.
3. Abre la URL desde Safari (iPhone) o Chrome (Android).
4. Crea una cuenta. No uses una contraseña que utilices en otros servicios.
5. En iPhone: Safari → Compartir → Añadir a pantalla de inicio. En Android: menú de Chrome → Instalar aplicación / Añadir a pantalla principal.

No abras `index.html` directamente desde Archivos como `file://`: IndexedDB, Web Crypto y Service Worker requieren un origen seguro. `localhost` es válido para desarrollo; para el teléfono se necesita HTTPS. El manifest y el service worker están incluidos, pero el navegador puede exigir iconos de aplicación para una experiencia de instalación completa.

## Incluye
- Registro e inicio/cierre de sesión local.
- Datos de cada cuenta cifrados con AES-GCM; clave derivada mediante PBKDF2 (310.000 iteraciones).
- IndexedDB persistente.
- Inventario, entradas/salidas e historial de movimientos.
- Servicios de transporte, estados, costos estimados.
- Calculadora de costos con margen calculado sobre precio de venta.
- Parámetros por cuenta, clientes, reportes CSV.
- Respaldo JSON cifrado; importación por combinación de IDs sin sobrescribir registros existentes.

## Límites importantes
Es un prototipo local, no un WMS multiusuario empresarial. La separación de cuentas y el cifrado reducen exposición casual, pero no protegen contra malware, extensiones maliciosas, XSS, acceso físico al dispositivo desbloqueado ni un atacante que copie los datos y pueda intentar adivinar contraseñas. No hay recuperación de contraseña: si se pierde, se pierde el acceso a los datos cifrados. Los respaldos también requieren la misma contraseña. No existe sincronización entre dispositivos ni control de acceso remoto.

## Cálculos
- Combustible: km / rendimiento × precio por litro.
- Conductor: horas × costo por hora.
- Mantención: km × costo por km.
- Costos indirectos: porcentaje sobre costos directos.
- Margen: (precio venta − costo total) / precio venta × 100.
- Precio mínimo para margen objetivo: costo total / (1 − margen objetivo).

Los parámetros iniciales son ejemplos ilustrativos y deben sustituirse por valores reales. En el registro de servicios se estima combustible desde kilómetros y rendimiento; el campo de combustible del formulario se utiliza como gasto ingresado cuando se captura el servicio (revisar la estimación según los datos de la operación).

## Alcance de esta primera etapa
El MVP permite crear y editar productos, registrar entradas y salidas, registrar servicios y cambiar su estado, clientes, parámetros, cálculo de rentabilidad, exportación e importación de respaldos y CSV. No incluye sincronización cloud, permisos granulares, facturación tributaria, IVA desglosado en cotizaciones, Excel XLSX ni gestión avanzada de conductores/vehículos.
