# Proyecto Integrador Diplomatura IOT - Grupo 4
  
## Sistema de monitoreo de temperatura de Shelters Industriales usando nodos IOT ESP32 con comunicacion MQTT y gestion de datos por Node-RED, MySQL y Grafana

> **Palabras claves:** IOT, ESP32, LM35, MQTT, Node-RED, MySQL, Grafana  

|Integrantes|Contacto|
|---|---|
|Anhorn Marin, Leandro |[anhornlem@gmail.com](anhornlem@gmail.com)|
|Chacon, Leonardo|[leonardian.72@gmail.com](leonardian.72@gmail.com)|
|Ferramola, Belen|[belferramola@gmail.com](belferramola@gmail.com)|
|Lamas, Gustavo|[tavolamas@gmail.com](tavolamas@gmail.com)|
|Tapia, Maximiliano|[maxygustavo@gmail.com](maxygustavo@gmail.com)|
 

## 1. Introduccion
#### Fundamentacion y contexto
Un shelter es un refugio/habitacion de resguardo de equipos industriales que deben operar en locaciones remotas donde los sistemas de monitoreo de temperatura son criticos para garantizar la correcta operacion de los equipos.

#### Descripcion General
El sistema de monitoreo realiza adquisiciones periodicas de temperatura desde un *nodo sensor IOT* ubicado en el shelter que transmite los datos por [MQTT](https://mqtt.org/) 
a un servidor remoto encargado de registrarlos en una base de datos [MySQL](https://www.mysql.com/) y de proveer una adecuada presentacion a traves de los [dashboards](https://es.wikipedia.org/wiki/Dashboard_(software)) de [Grafana](https://grafana.com/).  

<img src="https://github.com/Lea272021/lm35-grupo4/blob/master/wiki_images/esquema_general.png" alt="Esquema general" width="80%" height="80%">  

## 2. Implementacion
### 2.1. Nodo Sensor IOT
#### Sensor de temperatura

La adquisicion de temperatura la realiza el sensor analogico [LM35](https://www.ti.com/lit/ds/symlink/lm35.pdf) que genera un nivel de tension proporcional a la temperatura ambiente con una factor de escala de 10mV/ºC. Este valor de tension digitalizado por el ADC[^1] del nodo [ESP32](https://www.espressif.com/en/products/devkits).  

[^1]: Conversor Analogico Digital. 

<img src="https://github.com/Lea272021/lm35-grupo4/blob/master/wiki_images/lm35_curva.bmp" alt="Curva Transferencia Temp/Tension" width="60%" height="60%">  

#### Monitoreo de temperatura
El sistema distingue tres **estados** segun la temperatura sensada y se indican a traves de tres leds dispuestos a tal fin:

| Condicion                 | Estado            |
|---------------------------|-------------------|
| Temp < **25ºC**             | **<span style="color:green;">Normal</span>**  |
| **25ºC** < Temp < **30ºC**    | **<span style="color:orange;">Precaucion</span>**  |
| Temp > **30ºC**             | **<span style="color:red;">Critico</span>**  |  

<img src="https://github.com/Lea272021/lm35-grupo4/blob/master/wiki_images/circuito_nodo.png" alt="Esquema de conexion nodo sensor" width="50%" height="50%">  


#### Transmision de datos: WiFi + Cliente MQTT
El nodo ESP32 implementa un cliente MQTT que envia, a traves de una conexion WiFi, la **temperatura** y el **estado** del sistema a un **broker MQTT** alojado en el servidor.  
La comunicacion TCP/IP se establece entre el nodo ESP32 y un router con salida a internet o en su defecto una conexion directa al servidor.
Para establecer la conexion WiFi TCP/IP se utiliza la libreria **WiFi.h**:  
> El siguiente codigo es un ejemplo simplificado para describir el mecanismo de conexion. Para ver el codigo efectivamente utilizado para el monitoreo de temperatura ir a [main.cpp](https://github.com/Lea272021/lm35-grupo4/tree/master/src/main.cpp).

``` C++
#include <WiFi.h>

// datos para la conexion con router
const char ssid[] = "SSID";
const char pass[] = "PASS";

void setup()
{
    WiFi.begin(ssid,pass);
    while( WiFi.status() != WL_CONNECTED )
    {
        delay(1000);
    }
}
```

Una vez establecida la comunicacion TCP/IP es posible instanciar un objeto tipo **MQTTClient** (de la libreria **MQTT.h**) para comunicar datos al broker MQTT:

``` C++
#include <WiFi.h>
#include <MQTT.h>

// datos para la conexion con router
const char ssid[] = "SSID";
const char pass[] = "PASS";

// objetos instanciados para comunicacion MQTT
WiFiClient net;
MQTTClient client;
const char  IP[] = "192.168.11.170";
uint16_t    PORT = 1883;

void setup()
{
    WiFi.begin(ssid,pass);
    while( WiFi.status() != WL_CONNECTED )
    {
        delay(1000);
    }

    // establece conexion MQTT
    client.begin( IP, PORT, net);
    while( !client.connect() )
    {
        delay(1000);
    }

}
```
Ahora es posible transmitir el valor de temperatura y el estado del sistema a traves del metodo `publish()` que envia objetos **JSON** al broker MQTT:

``` C++
void publicar()
{
  //Las variables ESTADO y temp son globales que se las
  //concatena respetando la sintaxis JSON:
  //-ESTADO es tipo String y contiene alguno de los
  //siguientes valores: "NORMAL", "PRECAUCION" o "CRITICO"
  //-temp es tipo float y contiene el valor de en ºC
  String mensaje = "{\"topico1\":" + ESTADO + ",\"topico2\":" + String(temp) + "}";

  //Temp es el topico en el cual se publica
  client.publish("Temp", mensaje);
}
```

### 2.2. Implementacion lado Servidor
#### Node-RED
El flow de Node-RED se muestra a continuacion e implementa el broker MQTT y el acceso a la base de datos:

<img src="https://github.com/Lea272021/lm35-grupo4/blob/master/wiki_images/node%20red.JPG" alt="Flow Node-RED">

Este flow consiste de cinco nodos fundamentales:
- Nodo **Temp**: define el topico *Temp* y permite la recepcion de mensajes MQTT en este topico.  
- Nodo **json**: interpreta el mensaje json proveniente del nodo *Temp* y lo convierte en string, cargando los datos json en el campo **payload**.
- Nodo **function**: interpreta el **payload** para generar la sintaxis adecuada para escribir en la base de datos. Escribe en la tabla **sensor_uno** en las columnas **estado** y **temperatura** lo contenido en **payload.topico1** (que corresponde al estado) y **payload.topico2** (que corresponde al valor de temperatura):
```SQL
    INSERT INTO sensor_uno(estado,temperatura)
    VALUES(msg.payload.topico1 , msg.payload.topico2 );
```  
- Nodo **Aedes MQTT broker**: describe la configuracion del broker MQTT, en particular define el puerto de comunicacion en 1883.
- Node **GRUPO4IOT**: establece conexion con la base de datos MySQL.

#### MySQL
La base de datos creada para almacenar los estados y la temperatura del sistema se ha denominado **GRUPO4IOT**, contiene una tabla llamada **sensor_uno** con las siguientes columnas:
|id_sensor|estado|temperatura|tiempo|
|---|---|---|---|
|INT AUTOINCREMENT|VARCHAR(15) NOT NULL|FLOAT|TIMESTAMP|  

#### Grafana
La interface de presentacion de datos se implementa mediante un servidor **Grafana** que permite generar dashboard configurables.  
<img src="https://github.com/Lea272021/lm35-grupo4/blob/master/wiki_images/grafana2.jpeg/" alt="Flow Node-RED">
