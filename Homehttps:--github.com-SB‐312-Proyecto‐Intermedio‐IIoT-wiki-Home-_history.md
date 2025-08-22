# Informe – Montaje y Programación del *Almacén de Gran Altura* de fischertechnik

## Resumen General  
El presente documento describe el proceso de montaje y programación del sistema didáctico *Almacén de Gran Altura* de fischertechnik, utilizando el entorno de programación **ROBO Pro Coding** y el controlador **ROBO TX Automation Robots**.  
El proyecto busca simular un sistema automatizado de almacenamiento y recuperación (AS/RS), integrando mecánica, electrónica y control mediante software. El trabajo se organiza en varias partes: desde la justificación y motivación del montaje, hasta la descripción de la arquitectura de la solución, pruebas experimentales, análisis de resultados y conclusiones.  

## Motivación  
El uso de almacenes automáticos es una tendencia clave en la **industria 4.0**, donde la optimización del espacio y la eficiencia de manejo de materiales son esenciales. Con este montaje didáctico se pretende:  
- Comprender el funcionamiento de un sistema AS/RS real a escala reducida.  
- Desarrollar habilidades en control de motores, sensores y subprogramas de referencia.  
- Aplicar principios de diseño de ingeniería a un sistema físico programable.  

## Justificación  
La implementación del sistema *Almacén de Gran Altura* de fischertechnik junto con el controlador ROBO TX Automation Robots y los sensores de fin de carrera permite construir un sistema de almacenamiento automatizado a escala que replica el funcionamiento de los sistemas AS/RS utilizados en la industria. Esto, junto con la programación en ROBO Pro Coding, que cumple el papel de coordinar las acciones de los motores y la lectura de sensores, actúa como la “lógica de control” del sistema, permitiendo la integración de hardware y software en un entorno modular y didáctico.
  
### # Solución Propuesta  
- Restricciones de diseño identificadas.  
- Arquitectura propuesta del sistema (hardware + software).  
- Desarrollo teórico modular: criterios de diseño establecidos.  
- Estándares de diseño de ingeniería aplicados.

### # Configuración Experimental, Resultados y Análisis  
- Montaje físico.  
- Programación de las rutinas de referencia y de movimiento.  
- Resultado y análisis.  

### # Autoevaluación del Protocolo de Pruebas   
- Evaluación de la robustez y confiabilidad de las pruebas.  
- Identificación de errores y mejoras posibles.  

### # Conclusiones  
- Principales hallazgos del montaje y la programación.  
- Lecciones aprendidas en términos de diseño y ejecución.  
- Proyecciones hacia futuras mejoras o ampliaciones del sistema.  

### # Anexos   
- Fragmentos de código en ROBO Pro Coding.  

## Solución Propuesta  
### Restricciones de diseño identificadas

Durante la construcción del prototipo del *Almacén de Gran Altura* utilizando fichas de Fischertechnik, la primera restricción de diseño se presentó en la disponibilidad de componentes. El manual de construcción sugería piezas específicas, entre ellas un palo metálico de 260 mm, que no se encontraba disponible dentro del kit. Esta limitación obligó a replantear la continuidad del diseño a partir del paso 4 de las instrucciones. Posteriormente, en la fase del paso 8, esta ausencia se hizo más crítica, ya que el ensamblaje con otras piezas se veía afectado por las dimensiones no estándar de los sustitutos. Otro factor de restricción fue la estabilidad estructural: al implementar variaciones en los ejes y carriles, surgieron problemas de fricción y bloqueo en el motor, lo que obligó a modificar el tornillo vertical inicial por un sistema de carril. Finalmente, hacia el paso 29, las restricciones en la longitud de los palos metálicos impactaron en la distancia de los componentes, reduciendo el espacio disponible y exigiendo ajustes en la disposición del almacén para garantizar la operatividad de la máquina.

<img width="1920" height="1080" alt="Antes_Despues" src="https://github.com/user-attachments/assets/d23e0162-5fd3-4736-b58c-41bd3410be03" />

### Arquitectura propuesta del sistema (hardware + software)

El sistema diseñado se concibe bajo una arquitectura modular que integra componentes de hardware y software. Desde el punto de vista del hardware, la estructura física está constituida por la plataforma de Fischertechnik adaptada, con un sistema de elevación vertical basado en carriles, motores encargados del movimiento, y sensores de activación mediante botones que definen los límites de desplazamiento. La modificación de elementos estructurales fue necesaria para compensar la falta de componentes originales, dando como resultado un diseño híbrido entre la guía inicial y la solución práctica planteada por el equipo. Por su parte, el software tendrá la función de controlar los movimientos del motor, garantizar la precisión en los desplazamientos y coordinar las señales de los sensores, asegurando la interacción correcta entre el mecanismo de elevación y el sistema de almacenamiento.

### Desarrollo teórico modular: criterios de diseño establecidos

En cuanto al desarrollo teórico modular, el diseño se fundamentó en criterios de adaptabilidad y funcionalidad. El criterio principal fue garantizar que, a pesar de la ausencia de piezas originales, el sistema pudiera mantener un movimiento vertical estable y controlado. Esto llevó a la decisión de sustituir el tornillo vertical por un carril, priorizando la reducción de fricción y la alineación precisa del mecanismo. Adicionalmente, se adoptó el criterio de compatibilidad estructural, buscando que cada modificación no comprometiera la capacidad del motor ni el acceso al almacén. Finalmente, se mantuvo el principio de modularidad, asegurando que las adaptaciones realizadas pudieran ser integradas sin alterar completamente el sistema, permitiendo así que el software se ajustara a la nueva configuración sin mayores cambios en la lógica de control.

### Estándares de diseño de ingeniería aplicados

