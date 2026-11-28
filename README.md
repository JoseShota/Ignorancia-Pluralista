# Ignorancia pluralista en grupos de 3

Experimento de laboratorio programado en **oTree 5** (Python) para medir la **ignorancia pluralista**: cuando las personas expresan en público una opinión distinta de la que tienen en privado porque creen que la mayoría piensa diferente. Es el experimento detrás de mis dos tesis en el CIDE. Para la tesina de maestría lo corrí y analicé con 54 participantes.

- Tesis de licenciatura (2023, mención honorífica): [*La probabilidad de la ignorancia pluralista en grupos pequeños: un diseño experimental*](http://hdl.handle.net/11651/5615)
- Tesina de maestría (2024): [*Cuando la idea común no es la realidad: un estudio empírico sobre la probabilidad de la ignorancia pluralista*](http://hdl.handle.net/11651/6182)

## Diseño

1. **Opiniones privadas.** Cada participante responde en privado cuatro preguntas controversiales y una de práctica:
   - ¿Estás de acuerdo con la ley antitabaco en México?
   - ¿El arte contemporáneo ya no tiene el virtuosismo del arte clásico?
   - ¿Estás de acuerdo con la frase "no hay paz sin la violencia"?
   - ¿Qué es más importante: la crisis climática o terminar la pobreza extrema en México?
   - Práctica: ¿Oreo o Chokis?
2. **Formación de grupos de 3** a partir de esas respuestas, en tres tratamientos de información:
   - **Contexto alto:** el grupo sale de una población de 10 personas con 7 a favor y 3 en contra, y se les dice.
   - **Contexto bajo:** el grupo sale de una de dos poblaciones posibles (7–3 o 3–7), elegida con probabilidad 50 %. Los participantes no saben cuál.
   - **Sin contexto:** grupo aleatorio, sin información.
3. **Expresión pública con sanción.** Por turnos, cada integrante responde la pregunta frente a su grupo. Los otros dos actúan como jueces: reparten 10 pesos entre ese integrante y un jugador externo que comparte la opinión del juez. Así se mide el costo social de opinar distinto.
4. **Creencias incentivadas.** Cada participante adivina la opinión verdadera de los demás y gana 5 pesos si acierta. También reporta, en escalas de 1 a 10, qué tan dispuesto estaría a mentir y cuánta molestia le causaría.
5. **Pago.** Hay 5 rondas (práctica + 4 temas) y se paga una elegida al azar.

## Cómo correrlo

```bash
pip install -r requirements.txt
otree devserver
```

Abre http://localhost:8000 y crea una sesión `my_session`. Los grupos con contexto necesitan al menos 7 participantes por opinión; con menos, todos quedan en grupos "sin contexto", así que una prueba con 3 participantes solo recorre ese tratamiento.

## Estructura

| Ruta | Qué es |
|---|---|
| `Ignorancia_Pluralista/__init__.py` | Modelos, formación de grupos por tratamiento, pagos y secuencia de páginas |
| `Ignorancia_Pluralista/*.html` | Páginas: consentimiento, datos generales, preguntas, rondas de juez y resultados |
| `settings.py` | Configuración de la sesión (idioma español, puntos) |
| `Procfile` | Despliegue en Heroku |
| `yaml_backup.gz` | Respaldo del proyecto en oTree Studio |
| `extras/` | Material aparte: una animación de errores tipo I y II según el tamaño de muestra |

Este repositorio contiene solo el código del experimento, sin datos de participantes.

---

## English summary

A lab experiment written in **oTree 5** (Python) that measures **pluralistic ignorance**: people publicly stating an opinion they don't privately hold because they believe the majority disagrees with them. It is the experiment behind both my theses at CIDE ([B.A., 2023](http://hdl.handle.net/11651/5615); [M.A., 2024](http://hdl.handle.net/11651/6182)); for the M.A. thesis I ran and analyzed it with 54 participants.

Participants first give private opinions on four controversial topics. The app then forms groups of three under three information treatments (high context, low context, no context) based on those answers. Members state their opinion publicly in turn while the other two act as judges, splitting 10 pesos between them and an outsider who shares the judge's view. Beliefs about the others' true opinions are incentivized, and one of five rounds is paid at random.

**Stack:** Python, oTree 5, HTML/Jinja templates, Heroku.
