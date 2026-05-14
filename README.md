# Califica Inglés Pro

Una aplicación web para generar sesiones de aprendizaje de Inglés para primaria, basada en el currículo peruano.

## Características

- Genera sesiones de aprendizaje completas con propósito, evidencia, estándares, criterios de evaluación y secuencia didáctica.
- Incluye lista de estudiantes para el instrumento de evaluación.
- Opción de usar IA externa (API key) para generar sesiones más ricas.
- Guarda automáticamente el estado en localStorage.
- Exporta a formato Word (.doc).
- Vista previa para imprimir.
- Interfaz responsiva.

## Tecnologías Utilizadas

- React 18
- Vite (bundler y servidor de desarrollo)
- HTML5/CSS3
- JavaScript ES6+

## Cómo Ejecutar el Proyecto

1. Asegúrate de tener Node.js instalado (versión 14 o superior).
2. Clona o descarga este repositorio.
3. Navega al directorio del proyecto:
   ```bash
   cd califica-ingles-pro-react
   ```
4. Instala las dependencias:
   ```bash
   npm install
   ```
5. Inicia el servidor de desarrollo:
   ```bash
   npm run dev
   ```
6. Abre tu navegador en `http://localhost:3000` (o la URL que indique la terminal).

## Estructura del Proyecto

```
src/
├── components/
│   ├── Sidebar.jsx       # Barra lateral con formularios y controles
│   ├── Main.jsx          # Área principal con vista previa de sesiones
│   ├── Sidebar.css       # Estilos específicos de la barra lateral
│   └── Main.css          # Estilos específicos del área principal
├── styles/
│   └── index.css         # Estilos globales de la aplicación
├── App.jsx               # Componente principal que maneja el estado
├── main.jsx              # Punto de entrada de la aplicación
└── index.html            # Plantilla HTML
```

## Funcionalidades Implementadas

### Generación de Sesiones
- Generación local basada en el currículo peruano por grado.
- Opción de generación mediante API externa (requiere API key válida).
- Incluye todos los elementos de una sesión de aprendizaje: propósito, evidencia, estándares, criterios, secuencia didáctica, etc.

### Gestión de Estado
- Guardado automático en localStorage de todos los formularios y selecciones.
- Restauración del estado al recargar la página.

### Interfaz de Usuario
- Barra lateral con todos los controles necesarios.
- Área principal con vista previa de la sesión generada.
- Indicadores de estado (loading, éxito, error).
- Notificaciones tipo toast para retroalimentación del usuario.

### Exportación e Impresión
- Botón para imprimir la vista previa (usa la función de impresión del navegador).
- Botón para descargar la sesión en formato Microsoft Word (.doc).

## Próximos Pasos / Mejoras Futuras

1. **Mejorar el diseño**:
   - Implementar un tema de colores más moderno.
   - Añadir animaciones y transiciones.
   - Mejorar la accesibilidad (ARIA labels, contraste de colores, navegación con teclado).

2. **Expandir funcionalidades**:
   - Historial de sesiones generadas.
   - Plantillas personalizadas de sesiones.
   - Más opciones de exportación (PDF, Google Docs, etc.).
   - Colaboración en tiempo real (opcional).

3. **Optimización**:
   - Dividir el código en más componentes reutilizables.
   - Implementar lazy loading para componentes pesados.
   - Añadir pruebas unitarias y de integración.

4. **Calidad del código**:
   - ESLint y Prettier para formato de código consistente.
   - Documentación de componentes con JSDoc.
   - Separación de lógica de negocio y presentación.

## Licencia

Este proyecto está bajo la licencia MIT - siéntete libre de usarlo y modificarlo según tus necesidades.

---
*Desarrollado con ❤️ para educadores de Inglés en primaria.*