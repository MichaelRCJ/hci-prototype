# Prototipo Interactivo HCI - Dashboard Moderno

Prototipo funcional y moderno basado en principios de Interacción Humano-Computadora (HCI), usabilidad y accesibilidad.

## 🎯 Características Implementadas

### Pantallas Principales
- **Pantalla de Inicio**: Landing page con diseño futurista y gradientes
- **Dashboard**: Panel de control con métricas y actividad reciente
- **Formularios**: Formulario de contacto interactivo con validación
- **Mensajes**: Centro de notificaciones con gestión de mensajes

### Interacciones Funcionales
- ✅ Botones clicables con efectos hover
- ✅ Formularios interactivos con validación
- ✅ Menús de navegación responsive
- ✅ Ventanas emergentes (modals)
- ✅ Navegación fluida entre pantallas
- ✅ Mensajes de éxito y error (toasts)
- ✅ Animaciones suaves y modernas

### Diseño Visual
- 🎨 Estilo futurista y profesional
- 📱 Diseño responsive (móvil, tablet, escritorio)
- 🌈 Gradientes modernos y glass effects
- 🎯 Bordes redondeados y sombras suaves
- 📊 Tarjetas visuales con hover effects
- 🔤 Tipografía clara (Inter font)
- ♿ Alto contraste para accesibilidad

### Accesibilidad
- ✅ Alto contraste entre texto y fondo
- ✅ Botones grandes y visibles
- ✅ Texto legible con tamaño adecuado
- ✅ Navegación simple e intuitiva
- ✅ Aria-labels en elementos interactivos
- ✅ Indicadores visuales claros

## 🚀 Cómo Usar

### Opción 1: Abrir directamente en navegador
1. Abre el archivo `index.html` en tu navegador favorito
2. No requiere instalación ni dependencias

### Opción 2: Usar servidor local (recomendado)
```bash
# Con Python
python -m http.server 8000

# Con Node.js
npx serve

# Con PHP
php -S localhost:8000
```

Luego abre `http://localhost:8000` en tu navegador.

## 📱 Navegación

### Desde Pantalla de Inicio
- Haz clic en "Comenzar Experiencia" para ir al Dashboard

### Desde Dashboard
- Navega a Formularios o Mensajes desde el menú superior
- Haz clic en "HCI Prototype" para regresar al inicio

### Desde Formularios
- Completa el formulario y envíalo
- Verás un modal de confirmación
- Usa "Regresar" para volver al Dashboard

### Desde Mensajes
- Marca mensajes como leídos
- Elimina mensajes
- Usa "Regresar" para volver al Dashboard

## 🎨 Características Técnicas

### Tecnologías Utilizadas
- **React 18**: Para la interfaz interactiva
- **Tailwind CSS**: Para el diseño responsive y moderno
- **CSS Animations**: Para animaciones suaves
- **Google Fonts**: Tipografía Inter

### Principios de HCI Aplicados
1. **Consistencia**: Diseño coherente en todas las pantallas
2. **Feedback**: Retroalimentación visual inmediata
3. **Eficiencia**: Navegación rápida e intuitiva
4. **Prevención de errores**: Validación de formularios
5. **Reconocimiento vs. Recuerdo**: Interfaz familiar
6. **Flexibilidad**: Adaptación a diferentes dispositivos

### Accesibilidad (WCAG)
- Contraste de color AA/AAA
- Navegación por teclado
- Textos alternativos
- Etiquetas ARIA
- Tamaño de fuente legible

## 📊 Funcionalidades Detalladas

### Dashboard
- 3 tarjetas de métricas con estadísticas
- Lista de actividad reciente
- Indicadores de crecimiento
- Hover effects interactivos

### Formularios
- Validación en tiempo real
- Loader durante envío
- Modal de confirmación
- Toast de éxito
- Campos accesibles

### Mensajes
- Sistema de notificaciones
- Indicadores de mensajes no leídos
- Acciones de marcar como leído/eliminar
- Diferentes tipos de mensajes (info, success, error)

### Retroalimentación Visual
- Toast notifications (3 segundos)
- Modal dialogs
- Loading spinners
- Animaciones de entrada
- Hover states
- Active states

## 🎯 Objetivos Cumplidos

- ✅ Funcionalidad interactiva completa
- ✅ Usabilidad intuitiva
- ✅ Accesibilidad visual y funcional
- ✅ Diseño visual coherente
- ✅ Aplicación correcta de HCI
- ✅ Flujo intuitivo de navegación
- ✅ Experiencia de usuario moderna
- ✅ Responsividad en todos los dispositivos

## 📝 Notas

- El prototipo es completamente funcional sin backend
- Todos los datos se manejan en el estado local de React
- Las animaciones están optimizadas para rendimiento
- El diseño sigue principios de diseño moderno SaaS

## 🔧 Personalización

Para personalizar el prototipo:
1. Modifica los colores en las clases de Tailwind
2. Ajusta las animaciones en el CSS
3. Agrega nuevas pantallas en el componente App
4. Modifica los datos de ejemplo en los componentes

## 📄 Licencia

Este prototipo fue creado para demostrar principios de HCI, usabilidad y accesibilidad en el diseño de interfaces modernas.
