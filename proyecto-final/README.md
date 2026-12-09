# Presentación final · Mis diapositivas (las pares)

Idea que repito toda la presentación:

> La app **no es la estrategia**: es la **herramienta** para ejecutarla. La estrategia es proteger lo que el cliente le compra a La Josefina: **costo y cumplimiento**.

**Hilo en una línea:** industria **en cadena** → problema: **no se mide** → creció **más rápido que sus sistemas** → **Porter**: por qué esta solución y no otra → prototipo **barato** → **QR = dato** → tablero = **OEE y BSC** → **probado y validado** → **estrategia, no app**.

---

## Diap. 2 · La industria

"En una planta de envasado todo trabaja **en cadena**: si falla una envasadora, se para toda la línea. En manufactura, un paro no planeado cuesta **de 3 a 5 veces** más por hora que uno planeado. La confitería en México **crece** (en 2022 produjo 5% más que en 2020), y la tendencia es el **mantenimiento 4.0**: medir y decidir con datos."

**Lo que tengo que meter:**
- La Josefina hace **maquila** para clientes como **Mars**, y el cliente compra **precio por pieza y entregas a tiempo**.
- Un paro **no es un problema técnico**: le pega directo a aquello por lo que el cliente la escoge.

## Diap. 4 · El problema

"Hoy, para reportar una falla, el operador tiene que **buscar al mecánico** o mandarle **WhatsApp**. **No queda registro** de quién reportó, a qué hora llegó el mecánico ni cuánto duró el paro, y Coordinación arma el reporte **a mano**."

**Lo que tengo que meter:**
- "El problema de fondo **no es que falte una app**: es que la empresa **no puede medir ni controlar la disponibilidad** de sus máquinas, que es justo lo que le permite competir por costo y cumplimiento."
- "**Lo que no se mide no se puede mejorar** ni defender ante el cliente."

## Diap. 6 · Cómo creció el problema

"El problema **creció con la empresa**. Con **pocas líneas** era fácil encontrar al mecánico. Con **cuatro plantas**, el WhatsApp ya no alcanza."

**Lo que tengo que meter:**
- "Como vimos con el caso ***Did We Expand Too Quickly?*** (Greathead), una empresa puede **crecer más rápido que sus sistemas** de control. Eso le pasó al mantenimiento de La Josefina."
- "Por eso la solución tiene que **poder crecer**: primero un **piloto** en una línea y después las cuatro plantas."

## Diap. 8 · Cadena de valor (la más importante para el "por qué")

"Con la **cadena de valor de Porter** ubicamos dónde crea valor la plataforma. En **Operaciones** baja el tiempo de paro. En las **actividades de apoyo** aporta tecnología, infraestructura y **roles claros** por puesto."

**Lo que tengo que meter:**

1. **Estrategia competitiva (Porter):** "La Josefina compite con **enfoque en costos** dentro de la maquila de confitería. **No se diferencia por marca**, porque la marca es del cliente. Cada hora de paro **sube el costo por pieza** y **retrasa entregas**, así que el mantenimiento **protege la ventaja competitiva**."
2. **Conexión con el FODA (de José):** "Del FODA salió la estrategia: aprovechar que **la tecnología ya es barata** (oportunidad) para atacar el **reporte informal** (debilidad), **de forma gradual**, primero con un piloto."
3. **Alternativas descartadas** (lo que más pide el profe):
   - "**Seguir con WhatsApp**: no cambia nada."
   - "**Más mecánicos**: costo fijo alto y sigues sin saber dónde hacen falta."
   - "**Software comercial**: licencias caras para empezar sin evidencia."
   - "Elegimos una **plataforma propia**: **barata, rápida, da datos** y la hicimos **con el personal**."
4. **Trade-off:** "Estrategia también es **decidir qué NO hacer**: no compramos un sistema corporativo caro."

## Diap. 10 · Prototipo

Abro así: "**Todo lo anterior explica por qué la solución es esta. Ahora sí, la herramienta.**"

Luego la describo: **web en el celular**, un **QR por máquina**, **alarma** al mecánico, **tablero en vivo** y **usuarios por puesto**.

**Lo que tengo que meter: los costos** (la rúbrica los pide, 25%, y no hay diapositiva de costos):
- "Es **innovación de bajo costo**: usa los **celulares que ya tiene** el personal, el hosting tiene **plan gratuito** y los QR son **impresiones**."
- "Estimamos que un **piloto de 3 meses** cuesta unos **23 mil pesos**, contando desarrollo, QR, capacitación y soporte."
- "Si se evitan unos **12 mil pesos de paro al mes**, se recupera en unos **2 meses**."

