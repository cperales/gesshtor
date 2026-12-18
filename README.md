# gesshtor

`gesshtor` es una herramienta para el terminal que permite a autónomos y/o asalariados llevar la contabilidad de su actividad, con las siguientes *features*:
* Acceder a toda la información de Hacienda y Seguridad Social en un único *dashboard*.
* Llevar la contabilidad de nóminas del año en curso y pasados para anticiparse a la retención en la renta.
* Emitir facturas y contabilizar gastos para autónomos, calcular IVA, ver cuotas. Ver `PANEL_CLASIFICAR=api` y `ANTHROPIC_API_KEY` para clasificar automáticamewnte facturas, gastos y nóminas, o [con un modelo propio](#con-un-modelo-propio) para que no salgan de tu ordenador.
# uso

```sh
curl -fsSL https://raw.githubusercontent.com/alrevuelta/gesshtor/main/install.sh | sh
```

Run:
```sh
./gesshtor --certificado tucertificado.p12
```

# con un modelo propio

Los documentos que arrastras (nóminas, facturas, tiques) también los puede leer un modelo tuyo con visión, servido con la API de OpenAI (llama-server con su `--mmproj`, vLLM, Ollama…), en vez de Claude. Por defecto se busca en `http://127.0.0.1:8080/v1`:

```sh
export PANEL_LOCAL_URL=http://127.0.0.1:8080/v1           # dónde está su API (hasta /v1)
export PANEL_LOCAL_CLAVE_FICHERO=~/.config/mi-modelo.key  # si pide clave (o PANEL_LOCAL_CLAVE=la-clave)
./gesshtor --certificado tucertificado.p12
```

Si el modelo contesta al abrir la app, te pregunta (una vez) con qué quieres leerlos: Claude Code, tu modelo o ninguno; lo elegido se guarda como `"lector"` en `gesshtor.json`, en la carpeta de tus datos (bórralo para que vuelva a preguntar). Para usarlo sin preguntar: `PANEL_CLASIFICAR=local`. De un PDF con texto se le manda el texto; de uno escaneado, sus primeras páginas como imágenes (hace falta `pdftoppm`, de poppler-utils); de una foto, la foto. Más detalles en [AVANZADO.md](AVANZADO.md#arrastrar-documentos-opcional).

# con quién habla

Solo con Hacienda (`agenciatributaria.gob.es`) y la Seguridad Social (`seg-social.es`) y, solo si activas la opción con Claude para procesar facturas/nóminas/gastos, con Anthropic. Con un modelo propio, los documentos van solo a la dirección que le pongas. Sin esta segunda opción, nada sale de tu ordenador.

# disclaimer

Aviso. gesshtor es un proyecto personal, sin relación con la Agencia Tributaria ni con la Seguridad Social. Lo que enseña y calcula es orientativo y puede tener errores. No es asesoramiento fiscal y no sustituye a Hacienda, a la Seguridad Social ni a un asesor. Úsalo bajo tu responsabilidad y comprueba siempre los datos oficiales antes de presentar o pagar nada. Se ofrece tal cual, sin ninguna garantía.