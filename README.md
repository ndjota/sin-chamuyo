# Sin Chamuyo

Una skill para sacar las marcas de IA en textos en español rioplatense.

## Qué es

La escritura de IA tiene patrones: frases predecibles, estructuras armadas, ritmos repetidos. En español suma una capa propia, el **neutro de doblaje**, que delata cuando un texto no lo escribió alguien de acá. Esta skill le enseña a Claude (o a cualquier LLM) a cazar esos patrones y sacarlos.

*Chamuyo*: verso lindo y vacío para impresionar sin decir nada. La IA chamuya por defecto.

## Estructura

```
sin-chamuyo/
├── SKILL.md                 # Instrucciones centrales
├── references/
│   ├── frases.md            # Frases para sacar (incluye español neutro)
│   ├── estructuras.md       # Patrones estructurales a evitar
│   └── ejemplos.md          # Transformaciones antes/después
├── README.md
├── LICENSE
└── CHANGELOG.md
```

## Cómo usarla

**Claude Code:** agregá esta carpeta como skill.

**Proyectos de Claude:** subí `SKILL.md` y los archivos de `references/` al conocimiento del proyecto.

**Instrucciones personalizadas:** copiá las reglas centrales de `SKILL.md`.

**Llamadas a la API:** incluí `SKILL.md` en el system prompt. Los archivos de referencia cargan a demanda.

## Qué caza

**Frases marcadas** — aperturas de carraspeo, muletillas de énfasis, jerga marketinera, adverbios en -mente, declaraciones vagas, metacomentario. Mirá `references/frases.md`.

**Clichés estructurales** — contrastes binarios, enumeraciones negativas, fragmentación dramática, armados retóricos, falsa agencia, narrador a la distancia, voz pasiva, gerundio de posterioridad. Mirá `references/estructuras.md`.

**Español neutro** — tuteo en vez de voseo, léxico de otros países ("ahorita", "vale", "coche", "ordenador"). La capa propia de la versión argentina. Mirá la última sección de `references/frases.md`.

## Puntaje

Calificá de 1 a 10 cada dimensión:

| Dimensión | Pregunta |
|-----------|----------|
| Claridad | ¿Afirma o anuncia? |
| Ritmo | ¿Variado o monótono? |
| Confianza | ¿Respeta la inteligencia de quien lee? |
| Autenticidad | ¿Suena a persona y a argentino? |
| Densidad | ¿Sobra algo? |

Menos de 35/50: corregí.

## Crédito

Adaptación al español rioplatense de **[Stop Slop](https://hvpandya.com)**, de Hardik Pandya. No es una traducción: los patrones, las frases y los ejemplos se reescribieron desde cero para el castellano de Argentina.

Adaptación: [Nicolás Juarez](https://ndjota.io).

## Licencia

MIT. Usala libre, compartila sin vueltas.
