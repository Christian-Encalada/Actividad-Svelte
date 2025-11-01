# Actividad Svelte - Gestión de Tareas

**Actividad en clase:** Primeros pasos con Svelte

## 📋 Descripción

Mini aplicación interactiva que demuestra los conceptos básicos de Svelte:
- ✅ Variables y constantes
- ✅ Data Binding bidireccional
- ✅ Eventos (click, keypress)
- ✅ Variables reactivas
- ✅ Bloques lógicos (if, each, await)
- ✅ Consumo de API REST (JSONPlaceholder)

## 🚀 Instalación y Ejecución

### Prerrequisitos
- Node.js instalado
- PowerShell (Windows)

### Pasos para ejecutar:



# 1. Navegar a la carpeta del proyecto
cd actividad-svelte

# 2. Instalar dependencias
npm install

# 3. Ejecutar servidor de desarrollo
npm run dev
```

La aplicación estará disponible en: **http://localhost:5173/**

## 📁 Estructura del Proyecto

```
actividad-svelte/
├── src/
│   └── routes/
│       └── +page.svelte    ← Componente principal con toda la actividad
├── package.json
└── README.md
```

## 🎯 Requisitos Implementados

### 1. Variables y Constantes
- Variable `nombre` con valor inicial
- Constante `APP_TITLE` para el título de la aplicación

### 2. Data Binding
- Campo de texto bidireccional con `bind:value`
- Actualización automática del saludo personalizado

### 3. Eventos Click
- Botón para agregar nuevas tareas
- Función `agregarTarea()` conectada con `on:click`
- También soporta Enter con `on:keypress`

### 4. Bloques If y Each
- Bloque `{#if}` para mostrar mensaje cuando no hay tareas
- Bloque `{#each}` para iterar sobre el array de tareas
- Lista dinámica que se actualiza automáticamente

### 5. Variables Reactivas
- `$: totalTareas` - Total de tareas
- `$: tareasCompletadas` - Tareas marcadas como completadas
- `$: tareasPendientes` - Tareas pendientes
- Actualización automática en tiempo real

### 6. Bloque Await
- Consumo de API: `https://jsonplaceholder.typicode.com/todos?_limit=5`
- Estados: loading, success, error
- Renderizado condicional según el estado de la promesa

## 🎨 Funcionalidades Adicionales

- ✨ Diseño moderno con gradientes
- ✅ Marcar/desmarcar tareas como completadas
- 🗑️ Eliminar tareas
- 📊 Estadísticas en tiempo real
- 🎯 Interfaz intuitiva y responsiva

## 📸 Evidencias Requeridas

### Para la entrega, incluir:

1. **Archivo .svelte completo** ✅
   - Ubicación: `src/routes/+page.svelte`

2. **Captura de pantalla mostrando:**
   - ✅ Tareas cargadas desde la API (sección "Bloque Await")
   - ✅ Lista de tareas creadas manualmente
   - ✅ Contadores reactivos funcionando

3. **Evidencia de Data Binding:**
   - ✅ Escribir en el campo "Ingresa tu nombre"
   - ✅ Ver actualización automática del saludo

4. **Evidencia de Eventos:**
   - ✅ Agregar tareas con el botón
   - ✅ Marcar/desmarcar tareas
   - ✅ Eliminar tareas

## 🛠️ Tecnologías Utilizadas

- **Svelte** 4.2.7
- **SvelteKit** 2.0.0
- **Vite** 7.1.12
- **API**: JSONPlaceholder

## 📝 Notas

- El proyecto usa SvelteKit con template minimal
- No requiere TypeScript
- Todas las funcionalidades están en un solo archivo para facilitar la revisión
- El diseño es completamente responsivo

## 🎓 Autor

Actividad desarrollada para la clase de Svelte

---

**Fecha:** Octubre 2025
