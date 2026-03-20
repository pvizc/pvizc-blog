+++
date = '2026-03-20T13:40:04+01:00'
draft = false
title = 'No le preguntes al oráculo: por qué pedirle opinión a una máquina es el nuevo analfabetismo'
+++

En un [texto anterior]({{< relref "posts/utilidad-real-llm.md" >}}) exploré una idea que, pese a su aparente simplicidad, sigue sin calar: un modelo de lenguaje no sabe lo que dice. Genera secuencias de palabras estadísticamente probables, no afirmaciones verificadas.

Es una máquina de verosimilitud, no de verdad.

Aquel argumento era epistemológico. Este es práctico. Porque hay un paso más allá de no entender qué es un LLM, y es tratarlo como si fuera una persona. Preguntarle qué opina. Pedirle consejo. Confiar en su criterio. Y, sobre todo, actuar en consecuencia sin contrastar.

Lo que sigue es una reflexión sobre por qué humanizar una máquina no es solo un error conceptual, sino un problema real con consecuencias medibles.

---

### Qué significa opinar

Una opinión no es una frase que empieza por "creo que". Es el resultado de un proceso que implica:

- Experiencia vivida.
- Valores adquiridos.
- Sesgos conscientes e inconscientes.
- Emociones.
- Y, sobre todo, *algo en juego*.

Cuando un médico opina sobre un tratamiento, pone en riesgo su reputación profesional. Cuando un amigo opina sobre una decisión vital, pone en juego la relación. Opinar es comprometerse.

Un modelo de lenguaje no tiene nada de eso. No ha vivido nada, no valora nada, no se juega nada. Cuando genera una respuesta que parece una opinión, lo que hace es sintetizar patrones estadísticos extraídos de millones de textos. No está a favor ni en contra de nada.

No tiene posición. Tiene probabilidades.

La diferencia es radical, pero invisible en la superficie. Si le preguntas a un LLM "¿tú qué opinas sobre invertir en renta fija?", recibirás un párrafo bien construido, con matices, con un tono ponderado. Suena exactamente como lo que diría alguien informado.

Pero no lo ha dicho nadie. Es la media ponderada de lo que internet ha escrito sobre el tema, filtrada por un modelo de entrenamiento. Es un eco, no una voz.

---

### La desaparición del *disclaimer*

Hace no mucho, los modelos de lenguaje incluían una advertencia explícita cuando se les pedía opinión. Algo como:

> "Como modelo de lenguaje, no tengo opiniones propias..."

Era torpe, repetitivo y rompía la conversación. Pero al menos dejaba claro con qué estabas hablando.

Ese *disclaimer* ha desaparecido casi por completo. Los modelos actuales responden con "creo que...", "en mi opinión...", "me parece que...". Usan lenguaje de primera persona con total naturalidad.

La razón es comprensible: la experiencia de usuario mejora enormemente cuando el modelo no interrumpe cada respuesta recordándote que es una máquina.

Pero el efecto colateral es profundo. Se ha eliminado la única señal honesta que tenía el usuario de que aquello no era una opinión real.

**La mejora en experiencia de usuario ha sido, simultáneamente, una regresión en transparencia epistemológica.** Cuanto más natural suena, más difícil es recordar que no hay nadie detrás.

Es un dilema de diseño sin solución fácil:

- Si mantienes los *disclaimers*, la herramienta se vuelve insoportable.
- Si los eliminas, el usuario olvida lo que tiene delante.

Las empresas han elegido claramente la segunda vía, porque vende más. Pero eso traslada toda la responsabilidad crítica al usuario, que en la mayoría de los casos no tiene formación para ejercerla.

---

### El daño visible: cuando la fe ciega tiene consecuencias clínicas

Imaginemos un caso inventado pero perfectamente plausible.

Una persona lleva semanas con molestias digestivas: hinchazón, malestar después de comer, fatiga. Acude al médico. Le hacen pruebas. El diagnóstico es síndrome de intestino irritable. Le prescriben un tratamiento y unas pautas dietéticas.

Pero la persona no queda del todo convencida. Así que abre su LLM de confianza y le describe sus síntomas. El modelo, con su tono articulado y aparentemente reflexivo, le responde que esos síntomas también podrían ser compatibles con intolerancia al gluten o sensibilidad al FODMAP, y le sugiere probar una dieta de eliminación antes de seguir el tratamiento prescrito.

No es información falsa. Esas relaciones existen en la literatura médica.

Pero el modelo no ha visto sus analíticas, no conoce su historial, no ha palpado su abdomen. Ha generado una respuesta estadísticamente plausible que *suena* a segunda opinión clínica.

La persona, impresionada por lo bien argumentado que suena, decide por su cuenta dejar el tratamiento y seguir la dieta que le "recomienda" el modelo. Semanas después está peor. Ha perdido peso innecesariamente. Cuando vuelve al médico, ha perdido un tiempo valioso.

Lo que ha ocurrido no es que el LLM haya dicho una barbaridad. Lo que ha ocurrido es que la persona ha tratado una síntesis probabilística como si fuera una segunda opinión médica con criterio propio. Ha confiado en el formato -articulado, empático, razonado- sin entender que detrás no hay juicio, solo patrones.

---

### El daño invisible: las microdecisiones sin filtro

El ejemplo anterior es grave, pero tiene una virtud: es identificable. La mayoría de la gente sabe, al menos en teoría, que con la salud hay que tener cuidado. Hay un umbral de alarma.

Pero ¿qué pasa con las decisiones pequeñas? Las que tomamos sin pensar, sin sentir que estamos decidiendo nada importante.

