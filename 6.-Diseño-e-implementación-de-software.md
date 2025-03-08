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
### Primera Prueba

from hcsr04 import HCSR04
from time import sleep
from machine import Pin               # importa la clase Pin del módulo machine
import dht
import time
import machine
#sensor de flujo
# create an input pin on pin #2, with a pull up resistor(Flujo)
p2 = Pin(25, Pin.IN, Pin.PULL_UP)

pin_temp = dht.DHT11(Pin(26))            # crea el objeto pin_04 para un módulo DHT22 en el pin GPIO 04


#sintax=(trig, echo)

distancia1 = HCSR04(27, 23)
# Definir el pin del relé (cambia el número según tu conexión)
rele = machine.Pin(12, machine.Pin.OUT)


while True:
    sleep(3)
    pin_temp.measure()                      # realiza la lectura de la temperatura y humedad
    temperatura = pin_temp.temperature()    # asigna a la variable "temperatura" la temperatura
    print("La temperatura es de " + str(temperatura) + "ºC" )
    sleep(2)
    # read and print the pin value sensor flujo
    print(f'sensor flujo{p2.value()}')
    sleep(2)
    ultra1=distancia1.distance_cm()  
    print ("La distancia promedio es de " + str(ultra1))
    if (ultra1<10)and (p2.value()==1)and(temperatura<26):
        print("Encendiendo relé")
        rele.value(1)  # Activa el relé
        time.sleep(2)  # Espera 2 segundos
        print("Apagando relé")
    datos=(f'Temperatura:{temperatura} ºC ///, Flujo:{p2.value()}///, Nivel: {ultra1} ')
  ### Recolección y Transmisión de datos
# Configuración de sensores
p2 = Pin(32, Pin.IN, Pin.PULL_UP)  # Sensor de flujo
pin_temp = dht.DHT11(Pin(27))      # Sensor de temperatura
distancia1 = HCSR04(4, 16)         # Sensor de distancia
distancia2 = HCSR04(19, 18)
rele = Pin(2, Pin.OUT)            # Relé

# Configuración del servidor
HOST = '0.0.0.0'
PORT = 12345

server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_socket.bind((HOST, PORT))
server_socket.listen(1)

print("Esperando conexión...")

while True:
    conn, addr = server_socket.accept()
    print(f"Conexión establecida desde {addr}")
    

    try:
        while True:
            # Recibir comando
            data = conn.recv(1024).decode().strip()
            if not data:
                break
            
              

            try:
                comando = int(data)  # Convertir a entero
            except ValueError:
                print(f"Error: Comando no válido recibido ({data})")
                continue  # Ignorar y seguir esperando comandos válidos

            print(f"Comando recibido: {comando}")

            
            pin_temp.measure()
            temperatura = pin_temp.temperature()
            ultra1 = distancia1.distance_cm()
            time.sleep(3)
            ultra2 = distancia2.distance_cm()
            promedio=((ultra1+ultra2)/2)
            estado_rele = ""
            
            # Control de la bomba
            if (promedio < 17) and (temperatura < 30)and(comando==1):
                rele.value(1)  # Activa el relé
                estado_rele = "Encendido"
                
            else:
                rele.value(0)  # Desactiva el relé
                estado_rele = "Apagado"

                # Enviar datos al cliente
            datos = f"{temperatura},{promedio},{estado_rele}\n"
            conn.sendall(datos.encode())

            print(f"Datos enviados: {datos}")
            time.sleep(3)  # Esperar antes de la siguiente lectura

           
                
    except Exception as e:
        print(f"Error: {e}")

    finally:
        conn.close()
        print("Cliente desconectado, esperando nueva conexión...")

### Cliente

import socket

# Configuración del cliente
ESP32_IP = "192.168.178.8"  # Dirección IP del ESP32
PORT = 12345

# Conectar con el servidor (ESP32)
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client_socket.connect((ESP32_IP, PORT))

print("Conectado al ESP32")

try:
    while True:
        # Leer el comando desde el archivo
        with open('abrir_parar.txt', 'r') as est_file:
            onoff = est_file.readline().strip()  # Leer contenido y eliminar espacios innecesarios
            client_socket.sendall(onoff.encode())  # Enviar el comando al ESP32
            
        
        # Recibir datos del ESP32
        data = client_socket.recv(1024).decode().strip()
        
        if not data:
            break

        print(f"Datos recibidos: {data}")

        # Separar los valores recibidos
        valores = data.split(",")
        if len(valores) == 4:
            temperatura, flujo, nivel, estado_rele = valores

            # Guardar en archivos TXT
            with open("temperatura.txt", "a") as temp_file:
                temp_file.write(f"{temperatura}\n")

            with open("flujo.txt", "a") as flujo_file:
                flujo_file.write(f"{flujo}\n")

            with open("nivel.txt", "a") as nivel_file:
                nivel_file.write(f"{nivel}\n")

            with open("estado.txt", "a") as estado_file:
                estado_file.write(f"{estado_rele}\n")
            
except KeyboardInterrupt:
    print("Conexión cerrada por el usuario.")

finally:
    client_socket.close()
### Para revisar codigo sobre la Interfaz, revisar Archivo fuente Anexado en el repositorio