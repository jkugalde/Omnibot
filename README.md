# Omnibot V1.0

ENG: This robotic platform is meant to be an educational resource for the robotics course at the Department of Mechanical Engineering of the University of Chile, for this reason, the repository will be written in Spanish.

The purpose of this repository is to document the fabrication, assembly and basic code of each system in the platform. 

ESP: Esta plataforma robótica está destinada a ser un recurso educativo para el curso de robótica en el Departamento de Ingeniería Mecánica de la Universidad de Chile; por esta razón, el repositorio estará escrito en español. 

El objetivo de este repositorio es documentar la fabricación, el ensamblaje y funcionamiento básico de cada sistema en la plataforma.

<img src="/img/das1.png" width="500">

# Descripción del proyecto

- Plataforma robótica holonómica de 4 ruedas ominidireccionales (con encoder) de distribución simétrica.
- RPI4 como controlador principal.
- PCB hecha a medida, incluye RPI-Pico esclavo para control de motores, se comunica a través de serial. 
- Capacidades expandibles mediante módulos adosables a la cubierta superior. La RPI cuenta con varios pines disponibles. Hasta ahora se puede montar opcionalmente un brazo de 5 DOF y una cámara RPI.
- Energía mediante celda 18650 2S. 

Instrucciones y comentarios varios en la carpeta log.

# Partes

- El listado de partes y piezas se encuentra [ACÁ](https://docs.google.com/spreadsheets/d/199nK-SwkMQvrCg-LMNRs5O1A-IMt_N2Y9z8A-ooa2RM/edit?usp=sharing).
- Los archivos de las piezas se encuentran [AQUÍ](https://grabcad.com/library/omnibot-2).
- Todas las piezas, a excepción de las comerciales, son fabricadas mediante impresión 3D. La más grande mide 220x220 mm, dado que es plana, podría ser fabricada por CNC si es que no se cuenta con una impresora lo suficientemente grande.


# Trabajo futuro

- Incluir archivos .grbl para a PCB y su listado de partes.
- Añadir BMS.
- Añadir link al proyecto Fusion en la nube.
- Instrucciones de ensamble.
- Implementar software para el uso del brazo.

