# HerGuardianIA — Plataforma de Protección Contra la Violencia Digital # 

HerGuardianIA es una plataforma diseñada para acompañar, proteger y orientar a mujeres frente a situaciones de ciberacoso, chantaje emocional, difusión de contenido íntimo, y otras formas de violencia digital.
Este MVP fue desarrollado para una hackathon, integrando un frontend funcional y módulos simulados de inteligencia artificial que permiten:

## 1. Funciones:

- Detectar mensajes ofensivos
- Simular bloquear imágenes sensibles
- Simular orientación segura mediante un chatbot emocional
- Gestionar un dashboard.

## 2. Tecnologías utilizadas

#### Frontend:

- React
- React Router DOM
- CSS
- Lucide Icons
- JavaScript 


## 3. Módulos del proyecto

- Asistente IA (modo seguro): respuesta simulada basada en palabras clave.
- Moderador de contenido: bloqueo de texto e imágenes ofensivas/sensibles.
- Dashboard personalizado: métricas, alertas y accesos rápidos.
- Sistema de login/registro (sin backend real por ahora).


## 4. Estructura del proyecto

```txt
📦 herguardiania
 ┣ 📂 public
 ┃ ┗ favicon.ico
 ┣ 📂 src
 ┃ ┣ 📂 components
 ┃ ┣ 📂 views
 ┃ ┃ ┣ Home/
 ┃ ┃ ┣ Login/
 ┃ ┃ ┣ Register/
 ┃ ┃ ┣ Dashboard/
 ┃ ┃ ┣ Assistant/
 ┃ ┃ ┣ Help/
 ┃ ┃ ┗ ContentModerator/
 ┃ ┣ App.jsx
 ┃ ┗ main.jsx
 ┗ README.md
```


## 5. Mejoras futuras

- Detección real de imágenes desnudas con TensorFlow.js
- Integración de un chatbot real con OpenAI API
- Sistema de reportes y denuncias
- Conexión a entidades de apoyo psicológico o legal
- Modo para familias y organizaciones

## 🛠️ Estado actual: En desarrollo
Estamos trabajando para mejorar y completar todas las funcionalidades del MVP.