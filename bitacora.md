1. Entrada #01: Configuración inicial, tipografía y paleta base.
2. Entrada #02: Estructura semántica de cabecera (header) y navegación.
3. Entrada #03: Construcción de secciones principales (Hero, Nosotros, Espacios).
4. Entrada #04: Módulos interactivos (Preguntas frecuentes, Newsletter y Testimonios).
5. Entrada #05: Pendientes, correcciones y próximos pasos.

Entrada #01: Configuración del entorno y estilos base

• Fecha: [07/12/2026]
• Objetivo: Establecer la base del documento HTML y cargar las dependencias visuales.
• Actividades realizadas:
	• Configuración de idioma español (lang="es") y desplazamiento suave (scroll-smooth).
	• Integración del motor de Tailwind CSS v4.3.5 mediante el script de navegador (@tailwindcss/browser@4).
	• Importación de la familia tipográfica Poppins desde Google Fonts (pesos del 100 al 900 en normal e itálica).
	• Definición de estilos globales en el <body>: fondo oscuro (bg-[#0F1720]), texto blanco (text-white) y fuente principal Poppins.


Entrada #02: Cabecera y Navegación (<header>)

• Fecha: [07/12/2026]
• Objetivo: Crear la barra de navegación superior accesible y responsiva.
• Actividades realizadas:
	• Maquetación del contenedor .nav-shell con disposición en cuadrícula (grid).
	• Creación del logotipo textual (Altura Cowork) con enlace de anclaje al inicio (#inicio).
	• Implementación de botón de menú móvil con atributos de accesibilidad (aria-expanded="false", aria-label="Abrir menú").
	• Enlaces internos definidos: Inicio, Nosotros, Espacios, Preguntas, Opiniones y Precios.

Entrada #03: Secciones de Propuesta de Valor y Servicios

• Fecha: [07/12/2026]
• Objetivo: Estructurar el contenido comercial de la landing page.
• Actividades realizadas:
	• Sección Hero (#inicio): Título principal (<h1>), subtítulo descriptivo y formulario de captura de correo electrónico (.email-form) con validación nativa desactivada (novalidate) para control personalizado.
	• Sección Nosotros (#nosotros): Presentación de las sedes en Medellín/Antioquia (El Poblado, Laureles, Envigado), botón de llamada a la acción hacia #espacios y contenedor reservado para ilustración (.office-illustration).
	• Sección Espacios (#espacios): Diseño de tarjetas (<article class="space-card">) con iconografía vectorizada (SVG inline) para tres planes: Escritorio flexible, Oficina privada y Salas de reunión.