# Explorador de objetos Mojang

Extensión real para AddonCreator: consulta una API y mejora campos existentes. Requiere la versión web publicada el 27 de noviembre de 2026 o posterior, con soporte `parameterTypes[].remote`. No es una aplicación oficial de Mojang.

## Qué cambia al activarla

- En **dar objeto**, **al usar un objeto** e **ingredientes de recetas**, el botón de búsqueda abre el mismo selector personalizado.
- El selector consulta **GitHub REST Contents API** para leer `mojang-items.json` del repositorio oficial **Mojang/bedrock-samples**.
- Muestra identificadores, búsqueda por nombre/ID, categorías declaradas y paginación. El atlas `item_texture.json` aporta imágenes cuando el identificador coincide; los demás objetos conservan un marcador de texto, no una textura inventada.
- Añade el bloque **dar objeto del catálogo**, con los parámetros objeto y cantidad. Usa la operación exportable `giveItem` existente.
- No ejecuta JavaScript descargado. La app implementa el transporte HTTP y el renderizador; esta extensión declara datos y vínculos.

## Probar en AddonCreator

1. Abre Extensiones y busca **Explorador de objetos Mojang**; entra a su detalle e instala.
2. Confirma **Activa en todos los proyectos** en Instaladas.
3. Abre un proyecto, entra a Recetas, crea una receta y elige una casilla de ingrediente.
4. Pulsa la lupa del campo **Objeto · catálogo de Mojang**. Verás el estado de consulta, el número real de objetos recibidos y el botón **Actualizar desde GitHub**.
5. Busca `diamond`, cambia de categoría o carga más resultados. Selecciona un objeto y confirma el ingrediente. Su valor será un ID como `minecraft:diamond`.
6. También funciona en el parámetro objeto de `giveItem` dentro del lienzo. Desactiva la extensión y el campo vuelve al selector integrado; al reactivarla recupera la API.

## Cómo funciona el manifiesto

```json
{
  "parameterTypes": [{
    "id": "online_items",
    "base": "item_id",
    "label": "Objeto · catálogo de Mojang",
    "storage": "text",
    "allowCustom": true,
    "remote": {
      "url": "https://api.github.com/repos/Mojang/bedrock-samples/contents/metadata/vanilladata_modules/mojang-items.json?ref=15701fa9c13923f12662984c32c124327e40e3d3",
      "itemsPath": "data_items",
      "idPath": "command_name"
    }
  }],
  "fieldBindings": [{"operation":"giveItem","index":0,"semanticType":"online_items"}]
}
```

`itemsPath` selecciona el arreglo del JSON; `idPath` toma el identificador de cada fila. `categories` clasifica por fragmentos del ID. `images` declara otra respuesta JSON y un prefijo HTTPS para las texturas. El esquema admite reutilizar estas reglas sin comprobar el nombre de esta extensión en el motor.

## Red, caché y límites

Solo HTTPS en `api.github.com` y `raw.githubusercontent.com`. Lectura pública sin contraseña ni token, sin cookies, con timeout de 12 segundos, límite de respuesta de 3 MB y máximo de 10000 registros. No se envía el proyecto ni la consulta de búsqueda: la búsqueda y filtros se ejecutan localmente después de descargar los datos.

La aplicación guarda la respuesta validada en IndexedDB durante 24 horas. Actualizar fuerza una consulta; si falla y existe caché, se conserva. Sin caché, se informa el error y permanecen las opciones integradas. GitHub puede limitar consultas anónimas. Un fallo del atlas no impide seleccionar objetos.

El commit de Mojang está fijado para reproducibilidad; no promete incluir objetos añadidos después. Una versión nueva de la extensión puede actualizar la referencia. Los nombres se derivan del identificador, no son traducciones oficiales. Los recursos se consultan desde Mojang y mantienen sus propios derechos y condiciones; MIT cubre únicamente este manifiesto y documentación.

## Publicación

Archivos obligatorios: `extension.json`, `README.md`, `LICENSE`. Publica una etiqueta `v1.0.0` que coincida con la versión JSON; registra repositorio y etiqueta en AddonCreator. El catálogo comprueba estructura, commit y SHA-256, y requiere revisión. El autor no obtiene permisos de publicación automática.

Referencias: https://docs.github.com/en/rest/repos/contents · https://github.com/Mojang/bedrock-samples · https://www.minecraft.net/usage-guidelines
