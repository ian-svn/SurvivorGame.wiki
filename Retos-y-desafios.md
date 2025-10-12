## 🚧 Desafíos Encontrados y Soluciones

| Desafío | Descripción | Solución |
|----------|--------------|-----------|
| **Viewport desalineado** | Algunas pantallas no ajustaban correctamente al tamaño de la ventana. | Se corrigió el `FitViewport` en `OptionsScreen` y `GameScreen`. |
| **Caída de FPS al cambiar de pantalla** | El uso de `dispose()` reducía el rendimiento. | Se optimizó la gestión de recursos y se reutilizan instancias cuando es posible. |
| **Movimiento de cámara incorrecto** | La cámara seguía al jugador, pero no se limitaba a los bordes del mapa. | Se agregaron límites en X e Y para mantener la cámara dentro del mundo. |
| **Tooltips persistentes** | Los tooltips quedaban activos al cambiar de pantalla. | Se agregó `hideAll()` en la inicialización del `TooltipManager`. |
| **Inestabilidad con JDK 23** | Errores en compilación y compatibilidad de dependencias. | Cambio a **JDK 17 (Corretto)** por estabilidad comprobada. |
