# cl-nica-sonrisa-sana-prototipo
Prototipo web funcional del Sistema de Gestión para Clínica Odontológica "Sonrisa Sana". Incluye control de acceso por rol (Administrador, Recepcionista y Odontólogo), agenda diaria sin colisión de boxes, ficha clínica inmutable, odontograma FDI y bitácora de auditoría.

# 🦷 Sistema de Gestión — Clínica Odontológica "Sonrisa Sana" (Prototipo Web)

Prototipo web interactivo desarrollado como parte del proyecto de Ingeniería de Software (**Analista Programador — INACAP**), diseñado bajo estándares de calidad **ISO/IEC 25010** y marco ágil **Scrum**.

El sistema digitaliza y controla el flujo operativo completo de una clínica odontológica, asegurando trazabilidad clínica, integridad de registros y segregación de funciones por perfil de usuario.

---

## 🚀 Módulos y Funcionalidades Principales

* **Control de Acceso y Seguridad por Roles:**
  * **Administrador:** Configuración de horarios, gestión/bloqueo de boxes de atención y acceso completo a la bitácora de auditoría.
  * **Recepcionista:** Agendamiento de citas, asignación de boxes con validación automática anti-colisión entre odontólogos, registro de llamadas de confirmación y notificaciones simuladas.
  * **Odontólogo:** Visualización de su agenda diaria ordenada cronológicamente, acceso a ficha clínica y registro de evoluciones.
* **Agenda Diaria y Gestión de Boxes:** Validación en tiempo real para evitar topes horarios o asignación simultánea de un mismo box clínico.
* **Ficha Clínica Inmutable:** Registro clínico estructurado con historial de atenciones protegido contra alteraciones posteriores.
* **Odontograma FDI:** Representación gráfica interactiva por pieza dental según nomenclatura internacional FDI.
* **Bitácora de Auditoría (Solo Lectura):** Registro inmutable de eventos críticos del sistema (inicios de sesión, intentos fallidos, cambios de agenda y registros clínicos) con filtros de búsqueda, vista de detalle y exportación.

---

## 🛠️ Tecnologías y Arquitectura

* **Frontend:** HTML5, CSS3, JavaScript (ES6+)
* **Persistencia en Prototipo:** `localStorage` (simulación de estado y base de datos relacional)
* **Diseño y Modelamiento Previo:** Modelo Entidad–Relación en Tercera Forma Normal (3FN), diagramas UML (Casos de Uso, Secuencia, Clases), historias de usuario con priorización **MoSCoW** y tablero **Kanban**.

---

## 🌐 Vista Previa en Vivo (GitHub Pages)

*(Una vez que actives GitHub Pages en Settings → Pages, pega aquí tu link: `https://estefaniaantilao2414-lgtm.github.io/clinica-sonrisa-sana-prototipo/`)*

---

## 👩‍💻 Autora

**Estefanía Loreto Antilao Lepín** — Scrum Master & Desarrolladora  
Estudiante de Analista Programador | INACAP  
[GitHub](https://github.com/estefaniaantilao2414-lgtm) · estefaniaantilao2414@gmail.com
