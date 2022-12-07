## Brochure

![100px](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/main/Imagenes/Smash%20Rows%20-%20Sistemas%20Embebidos.png)

## Descripción de la Problemática

Entre los objetivos de desarrollo sostenible planteados por las Naciones Unidas (ODS) se encuentra el de la salud y el bienestar, donde se tienen como metas "el acceso a servicios de salud esenciales de calidad y el acceso a medicamentos y vacunas inocuos, eficaces, asequibles y de calidad para todos". (ODS. 2030)

En la actualidad, las entidades encargadas de velar por garantizar al usuario procesos ágiles y sencillos son las EPS (Entidades Promotoras de Salud), donde la entrega de medicamentos destaca como uno de dichos procesos. Pese a su gran importancia, en los últimos años se ha presentado la problemática de la poca eficiencia en la entrega de medicamentos, trayendo como consecuencia para los usuarios malas experiencias tales como filas de largas horas de espera, grandes aglomeraciones de personas y desorden en los trámites. Además de generar grandes inconformidades y quejas, se puede evidenciar el no cumplimiento con la meta de ofrecer un servicio digno y de calidad en un sector tan importante como lo es el de la salud.

La falta de eficiencia observada puede deberse a la creciente demanda de medicamentos, el aumento en la cantidad de usuarios y la escasez de puntos de distribución y de personal encargado en los mismos, pero principalmente, se debe al desconocimiento y falta de investigación de la problemática. Se esperaría que con el pasar del tiempo, una problemática que afecta significativamente la prestación del servicio de la salud se fuese solucionando, sin embargo, lamentablemente y por experiencia del equipo de trabajo, esto no ha sucedido. Como respuesta a la problemática anterior, se planea realizar una propuesta tecnológica que permita desde el conocimiento de la problemática y las experiencias propias, optimizar el proceso de entrega de medicamentos en las EPS, buscando un mejoramiento en la prestación del servicio, con gran calidad y eficacia.

## Objetivos
### General
Facilitar el registro, procesamiento y entrega de los medicamentos a los pacientes, a través del desarrollo de una interfaz sencilla que comunique al usuario con el sistema embebido con el fin de minimizar los tiempos de espera en las filas que se forman en los centros de distribución de medicamentos.

### Específicos
1. Agilizar las filas que se crean en las unidades prestadoras de salud.
2. Optimizar el proceso de registro y entrega de medicamentos.
3. Evitar tiempos de espera innecesarios debido a la no disponibilidad de los medicamentos a reclamar en ese momento.

## Alcance
Este proyecto busca atacar una problemática conocida en el sector de la salud pública como lo es la gran cantidad de tiempo gastado en las enormes filas que se forman para reclamar medicamentos a las puertas de los centros de distribución de medicamentos mediante un sistema embebido que hace un primer registro de forma rápida del paciente, reconoce su formula médica e informa sí dicho tipo y cantidad de medicamento se encuentra disponible en el lugar. De ser así, el sistema embebido se encargara de, automáticamente, registrar y efectuar la entrega de medicamentos de bajo riesgo al paciente.

## Requerimientos
### Funcionales
- Identificación del usuario mediante la lectura de documento o digitación del mismo.
- La base de datos, se encargará de determinar si los usuarios ingresados están registrados, además de revisar si tienen o no asignados medicamentos.
- Se informará desde el registro, si hay o no la disponibilidad de los medicamentos requeridos por el usuario.
- El sistema realizará una identificación de los medicamentos requeridos por cada usuario registrado y posteriormente estos se dispensarán automáticamente a caja.

### No Funcionales
- Si un usuario no está registrado no habrá funcionalidad por parte del dispositivo.
- Posibilidad de dispensación de medicamentos erróneos. El personal encargado debe realizar una confirmación de la entrega.
- Se recomienda el uso de personal encargado para la supervisión de la operación del dispositivo,

