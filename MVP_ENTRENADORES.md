# App de seguimiento para entrenadores personales

## 1. Objetivo

Crear una aplicación web simple para que los entrenadores personales puedan gestionar alumnos y demostrar su evolución con datos, entrenamientos y fotos de progreso.

## 2. Usuario inicial

Entrenadores independientes o pequeños estudios que trabajan con entre 5 y 50 alumnos y hoy utilizan WhatsApp, Excel o cuadernos.

## 3. Propuesta de valor

El entrenador puede organizar el seguimiento de cada alumno en un solo lugar, ahorrar tiempo y mostrar resultados de forma profesional para mejorar la retención y las renovaciones.

## 4. MVP — primera versión

### Autenticación

- Registro e inicio de sesión del entrenador.
- Recuperación de contraseña.

### Panel principal

- Total de alumnos activos.
- Entrenamientos recientes.
- Alumnos que necesitan seguimiento.
- Resumen de objetivos y progreso.

### Alumnos

- Crear, editar, archivar y buscar alumnos.
- Datos básicos: nombre, email, teléfono, fecha de inicio y notas.
- Objetivo principal: pérdida de grasa, fuerza, masa muscular, rendimiento u otro.

### Ficha del alumno

- Datos personales y objetivo.
- Peso, medidas y porcentaje de grasa.
- Historial de métricas con fechas.
- Fotos de progreso.
- Historial de entrenamientos.
- Notas privadas del entrenador.

### Entrenamientos

- Crear una sesión para un alumno.
- Registrar ejercicios, series, repeticiones, peso, duración y observaciones.
- Marcar la sesión como completada.

### Evolución

- Gráfico de peso y medidas.
- Comparación de fotos por fecha.
- Resumen de cambios desde el inicio.
- Reporte visual compartible con el alumno.

## 5. Pantallas principales

1. Inicio de sesión.
2. Dashboard del entrenador.
3. Lista de alumnos.
4. Crear alumno.
5. Perfil del alumno.
6. Registrar medición.
7. Registrar entrenamiento.
8. Evolución y gráficos.
9. Configuración de cuenta.

## 6. Modelo de datos inicial

### Trainer

- id
- name
- email
- password_hash
- created_at

### Student

- id
- trainer_id
- name
- email
- phone
- start_date
- goal
- status
- notes

### Measurement

- id
- student_id
- measured_at
- weight
- body_fat_percentage
- waist
- chest
- arm
- leg
- notes

### ProgressPhoto

- id
- student_id
- photo_url
- taken_at
- position

### Workout

- id
- student_id
- trained_at
- duration_minutes
- notes
- completed

### WorkoutExercise

- id
- workout_id
- exercise_name
- sets
- repetitions
- weight
- notes

## 7. Fuera del MVP

- App móvil nativa.
- Pagos y facturación.
- Nutrición y planes alimentarios.
- Chat interno.
- Integración con relojes inteligentes.
- Marketplace de entrenadores.
- Automatizaciones avanzadas.

## 8. Decisión de producto

La primera versión debe priorizar velocidad y claridad. El flujo principal será:

**Entrenador inicia sesión → selecciona alumno → registra progreso → consulta evolución → comparte resultado.**

## 9. Próximo hito

Diseñar y construir un prototipo funcional de las pantallas de inicio, dashboard, alumnos y ficha de alumno usando datos de ejemplo.
