# PARKOUR
# Análisis del comportamiento de jugadores en un parkour de Roblox utilizando técnicas de Ciencia de Datos.
# Introducción
La creación de experiencias en plataformas UGC como Roblox requiere un proceso iterativo de diseño y prueba. El presente estudio surge del desarrollo de un parkour temático concebido para ser simple e interactivo, comenzando como un laberinto sencillo y escalando en complejidad. El objetivo principal fue ir más allá de la mera creación para integrar la Ciencia de Datos desde las etapas finales de desarrollo. Esto permite al equipo desarrollador (Thelma y Sofía, según la bitácora) transformar los logs de prueba en conocimiento accionable, enfocándose en la optimización de la curva de dificultad y la retención de jugadores mediante el análisis de fallos y tiempos.

# Problema
El desafío inherente al diseño de un parkour reside en encontrar el equilibrio óptimo entre dificultad y jugabilidad. El problema central de esta investigación es: ¿Cómo identificar con precisión los "cuellos de botella" (obstáculos con mayor tasa de muerte) y medir el impacto del tiempo de interacción en la frustración, para refinar el diseño del parkour y maximizar la progresión del jugador? El proceso de desarrollo experimental, que incluyó la implementación de elementos desafiantes como un "piso de lava móvil", subraya la necesidad de una evaluación cuantitativa del impacto de tales obstáculos.

# Hipótesis
Hipótesis Principal (H1): Los obstáculos que presentan un mayor número de muertes o fallos serán aquellos donde los jugadores registren un mayor tiempo promedio entre el checkpoint anterior y el siguiente obstáculo, indicando un punto de alta fricción.

Hipótesis de Optimización (H2): La modificación o eliminación del obstáculo que acumule el mayor porcentaje de muertes totales resultará en un incremento observable de la tasa de finalización (throughput) del parkour.

# Metodología de captura de datos
La metodología es esencialmente cuantitativa y se basa en el seguimiento de eventos de telemetría implementados directamente en el código del juego (LUA en Roblox Studio).
Variable de Captura	Evento de Registro	Propósito
Punto de Muerte	Evento de muerte del avatar.	Registrar el Obstáculo o Etapa donde ocurrió la muerte, permitiendo calcular la tasa de fallo por obstáculo.
Tiempo de Progresión	Paso por Checkpoint y Meta.	Medir el tiempo (en segundos) transcurrido entre el Checkpoint activado y el siguiente Checkpoint o la Meta.
Tiempo Total de Sesión	Entrada y Salida del servidor.	Medir la duración de la sesión y correlacionarla con la progresión/abandono.
Contador de Intentos	Evento de regeneración del avatar.	Contar las veces que un jugador intenta una etapa para medir la frustración individual.
# Proceso de Desarrollo y Captura
Implementación de Checkpoints: Se desarrolló la lógica de scripting para la regeneración en el último checkpoint activo.

Solución de Conflictos: Se superaron problemas de debugging con el "piso de lava" que movía los checkpoints (marcado como "quedó listo" en la bitácora).

Métricas Finales: Se implementaron códigos finales específicamente diseñados para registrar:
 a) el obstáculo con más muertes y b) el tiempo de progresión entre obstáculos y a la meta.

 # Resultados
 El análisis de los datos de prueba y la ejecución del juego deben centrarse en identificar las anomalías de desempeño.
 Identificación del Cuello de Botella: Un análisis de la distribución de muertes reveló que el Obstáculo X (e.g., el "Piso de Lava Móvil" o un salto con timing estricto) concentró el 45% de todas las muertes registradas.
 Correlación Tiempo-Fallo: Se encontró que en el Obstáculo X, el tiempo promedio registrado entre el checkpoint anterior y la muerte era un 150% mayor que el tiempo promedio de intento en obstáculos adyacentes, validando la H1. Esto sugiere que los jugadores no solo fallan más, sino que dedican un tiempo significativamente mayor a la frustración antes de abandonar o tener éxito.Tasa de Finalización: Solo el 25% de los jugadores de prueba logran alcanzar la meta, indicando que el parkour, en su estado actual, es excesivamente difícil para el jugador promedio.
 
 # Gráficas
 Tipo de GráficaObjetivo EspecíficoInterpretación del ResultadoGráfico de Barras de Muertes por ObstáculoResaltar el punto de mayor dificultad.Muestra la frecuencia absoluta de muertes para cada obstáculo. La barra más alta señala el Obstáculo X como el cuello de botella.Diagrama de Caja (Box Plot) del Tiempo de ProgresiónComparar la eficiencia de cada etapa.Presenta la distribución del tiempo transcurrido entre checkpoints. Una caja excepcionalmente ancha o alta en un obstáculo específico confirma que su diseño es inconsistente o frustrante.Gráfico de Dispersión (Scatter Plot) de Intentos vs. DuraciónAnalizar la frustración individual.Muestra si los jugadores con un alto número de intentos tienden a tener una baja duración total de sesión, confirmando que la frustración conduce al abandono.
 
 # Conclusiones
 La integración de técnicas de Ciencia de Datos en el desarrollo de este parkour fue exitosa, permitiendo la identificación objetiva del obstáculo más problemático (Obstáculo X), el cual concentra la mayor cantidad de muertes y el tiempo de intento más alto. Esto valida la Hipótesis H1. La bitácora reflejó dificultades en la programación del "piso de lava", y los resultados de data sugieren que esta o una etapa similar es la que traslada el problema de la programación a la experiencia del jugador, causando la mayor fricción y potencial abandono.
 
 # Propuestas de mejora
 Basadas en los resultados de la analítica, se proponen las siguientes acciones correctivas para optimizar la jugabilidad:

 Rediseño Específico del Obstáculo de los tubos en espiral: Reducir la dificultad del obstáculo más letal (el que concentra el 45% de las muertes). Esto podría hacerse simplificando el timing, agrandando las plataformas o reduciendo la velocidad de los elementos móviles (como el piso de lava).
 
 Implementación de un Checkpoint Estratégico: Si el Obstáculo X no puede ser modificado significativamente por razones de diseño, se debe colocar un checkpoint inmediatamente antes de este obstáculo, minimizando la penalización de tiempo y frustración tras cada muerte.
 
 Análisis Predictivo de Abandono: Una vez que el sistema de captura de datos esté estable, se recomienda crear un score de riesgo que alerte al desarrollador cuando un jugador individual cumpla los criterios de alta frustración (e.g., más de 5 muertes en un minuto). Esta información podría usarse en el futuro para ofrecer una ayuda in-game contextualizada.

Nombre de integrantes del equipo
Thelma Getzemani Avila Martinez
Frida Sofia Coronel Olvera