### Del cliente
El cliente se encontrará con una interfaz amigable e intuitiva donde podrá hacer su inicio de sesión mediante un carnet o ingresando en la opción de número de documento. Al hacerlo, el sistema le informa la disponibilidad de los medicamentos en el lugar y en caso afirmativo, el cliente podrá confirmar la solicitud de entrega de medicamentos de bajo riesgo con los botones disponibles en la interfaz. Luego, el cliente podrá finalizar su sesión y recoger sus medicamentos en la zona de dispensación.

![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/main/Imagenes/SE%20Smash_Rows.png  "Boceto del prototipo funcional")

## Logo

![70px](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/791833c79e3f0763105ecee6283dce88860c72be/Imagenes/MASH%202.png)

## Diagrama de bloques
En el siguiente diagrama de bloques podrá observar un primer acercamiento al planteamiento de las conexiones entre los diferentes dispositivos que se utilizaran en el proyecto. 
![](https://raw.githubusercontent.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/main/Imagenes/Diagrama-bloques-P.-Embebidos.png "Diagrama de bloques que modela el sistema embebido")

## Diagrama de flujo
En el siguiente diagrama de flujo podrá observar el flujo de instrucciones y acciones que debe cumplir el sistema embebido desde la aplicación de usuario hasta las señales de activación para que los dispositivos cumplan con su función. 
![](https://raw.githubusercontent.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/main/Imagenes/D.-Flujo-Sistemas-Embebidos.png  "Descripción de funcionamiento")

## Diagrama de bloques ESP32
En el siguiente diagrama de bloques podrá observar de forma más específica los diferentes puertos del ESP32 que se utilizaran para la conexión de los diferentes dispositivos. 
![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/main/Imagenes/ESP32_Blocks.png  "Diagrama de bloques planteado.")

## Datasheets
En este espacio encontrará los datasheets de los dispositivos empleados en el proyecto.

- [ESP-32 WROOM](https://pdf1.alldatasheet.com/datasheet-pdf/view/1179101/ESPRESSIF/ESP-WROOM-32.html)
- [RFID-RC522](https://pdf1.alldatasheet.com/datasheet-pdf/view/227839/NXP/MFRC522.html)
- [Driver - ULN2003](https://www.diodes.com/assets/Datasheets/ULN200xA.pdf)
- [Motor paso a paso 28-BYJ-48](https://pdf1.alldatasheet.com/datasheet-pdf/view/1245086/ETC1/28BYJ48.html)
- [Módulo Optoacoplador](https://pdf1.alldatasheet.com/datasheet-pdf/view/32424/TOSHIBA/TLP281.html)
- [Leds SMD](https://pdf1.alldatasheet.com/datasheet-pdf/view/245386/LUCKY-LIGHT/GB-SM1204.html)
<!-- - [Pantalla OLED - 128O064D](https://www.vishay.com/docs/37902/oled128o064dbpp3n00000.pdf) -->
<!-- - [Batería de Litio - LIPO 18650](https://www.ineltro.ch/media/downloads/SAAItem/45/45958/36e3e7f3-2049-4adb-a2a7-79c654d92915.pdf) -->

## Diseño de la PCB en KiCad

Para el diseño de la PCB se utilizó la herramienta KiCad, tomando de referencia los estándares de diseño recomendados por el docente. El proceso de diseño se dividió en 3 partes importantes:
- Diseño de esquemáticos por etapas.
- Interconexión de etapas y selección de huellas.
- Enrutamiento y selección de zonas de ground.

## Esquemático

![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/f5fb040bb86a0d20f0eb1abb804a5895498a1d0e/Imagenes/Esquem%C3%A1tico_SE/esquematico_bloques.png)
## Etapa de Potencia

Se pensó en una única alimentación directa a un tomacorriente, dada la aplicación del proyecto. Se utilizó un Barrel Jack como entrada de energía, un diodo 1N4007 como rectificador, un condensador como filtro ante posibles ruidos y 2 reguladores de voltaje, ambos de 12V a 5V y 3.3V respectivamente. Estos voltajes se eligieron dada la alimentación requerida por los componentes que conformarán el sistema embebido. Adicionalmente, se utilizan condensadores a la salida por recomendación de los datasheets para asegurar estabilidad en dicha señal.

![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/f5fb040bb86a0d20f0eb1abb804a5895498a1d0e/Imagenes/Esquem%C3%A1tico_SE/potencia_esquematico.png)

## Etapa de Procesador

El ESP32 es un microprocesador que requiere 3.3V de alimentación. Se le colocan condensadores de bypass a la entrada para eliminar armónicos de las señales múltiples que se usarán. Finalmente, se nombra cada pin buscando claridad sobre el uso que se le dará.

![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/f5fb040bb86a0d20f0eb1abb804a5895498a1d0e/Imagenes/Esquem%C3%A1tico_SE/programacion_esquematico.png)


NOTA: Notar que solo en la etapa de potencia se usaron variables globales. El resto de etapas usaron variables de tipo jerárquico.

## Etapa RFID

Conectamos la alimentación y los gpio necesarios para comunicar la ESP32 con el RFID RC522 a través del protocolo SPI.

![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/f5fb040bb86a0d20f0eb1abb804a5895498a1d0e/Imagenes/Esquem%C3%A1tico_SE/RFID_esquematico.png)

## Etapa de motores

Se diseñó inspirada en las conexiones necesarias para trabajar con motores paso a paso vistas en semestres anteriores, esto es, conectando el motor a su driver (Transistores Darlington dentro del módulo ULN2003 y este a su vez a un módulo optoacoplador basado en el optoacoplador de 4 canales TLP281, el cual tiene como propósito aislar los motores del resto del sistema, ,para que, en caso de requerir demasiada corriente porque los motores se traban o bien se les obliga a mover una carga mayor a la esperada, no se quemen el resto de componentes por ese exceso de corriente, sino que solo se dañe ese módulo.

Los condensadores y resistencias se eligieron tal cual los que vienen en los módulos para Arduino de estos circuitos, con la excepción de que, para los módulos optoacopladores, se cambiaron los transistores a unos de tipo PNP, para que estos no estén consumiendo energía en todo momento y además, para que, en caso de que un motor falle o bien se dañe, no se corra el riesgo de dispensar medicamentos en cualquier momento por error, por ejemplo.

![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/f5fb040bb86a0d20f0eb1abb804a5895498a1d0e/Imagenes/Esquem%C3%A1tico_SE/motores_esquematico.png)

## Ruteo y selección de zonas GND

Para el ruteo, se utilizó la opción de Espectra DSN de Kicad para usar una herramienta basada en Python llamada FreeRouting, la cual fue de gran utilidad dada la cantidad de componentes que se manejó. Esta herramienta genera un autorruteo de todos los pines que Kicad asigna a partir del esquemático. Es importante mencionar que esta opción rutea las zonas de tierra, por lo que previo a su uso, se desconectaron dichas zonas para posteriormente asignar a la capa trasera de cobre las respectivas zonas de GND, donde fue necesario el uso de Vías para la correcta conexión.

![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/8ca4646c4c157faf625dc14d795ad397bd3cc1c2/Imagenes/Ruteo/F_Cu.png)

![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/8ca4646c4c157faf625dc14d795ad397bd3cc1c2/Imagenes/Ruteo/B_Cu.png)

Finalmente, así quedó la placa previa a la fabricación:

![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/main/Imagenes/Visor.png)

## Compra de la PCB y de los materiales

Luego de tener listos los archivos .gerber, se realizó una búsqueda de distintas empresas que realizaran la PCB. Luego de varias cotizaciones, se decidió realizar la compra con la empresa JLCPCB. A continuación se muestra el comprobante de la compra:

![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/29b27ae9c4b38a266ce8ee3622f850956fe88aac/Imagenes/orden_compra.png)

Luego de varios días, se recibió la PCB correspondiente.

![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/d690a6c60bc4f015e4ee4c019e75658f4caef9dc/Imagenes/pcb_frontal.jpg)

![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/d690a6c60bc4f015e4ee4c019e75658f4caef9dc/Imagenes/pcb_trasera.jpg)

Adicionalmente, la cotización de los materiales se realizó en tiendas de electrónica ubicadas en Bogotá. A continuación se presenta la lista de los materiales revisados con su tienda respectiva.

![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/251e3a0e5c4248b9550ffe62f75bdbda903aeebb/Imagenes/lista_compras.png)


## Fase de Soldadura

Luego de realizar la compra de todos los componentes, se realizó la etapa de soldado. Para ello se contó con la ayuda de Alexa en los laboratorios de mecatrónica. Allí, inicialmente se soldó la ESP32 en un horno, y luego el resto de los componentes. Al finalizar este proceso, se hizo un lavado de la PCB con alcohol. La placa con los componentes soldados se muestra a continuación:

![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/01aa4586d8fcf6e09132b05178a7a831bb048921/Imagenes/placa_soldada.png)

## Primera fase de pruebas

Se realizaron pruebas de continuidad para confirmar que las conexiones estuvieran correctas y para descartar cualquier corto. Luego, se aplicó voltaje a la placa. En el primer intento, todo parecía en orden, pero luego de unos segundos, uno de los LED destelló muy fuerte, por lo que se desconectó la placa. Se realizaron pruebas, donde lamentablemente se confirmó que se quemó la ESP32. Se verificó al observar que había continuidad entre la alimentación y la tierra del componente.
Luego de esto, tocó retirar la ESP32 de la placa, aplicando calor localizada. Como error en el primer intento, no se siguió una metodología correcta para revisar la alimentación.
Se deben seguir las siguientes recomendaciones:
* Inicialmente, se debe soldar reguladores únicamente y probar que los valores de tensión de salida son los deseados.
* Probar el pull de los pulsadores, revisando que su salida sea baja al no presionarlos y alta al presionarlos.
* Revisar el aislamiento de los pines e islas, para confimar que están bien polarizados.
* Soldar la ESP32. Verificar su funcionamiento al conectarla al adaptador UART y oprimiendo el botón de RESET, seguidamente se debe revisar la consola.
* Finalmente, luego de este proceso, se sueldan los demás componentes.

## Segunda fase de pruebas
Dado lo anterior, se procedió a realizar las pruebas de código con la tarjeta de desarrollo ESP32, cabe mencionar que para programar la ESP32 se decidió utilizar el sistema operativo Zephyr, que nos permitiera ir probando el código de nuestro sistema. Con esta pudimos obtener el funcionamiento de los motores y del RFID, sin embargo para el uso del RFID tuvimos que apoyarnos con un ARDUINO UNO, y dadas las limitaciones en tiempo, se decidió realizar el proyecto con dicha tarjeta de desarrollo.


## Diseño de la aplicación
Para el diseño de la aplicación se utilizó el entorno de desarrollo de Android Studio y se programó con el lenguaje JAVA. Al correr la aplicación en cualquier dispositivo Android se podrá observar la siguiente interfaz principal: 

![Interfaz Principal](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/main/Imagenes/App_Image/Interfaz_Principal.png)

Al dar clic en el botón “Insertar Documento” nos llevará a otra interfaz donde debemos diligenciar el campo con el número de documento de la persona a la cuál se le recetó el medicamento y dar clic en el botón “Consultar” por lo cuál se buscará en la base de datos y como respuesta se obtiene el nombre, apellido y el medicamento recetado de la persona. Justo en este momento, se abre la opción de “reclamar” el medicamento sí este llega a estar disponible en el lugar donde se está haciendo la consulta o la opción de “Cancelar” la operación. Sí se da clic en “Reclamar” se manda una señal de confirmación que funciona para la activación de los motores y la posterior dispensación automática del medicamento correspondiente. 

![10px](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/main/Imagenes/App_Image/Insertar_Documento.png)

Al dar clic en “Escanear Documento” nos llevará a otra interfaz que aún se encuentra en desarrollo ya que no se ha logrado hacer la conexión mediante la aplicación de la tecnología NFC del dispositivo utilizado. 

![5px](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/main/Imagenes/App_Image/EscanearDocumento.png)

Al dar clic en “Acerca de” nos llevará a otra interfaz donde se muestra la información correspondiente al equipo que desarrolló el proyecto. 

![5px](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/main/Imagenes/App_Image/AcercaDe.png)

Al dar clic en “Salir” la aplicación se cerrará. 

Además, hay un apartado especial de configuración el cuál da acceso solo a personal autorizado para modificar la base de datos tanto de usuarios como de medicamentos disponibles en el lugar. 

![Login](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/main/Imagenes/App_Image/Login.png)

![DB](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/main/Imagenes/App_Image/BaseDatos.png)

## Diseño de la caja

Para el diseño de la caja, se tomó como punto de partida la medición de los componentes que estarían dentro de ella. Así, se realizaron mediciones de nuestra placa, un Arduino UNO y una protoboard. Con eso en cuenta, decidimos que lo mejor sería hacer un contenedor de 20cm X 20cm X 4.5cm; proyectando el diseño de acuerdo al boceto acordado previamente.

![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/6ebb6a411e19a2d7d6a71270f6c9e23aabee9313/Imagenes/caja_bosquejo.jpeg)

Como ayuda para la generación de los archivos de corte láser, usamos la herramienta online MakerCase, la cual nos permitió exportar en formato svg, y con ella tendríamos un buen punto de partida.
![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/main/Imagenes/cajaautocad.png)

Posteriormente, se realizó en Illustrator la colocación de todos los agujeros que llevaría la caja, revisando siempre que las medidas fueran las adecuadas para las salidas de los componentes. Adicionalmente, se añadieron las imágenes que se querían colocar en la caja, luego de vectorizarlas.
![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/main/Imagenes/Illustrator.png)

Luego de terminado el diseño, se exportó como dwg y se abrió en AutoCAD, donde se pudo hacer la separación entre las capas que serían de corte y las de grabado. Así finalmente se pudo exportar el PDF que nos permitió realizar el corte de la caja.
![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/main/Imagenes/PDFCaja.png)

Finalmente, el resultado de la caja con los componentes montados es el siguiente:
![](https://github.com/Diegoapp55/Proyecto-Sistemas-Embebidos-Smash-Rows/blob/main/Imagenes/caaaaja.jpeg)

## Dificultades
Durante el desarrollo del proyecto, presentamos varias dificultades. Entre esas está un fallo con la PCB. Al realizar las pruebas de conexión siempre se presentaba un corto, que resultó dañando la ESP32. Revisando se pudo comprobar que había un fallo en la sección de potencia, donde los reguladores no estaban cumpliendo correctamente su función.
También tuvimos dificultades para implementar todas las funcionalidades propuestas en un principio. Se pudo realizar el código de los motores en Zephyr, el llamado de una bandera por un pin GPIO para la comunicación con el módulo RFID y el acceso a un servicio. Sin embargo, queda pendiente poder realizar una mejor conexión entre los módulos, para que la lógica sea la deseada, donde el servicio al que se acceda sea la aplicación desarrollada. Esto incluye también la implementación del RFID pero no mediante el uso de Arduino sino directamente desde Zephyr.

## Proyección y Trazabilidad
A futuro, entre las tareas que se pueden realizar con el proyecto está la corrección de los errores de la PCB. Especialmente en la etapa de potencia, donde al momento de realizar el diseño se tuvieron dificultades, pues aún ningún miembro del equipo había cursado la materia.
Adicionalmente, se pueden seguir añadiendo más funcionalidades, por ejemplo: Reconocimiento del usuario y relación con sus medicamentos asociados, escalabilidad al número de dispensadores activos, lo que permita aumentar la cantidad de productos, mejoras en la implementación de todos los bloques, para que la lógica de la programación sea más robusta.

## Pruebas de funcionamiento

<https://drive.google.com/drive/folders/1b6EOc5QzwecZvK2EodVcV5j4JyUsf6Fk?usp=sharing>

Referencias:
* https://consultorsalud.com/usuarios-eps-de-cajas-de-compensacion-familiar/
* https://docs.zephyrproject.org/latest/
* https://gitlab.com/johnnycubides/zephyros-esp32-sample
* Allende, S., Gibellini, F., Sistema Operativo Linux: Teoría y práctica. 2° Edición. REUN, 2018.