
Proyecto para probar NodeJS + Express

Usamos NVM para menajar las versiones de node
- creamos el archivo .nvmrc con la version node que escogemos

Habilitamos CorePack para gestionar los manejadores de dependencias:
- corepack enable
- corepack use pnpm@10 

Manejador de dependencias:
pnpm


Para crear un proyecto ejecutamos el siguiente comando

pnpm init

dentro del package.json definimos la version de pnpm, ejemplo:
  "packageManager": "pnpm@10.33.0+sha512.10568bb4a6afb58c9eb3630da90cc9516417abebd3fabbe6739f0ae795728da1491e9db5a544c76ad8eb7570f5c4bb3d6c637b2cb41bfdcdb47fa823c8649319",

tambien lo podemos cambiar usando el siguiente comando:

corepack use pnpm@10 


instalamos typescript
pnpm add -D typescript ts-node @types/node
Lo instalamos con -D ya que solo se requiere en desarrollo ya que con estos podemos ejecutar directamente typescript y no se requiere en produccion xq ahi se entregara el proyecto en javascript y no se requiere

para este exmple agregamos express

- pnpm add express
hay que tener en cuetna con algunas dependencias no tienen los types por cual si es su caso se tiene que agregar

- pnpm add -D @types/express  

Ahora para configurar typescript necesitamos ejecutar
- npmp exec tsc --init

se recomenda esta version simplificada para backend

{
  "compilerOptions": {
    "target": "ES2022", // version de enmascript el cual define a version de JavaScript se compila
    "module": "CommonJS",  // como funciona los imports como se conectan los archivos
    "rootDir": "src", // directorio donde estan los archivos a compilar
    "outDir": "dist", // aqui guarda el codigo compilado

    "strict": true, // este activa el modo estricto de tupescript
    "esModuleInterop": true, // habilita import modernos 
    "skipLibCheck": true, // no revisa los tipos de librerias externas

    "types": ["node"]
  }
}