## Diap. 12 · Así se ve en el celular

"El operador **reporta**, al mecánico le **suena la alarma** y solo la apaga **escaneando el QR** en la máquina."

**Lo que tengo que meter:** cada decisión de diseño tiene una razón estratégica.
- "Obligar a escanear el QR **no es un capricho**: así sabemos **a qué hora llegó realmente el mecánico**. Ese dato **no existía** y es el que **alimenta los indicadores**."
- "Le da **autonomía a la primera línea**: el operador ya no depende de encontrar a nadie. Es lo que vimos de las **empresas chinas con plataformas internas** (Greeven et al.)."

## Diap. 14 · Tablero en vivo

Describo el semáforo: **verde** trabajando, **amarillo** atendiendo, **rojo** parada.

**Lo que tengo que meter: el OEE y el Balanced Scorecard** (la presentación no los trae):
- "Este tablero es la base del **OEE = Disponibilidad × Rendimiento × Calidad**. La plataforma ya da la **disponibilidad**. El referente de clase mundial es **85%** (Nakajima)."
- "Lo conectamos a un **Balanced Scorecard** (Kaplan y Norton) con cuatro perspectivas:
  - **Financiera**: costo de paro evitado.
  - **Clientes**: entregas a tiempo.
  - **Procesos**: tiempo de respuesta y MTTR.
  - **Aprendizaje**: que todos la usen."
- "Según **Mankins y Steele**, las estrategias que no se monitorean entregan solo el **63%** de lo que prometen. Por eso el tablero **es parte de la estrategia**, no un adorno."

## Diap. 16 · Prueba en la organización

"La probamos con **máquinas reales**, operadores, mecánicos y Coordinación. Con su **retroalimentación** hicimos cambios: el **QR abre directo** la máquina y **Coordinación tiene su pestaña**."

**Lo que tengo que meter:**
- **Expertos** (25% de la rúbrica; no hay diapositiva de expertos):
  - "El responsable de **Mejora Continua de AM Pack** nos recomendó empezar con un **piloto en la Línea A**, en la envasadora vertical."
  - "Un **técnico de mantenimiento** nos dijo que el **historial por máquina** y el **control de refacciones** ayudarán a evitar **fallas repetidas**."
- **Cómo lo digo:** "La **probamos en planta**; el siguiente paso es el **piloto formal en la Línea A**."
- **Regla para escalar:** "Pasamos a las cuatro plantas solo si:
  - el **80%** de las fallas se reporta por QR,
  - el tiempo de respuesta baja **20%**,
  - y el personal la califica con **8 de 10** o más."
- **Riesgos** (Kaplan y Mikes):
  - "Que **no la adopten**: por eso capacitación y piloto."
  - "Que se **caiga el internet**: hay **reporte manual de respaldo**."

## Diap. 18 · Video

"Aquí está el video, **menos de 5 minutos**, con **los dos integrantes**."

**Lo que tengo que meter: la conclusión estratégica** (no hay diapositiva de conclusión):

"En resumen:
- **Diagnóstico**: el reporte informal no deja medir la disponibilidad.
- **Decisión**: una plataforma **propia, gradual y barata**, porque La Josefina compite por **costo y cumplimiento**.
- **Control**: con **indicadores**, un **piloto** y una **regla para escalar**.

**No presentamos una app: presentamos una estrategia.**"

## Diap. 20 · Gracias

"Gracias. ¿Preguntas?"

**Respuestas listas por si el profe pregunta:**
- **¿Por qué no un software comercial?** "Es **caro para empezar sin evidencia**. Si el piloto demuestra el ahorro, se puede **reevaluar con datos**; es una opción que dejamos abierta."
- **¿Cuánto cuesta?** "Unos **23 mil pesos** el piloto de 3 meses; se recupera en **unos 2**."
- **¿Cómo saben que funciona?** "Con **tiempo de respuesta, MTTR, horas de paro y OEE**. Todo sale de los registros de la plataforma."
- **¿Por qué es estrategia y no sistemas?** "Porque **protege la ventaja competitiva**: **costo y cumplimiento**. La app solo es **cómo se ejecuta**."
