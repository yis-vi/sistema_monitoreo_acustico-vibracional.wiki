SMAVO-ESP32: Sistema de monitoreo de vibración de motor para reducir el ruido sobre la ballena jorobada
Índice
0. Home
1. Contexto
2. Diseño de la solución
[3. Diseño e implementación del caso](https://github.com/yis-vi/sistema_monitoreo_acustico-vibracional/tree/main/03_prototipo-final)
4. Diseño e implementación electrónica
5. Diseño e implementación del software
[6. Evidencias (bitácora)](https://sites.google.com/unal.edu.co/bitcora-prototipo/inicio)
7. Conclusiones y recomendaciones
Integrantes
Samuel Gabriel Medina Arciniegas
Mateo Ruiz Palencia
Juan David Martínez Padilla
Juan Sebastián Rojas Rocha
Yised Viviana Bellaizan Valencia
Descripción y/o Introducción
En el Golfo de Tribugá (Chocó), el ruido de los motores y la cavitación de las embarcaciones turísticas y de transporte interfiere con las frecuencias que las ballenas jorobadas usan para comunicarse, orientarse, reproducirse y cuidar a sus crías (enmascaramiento acústico). Los lancheros no cuentan con instrumentos para saber qué tanto ruido generan, así que regulan la velocidad solo por experiencia.

SMAVO-ESP32 es un sistema de alerta temprana de bajo costo, con dos nodos ESP32. El Nodo 1, en la sentina de la panga, mide la vibración del motor con un acelerómetro MPU-6050. Si supera un umbral, envía una señal por ESP-NOW al Nodo 2, en la cabina, que activa una alerta en pantalla OLED, LED y buzzer para que el lanchero reduzca la velocidad. Todo funciona sin internet ni telefonía celular.

Palabras clave
ESP32, ESP-NOW, vibración, enmascaramiento acústico, ballena jorobada, Golfo de Tribugá, alerta temprana, sistema offline, ODS 14

Póster o folleto
Pendiente: póster con la problemática, la solución y el resultado.

Imagen tipo banner de la implementación
Pendiente: foto del prototipo final con los dos nodos instalados.

Vídeo del proyecto
Pendiente: enlace del vídeo en YouTube.

El vídeo explica:

La problemática
La solución planteada (los módulos usados)
El criterio que se tuvo para las decisiones tomadas
El funcionamiento del proyecto desde el punto de vista del usuario
Recomendaciones y conclusiones
Evidencias
📓 [Abrir la bitácora del prototipo](https://sites.google.com/unal.edu.co/bitcora-prototipo/inicio): registro del proceso de integración y ensamble, con aciertos y desaciertos.