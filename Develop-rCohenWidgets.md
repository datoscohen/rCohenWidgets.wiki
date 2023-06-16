# Guía de desarrollo para la librería de R

Esta wiki te guiará a través de los pasos necesarios para realizar cambios en nuestra librería de R.

## Prerrequisitos

Antes de comenzar, necesitas tener instalados `node` y `yarn` en tu computadora.

### Instalación de Node

[Instalar Node.js](https://nodejs.org/)

### Instalación de Yarn

Una vez que `node` esté instalado, puedes instalar `yarn` usando el siguiente comando en tu terminal:

```bash
npm install --global yarn
```

### Añadir nuevas dependencias

Para instalar nuevas dependencias, debes ejecutar el comando yarn add seguido del nombre de la dependencia que deseas instalar. Puedes encontrar mas detalles del comando add en el siguiente [link](https://classic.yarnpkg.com/lang/en/docs/cli/add/).

## Flujo de trabajo

Lo primero a realizar si acabas de clonar el repo y tienes instalado yarn, es ejecutar el comando:
```
yarn install
```
Eso descarga las librerias necesarias de javascript como sucede con `renv::restore`

Finalmente, cuando se realizan modificaciones en archivos de javascript que se encuentran dentro de la carpeta src, hay que ejecutar el comando:

```
yarn run webpack
```
Adicionalmente, se puede utilizar `yarn run webpack --mode=development` que compila el codigo de una manera menos robusta y sirve para testear. 
