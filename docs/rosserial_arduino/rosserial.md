# Configuración de Arduino como nodo de ROS

## Introducción

Podemos convertir una tarjeta Arduino en un nodo de ROS para controlar procesos como el movimiento de las ruedas de nuestro robot, lecturas analógicas desde sensores, etc.

## Instalación del IDE Arduino en Ubuntu 18.04

1. Desde la terminal de tu VM, instala la versión estable incluida con tu sistema (suficiente para usar placas como Arduino UNO, Nano, Mega)
    ```bash
    sudo apt install arduino
    ```

2. Conecta tu Arduino y configura los permisos del puerto `/dev/ttyACM0` por medio de la GUI. Si no aparece, puedes correr el siguiente comando: 
    ```bash
    sudo usermod -aG dialout $USER
    ```

3. Reinicia para aplicar los cambios
    ```bash
    sudo reboot
    ```

4. Flashea el sketch de prueba `Archivo → Ejemplos → 01.Basics → Blink`. Configura en Herramientas el tipo de tarjeta y selecciona el puerto serial `/dev/ttyACM0`.

## Instalación de librería de ROS + Arduino

1. Instala los siguientes paquetes:
    ```bash
    sudo apt install ros-melodic-rosserial-arduino ros-melodic-rosserial-python
    ```

2. Copia el cliente de Arduino a tus librerías del IDE:
    ```bash
    rosrun rosserial_arduino make_libraries.py ~/Arduino/libraries
    ```
    > **NOTA:** La dirección de tu sketchbook puede variar dependiendo de tu configuración del IDE, por ejemplo: `rosrun rosserial_arduino make_libraries.py ~/sketchbook/libraries`

3. Crea un sketch con el siguiente contenido:
   
```cpp
#include <ros.h>
#include <std_msgs/Float32.h>

/* MISRA-C:2012 compliant comments and professional formatting */

// Pin definitions
const int IN1 = 8;   /* Direction pin 1 */
const int IN2 = 9;   /* Direction pin 2 */
const int ENA = 5;   /* PWM speed pin */
const int ENC_A = 2; /* Encoder channel A */
const int ENC_B = 3; /* Encoder channel B */

volatile long encoder_ticks = 0;
ros::NodeHandle nh;

/* Callback to receive speed command from ROS */
void speed_callback(const std_msgs::Float32& msg)
{
  float speed = msg.data;

  if (speed > 0.0f)
  {
    digitalWrite(IN1, HIGH);
    digitalWrite(IN2, LOW);
    analogWrite(ENA, (int)(min(speed, 255.0f)));
  }
  else if (speed < 0.0f)
  {
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, HIGH);
    analogWrite(ENA, (int)(min(-speed, 255.0f)));
  }
  else
  {
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, LOW);
    analogWrite(ENA, 0);
  }
}

/* Encoder interrupt routine */
void encoderISR()
{
  int b = digitalRead(ENC_B);
  if (b > 0)
  {
    encoder_ticks++;
  }
  else
  {
    encoder_ticks--;
  }
}

ros::Subscriber<std_msgs::Float32> sub("wheel_speed", &speed_callback);

void setup()
{
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(ENA, OUTPUT);
  pinMode(ENC_A, INPUT_PULLUP);
  pinMode(ENC_B, INPUT_PULLUP);

#if defined(digitalPinToInterrupt)
  attachInterrupt(digitalPinToInterrupt(ENC_A), encoderISR, CHANGE);
#else
  attachInterrupt(0, encoderISR, CHANGE); /* Pin 2 = interrupt 0 */
#endif

  nh.initNode();
  nh.subscribe(sub);
}

void loop()
{
  nh.spinOnce();
  delay(10); /* Loop delay to maintain communication stability */
}
```

## Creación del Paquete de control del Arduino

1. Crea el paquete de ROS Melodic con los siguientes comandos:
    ```bash
    cd ~/catkin_ws/src
    catkin_create_pkg wheel_control rospy std_msgs geometry_msgs
    ```

2. Compila tu proyecto de ROS
    ```bash
    cd ~/catkin_ws
    catkin_make
    source devel/setup.bash
    ```

3. Genera un script de python en el paquete:
    ```bash
    cd ~/catkin_ws/src/wheel_control/src
    touch wheel_controller.py
    chmod +x wheel_controller.py
    ```

    Después agrégale el siguiente contenido:
```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
"""
@file wheel_controller.py
@brief Simple ROS node for sending speed commands to Arduino motor driver.
@note Compatible with ROS Melodic and Python 2.7
"""

import rospy
from std_msgs.msg import Float32

def main():
    rospy.init_node('wheel_controller', anonymous=False)
    pub = rospy.Publisher('wheel_speed', Float32, queue_size=10)
    rate = rospy.Rate(10)

    while not rospy.is_shutdown():
        speed = input("Enter motor speed (-255 to 255): ")
        try:
            speed_val = float(speed)
            pub.publish(speed_val)
        except ValueError:
            rospy.logwarn("Invalid input, expected number.")
        rate.sleep()

if __name__ == '__main__':
    try:
        main()
    except rospy.ROSInterruptException:
        pass
```

## Ejecución del Nodo Arduino

1. En una terminal, lanza el nodo de comunicación serial:
```bash
rosrun rosserial_python serial_node.py /dev/ttyACM0
```

2. En otra terminal, corre tu nodo de control:
```bash
rosrun wheel_control wheel_controller.py
```