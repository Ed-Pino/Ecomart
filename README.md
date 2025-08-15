# Ecomart: Servicios de IA para el Comercio

![Licencia](https://img.shields.io/badge/license-MIT-blue.svg)

## Descripción

**Ecomart** es un proyecto Spring Boot que integra capacidades de Inteligencia Artificial utilizando Spring AI para ofrecer servicios relacionados con el comercio electrónico. Este proyecto explora el uso de modelos de lenguaje grandes (LLMs) y modelos de generación de imágenes para tareas como la categorización de productos, la generación de descripciones de productos y la creación de imágenes.

El objetivo principal es demostrar cómo se pueden incorporar funcionalidades de IA avanzadas en una aplicación backend, facilitando la automatización y mejora de procesos en un contexto de e-commerce.

## Características

*   **Categorización de Productos**: Endpoint que permite categorizar productos automáticamente en base a una lista predefinida de categorías (Higiene Personal, Electrónicos, Deportes, Otros) utilizando el modelo `gpt-4o-mini` de OpenAI. Incluye un contador de tokens para la solicitud.
*   **Generación de Imágenes**: Endpoint para generar imágenes a partir de descripciones textuales (prompts) utilizando un modelo de generación de imágenes de OpenAI. Las imágenes se generan con dimensiones de 1024x1024 píxeles.
*   **Generación de Listas de Productos**: Endpoint que genera una lista de 5 productos ecológicos utilizando un modelo de chat de OpenAI.
*   **Desarrollo Rápido**: Construido con Spring Boot 3.2.5 y Spring AI 1.0.1, facilitando el desarrollo y despliegue de microservicios.
*   **Contador de Tokens**: Integración con `jtokkit` para el conteo de tokens en las interacciones con el modelo de categorización, útil para la gestión de costos y límites de la API.

## Requisitos Previos

Para ejecutar este proyecto, necesitarás tener instalado lo siguiente:

*   **Java 17** o superior
*   **Maven**
*   Una **API Key de OpenAI**: Necesaria para interactuar con los modelos de OpenAI.

## Instalación

Sigue estos pasos para configurar y ejecutar el proyecto localmente:

1.  **Clona el repositorio:**
    ```bash
    git clone https://github.com/tu-usuario/ecomart.git
    cd ecomart
    ```

2.  **Configura tu API Key de OpenAI:**
    Crea un archivo `src/main/resources/application.properties` (si no existe) y añade tu clave de API de OpenAI:
    ```properties
    spring.ai.openai.api-key=<TU_API_KEY_OPENAI>
    ```
    También puedes configurar esta clave como una variable de entorno: `SPRING_AI_OPENAI_API_KEY`.

3.  **Construye el proyecto con Maven:**
    ```bash
    mvn clean install
    ```

4.  **Ejecuta la aplicación:**
    ```bash
    mvn spring-boot:run
    ```
    La aplicación se iniciará en `http://localhost:8080` por defecto.

## Uso

Una vez que la aplicación esté ejecutándose, puedes interactuar con los siguientes endpoints:

### 1. Categorización de Productos

Categoriza un producto dado en una de las categorías predefinidas.

*   **URL:** `http://localhost:8080/categorizador`
*   **Método:** `GET`
*   **Parámetros de consulta:** `producto` (String)

**Ejemplo:**
```bash
curl "http://localhost:8080/categorizador?producto=Pasta%20dental"
# Respuesta esperada: Higiene Personal

curl "http://localhost:8080/categorizador?producto=Smartphone%20Xiaomi"
# Respuesta esperada: Electrónicos
