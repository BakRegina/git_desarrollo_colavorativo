# clase 01 - Git desarrollo colaborativo 

## Crear un repositorio de GIT

´´´´´´sh 
git init -> crear un repositorio dentro de la carpeta actual 
´´´´

## Configurar por primera y unica vez a GIT

´´´´´´sh 

git config --global user.name "Regina Bak"
git config --global user.email "regiibak4@gmail.com"

´´´´´´´´´´´
## Listar configuraciones git para verificar si tengo o no esto configurado 
´´´´´´sh 
git config --list
´´´´´´´´´

## Cambiar de aca en adelante como se va a llamar la rama princial por defencto (abrir el power shellgi)
## Tmb hay que borrar el master con el rm -rf .git (ahi se borra master), luego de eso vuelvo a poner git init
´´´´´sh
git config --global init.defaultBranch main
´´´´´´´´

