# Cómo comprobar las fotos de un aviso público al migrar desde TwitterAPI.io

Imagina que un municipio publica el horario de reparto de agua en dos imágenes. El texto solo dice «Consulta los turnos de hoy». Tras cambiar de API, el titular llega al boletín, pero se pierde el horario del segundo barrio.

Antes de activar el boletín, elige un aviso público con dos fotos y anota su enlace, su identificador y el número de fotos que ves en la publicación original. La prueba consiste en localizar **ese mismo aviso** en la respuesta, una sola vez, y comprobar las dos imágenes en el orden en que se publicaron.

## Ejercicio sin cuenta ni clave

Estos datos son ficticios. Simulan una página en la que el aviso fijado aparece también en la cronología. El segundo aviso tiene una lista vacía y el tercero llega sin el campo de adjuntos. ¿Cuántos avisos distintos hay? ¿En cuál faltan datos para poder contar los adjuntos?

Copia el bloque completo en `avisos.py` y ejecuta `python3 avisos.py`. El ejemplo funciona sin conexión y usa únicamente la biblioteca estándar de Python.

```python
aviso = {
    "id": "101",
    "text": "Consulta los turnos de hoy",
    "media": [{"type": "photo"}, {"type": "photo"}],
}
pagina = {
    "data": {
        "pin_tweet": aviso,
        "tweets": [aviso, {"id": "102", "media": []}, {"id": "103"}],
    }
}


def contar_adjuntos(respuesta):
    datos = respuesta["data"]
    publicaciones = list(datos["tweets"])
    if datos.get("pin_tweet"):
        publicaciones.append(datos["pin_tweet"])

    resultado = {}
    for publicacion in publicaciones:
        identificador = str(publicacion["id"])
        adjuntos = publicacion.get("media")
        cantidad = len(adjuntos) if isinstance(adjuntos, list) else "revisar"
        if identificador in resultado and resultado[identificador] != cantidad:
            cantidad = "revisar"
        resultado[identificador] = cantidad
    return resultado


for identificador, cantidad in contar_adjuntos(pagina).items():
    print(identificador, cantidad)
```

| Aviso | Resultado | Decisión antes de publicar |
| --- | --- | --- |
| 101 | 2 | Cuenta una sola vez el aviso. Abre las dos fotos y coteja barrio, fecha y turno. |
| 102 | 0 | La respuesta trae una lista vacía. Si el original tenía una foto, investiga la discrepancia. |
| 103 | revisar | Falta la lista. Conserva el caso para revisión manual. |

El recuento incluye todos los adjuntos, también los vídeos. Dos listas de la misma longitud pueden contener fotos distintas. Confirma el contenido y el orden en el original.

## Comprobación con una respuesta real

`twitterapi.io` anunció el cierre del servicio el 19 de diciembre de 2026 ([aviso y detalles de reembolso](https://xfeedapi.com/docs/twitterapi-io-shutdown)). Para probar la lectura en XFeedAPI, [crea una clave nueva](https://xfeedapi.com/sign-up) y consulta el [ejemplo de cronología](https://xfeedapi.com/docs/user-timeline). Guarda la clave en la configuración privada de tu cliente y usa la cabecera `X-API-Key`.

```http
GET /twitter/user/last_tweets?userName=CUENTA_PUBLICA HTTP/1.1
Host: api.xfeedapi.com
X-API-Key: <clave configurada en el cliente>
```

Sustituye `CUENTA_PUBLICA` por el nombre de la cuenta, sin la arroba. Empieza sin cursor. Si la petición se completó correctamente, sustituye `pagina` en la llamada a `contar_adjuntos` por la respuesta JSON ya convertida a un diccionario. Conserva los identificadores como texto.

- **Aviso ausente.** Comprueba `data.tweets` y `data.pin_tweet`. El segundo puede ser nulo. Si el aviso queda fuera de la primera página, el resultado es inconcluso. Para repetir la prueba sirve un aviso más reciente.
- **Fotos ausentes.** Si tu lector anterior buscaba `extendedEntities.media`, compara esa ruta con `media` en el objeto del mismo aviso. El [ejemplo público de la API](https://xfeedapi.com/openapi.json) incluye una lista vacía. Comprueba los campos de cada adjunto en tu respuesta antes de elegir la URL que empleará el boletín.
- **Recuento distinto.** Si las dos copias del mismo aviso devuelven cantidades diferentes, el ejercicio indica `revisar`. Conserva el enlace original y registra la hora de consulta para que otra persona pueda repetir la comprobación.

## Coste de la prueba

El ejercicio local cuesta cero créditos. En una consulta de cronología sin caché, la tarifa estándar es de 12 créditos por publicación, con un mínimo de 30 por petición. Dos publicaciones facturables cuestan 30 créditos y diez cuestan 120. La prueba gratuita de 14 días incluye 5.000 créditos y acceso a la primera página. La paginación con cursor requiere créditos de pago.

[Precios y límites](https://xfeedapi.com/pricing) · [Guía de migración y rutas compatibles](https://xfeedapi.com/docs/twitterapi-io-migration)

Guía elaborada por el equipo de XFeedAPI. Ejemplo y documentación revisados el 27 de diciembre de 2026.
