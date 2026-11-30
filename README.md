# aa3-examen-p3-equipo-5

Examen del Parcial III de IN1042 (Aprendizaje Automático III), Grupo A7.

**Integrantes:**
- Andrea Paola Reyes Echeveste
- Paula Fernanda Rayas Lopez
- Diana Valeria Estrada Alvarez

**Quién hizo qué:** (por integrante; debe verse también en los *commits*)
- **Andrea:** Problema 1, parte A (modelo): datos, Intento 0, búsqueda con Optuna, elección y prueba.
- **Paula:** Problema 1, parte B (edge y página): exportación a ONNX, INT8 dinámica y estática, `docs/latidos/` y captura del celular.
- **Diana:** Problema 2 completo (TrasladoSeguro): entorno y línea base, Q-learning, SARSA, resultados_taxi.csv, tablas Q, episodio con lluvia, respuestas R1 a R5 y este README.

**URL de la página:** https://valerialva.github.io/aa3-examen-p3-equipo-5/latidos/

| Problema | Cuaderno | Lo que eligieron |
|---|---|---|
| 1 · CardioRitmo Wearable | `ecg/problema1_ecg.ipynb` | **Optuna intento 7 (2 bloques, 8 filtros, kernel 7), float32.** 993 parámetros, 13.1 veces más pequeño que el intento 0. En la prueba: sensibilidad 98.32 %, especificidad 99.66 % y AUC 0.9988, así que cumple las tres especificaciones. Se eligió la versión float32 porque es la más pequeña (7.1 KB) y la más rápida (0.032 ms por latido); el INT8 no ayudó en un modelo tan chico. |
| 2 · TrasladoSeguro | `taxi/problema2_taxi.ipynb` | **Q-learning, 5,000 episodios.** Cumple las tres especificaciones con lluvia: 100 % entregados, 0 ilegales y 15.92 pasos en promedio. SARSA también cumple (16.16 pasos), así que se eligió el de menos pasos. |