Durante el proceso se aplicaron estándares básicos de diseño de ingeniería relacionados con la ergonomía mecánica, la estabilidad estructural y la eficiencia funcional. En primer lugar, se priorizó la precisión en la alineación de los componentes verticales, garantizando que el movimiento del carril fuera recto y constante. En segundo lugar, se aplicó el principio de minimización de fricción en los puntos de contacto entre el motor y los elementos móviles, lo cual permitió evitar bloqueos y sobrecarga en el sistema. Asimismo, se procuró mantener la proporcionalidad de fuerzas y cargas en la estructura para prevenir desbalances que comprometieran el funcionamiento. Aunque las adaptaciones implicaron alejarse parcialmente del diseño original, se respetaron los estándares de seguridad y confiabilidad en el ensamblaje, asegurando que la máquina cumpliera con su propósito de almacenamiento a pesar de las limitaciones materiales.

## Configuración Experimental, Resultados y Análisis  
### Montaje físico 

![Imagen de WhatsApp 2025-08-15 a las 09 48 19_8e6c8a9c](https://github.com/user-attachments/assets/309baf30-da90-4053-be2a-88ca984f916a)
![Imagen de WhatsApp 2025-08-15 a las 10 20 35_f4dca6f6](https://github.com/user-attachments/assets/d7d05e3b-2ef6-4a94-8a1c-dbe9a4ae5f07)
![Imagen de WhatsApp 2025-08-20 a las 14 09 54_41cf721d](https://github.com/user-attachments/assets/892ba806-e2d9-4216-9083-110dd83e7710)

### Programación de las rutinas de referencia y de movimiento.

Para este montaje se programaron funciones encargadas de dejar el sistema en el estado inicial y son las siguientes:

```python
def reference_m1():
    TXT_M_M1_encodermotor.move_to(0, 200)
    TXT_M_M1_encodermotor.start_sync()
    TXT_M_M1_encodermotor.wait_for()
    print("Referencia M1 lista")

def reference_m2():
    TXT_M_M2_motor.set_speed(150, Motor.CCW)
    TXT_M_M2_motor.start_sync()
    while not TXT_I2_switch.state():
        check_stop()
        sleep(0.01)
    TXT_M_M2_motor.stop()
    print("Referencia M2 lista")

def reference_m3():
    TXT_M_M3_motor.set_speed(150, Motor.CCW)
    TXT_M_M3_motor.start_sync()
    while not TXT_I3_switch.state():
        check_stop()
        sleep(0.01)
    TXT_M_M3_motor.stop()
    print("Referencia M3 lista")

def reference_all():
    display.clear()
    display.draw_text(10, 10, "Haciendo referencia...")
    reference_m1()
    reference_m2()
    reference_m3()
    display.clear()
    display.draw_text(10, 10, "Referencia completa")
    sleep(1)
```

También se programaron funciones para determinar como se mueve el brazo en cada eje, estas fueron:

```python
def move_x_to(pos):
    TXT_M_M1_encodermotor.move_to(pos, 200) #Posicion y velocidad
    TXT_M_M1_encodermotor.start_sync()
    TXT_M_M1_encodermotor.wait_for()

def fork_forward():
    TXT_M_M2_motor.set_speed(150, Motor.CW) #Velocidad y dirección
    TXT_M_M2_motor.start_sync()
    while not TXT_I4_switch.state():
        check_stop()
        sleep(0.01)
    TXT_M_M2_motor.stop()

def fork_backward():
    TXT_M_M2_motor.set_speed(150, Motor.CCW) #Velocidad y dirección
    TXT_M_M2_motor.start_sync()
    while not TXT_I2_switch.state():
        check_stop()
        sleep(0.01)
    TXT_M_M2_motor.stop()

def fork_up():
    TXT_M_M3_motor.set_speed(150, Motor.CW) #Velocidad y dirección
    TXT_M_M3_motor.start_sync()
    t = 0
    while t < 1.5:
        check_stop()
        sleep(0.1)
        t += 0.1
    TXT_M_M3_motor.stop()

def fork_down():
    TXT_M_M3_motor.set_speed(150, Motor.CCW) #Velocidad y dirección
    TXT_M_M3_motor.start_sync()
    while not TXT_I3_switch.state():
        check_stop()
        sleep(0.01)
    TXT_M_M3_motor.stop()
```
### Resultado y análisis.
A la fecha no se alcanzo a realizar pruebas del código por lo que se desconoce si realmente funciona o que ajustes hay que realizar.
Por otra parte se probo a encender los motores de manera individual para comprobar que el diseño permite al modelo hacer los movimientos necesarios para transportar objetos atreves del uso del brazo, con estas pruebas se comprobó que el montaje es capaz de realizar los movimientos necesarios por lo que el comprobar su funcionamiento depende completamente del código.

### Conclusiones

El montaje y programación del *Almacén de Gran Altura* de Fischertechnik permitió comprender de manera práctica los principios de funcionamiento de un sistema automatizado de almacenamiento y recuperación (AS/RS). A pesar de las restricciones de diseño, como la ausencia de componentes originales y la necesidad de realizar modificaciones estructurales, fue posible adaptar la arquitectura propuesta garantizando estabilidad mecánica y coherencia con los estándares básicos de diseño de ingeniería.


Entre las principales lecciones aprendidas se encuentra la importancia de la adaptabilidad en el diseño, la necesidad de prever la disponibilidad de componentes antes de iniciar el montaje y la relevancia de integrar pruebas modulares para detectar fallos de manera temprana.

Finalmente, este proyecto abre la posibilidad de futuras mejoras, tales como optimizar el código de control, ampliar la capacidad de almacenamiento del sistema, incorporar sensores adicionales para aumentar la precisión y trabajar en la robustez del montaje para acercarse aún más a las condiciones reales de un AS/RS en la industria 4.0.

