# Diseño e implementación de software :
## Diagrama de Flujo
![Image](https://github.com/user-attachments/assets/b5412b93-614f-456e-994f-fe52f4be5c05)

## Código sobre las diferentes pruebas unitarias de sensores y actuadores
### Sensor Ultrasonido

import time
from hcsr04 import HCSR04
from machine import Pin


        # Sensor de distancia
distancia1 = HCSR04(4, 16)         # Sensor de distancia


distancia4 = HCSR04(19, 18)

### Relé

import machine
import time 

# Definir el pin del relé (cambia el número según tu conexión)
rele = machine.Pin(2, machine.Pin.OUT)

while True:
  print("Encendiendo relé")
  rele.value(1)  # Activa el relé
  time.sleep(5)  # Espera 2 segundos
  print("Apagando relé")
  rele.value(0)  # Desactiva el relé
  time.sleep(5)  # Espera 2 segundos


while True:
    ultra1 = distancia1.distance_cm()
    time.sleep(3)
    ultra4 = distancia4.distance_cm()
    time.sleep(3)
    promedio=((ultra1+ultra4)/2)
    print(ultra1, ultra4,promedio)
    time.sleep(3)
### Sensor de temperatura

from time import sleep
from machine import Pin
import dht

sensor_dht = dht.DHT11(Pin(27))

while True:
    sleep(3)
    try:
        sensor_dht.measure()
        temperatura = sensor_dht.temperature()
        print(temperatura)  # Imprime solo el valor de la temperatura
    except OSError:
        print("error")
        pass  # Ignora errores para evitar interrupciones en la ejecución

###Sensor de Flujo
from machine import Pin
import time

while True:
    
 
    flujo = p2.value()
    time.sleep(3)
    print(flujo)
