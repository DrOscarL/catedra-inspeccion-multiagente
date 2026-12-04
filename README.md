# Inspección multiagente · demostración web

Demostración de la cátedra pública «Investigación de operaciones y optimización matemática: modelos avanzados para la gestión de sistemas complejos» (Universidad de Valparaíso, 2026).

Cinco robots inspeccionan una instalación de 25 × 25 celdas. Cada robot aprende con SARSA tabular; la motivación intrínseca por aburrimiento (oscilador de Chua; Loyola, Kern y Urrea, 2021) se pondera con λ, y la memoria colectiva es un mapa de feromona compartido inspirado en ACO. El desempeño se evalúa con J = 0,6·C − 0,2·E − 0,2·D.

- Abrir `index.html` (funciona sin internet) o la página publicada en GitHub Pages.
- Votación: el botón «Votación» abre una ronda y muestra el código QR de `votar.html`; los asistentes eligen λ y memoria desde el teléfono y se aplica la mediana de λ y la opción con mayoría. Los votos viajan por ntfy.sh (requiere internet en el notebook y en los teléfonos); sin conexión, los controles manuales siguen disponibles.
- Controles: λ ∈ {0; 0,25; 0,5; 0,75; 1}, memoria colectiva sí/no, escenarios A–D, ejecutar, reiniciar y velocidad.
- Teclado: A–D escenarios, espacio ejecutar/pausar, R reiniciar, M memoria, ↑/↓ λ.

Las corridas se generaron con la simulación en Python (políticas entrenadas durante 3 000 episodios por configuración, ε = 0,05, sin aprendizaje durante la evaluación). Para cada configuración se reproduce la semilla de evaluación cuyo J es el más cercano a la mediana de 20 semillas; la tabla compara media y desviación estándar con la referencia A (λ = 0, sin memoria).
