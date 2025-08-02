# Electrónica

Las partes aparecen en detalle en la lista del README. 

- El robot básico sólo consta del controlador y las ruedas.
- Los pines RX y TX de la RPI están conectados a los de la Pico.
- El módulo del brazo posee su propio driver PCA9685, a comunicar por I2C con la RPI4. Para que el brazo funcione se requiere energizar mediante una celda 18650 separada. El voltaje ideal es 5V, pero una celda es suficiente.

- El robot está apagado cuando el switch apunta a la izquierda.

Para la conexión entre la RPI4 y el PCA9685 se debe hacer un match de pines: 

- 5V-VCC
- GND
- SCL
- SDA

El pin V+ es para proveer la potencia externa desde la celda 18650. Nótese que existe un conector de tornillo específico para esto en el driver, no obstante, no siempre funciona la alimentación positiva V+, por lo que se debe usar el pin vecino al resto. La tierra de esta potencia externa debe ir conectada al conector de tornillo.