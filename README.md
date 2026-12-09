# Piura Transitable

Monitor de vías y ruteo de ayuda humanitaria ante el Fenómeno de El Niño en Piura.

Proyecto del curso **Análisis y Diseño de Algoritmos**. Se asume el rol de un equipo técnico del Estado que debe decidir por dónde y a quién llevar ayuda cuando las lluvias dejan calles inundadas y sectores aislados.


## Qué hace

- Muestra un mapa esquemático con 10 sectores de Piura y 16 vías.
- Permite marcar cada calle como **libre**, **restringida** (tarda 2,5 veces más) o **cerrada**.
- Permite marcar un sector como **inundado** (suma 10 min) y darle un **nivel de ayuda** de 0 a 3.
- Calcula la **ruta más corta** entre dos sectores y la compara con la ruta en condición normal.
- Avisa **"Sin acceso"** cuando un sector queda aislado.
- Ordena los sectores que piden ayuda por urgencia y cercanía.
- Incluye el escenario "Simular lluvias intensas" para probarlo rápido.

## Algoritmos aplicados

| Tema del curso | Uso en el proyecto | Complejidad |
|---|---|---|
| Grafos (lista de adyacencia) | Sectores como nodos y vías como aristas con peso | O(V+E) en espacio |
| Dijkstra | Ruta de menor tiempo y detección de sectores aislados | O(V²) en esta versión; O((V+E) log V) con cola de prioridad |
| Quick sort (pivote aleatorio) | Prioridad de los sectores que necesitan ayuda | O(n log n) promedio |
| Análisis Big O | Justificación de las decisiones de diseño | |
