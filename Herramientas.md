# TOOLS.md

## get_weather -- Servicio Meteorológico Externo

**Descripción:**  
Herramienta externa que permite consultar el clima actual de una ubicación usando la API de Open-Meteo.

**Endpoint base:**  
https://api.open-meteo.com/v1/forecast

**Método HTTP:**  
GET

**Propósito:**  
Obtener información climática en tiempo real para responder preguntas relacionadas con temperatura, viento y condiciones actuales del clima.

**Parámetros requeridos:**  
- `latitude` (float): latitud de la ubicación
- `longitude` (float): longitud de la ubicación
- `current_weather` (boolean): debe enviarse como `true`

**Ejemplo de solicitud:**  
`GET https://api.open-meteo.com/v1/forecast?latitude=32.53&longitude=-117.04&current_weather=true`

**Respuesta esperada:**  
La API devuelve un objeto JSON con una sección llamada `current_weather`.

**Campos importantes de la respuesta:**  
- `temperature`: temperatura actual
- `windspeed`: velocidad del viento
- `weathercode`: código de condición climática
- `time`: fecha y hora de la medición

**Interpretación de resultados:**  
El agente debe extraer al menos:
- la temperatura actual
- la velocidad del viento

Opcionalmente puede interpretar el `weathercode` para describir el estado del clima.

**Uso recomendado:**  
Usar esta herramienta cuando el usuario pregunte por el clima actual, temperatura, viento o condiciones ambientales de una ubicación específica.
