## 8. Mecanicas Implementadas

🎮 Mecánicas Implementadas
👤 Jugador (Jugador)

Puede moverse libremente por el mapa en las cuatro direcciones cardinales.
Posee una barra de vida visible en pantalla.
Interactúa con objetos (Pociones) que pueden ser recogidos.
Las pociones restauran vida al jugador.
Tiene un sistema de inventario básico.
Detecta colisiones con los bloques del mapa.

🧱 Bloques (Bloque y BloqueDeBarro)

Los bloques definen los límites físicos del mapa.
Algunos son atravesables, mientras que otros son sólidos.
Implementan la interfaz Colisionable, lo que permite una detección uniforme de colisiones.

🧪 Objetos (Objeto, PocionDeAmatista)

Los objetos se encuentran dispersos en el mapa.
Al ser recogidos, ejecutan una acción (por ejemplo, restaurar vida).
Muestran tooltips con información descriptiva.

🧭 Cámara

La cámara sigue dinámicamente al jugador mientras se desplaza.
El movimiento está limitado a los bordes del mundo (no se muestran áreas vacías fuera del mapa).
Mejora la inmersión al permitir explorar un mundo más amplio que la pantalla.

💡 TooltipManager

Sistema de tooltips personalizados para elementos interactivos:
Bloques
Pociones
Barra de vida
Configurado con tiempos de aparición y desaparición personalizados para mejorar la experiencia del usuario.

🌍 Mapa

Mapa fijo con bloques que rodean el área jugable, definiendo los límites del mundo.
Contiene estructuras internas que simulan obstáculos y escenarios.