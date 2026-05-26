# Instrucciones de Despliegue del Prototipo HCI

Este documento explica cómo subir el prototipo a plataformas gratuitas de hosting para que cualquier persona pueda acceder a él.

## Opciones de Hosting Gratuito

### 1. GitHub Pages (Recomendado)

**Ventajas:**
- Totalmente gratuito
- Fácil de configurar
- Integración con GitHub
- Soporte para HTTPS

**Pasos:**

1. **Crear una cuenta en GitHub:**
   - Ve a https://github.com y regístrate

2. **Crear un nuevo repositorio:**
   - Clic en "New repository"
   - Nombre: `hci-prototype` (o el que prefieras)
   - Marca "Public"
   - Clic en "Create repository"

3. **Subir los archivos:**
   ```bash
   cd C:\Users\User\CascadeProjects\hci-prototype
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/hci-prototype.git
   git push -u origin main
   ```

4. **Activar GitHub Pages:**
   - Ve al repositorio en GitHub
   - Clic en "Settings" → "Pages"
   - En "Source", selecciona "Deploy from a branch"
   - En "Branch", selecciona "main" y "/ (root)"
   - Clic en "Save"

5. **Esperar el despliegue:**
   - En unos minutos, tu sitio estará disponible en:
   - `https://TU_USUARIO.github.io/hci-prototype/`

---

### 2. Netlify (Más rápido)

**Ventajas:**
- Despliegue instantáneo
- Drag & drop
- Soporte para HTTPS automático
- Preview deployments

**Pasos:**

1. **Crear cuenta en Netlify:**
   - Ve a https://netlify.com y regístrate

2. **Subir el proyecto:**
   - Ve a https://app.netlify.com/drop
   - Arrastra la carpeta `hci-prototype` al área de carga
   - Espera unos segundos

3. **Obtener la URL:**
   - Netlify te asignará una URL aleatoria como:
   - `https://random-name-12345.netlify.app`

4. **Cambiar el nombre (opcional):**
   - Ve a "Site settings" → "Change site name"
   - Elige un nombre más fácil de recordar

---

### 3. Vercel

**Ventajas:**
- Optimizado para React
- Despliegue rápido
- Dominios personalizados gratuitos
- Preview deployments

**Pasos:**

1. **Instalar Vercel CLI:**
   ```bash
   npm install -g vercel
   ```

2. **Desplegar:**
   ```bash
   cd C:\Users\User\CascadeProjects\hci-prototype
   vercel
   ```

3. **Seguir las instrucciones:**
   - Presiona Enter para confirmar
   - Selecciona "Link to existing project"
   - Elige tu cuenta
   - Confirma el despliegue

---

### 4. Surge.sh (Más simple)

**Ventajas:**
- Muy simple de usar
- No requiere registro
- Despliegue en un comando

**Pasos:**

1. **Instalar Surge:**
   ```bash
   npm install -g surge
   ```

2. **Desplegar:**
   ```bash
   cd C:\Users\User\CascadeProjects\hci-prototype
   surge
   ```

3. **Seguir las instrucciones:**
   - Ingresa tu email
   - Elige un dominio (o acepta el sugerido)
   - Confirma el despliegue

---

## Archivos Necesarios

Asegúrate de que tu proyecto contenga estos archivos:

```
hci-prototype/
├── index.html          # Archivo principal del prototipo
├── README.md          # Documentación del proyecto
├── INFORME.md         # Informe de diseño y usabilidad
└── DESPLIEGUE.md      # Este archivo
```

## Consideraciones Importantes

### CDN en Producción

El prototipo usa CDN para Tailwind CSS y React, lo cual no es ideal para producción pero funciona. Para producción, deberías:

1. **Instalar dependencias:**
   ```bash
   npm init -y
   npm install tailwindcss react react-dom
   ```

2. **Configurar Tailwind:**
   ```bash
   npx tailwindcss init
   ```

3. **Compilar CSS:**
   ```bash
   npx tailwindcss -i ./src/input.css -o ./dist/output.css
   ```

### Advertencias del Navegador

Al abrir el archivo directamente (`file://`), verás advertencias de:
- "Tracking Prevention blocked access to storage"
- "cdn.tailwindcss.com should not be used in production"

Estas advertencias desaparecerán cuando el sitio esté en un servidor HTTP real (GitHub Pages, Netlify, etc.).

## Recomendación

**Para principiantes:** Usa Netlify (drag & drop)
**Para desarrolladores:** Usa GitHub Pages
**Para proyectos React:** Usa Vercel

## Soporte

Si tienes problemas con el despliegue, consulta:
- GitHub Pages: https://docs.github.com/en/pages
- Netlify: https://docs.netlify.com/
- Vercel: https://vercel.com/docs
- Surge: https://surge.sh/help/
