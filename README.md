[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/-s1_zvqh)
# SDLC-Lab01

- Requisitos de entrega y aprobacion:
  - Respetar el formato Markdown.
  - Solo se aceptan los trabajos por GitHub Classroom
  - Todas las respuestas deben realizarse en el archivo **README.md** del repositorio asignado..
  - El Trabajo en individual. Si bien se puede realizar de forma grupal, la entrega es siempre ***individual***
  - Defensa individual
  - Respetar las fechas de entraga. No se aceptan las actividades fuera de termino.

> Si surge algún cambio o aclaración adicional, se comunicará durante la clase.

### Actividad 1
Teniendo en cuenta el material de clase, responda las siguientes preguntas:

1. ¿Por qué el desarrollo de software no puede realizarse simplemente comenzando a programar?

   R: El desarrollo no puede comenzar solo programando ya que se debe seguir una serie de pautas y tareas consecutivas para garantizar el exito del desarrollo y calidad en el software 

3. ¿Qué significa que un desarrollo sea dirigido por un plan?

   R: Que el desarrollo sea dirigido por un plan significa significa que se establece una ruta estructurada que se debe seguir a la hora del desarrollo 

4. ¿Cuáles son las ventajas de utilizar un plan de desarrollo?

   R: Las ventajas de utilizar un plan de desarrollo son la estimación de tiempo y costos, el desarrollo se vuelve mas predecible y los requisitos planteados en el inicio seran los que reflejen como quede la version final

5. ¿Qué críticas se hacen a los modelos tradicionales de desarrollo?

   R: Las criticas a los modelos de desarrollo tradicionales son que rara vez son lineales, poca comunicación con el cliente, los errores u omisiones te pueden hacer retroceder de etapa, los requerimientos se piden al inicio sin posibilidad de cambio y es difícil aplicarlo a proyectos grandes

6. ¿Por qué en la práctica muchas organizaciones combinan metodologías ágiles y modelos dirigidos por un plan?

   R: Las organizaciones combinan metodologías ágiles y modelos dirigidos por un plan porque así logran equilibrar control y flexibilidad. Usan enfoques dirigidos por plan para requisitos claros, control, documentación y cumplimiento.
Usan ágil para adaptarse a cambios y entregar valor rápidamente.


### Actividad 2

| Etapa                         | Descripción |
| ----------------------------- | ----------- |
| Análisis                      |   identifican las necesidades y problemas que deben abordarse en un sistema informatico. el resultado es un documento que capture todos los requerimientos de usuario  |
| Diseño                        | Se diseña una solución informática a los problemas identificados, teniendo en cuenta los requisitos y restricciones establecidas. En base a eso se hace una documentación detallada para que los programadores puedan hacer el código|
| Codificación                  | en esta etapa se encargan de construir el codigo empleando un lenguaje determinado, esto siguiendo las especificaciones del diseño          |
| Prueba                        | Esta etapa se encarga de encontrar errores para reportarlos y corregirlos, antes de su puesta en uso |
| Puesta en marcha / Despliegue |   se proporciona el software al cliente y capacitación para que pueda usarlo   |


* Luego responda:
  * ¿En qué etapa se obtienen los requerimientos del sistema?
    
    R: Los requerimientos basicos del sistem se obtienen en la etapa de análisis
    
  * ¿En qué etapa se construye el programa?

    R: El programa se construye en la etapa de codificación
    
  * ¿Cuál es el objetivo principal de las pruebas?
    
    R: Esta etapa cumple el objetivo de encontrar posibles errores para reportarlos y tratar de arreglarlos
    
### Actividad 3
Ordene las siguientes etapas según corresponda  Diseño
-al modelo lineal secuencial:
- Codificación
- Prueba
- Diseño
- Despliegue
- Ingeniería de requerimientos
---
R: ingieneria de requerimientos, diseño, codificación, prueba y despliegue

- Luego responder:
  * ¿Qué problema puede surgir si hay un error en una etapa inicial?
    
    R: Como cada fase depende completamente de la anterior, si hay un fallo en la etapa inicial, ese error se arrastra a todas las demás etapas.
    
  * ¿Por qué este modelo puede ser problemático cuando los requerimientos cambian?

    R: Este modelo es problemático cuando los requerimientos cambian porque afecta a todas las etapas

### Actividad 4
Complete la siguiente tabla.
| Modelo      | Característica principal | Cuándo conviene usarlo |
| ----------- | ------------------------ | ---------------------- |
| Cascada     | Proceso secuencial por etapas, sin retrocesos                         |   Cuando los requisitos están bien definidos y no se esperan cambios                     |
| Incremental |   El sistema se desarrolla en partes (incrementos) funcionales                       |  Cuando se quiere entregar valor rápidamente y dividir el proyecto en módulos                      |
| Prototipos  |  Se crean versiones preliminares para entender mejor los requisitos   |   Cuando los requisitos no están claros o el cliente no sabe exactamente lo que quiere     |
| Espiral     |  Desarrollo rápido usando herramientas y componentes reutilizables |  En proyectos grandes, complejos y con alto nivel de incertidumbre   |
| RAD         |   Desarrollo rápido usando herramientas y componentes reutilizable |  Cuando se necesita desarrollar el sistema en poco tiempo y con requisitos bien acotados   |

- Responder:
  - ¿Qué modelo es más adecuado cuando existen muchos riesgos en el proyecto?
  El modelo más adecuado cuando existen muchos riesgos es el modelo espiral.
  - ¿Qué modelo ayuda a comprender mejor los requerimientos del usuario?
    El modelo que mejor ayuda a comprender los requerimientos del usuario es el modelo de prototipos.
    
### Actividad 5 – Caso práctico
Una empresa quiere desarrollar un sistema de ventas para un pequeño comercio.

**Características del proyecto:**
- Sistema relativamente pequeño
- Pocos usuarios
- Requerimientos claros
- Tiempo limitado

**Preguntas**

- ¿Qué modelo de desarrollo recomendaría? 

  R: Para el sistema de ventas de un pequeño comercia Recomendaria el modelo RAD
- Justifique su respuesta.

  R: El proyecto es pequeño y los requisitos son claros. Hay pocos usuarios y tiempo limitado. Permite un desarrollo rápido usando componentes reutilizables y entregas tempranas.
- ¿Qué etapas principales tendría el desarrollo?

  R: las etapas principales del desarrollo serian ingeniería en requerimientos, diseño, codificación (RAD), prueba (RAD), despliegue.

### Actividad 7 – Verdadero o Falso
Indique si las siguientes afirmaciones son Verdaderas (V) o Falsas (F). ***marcar con x la verdaderas, dejar en blanco las falsas***

1. [ ] El modelo en cascada permite cambios constantes en los requerimientos.
2. [x] El modelo incremental entrega el sistema en varias versiones.
3. [x] Un prototipo se utiliza para comprender mejor los requerimientos.
4. [x] El modelo RAD busca reducir los tiempos de desarrollo.
5. [x] El modelo en espiral incorpora el análisis de riesgos.
