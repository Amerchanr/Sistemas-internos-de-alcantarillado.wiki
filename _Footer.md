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


while True:
    ultra1 = distancia1.distance_cm()
    time.sleep(3)
    ultra4 = distancia4.distance_cm()
    time.sleep(3)
    promedio=((ultra1+ultra4)/2)
    print(ultra1, ultra4,promedio)
    time.sleep(3)


