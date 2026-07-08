# Manada — Landing Page Veterinaria (React + Vite)

Landing page de ejemplo para una clínica veterinaria ficticia llamada
**Manada**. Los datos de contacto (dirección, teléfono, correo, equipo) son
de ejemplo — reemplázalos por los datos reales de tu cliente en
`src/components/Contacto.jsx` y `src/components/Equipo.jsx`.

## Estructura

```
vet-manada-landing/
├── index.html
├── package.json
├── vite.config.js
├── public/favicon.svg
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── index.css
    └── components/
        ├── Header.jsx / header.css
        ├── Hero.jsx / hero.css
        ├── Servicios.jsx / servicios.css
        ├── Equipo.jsx / equipo.css
        ├── Testimonios.jsx / testimonios.css
        ├── Contacto.jsx / contacto.css
        └── Footer.jsx / footer.css
```

## Desarrollo local

```bash
npm install
npm run dev
```

## Despliegue en Amazon EC2

### 1. Renombra la carpeta del proyecto final
```
apellidos_nombre_proyecto_final
```

### 2. Conéctate a tu instancia
```bash
ssh -i tu-llave.pem ubuntu@<IP-PUBLICA>
```

### 3. Instala Node.js y un servidor estático (una sola vez)
```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g serve
```

### 4. Sube el proyecto a la instancia
```bash
scp -i tu-llave.pem -r apellidos_nombre_proyecto_final ubuntu@<IP-PUBLICA>:~
```

### 5. Instala dependencias y genera el build de producción
```bash
cd ~/apellidos_nombre_proyecto_final
npm install
npm run build
```

### 6. Sirve el sitio en el puerto 80
```bash
sudo serve -s dist -l 80
```
> Alternativa persistente: `sudo npm install -g pm2 && pm2 serve dist 80 --spa --name manada-vet`

### 7. Verifica el Security Group
Puerto **80 (HTTP)** abierto a `0.0.0.0/0`.

### 8. Prueba en el navegador
```
http://<IP-PUBLICA-DE-TU-EC2>
```

## Evidencia solicitada
1. Captura de consola EC2: instancia "Running", nombre e IP pública.
2. Captura del navegador con la IP pública cargando el sitio, junto con la
   carpeta `apellidos_nombre_proyecto_final` visible.
