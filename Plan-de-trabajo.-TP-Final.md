# Fase 1: Diseño del Datapath y Pipeline base (agosto/septiembre)
## Milestone 1: Instruction Fetch
* Top:
   * PC
   * Instruction Memory
   * Alu: Modificar la que ya tenemos, solo tiene que sumar y restar 
   * Mux 
* IF/ID 
* Test Bench 
* Prueba física 
* Prueba de clock 

## Milestone 2: Instruction Decode 
* Top:
   * Registers 
   * Immediate generator 
   * Shift left 1 
   * 2 Alus (solo conectar la que ya hicimos)
   * Mux
   * Control 
   * Hazard detection unit
* ID/EX 
* Test Bench 
* Prueba física 
* Prueba de clock 

## Milestone 3: Execution 
* Top:
   * 2 Mux
   * Alu
   * Forwarding unit 
* EX/MEM 
* Test Bench 
* Prueba física 
* Prueba de clock 

## Milestone 4: Memory Access y Write Back 
* Data Memory 
* MEM/WB 
* Lógica de escritura en los registros (Write Back) 
* Test Bench 
* Prueba física 
* Prueba de clock

# Fase 2: Integración y Set de Instrucciones (Octubre)

## Milestone 5: Conexión y Datapath completo
* Diseño de instrucciones
   * Tipo I
   * Tipo S
   * Tipo J
   * Tipo B
   * Tipo R
   * Tipo U
* Probar todo el procesador: diseñar el módulo RISCV Processor
* Prueba física
* Prueba de clock

# Fase 3: Comunicación y Debugging (Noviembre)

## Milestone 6: Módulo UART e Interfaz de PC
* Uart: adaptar el que ya tenemos. Conectar la UART para que envíe los 32 registros, los latches intermedios y la memoria de datos a la interfaz.
* Desarrollo de la interfaz gráfica o de consola (CLI/GUI/TUI) en la PC.

## Milestone 7: Debug Unit

* Modo de operación continuo
* Modo de operación paso a paso

## Milestone 8: Software, Traducción y Carga
* Crear el script/programa que traduzca lenguaje ensamblador a lenguaje máquina
* Implementar la lógica para escribir la memoria de programa mediante UART de manera dinámica (sin resintetizar).
* Inclusión de la instrucción HALT/Stop

# Fase 4: Análisis temporal, Ajustes y Documentación (Diciembre)

## Milestone 9: Análisis de Clock y Vivado
* Analizar cuál es el "camino crítico de mi sistema"
* Verificar si "genera Skew"
* Encontrar "la frecuencia de funcionamiento optima"

## Milestone 10: Informe
* Redactar las respuestas a las preguntas teóricas de la consigna (ej. ¿Es necesario vaciar la memoria? ¿Qué sucede si no hay instrucción de parada?).
* Documentar las decisiones de diseño tomadas.
