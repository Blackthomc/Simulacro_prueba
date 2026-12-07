
Bitácora de Desarrollo Web: Landing Page "Altura Cowork"

Autor: [Tu Nombre]
Stack: HTML5, Tailwind CSS v4 (CDN), Google Fonts (Poppins)
Repositorio / Archivo: index.html

Sesión 1: Definición de identidad visual y entorno base

• Fecha: [07/12/2026]
• ¿Qué hice?
Configuré el archivo index.html desde cero. Enlacé el script de Tailwind CSS v4.3.5 directamente por CDN para prototipar rápido sin configurar compiladores externos, e importé la familia Poppins (con todos sus pesos de 100 a 900) para darle un aspecto moderno y limpio a la interfaz.
• Decisiones de diseño:
En lugar de un fondo blanco tradicional, decidí apostar por una estética dark mode elegante. Apliqué bg-[#0F1720] (un azul petróleo muy oscuro) sobre todo el <body>, acompañado de texto en blanco (text-white) y suavizado de fuentes (antialiased) para mejorar la legibilidad en pantallas.

Sesión 2: Maquetación del Header y navegación responsiva

• Fecha: [07/12/2026]
• ¿Qué hice?
Construí la barra de navegación superior (<header>) pensando en que siempre esté accesible mientras el usuario hace scroll por la página.
• Detalles técnicos aplicados:
	• Efecto cristal (Glassmorphism): Combiné sticky top-0 z-50 con un fondo semitransparente bg-[#0F1720]/90 y desenfoque backdrop-blur-md, rematado con un borde sutil inferior (border-b border-white/5).
	• Logotipo y menú: Apliqué jerarquía visual en el logo poniendo "Altura" en negrita (font-bold) y "Cowork" en gris tenue (text-slate-400 text-sm). Para móviles, dejé preparado el botón hamburguesa (md:hidden) con borde redondeado y cambio de color a ámbar al pasar el cursor (hover:border-amber-400).

Sesión 3: Construcción de la sección Hero y llamado a la acción

• Fecha: [07/12/2026]
• ¿Qué hice?
Diseñé la primera pantalla (#inicio) enfocada en captar correos de interesados para agendar visitas.
• Detalles técnicos aplicados:
	• Atmósfera visual: Añadí profundidad al fondo usando un degradado radial (bg-radial from-slate-800/40 via-[#0F1720] to-[#0F1720]) para que el centro de la pantalla tenga una iluminación sutil.
	• Jerarquía tipográfica: Dividí el <h1> en dos bloques; resalté la primera frase ("Espacios que impulsan") en text-amber-400 para generar contraste inmediato frente al blanco de la segunda línea.
	• Formulario: Alineé el campo de correo y el botón principal en fila para escritorio (sm:flex-row) y apilados en móvil (flex-col). El botón "Reservar visita" lleva fondo bg-amber-400 con texto oscuro (text-slate-950) para lograr el máximo contraste de lectura.

Sesión 4: Sección "Nosotros" e integración de recursos gráficos

• Fecha: [07/12/2026]
• ¿Qué hice?
Armé la sección #nosotros presentando las tres sedes físicas (El Poblado, Laureles y Envigado) junto con una fotografía del espacio de trabajo.
• Detalles técnicos aplicados:
	• Distribución: Usé una cuadrícula de dos columnas en escritorio (grid-cols-1 md:grid-cols-2 gap-12 items-center) para equilibrar el texto a la izquierda y la imagen a la derecha.
	• Etiqueta y fotografía: Añadí una píldora superior (bg-amber-400/10 text-amber-400) como indicador de sección. Para la imagen (./img/espace.jpg), redondeé las esquinas (rounded-2xl) y superpuse un div absoluto con ring-1 ring-inset ring-white/10 para darle un borde interior fino que integre la foto con el fondo oscuro.