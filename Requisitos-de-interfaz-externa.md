## 3.1 Interfaz de Usuario

La aplicación LoanApp contará con una **interfaz gráfica intuitiva, coherente y visualmente clara**, diseñada para facilitar el uso del sistema por parte de usuarios no técnicos, específicamente prestamistas.

El diseño de la interfaz prioriza la simplicidad, la accesibilidad y la eficiencia en la navegación, permitiendo al usuario realizar sus tareas diarias de forma rápida y sin complicaciones.

--- 
## 3.1.1 Colores del sistema

El sistema usará una paleta de colores coherente, profesional y accesible, que represente **seriedad financiera**, **claridad visual** y facilite la lectura en pantallas móviles. Esta paleta será aplicada de manera consistente en todos los componentes de la interfaz para garantizar una experiencia de usuario uniforme y agradable.

| **Elemento**               | **Color**       | **Descripción**                                                                 |
|----------------------------|------------------|----------------------------------------------------------------------------------|
| **Fondo principal**         | `#F5F5F5` (Gris claro) | Color neutro y suave que evita la fatiga visual y mejora la legibilidad.        |
| **Encabezado**              | `#1E88E5` (Azul profesional) | Sección superior destacada. Transmite confianza y orden.                        |
| **Texto general**           | `#212121` (Negro grisáceo) | Alta legibilidad sobre fondos claros.                                            |
| **Botón principal (CTA)**   | `#43A047` (Verde) | Usado para acciones importantes (Ej: guardar, registrar, aceptar).              |
| **Menú de navegación**      | `#FFFFFF` (Blanco) con íconos `#1E88E5` | Limpio y claro, con íconos en azul para facilitar la orientación.              |
| **Mensajes de alerta**      | `#E53935` (Rojo) para errores<br>`#FB8C00` (Naranja) para advertencias<br>`#43A047` (Verde) para confirmaciones | Colores estándar para retroalimentación inmediata.                              |
| **Íconos representativos**  | `#424242` (Gris oscuro) | Contraste suficiente sobre fondo blanco o gris claro.                           |
| **Listados interactivos**   | Alternancia entre `#FFFFFF` y `#FAFAFA` | Mejora la separación visual entre filas de información.                         |
| **Formulario estandarizado**| Bordes `#BDBDBD`, fondo `#FFFFFF`, texto `#212121` | Diseño limpio, con enfoque en campos activos.|

---

## 3.1.2 Tipografía

La aplicación utilizará una **tipografía moderna, legible y compatible con la mayoría de los dispositivos móviles Android**, garantizando accesibilidad, buena lectura y consistencia visual en todas las pantallas.

### 📘 Fuentes principales
- **Fuente utilizada**: `Roboto`  
  Es la fuente estándar de Android, diseñada específicamente para pantallas móviles. Presenta una excelente legibilidad en distintos tamaños y resoluciones.
- **Alternativa compatible**: `Open Sans`  
  Se usará únicamente si se requiere una fuente secundaria para títulos o énfasis.

> *Nota: No es necesario instalar fuentes externas, ya que estas fuentes están preinstaladas o disponibles por defecto en Flutter.*

---

### Tamaños y estilos recomendados

| **Elemento**               | **Tamaño sugerido** | **Estilo**          | **Uso**                                                 |
|----------------------------|---------------------|----------------------|----------------------------------------------------------|
| **Texto base / cuerpo**     | 14–16 px             | Regular              | Para la mayoría del contenido, campos, descripciones.    |
| **Títulos de sección**      | 20–24 px             | Bold / SemiBold      | Para encabezados principales en cada pantalla.           |
| **Subtítulos / labels**     | 16–18 px             | Medium               | Para títulos de tarjetas, subtítulos y agrupaciones.     |
| **Texto de botones (CTA)**  | 14–16 px             | Bold / Uppercase     | Para botones principales y secundarios.                  |
| **Mensajes informativos / alertas** | 13–14 px        | Italic o Medium      | Para mostrar advertencias o confirmaciones rápidas.      |
| **Campos de formulario**    | 14–16 px             | Regular              | Para entradas de texto del usuario.                      |

---

### Contraste mínimo

Se seguirá la guía de accesibilidad WCAG para garantizar buena visibilidad:

- **Contraste mínimo entre texto y fondo**:  
  - **Texto normal**: Ratio mínimo **4.5:1**  
  - **Texto grande (títulos)**: Ratio mínimo **3:1**

> Los colores y tamaños han sido definidos para que la app sea accesible incluso para usuarios con baja visión o condiciones de luz adversas.

---

### Consideraciones adicionales

- El texto nunca debe quedar truncado o cortado en pantallas pequeñas.
- Se deben evitar textos en mayúscula prolongada (excepto botones).
- El espaciado entre líneas debe ser suficiente para mejorar la legibilidad (recomendado: line-height 1.4x).



