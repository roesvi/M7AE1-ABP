# Catálogo de Personajes Pokémon

Una aplicación web desarrollada con Vue.js que muestra un catálogo de personajes Pokémon utilizando componentes reutilizables y comunicación entre componentes padre-hijo.

## 📋 Características

- **Componentes Vue.js**: Utiliza componentes modulares para una mejor organización del código
- **Lista de Personajes**: Muestra una colección de personajes Pokémon con información detallada
- **Cards Responsivas**: Diseño de tarjetas atractivo y responsivo para cada personaje
- **Props y Comunicación**: Implementa el paso de datos entre componentes padre e hijo
- **Estilos CSS**: Aplicación de estilos modernos y atractivos

## 🚀 Tecnologías Utilizadas

- **Vue.js 3**: Framework progresivo para construir interfaces de usuario
- **Vite**: Herramienta de construcción rápida y moderna
- **JavaScript ES6+**: Características modernas del lenguaje
- **CSS3**: Estilos avanzados y responsivos
- **PokéAPI**: API pública para obtener imágenes de Pokémon

## 📁 Estructura del Proyecto

```
actividad1/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── CharacterCard.vue    # Componente para mostrar tarjetas individuales
│   │   └── CharacterList.vue    # Componente para mostrar la lista de personajes
│   ├── App.vue                  # Componente principal de la aplicación
│   ├── main.js                  # Punto de entrada de la aplicación
│   └── style.css                # Estilos globales
├── index.html
├── package.json
└── README.md
```

## 🔧 Instalación

1. **Clonar el repositorio**
   ```bash
   git clone [url-del-repositorio]
   cd actividad1
   ```

2. **Instalar dependencias**
   ```bash
   npm install
   ```

3. **Ejecutar el servidor de desarrollo**
   ```bash
   npm run dev
   ```

4. **Abrir en el navegador**
   ```
   http://localhost:5173
   ```

## 🎮 Uso

La aplicación mostrará automáticamente una lista de personajes Pokémon cuando se ejecute. Cada tarjeta incluye:

- **Imagen del personaje**: Obtenida desde la PokéAPI
- **Nombre**: Nombre del Pokémon
- **Descripción**: Información detallada sobre el personaje

## 📚 Conceptos Aprendidos

Este proyecto demuestra los siguientes conceptos de Vue.js:

- ✅ **Componentes y Reutilización**: Creación de componentes modulares
- ✅ **Props**: Paso de datos del componente padre al hijo
- ✅ **Script Setup**: Sintaxis moderna de Vue 3
- ✅ **Template y Styles**: Organización de la estructura HTML y estilos
- ✅ **Componente Padre-Hijo**: Comunicación efectiva entre componentes
- ✅ **Estilos Scopados**: CSS aislado para cada componente

## 🎯 Objetivos del Módulo 7

Esta actividad corresponde al **Módulo 7: Desarrollo de Aplicaciones Frontend** y tiene como objetivos:

- Comprender la arquitectura de componentes en Vue.js
- Implementar comunicación efectiva entre componentes
- Aplicar buenas prácticas de organización de código
- Crear interfaces de usuario atractivas y funcionales

## 👥 Desarrollado para

**Curso de Desarrollo de Aplicaciones Frontend**
- **Módulo 7**: Componentes y Props en Vue.js
- **Actividad**: AE1-ABP (Aprendizaje Basado en Proyectos)

## 📄 Licencia

Este proyecto es desarrollado con fines educativos para el curso de Desarrollo de Aplicaciones Frontend.