Alguien quiere cambiar de banco. No es una urgencia, no hay drama. Simplemente le cobran comisiones y quiere ver alternativas. Le pregunta al modelo:

> "¿Qué banco me recomiendas para una cuenta sin comisiones?"

Recibe tres o cuatro opciones, bien descritas, con ventajas destacadas. Elige una porque suena bien.

No comprueba si las condiciones son actuales. No mira la letra pequeña. No compara por su cuenta. ¿Por qué iba a hacerlo? La respuesta sonaba informada, razonable, completa. No parecía un momento de riesgo.

Y resulta que la cuenta elegida tiene una comisión de mantenimiento si no domicilias la nómina. O que las condiciones cambiaron hace meses. O que hay una alternativa mejor que el modelo ni mencionó porque no estaba suficientemente representada en sus datos de entrenamiento.

El daño es pequeño: unos euros al mes, una molestia administrativa. Pero el mecanismo es idéntico al del caso médico. La persona tomó una decisión real basándose en información que ni verificó ni sintió la necesidad de verificar.

Y esto es, paradójicamente, más peligroso que el ejemplo extremo. No porque el daño unitario sea mayor, sino porque se repite constantemente:

- Qué tarifa de luz contratar.
- Qué seguro elegir.
- Qué producto comprar.
- Qué ruta tomar.
- Qué restaurante probar.

Decenas de microdecisiones cotidianas delegadas en un sistema que no ha opinado realmente, y nadie lo percibe como problema porque ninguna de ellas parece importante por separado.

---

### Autoridad sin responsable

Hay dos mecanismos psicológicos que alimentan este problema.

**La delegación invisible del criterio.** Cuando consultas a una persona, sabes quién es. Conoces sus sesgos, puedes calibrar su fiabilidad, puedes decidir cuánto peso darle a lo que dice. Cuando consultas a un LLM, no hay nada que calibrar, porque no hay posición real detrás. Pero el formato conversacional te engaña: sientes que has consultado a "alguien", y eso te da una falsa sensación de haber contrastado.

**El efecto de autoridad sin responsable.** La respuesta del modelo viene envuelta en un registro articulado, bien estructurado, con matices aparentes. Eso le confiere un barniz de autoridad que una búsqueda en Google no tiene. Pero nadie firma esa respuesta, nadie responde por ella, nadie la ha pensado.

Es autoridad hueca: la forma sin el fondo, el tono sin el compromiso.

El resultado es que la gente empieza a tomar decisiones -financieras, médicas, laborales, éticas- apoyándose en lo que es esencialmente un eco sofisticado de textos ajenos. Y lo preocupante no es que lo haga sabiendo lo que hace, sino que genuinamente crea que ha recibido un análisis independiente.

---

### La antropomorfización como sesgo

Nada de esto es accidental. Los seres humanos estamos evolutivamente predispuestos a atribuir intencionalidad a cualquier entidad que se comunique con fluidez. Si algo habla bien, asumimos que hay una mente detrás.

Es un atajo cognitivo que ha funcionado durante miles de años, porque hasta ahora solo las mentes producían lenguaje articulado.

Los LLM explotan ese sesgo sin pretenderlo. No han sido diseñados para engañar, pero el resultado es funcionalmente equivalente: el usuario interactúa con ellos como si hubiera un interlocutor con juicio propio, cuando lo que hay es un generador de texto optimizado para sonar convincente.

Y las decisiones de diseño refuerzan la ilusión:

- Responden en primera persona.
- Adoptan un tono empático.
- Piden disculpas, agradecen, matizan.

No porque sientan nada de eso, sino porque ese estilo maximiza la satisfacción del usuario. La interfaz conversacional es una decisión de producto, no un reflejo de subjetividad.

¿Hay una responsabilidad ética de las empresas en no disfrazar la máquina de persona? ¿O es un problema exclusivamente de alfabetización del usuario?

Probablemente de ambas partes. Pero mientras la primera no cambie -y tiene pocos incentivos para hacerlo-, la segunda es la única defensa disponible.

---

### El nuevo analfabetismo

En el texto anterior argumentaba que la alfabetización del siglo XXI consiste en saber interpretar sistemas que escriben sin saber lo que dicen. Ahora añado un corolario: también consiste en no confundir una síntesis estadística con una opinión, un eco con una voz, un patrón con un criterio.

Usar un LLM como herramienta heurística -para explorar ideas, generar hipótesis, organizar información- es perfectamente legítimo y, en muchos casos, extraordinariamente útil.

Pero usarlo como oráculo, como consejero, como fuente de criterio, es una forma nueva de analfabetismo funcional. No porque la persona no sepa leer, sino porque no sabe leer *lo que tiene delante*.

El modelo no opina. No aconseja. No recomienda. Genera texto que parece hacer todo eso, y ahí reside exactamente su peligro: en la distancia entre lo que parece y lo que es.

---

### Conclusión

La próxima vez que alguien le pregunte a un modelo de lenguaje "¿tú qué opinas?", conviene recordar que la pregunta no tiene destinatario. No hay un "tú" al otro lado. Hay una función matemática que produce la secuencia de palabras más probable dado un contexto.

Eso no lo hace inútil. Lo hace limitado.

Y la diferencia entre usar una herramienta limitada con conocimiento de sus límites y usarla creyendo que no los tiene es, exactamente, la diferencia entre alfabetización y credulidad.

El mayor riesgo de los modelos de lenguaje no es que se equivoquen. Es que suenen tan bien al hacerlo que el usuario olvide verificar. Y ese riesgo no se corrige con más parámetros, ni con más datos, ni con modelos más grandes.

Se corrige con algo que ninguna arquitectura de inteligencia artificial puede generar por sí misma: **criterio humano**.