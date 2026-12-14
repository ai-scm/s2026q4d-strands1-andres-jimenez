# s2026q4d-strands1-andres-jimenez
This repository contains the information of the strandsdk activity

# Strands Travel Agent

## ¿Qué es Strands Agents?

Strands Agents es un framework de código abierto desarrollado por AWS para construir agentes de inteligencia artificial. Facilita la integración de modelos de lenguaje (LLM), herramientas (*tools*) y lógica de ejecución para crear agentes capaces de razonar, tomar decisiones y ejecutar tareas de forma autónoma.

## Propósito del aplicativo

El propósito de este proyecto es desarrollar un agente de asistencia para viajes que ayude a los usuarios a:

- Encontrar opciones de vuelos para sus destinos.
- Planificar su estancia mediante recomendaciones de actividades y operadores turísticos.
- Consultar las condiciones meteorológicas del lugar que desean visitar.

Para lograrlo, utilizamos herramientas propias y herramientas disponibles en Strands, definiendo las capacidades y acciones que el modelo puede ejecutar para responder a las solicitudes de los usuarios.

## Flujo de funcionamiento

El agente utiliza Strands como framework de orquestación y Amazon Bedrock como proveedor del modelo de lenguaje.

El funcionamiento sigue este flujo:

1. El usuario envía una solicitud al agente.
2. Strands recibe la solicitud y la envía al modelo de lenguaje alojado en Amazon Bedrock.
3. El modelo interpreta la solicitud y determina qué herramientas necesita utilizar.
4. Strands recibe la decisión del modelo y ejecuta las herramientas correspondientes.
5. Los resultados de las herramientas se envían nuevamente al modelo para continuar el proceso.
6. Este ciclo se repite hasta que el modelo cuenta con la información necesaria para generar una respuesta final.
7. El agente entrega al usuario una respuesta consolidada.

De esta manera, Strands coordina la interacción entre el modelo y las herramientas, mientras que Bedrock proporciona las capacidades de razonamiento y generación de respuestas.

Además, la arquitectura del aplicativo se puede observar desde: `StrandAgent.drawio.svg`.

## Strands Agents vs. Amazon Bedrock AgentCore

La principal diferencia entre ambas soluciones está en el nivel de control y abstracción durante la construcción y ejecución de agentes.

- **Strands Agents:** proporciona mayor control sobre la construcción, el comportamiento y la lógica de orquestación del agente. El desarrollador define las herramientas, las instrucciones y la manera en que se estructura el agente.
- **Amazon Bedrock AgentCore:** ofrece servicios administrados para desplegar, ejecutar y operar agentes de inteligencia artificial. Proporciona capacidades de infraestructura y ejecución que reducen la necesidad de gestionar determinados componentes directamente.

En resumen, Strands ofrece mayor control sobre la implementación del agente, mientras que AgentCore proporciona una capa adicional de abstracción mediante servicios administrados por AWS.

Es importante aclarar que ambas soluciones no son excluyentes: un agente construido con Strands también puede ejecutarse utilizando servicios de AgentCore.

## Ejecución del agente

A continuación, se muestra una ejecución del agente utilizando sus tres herramientas principales:

- `flight_search`: consulta las aerolíneas disponibles para un destino.
- `http_request`: realiza solicitudes para obtener información meteorológica.
- `retrieve`: recupera información sobre operadores turísticos y actividades disponibles.

### Prueba de las tres herramientas

Para probar el funcionamiento del agente, se puede ejecutar la siguiente solicitud:

```bash
aws lambda invoke \
    --function-name "$FUNCTION_NAME" \
    --payload '{
        "prompt": "I am planning a vacation to Seattle. Help me organize my trip by exploring travel options, checking what the weather will be like, and finding interesting activities, especially whale watching. Give me a complete recommendation.",
        "user": {
            "session_id": "test-all-tools-001"
        }
    }' \
    response_all_tools.json

cat response_all_tools.json
```

Esta solicitud permite comprobar cómo el agente interpreta una necesidad del usuario, identifica las herramientas que necesita y combina sus resultados para generar una recomendación de viaje.

**Nota:** la ejecución de las tres herramientas depende de las decisiones del modelo durante el proceso de razonamiento.