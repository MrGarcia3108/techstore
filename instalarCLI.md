1. Abre la terminal en la carpeta del proyecto y crea el package.json:

npm init -y

2. Instala Tailwind y su CLI:

npm install tailwindcss @tailwindcss/cli

3. Crea el CSS de entrada. Haz una carpeta src y dentro un archivo input.css con esta línea:

@import "tailwindcss";

Paso 6. Ejecutar Tailwind CLI
npx @tailwindcss/cli -i ./css/input.css -o ./css/output.css --watch

Paso 7. Vincular Tailwind con HTML
En el head de tu index.html agrega:
<!--<link rel="stylesheet" href="./css/output.css">-->

Opción 1. Instalación normal
npm install