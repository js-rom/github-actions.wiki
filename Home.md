---
author: Jesús Romero vidal
title: 'Despliegue Continuo - CD. Heroku'
subtitle: ''
publicationDate: 2025-03-15
thumbnail: ''
slug: 'despliegue-continuo-CD.-heroku'
tags: ['#devops', '#IWVG']
sources: ['https://www.youtube.com/watch?v=EfG2an7xyTM&list=PLj2IVmcP-_QPMqBw3O2h5co92BN32-ROF&index=17']
---

# Despliegue Continuo - CD. Heroku

Continuous Delivery es una práctica del desarrollo del software para liberar código en ciclos cortos.

El objetivo es que las mejoras del desarrollo sean visibles para el clientes lo antes posible y poder tener una retroalimentación.

Hay que diferencias entre entrega continua y despliegue contínuo, Continuos Deplyment resulta cunado las entregas se despliegan automáticamente. Por tanto, podemos tener una entrega contínua con despliegue automático o con despliegue manual.

Nosotros vamos a ver como hacer despliegue contínuo, cada vez que se sube a master automáticamente se desplegará ese código a nuestro servido en la nube de Heroku.

## Alternativas de despliegue

![alternativas-despliegue](assets/alternativas-despliegue.png)

## CD en Heroku

![heroku](assets/heroku.png)

![heroku](assets/heroku2.png)

![heroku](assets/heroku3.png)

Configuramos el despliegue de la app con github, no habilidtamos automatic deploys.
cpoiamos el apy key de heroku y generamos una variable de entorno en el repositorio de github HEROKU_API_KEY

En procfile indicamos qué jar vamos a desplegar, No tenemos que acordar de cambiar esto cuando sbamos a master sino aunque se vuelva a desplegar automaticamente desplegará la misma versión que había anteriormente. El procfile lo cambiamos cuando vamos a hacer la liberación de la release para que cuando la release se fusione con master se despliegue la nueva versión. Asiq ue ya ttemeos dos cosas que cambiar al liberar la release, el procfil y la version del pom.
creamos el archivo procfile indicando nombre proyeto y version:

```shell

web: java -Dserver.port=$PORT $JAVA_OPTS -jar target/github-actions-0.0.1-SNAPSHOT.jar

```

El fichero system.properties lo necesita Heroku para saber qué maquina virtual utilizar. Este archivo normalamente no se va a tocar, ponderemos la misma versión con la que estemos desarrollando.
creamos el archivo system.properties:

```shell

#Heroku
java.runtime.version=17
maven.version=3.6.2

```
Añadimo al wokflow de github actions:

```yml

name: CD - Heroku
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
        with: {fetch-depth: 0}
      - name: Install Heroku CLI # <- IMPORTANT!!! Make sure the cli is installed before using the action
        run: |
          curl https://cli-assets.heroku.com/install.sh | sh 
      - uses: akhileshns/heroku-deploy@v3.6.8 # This is the action
        with:
          heroku_email: "jesus.romerovidal@gmail.com"
          heroku_api_key: ${{secrets.HEROKU_API_KEY}}
          heroku_app_name: "github-actions" #Must be unique in Heroku


```

hacemos commit de los cambios en develop. Borramos la rama main que teniamos en local, la volvemos a crear a la altura de develop y la subimo al remoto de forma forzada, para que salte el despliegue continuo.

```shell

git push origin master --force

```

![heroku](assets/heroku3-1.png)





![heroku](C:\Users\Jesus\Desktop\DEV\contenido\private\IWVG\17_despliegue-continuo-CD.-heroku\assets/heroku4.png)



