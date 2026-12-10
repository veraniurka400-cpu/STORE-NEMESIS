# STORE NEMESIS

Explorador web de recursos de Roblox Creator Store.

## Estado
V1 inicial: interfaz adaptable, búsqueda por palabra clave, categorías, ordenamiento, tarjetas, miniaturas, copiar ID y abrir la ficha del recurso.

## Ejecutar
Abre `index.html` en un navegador o publica el repositorio con GitHub Pages.

## Integración con Roblox
La interfaz consulta el endpoint documentado de Toolbox Service: `https://apis.roblox.com/toolbox-service/v2/assets:search`.

La API es beta y puede cambiar. Si el navegador impide la petición por CORS, conecta un backend seguro (por ejemplo Render) como proxy. No pongas API keys ni secretos en el frontend.

## Límites actuales
- Las búsquedas se realizan cuando el visitante escribe; no es un espejo exhaustivo de todas las publicaciones de Roblox.
- Las imágenes y metadatos dependen de los datos devueltos por Roblox.
- Copiar ID y abrir Creator Store están disponibles cuando Roblox devuelve un ID.
- Una página web externa no puede insertar automáticamente recursos dentro de Roblox Studio.

## Fuente
[Documentación oficial: Creator Store queries](https://create.roblox.com/docs/projects/assets/api)
