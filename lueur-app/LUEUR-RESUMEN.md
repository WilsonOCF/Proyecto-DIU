# Lueur — Resumen de la aplicación

## ¿Qué es?
App móvil de **journaling + compañera de IA (Luna)** para acompañar el estado de ánimo. No es terapia médica: es un espacio suave para expresar cómo te sientes y, si quieres, hacer actividades calmadas.

---

## Cómo funciona (flujo básico)

1. **Splash** → onboarding (primera vez) o login
2. **Inicio de sesión** (email/Google) o modo invitado
3. En **Home**: eliges un **emoji/mood** y escribes cómo te sientes
4. Aparece un menú: ¿qué te vendría bien ahora?
5. Según lo que elijas, vas a Luna, respirar, dibujar o sudoku
6. Lo que haces puede quedar en tu **diario (Journal)**
7. En **Profile** ves ajustes, citas, dibujos e historial de sudoku

**Backend:** la app (frontend) habla con una API en Railway. La IA corre ahí (Groq), no en el teléfono.

---

## Actividades para el estado de ánimo

| Actividad | Qué hace | ¿Ayuda al ánimo cómo? |
|---|---|---|
| **Hablar con Luna** | Escribes tu mood + pensamientos; Luna responde y puedes seguir en chat | Desahogo, reflexión, compañía emocional |
| **Afirmaciones** | Tarjetas cortas de Luna según el mood | Mensaje positivo antes de una actividad |
| **Respirar con Luna** | Ejercicio guiado de inhalar / exhalar | Bajar ansiedad o tensión en el momento |
| **Dibujo libre** | Canvas para dibujar sin presión | Expresión creativa / distraer la mente |
| **Sudoku** | Puzzle calmado, con historial local | Enfoque suave, “ocupar la cabeza” de forma ligera |
| **Diario / Timeline** | Historial de moods, chats y actividades | Ver patrones y progreso en el tiempo |
| **Carta semanal** | Resumen de Luna si hay suficientes entradas | Mirada semanal a cómo te fue |
| **Planta / racha** | Crece con los días que te presentas | Motivación suave a volver cada día |
| **Citas guardadas** | Guardas frases de Luna que te gustaron | Recordatorios positivos en el dispositivo |

---

## Qué es local vs nube

- **Nube (servidor):** login, journal/chats con Luna, carta semanal, actividades registradas
- **Solo en el teléfono:** dibujos guardados, citas guardadas, historial de sudoku, tema e idioma

*(Invitado: no usa la IA de pago; lo que crees como guest se borra al reiniciar.)*

---

## Pantallas principales

- **Home** — mood + texto + acceso a actividades
- **Journal** — racha, carta semanal, recuerdos recientes, timeline
- **Profile** — cuenta, tema, idioma (Español / English), citas, dibujos, sudoku, borrar datos

---

## En una frase
Lueur combina **hablar con una IA empática (Luna)** con **actividades calmadas** (respirar, dibujar, sudoku) y un **diario visual** para cuidar el ánimo día a día.
