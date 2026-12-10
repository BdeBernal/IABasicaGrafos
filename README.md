
# TanksWaypoints

Se realizaron varias modificaciones en la escena **TanksWaypoints** de Unity para mejorar el sistema de navegación del tanque.

## Cambios realizados

- **Nuevo waypoint Oasis:** se creó una nueva zona llamada Oasis y se añadió el waypoint `WaypointOasis`, permitiendo que el tanque pueda desplazarse hasta ella mediante un nuevo botón.

- **Referencias a los objetos:** se modificó `TanksWaypointsFollow.cs` para utilizar referencias directas a los GameObjects (`Heli`, `Ruin`, `Rock`, `Factory` y `Oasis`) en lugar de acceder a los waypoints mediante índices del array. De esta forma, cambiar el orden de los waypoints en el Inspector no modifica los destinos de los botones.

- **Cambio de rutas:** se añadieron nuevas rutas a tener encuenta en el graph.

- **Nuevo botón:** se añadió el botón `Go to Oasis` al Canvas para enviar el tanque a la nueva zona.
