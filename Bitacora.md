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

Sesión 5: Sección "Espacios" y tarjetas de servicios con iconografía SVG

• Fecha: 07/12/2026
• ¿Qué hice?
Desarrollé la sección #espacios para mostrar las tres modalidades de trabajo disponibles: Escritorio flexible, Oficina privada y Salas de reunión.
• Detalles técnicos aplicados:
	• Proporción asimétrica con Flexbox: Estructuré la sección con flex flex-col md:flex-row items-start gap-12, asignando md:w-5/12 a la columna descriptiva izquierda y md:w-7/12 a la lista vertical de tarjetas a la derecha.
	• Tarjetas e iconos: Cada tarjeta (<article>) usa fondo bg-[#161F2C] con borde border-slate-800/80 y esquinas rounded-2xl. A la izquierda integré un contenedor circular dorado (w-12 h-12 rounded-full bg-amber-400 text-slate-950 shrink-0) que aloja los iconos vectoriales <svg>.

    
Sesión 6: Preguntas Frecuentes (FAQ) y formulario de Newsletter

• Fecha: 07/12/2026
• ¿Qué hice?
Construí la sección #preguntas combinando un bloque de preguntas frecuentes tipo acordeón con una tarjeta de suscripción al boletín informativo.
• Detalles técnicos aplicados:
	• Distribución en dos bloques: Empleé flex flex-col md:flex-row items-start gap-12 (md:w-7/12 para las preguntas y md:w-5/12 para el formulario de boletín).
	• Interfaz de acordeón y boletín: Cada pregunta cuenta con un botón de ancho completo (w-full flex items-center justify-between) acompañado de un indicador circular + en tonos ámbar. La tarjeta lateral derecha agrupa el formulario de suscripción con bordes rounded-3xl y botón ovalado rounded-full.

Sesión 6: Preguntas Frecuentes (FAQ) y formulario de Newsletter

• Fecha: 07/12/2026
• ¿Qué hice?
Construí la sección #preguntas combinando un bloque de preguntas frecuentes tipo acordeón con una tarjeta de suscripción al boletín informativo.
• Detalles técnicos aplicados:
	• Distribución en dos bloques: Empleé flex flex-col md:flex-row items-start gap-12 (md:w-7/12 para las preguntas y md:w-5/12 para el formulario de boletín).
	• Interfaz de acordeón y boletín: Cada pregunta cuenta con un botón de ancho completo (w-full flex items-center justify-between) acompañado de un indicador circular + en tonos ámbar. La tarjeta lateral derecha agrupa el formulario de suscripción con bordes rounded-3xl y botón ovalado rounded-full.
Sesión 7: Opiniones, precios y footer

Fecha: 07/12/2026
¿Qué hice?
Completé la landing page con las opiniones de la comunidad (#opiniones), los planes (#precios) y el pie de página (<footer>).
Detalles técnicos aplicados:
Carrusel sin JavaScript propio: usé radio buttons ocultos (sr-only) y botones numerados con <label>. Al elegir un número, las variantes group-has de Tailwind desplazan las tarjetas y resaltan la activa en ámbar. En escritorio se ven las tres en fila.
Precios: tres planes (Pase Diario, Membresía Flex y Oficina Privada), apilados en móvil y en fila en escritorio (md:flex-row). El plan central se destaca con un borde ámbar y la etiqueta "Popular".
Footer: nombre de la marca, sedes y año, separado con un borde sutil (border-t border-white/5).
