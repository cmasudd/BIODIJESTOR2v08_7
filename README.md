# BioDiges V0.8.7 - Sistema de Monitoreo de Biodigestor

## Descripción
Este repositorio contiene el firmware para una unidad de monitoreo de biodigestor basada en la placa SAMD21. El sistema está diseñado para registrar variables críticas del proceso de biodigestión, asegurando un seguimiento preciso y almacenamiento de datos para análisis posterior.

El sistema monitorea y registra:
*   **Temperatura**: Ambiental y del líquido (hasta 3 sensores DS18B20).
*   **pH**: Acidez/alcalinidad del sustrato (hasta 3 sensores).
*   **Conductividad Eléctrica (EC)**: Hasta 3 sensores.
*   **Humedad Relativa**: Mediante sensor DHT22.

Los datos se visualizan localmente en una pantalla OLED SSD1306 y se almacenan en una tarjeta SD en formato CSV. Además, cuenta con un Reloj de Tiempo Real (RTC) DS3231 para el sellado de tiempo preciso de los registros.

## Hardware Requerido
*   **Microcontrolador**: Placa basada en SAMD21 (compatible con Arduino Zero/M0).
*   **Sensores de Temperatura**: DS18B20 (x3).
*   **Sensor Ambiental**: DHT22 (Temperatura y Humedad).
*   **Módulos de pH**: Interfaces analógicas de pH (x3).
*   **Módulos de EC**: Interfaces analógicas de Conductividad Eléctrica (x3).
*   **Almacenamiento**: Módulo de tarjeta SD (SPI).
*   **Reloj**: RTC DS3231 (I2C).
*   **Visualización**: Pantalla OLED SSD1306 (I2C).
*   **Indicadores**: LED NeoPixel (integrado o externo).
*   **Interfaz de Usuario**: Botones pulsadores para navegación y control.

## Librerías Dependientes
El código depende de las siguientes librerías de Arduino:
*   `OneWire`
*   `DallasTemperature`
*   `DHT sensor library`
*   `Adafruit_NeoPixel`
*   `OneButton`
*   `RTClib`
*   `U8g2`
*   `SPI`
*   `SD`

## Implementación
Aquí se muestra el prototipo de la unidad de monitoreo:

![Prototipo del Sistema](img/bio.jpeg)

*(Nota: Para visualizar la imagen, crea una carpeta llamada `img` en este directorio y añade una foto nombrada `prototype.jpg`)*

## Autor
**Alejandro Rebolledo**


## Licenciamiento propuesto — en revisión

El esquema descrito en
[`LICENCIAMIENTO_PROPUESTO.md`](LICENCIAMIENTO_PROPUESTO.md) es una **propuesta
en revisión**. Todavía no constituye una política institucional aprobada ni una
concesión definitiva de licencia. Debe ser validado por las unidades jurídica
y de transferencia tecnológica de la Universidad del Desarrollo antes de su
adopción.

El archivo [`LICENSE`](LICENSE) existente (CC BY 4.0) no se modifica y sigue
vigente mientras la revisión no concluya.

Mientras esa revisión no termine, no debe asumirse que los logos, marcas,
código, documentación o datos de este repositorio pueden reutilizarse bajo las
licencias propuestas.

**Aviso de uso:** los diseños, prototipos, software y firmware de este proyecto
se proporcionan tal como están y sin garantía, conforme a la licencia
aplicable. Su publicación no constituye certificación de seguridad,
rendimiento ni idoneidad para un uso particular. Quien fabrique, modifique,
integre u opere estos materiales fuera de una actividad expresamente
supervisada por C+/UDD debe realizar su propia evaluación técnica, de
seguridad y regulatoria. Este aviso no agrega restricciones a los derechos
concedidos por la licencia abierta.
