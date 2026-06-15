# Sistema Experto


## Explicación de los componentes del sistema experto
Los componentes que contiene este sistema son los siguentes una serie de preguntas que por medio de estas nos devuelven un resultado en el cual ya dependera de uno o varios resultados depende de las preguntas que se responden y si coinciden se muestran ademas de eso se implementaron 2 nuevas modificaciones una donde se agregaron 3 reglas más y otro en el cual se hace un recorrido en una lista para que se puedan mostrar mas de 1 resultado, continuando con esto al responder la serie de preguntas se alimenta la base de hechos según las respuestas del usuario. 

## Justificación 
Se realizaron estas 2 modificaciones hacia el sistema experto para ver si al poner más reglas el sistema segui funcionando igual a lo cual si siguio funcionando de la misma manera ademas de eso al hacer el segundo cambio el cual es donde se nos muestran mas de 1 posible se hizo con el fin de que el usuario pudiera saber que posibilidades tiene de saber cuales componentes le pueden fallar y no solo se confie de que sea un posible componente tambien esta funcion se ejecuta como un estilo ranking evalua cuales reglas estan estan casi iguales de confianza y son las que se nos muestran.

## Explicación de los desafíos implementados
Decidi implementar estos 2 desafios por la razon de que me pareceria interezante el saber como se pueden incluir nuevas reglas a lo cual con un poco de investigacion aprendi que no solo deben de ponerse junto a los demas objetos si no que tambien agregar las preguntas y las condiciones en el array de preguntas para poder ser visibles. Tambien considere el poder mostrar mas de 1 opcion por el hecho de que puede existir más de una posibilidad de componentes que fallen como por "(ejemplo) los puertos usb son los que fallan o es la bateria la que esta mala al no entregar suficiente voltaje" entones por esa razon decidi agregar estos 2 defasifos.

## Preguntas
- 1. ¿Cuál es la diferencia principal entre un sistema experto y un programa de software tradicional? `Un programa de software tradicional se basa en datos y algoritmos son instruciones paso a paso. Un sistema experto se basa en conocimientos y reglas basadas en una persona experta en una area. Esto permite recolectar hechos de forma dinamica. `

- 2. ¿Por qué se dice que los sistemas expertos tienen conocimiento separado de su motor de razonamiento? ¿Cuál es la ventaja de esto?  `Es porque estos sistemas dividen el conociminento y el motor de inferencia ya que uno contiene la experiencia del especialista y el otro un algoritmo que se encarga de analizar las reglas para llegar a una conclusion la ventaja podria ser una mayor flexibilidad y mejora de mantenimiento.`


- 3. ¿Qué es la base de hechos y en qué se diferencia de la base de conocimiento? `Es como una memoria de temporal en la cual se almacenan los datos y los sintomas de un caso actual que se esta ejecutando.  `

- 4. ¿Qué significa que un sistema experto pueda "explicar su razonamiento"? ¿Por qué esto es importante en medicina o derecho? `El motivo por el cual el puede explicar su razonamiento es por el hecho se esta basando en los hechos del caso analizado permitiendo que el usuario pueda ver las reglas exactas para poder ver como se llego a esa conclusion. considero que es responsable por la validacion y la forma en la que lo analiza. `

- 5. ¿Por qué fracasaron comercialmente los sistemas expertos en los años 90? Menciona al menos 3 razones. `Por falta de conocimeinto, el costo de mantenerlas, y la capacidad de las computadoras en su momento. `

- 6. Dada la siguiente regla: SI (fiebre AND tos) OR perdida_olfato ENTONCES sospecha_covid y los hechos: {fiebre=True, 
tos=False, perdida_olfato=True} — ¿Se activa la regla? ¿Por qué? `Si la reglas se activa el por que se activa es porque el operador AND pide que ambas sean verdaderas por lo tanto nos dara false pero en el operador or solo nos piden que una condicion sea True para poder mostrarnos True por lo tanto se activa la condicion al ser True.`

- 7. Completa la tabla de verdad para la expresión (A AND NOT B) OR (NOT A AND B) para todos los valores posibles de A y B.

  **Respuesta:**

  | A | B | NOT A | NOT B | (A AND NOT B) | 
  | :---: | :---: | :---: | :---: | :---: |
  | **V** | **V** | F | F | F | F | **F** |
  | **V** | **F** | F | V | V | F | **V** |
  | **F** | **V** | V | F | F | V | **V** |
  | **F** | **F** | V | V | F | F | **F** |

- 8. ¿Cuál es la diferencia entre encadenamiento hacia adelante y hacia atrás? Da un ejemplo de una situación real donde usarías cada uno. La diferencia es de donde empieza a trabajar el motor de inferencia para llegar al resultado.

* **Hacia adelante:** **El mismo sistema experto de diagnóstico** Aquí el usuario no sabe qué tiene su computadora, por lo que ingresa los síntomas que nota (no enciende, pantalla negra, etc.) y el motor avanza hasta encontrar el ranking de los componentes que están fallando.

** **Uso de Encadenamiento hacia atrás:** **El mismo sistema experto de diagnóstico**  Aquí el usuario entrara al sistema sospechando directamente de una pieza, por ejemplo: *"Quiero verificar si mi Tarjeta de Video (GPU) está quemada"*. El sistema toma esa sospecha como meta y trabaja en reversa haciendo preguntas específicas solo para comprobar esa hipótesis: *"¿El monitor da video?", "¿Huele a quemado cerca de los ventiladores de la GPU?", "¿Los drivers arrojan error?"*. Si los hechos confirman las condiciones, el sistema valida la sospecha del usuario; si no, la descarta de inmediato sin tener que revisar el resto de los componentes de la PC.

- 9. Diseña 3 reglas IF-THEN para un sistema experto que asesore a estudiantes sobre qué lenguaje de programación aprender primero, basándose en su objetivo (desarrollo web, análisis de datos, desarrollo de videojuegos). ` Para este caso, las siguientes 3 reglas lógicas serian las siguientes: 
**Regla 1 (Enfoque Web):**
    `SI` el_objetivo_es = "desarrollo web" `Y` prefiere = "crear páginas interactivas y diseño visual"
    `ENTONCES` recomendacion = "Aprender JavaScript como primer lenguaje"

   **Regla 2 (Enfoque Datos):**
    `SI` el_objetivo_es = "análisis de datos" `Y` le_gusta = "las matemáticas, estadísticas o inteligencia artificial"
    `ENTONCES` recomendacion = "Aprender Python como primer lenguaje"
 
 **Regla 3 (Enfoque Videojuegos):**
    `SI` el_objetivo_es = "desarrollo de videojuegos" `Y` busca = "crear juegos en 3D de alto rendimiento con motores como Unreal o Unity"
    `ENTONCES` recomendacion = "Aprender C++ o C# como primer lenguaje" `

- 10. Dibuja la red de inferencia correspondiente a las 3 reglas que diseñaste en la pregunta anterior. 
![Dibujo reglas](./reglas_dibujo.png)

- 11. ¿Qué problema de diseño podría surgir si dos reglas tienen exactamente las mismas condiciones pero conclusiones diferentes? ¿Cómo lo resolverías? ` Si dos reglas llegan a tener las mismas codiciones pero distintas conclusiones, llega a surgir un problema el cual es un conflicto entre las reglas ya que eñ motor de inferencia no sabe cual de las dos reglas es la respuesta correcta ya que ambas tienen la mismas condiciones. Como lo resolveria yo seria agregando una propiedad mas a las reglas la prioridad para saber cual es mas importante.`


