

[![Build Status](https://travis-ci.org/andefined/twitterfarm.svg?branch=master)](https://travis-ci.org/andefined/twitterfarm)
[![Go Report Card](https://goreportcard.com/badge/github.com/andefined/twitterfarm)](https://goreportcard.com/report/github.com/andefined/twitterfarm)

# twitterfarm
twitterfarm es una herramienta de línea de comandos (CLI) para Twitter escrita en [Go](https://golang.org/). El objetivo es recopilar y almacenar datos de la API de transmisión de Twitter en un índice de Elasticsearch de forma rápida y sencilla. Antes de comenzar, debes tener Elasticsearch en funcionamiento y las claves/secretos de tu aplicación de Twitter.

- [Instalación de Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/5.x/install-elasticsearch.html)
- [Aplicaciones de Twitter](https://apps.twitter.com/)


## Instalación
Puedes descargar los binarios desde la sección de [publicaciones](/releases), o puedes instalarlo con Go.

```bash
go install github.com/andefined/twitterfarm
```

## Cómo usarlo
```
NOMBRE:
   twitterfarm - Recopila datos de Twitter

USO:
   twitterfarm [opciones globales] comando [opciones del comando] [argumentos...]

VERSIÓN:
   $VERSION

COMANDOS:
     init     Inicializa twitterfarm. Creará una carpeta en $HOME/.twitterfarm
     create   Crea un nuevo proyecto
     list     Lista todos los proyectos
     test     Prueba la configuración del proyecto
     rm       Elimina un proyecto
     start    Inicia un proyecto
     stop     Detiene un proyecto
     restart  Reinicia un proyecto
     exec     Ejecuta un proyecto
     help, h  Muestra una lista de comandos o ayuda para un comando

OPCIONES GLOBALES:
   --help, -h     muestra ayuda
   --version, -v  imprime la versión
```

## Inicializar twitterfarm
Para comenzar a usar twitterfarm necesitas crear un directorio de trabajo. El comando simplemente crea una carpeta bajo `$HOME/.twitterfarm` donde almacenamos los archivos de configuración para cada proyecto y solo debe ejecutarse una vez.

```bash
twitterfarm init
```

## Crear un proyecto
Puedes crear un proyecto ya sea usando la bandera `--config` para cargar tu [configuración](config/default.yml) personalizada, o proporcionando banderas individuales. Si se crea correctamente, devolverá el **ID** del proyecto.

```bash
twitterfarm create --config config/default.yml
```

O

```bash
twitterfarm create \
    --name "us2016" \
    --track "trump,the giant douche,hillary,turd sandwich" \
    --elasticsearch-host "http://elastic:changeme@localhost:9200" \
    --elasticsearch-index "twitterfarm_trump_hillary" \
    --consumer-key $TWITTER_CONSUMER_KEY \
    --consumer-secret $TWITTER_CONSUMER_SECRET \
    --access-token $TWITTER_ACCESS_TOKEN \
    --access-token-secret $TWITTER_ACCESS_TOKEN_SECRET
```

#### Archivo de configuración de ejemplo

```yaml
# Project Name
name: us2016

# Streaming Specific (https://dev.twitter.com/streaming/overview/request-parameters)
track: trump,the giant douche,hillary,turd sandwich
filter-level: none
language: en
location: -126.56,22.88,-65.04,49.98
follow: ""
streaming-type: filter
stall-warnings: false

# Twitter Application Specific (https://apps.twitter.com/)
# Consumer Key
consumer-key: TWITTER_CONSUMER_KEY
# Consumer Secret
consumer-secret: TWITTER_CONSUMER_SECRET
# Access Token
access-token: TWITTER_ACCESS_TOKEN
 # Access Token Secret
access-token-secret: TWITTER_ACCESS_TOKEN_SECRET

# Elasticsearch Specific (https://www.elastic.co/)
# Elasticsearch Host (ex. http://elastic:changeme@host-a:9200, http://elastic:changeme@host-b:9200)
elasticsearch-host: http://elastic:changeme@localhost:9200
# Elasticsearch Index
elasticsearch-index: twitterfarm_trump_hillary
```

## Listar tus proyectos
Devolverá el **ID**, **PID**, **ESTADO**, **NOMBRE** y **TRACK**.

```bash
twitterfarm list

ID         | PID   | STATUS           | NAME             | TRACK
           -       -                  -                  -
215BC106C5 | 0     | not initialized  | us2016           | trump,the giant douch...
247FBA4667 | 0     | not initialized  | us2016           | trump,the giant douch...
```

O si deseas devolver solo el **ID**.

```bash
twitterfarm list -q

215BC106C5
247FBA4667
```

## Probar un proyecto
El comando de prueba es muy útil para verificar la conexión con la API de transmisión de Twitter y tu Elasticsearch. Al proporcionar la bandera `--create-index` creará el índice de Elasticsearch correspondiente (si no existe).

```bash
twitterfarm test $PROJECT_ID

ID           | TWITTER API  | ELASTIC HOST | ELASTIC INDEX
             -              -              -
28342C7FF7   | true         | false        | false
```

## Iniciar un proyecto
```bash
twitterfarm start $PROJECT_ID
```

## Reiniciar un proyecto
```bash
twitterfarm restart $PROJECT_ID
```

## Detener un proyecto
```bash
twitterfarm stop $PROJECT_ID
```

## Eliminar un proyecto
El comando intentará detener el proyecto `proc.Kill()` y luego eliminará el archivo de configuración de `$HOME/.twitterfarm/{{$PROJECT_ID}}.yml`. NO eliminará ningún dato de tu índice de Elasticsearch.

```bash
twitterfarm rm $PROJECT_ID
```

## PENDIENTE

- [ ] Registro global (Logger) y comando de registro
- [ ] Parámetros de solicitud de la API de transmisión de Twitter
- [ ] API de transmisión de Twitter Usuario/Sitio
- [ ] Mapeos de Tweets en Elasticsearch
- [ ] Script de canalización antes de guardar

## Contribuir
1. Haz un fork del proyecto
2. Crea tu rama de característica: `git checkout -b feature-name`
3. Envía tus cambios: `git commit -am feature-name`
4. Sube a la rama: `git push origin feature-name`
5. Envía una pull request

## Créditos
- [urfave/cli](https://github.com/urfave/cli)
- [olivere/elastic.v5](https://github.com/olivere/elastic/tree/v5.0.38)
- [dghubble/go-twitter](https://github.com/dghubble/go-twitter)
- [dghubble/oauth1](https://github.com/dghubble/oauth1)
- [mitchellh/go-homedir](https://github.com/mitchellh/go-homedir)
