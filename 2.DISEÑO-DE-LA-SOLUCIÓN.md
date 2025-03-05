## -Diagrama de caja negra:

El diagrama de caja negra busca mostrar o dar una idea de como deben funcionar los componentes del dispositivo a través de estos, de variables que asigna el usuario, etc...  dando a entender el paso a paso del proceso. 

![Diagrama de caja negra](https://github.com/user-attachments/assets/2dde6025-85a0-47ac-b0eb-49b266825188) 

## -Diagrama tecnológico:


## -Diagrama de flujo general:

El diagrama de flujo general demuestra el funcionamiento del dispositivo, muestra como ocurre la interacción del usuario con el dispositivo al ingresar los datos, los componentes que procesan esos datos y el resultado final.

![diagrama tecnologico](https://github.com/user-attachments/assets/ea02228f-417c-489d-9d5d-2c61a8519e0d)

## -Impacto ambiental y acciones propuestas de mitigación:

### **Impactos ambientales:**

-El impacto ambiental más notable  es el consumo continuo de energía, debido a que el dispositivo no usa baterías, sino que se conecta directo al toma-corriente, que aunque la ESP32 no tenga un gran consumo de energía, sigue habiendo un consumo constante.

-otro posible impacto ambiental seria el un caso posible en el que se ingresen datos incorrectos (como la hora de riego, o la hora estándar), el cual por consecuencia evitaría que el dispositivo cumpla su función, o por lo menos no sea tan eficiente al realizar su función.

### **Acciones propuestas de mitigación:**

-Se propuso cambiar el diseño para pasar de necesitar conectarse a algún toma-corriente a solo requerir  baterías, volviéndolo más portable y con un consumo fijo y limitado, en vez de un consumo fijo y constante.

-Se propuso cambiar la programación, tal que no solo le muestre el estado de la planta al usuario sino que respecto a esos datos, calcular la cantidad de agua necesaria para la planta. 