# Actividad: Propuesta de Práctica Temática Pequeña (Documentación Primero)

## 1) Título de la práctica
**Diseño de Práctica Temática Pequeña para GitHub Classroom**

> Puedes usar un título específico para tu idea final. Ejemplos:
> - **Mini Toolkit en ARM64**
> - **Asistente de Estudio en Terminal**
> - **Reporteador de Información del Sistema**
> - **Organizador de Archivos**
> - **Juego de Aprendizaje en Línea de Comandos**

---

## 2) Descripción general
En esta actividad **no vas a empezar programando en grande**. Primero vas a diseñar y justificar una propuesta de proyecto pequeño, con enfoque en:

- documentación técnica,
- planeación,
- estructura clara del repositorio,
- explicación del caso de uso.

Tu propuesta debe describir una práctica temática que pueda implementarse con **alcance reducido** y que sea viable con herramientas gratuitas (incluyendo IA con límite de uso).

### Lenguaje principal (elige uno)
- ARM64 Assembly
- C
- Python
- Bash

> **Nota importante sobre ARM64 Assembly:** úsalo solo si tu idea es **muy pequeña y controlada** (por ejemplo, operaciones simples, manejo básico de entrada/salida, ejercicios de registros o flujo). No se esperan sistemas complejos en Assembly.

La prioridad de la actividad es que demuestres que sabes **definir bien el problema y planear la solución** antes de escribir mucho código.

---

## 3) Entregables del estudiante
Tu repositorio debe incluir, como mínimo, los siguientes archivos:

- `README.md`
- `docs/propuesta.md`
- `docs/caso_de_uso.md`
- `docs/estructura_repositorio.md`
- `docs/plan_de_pruebas.md`

Opcionales (si tu propuesta lo requiere):
- `src/`
- `scripts/`
- `tests/`

### Contenido esperado por archivo

#### `README.md`
Incluye:
1. Título de la práctica propuesta.
2. Resumen de 1 párrafo.
3. Lenguaje principal elegido y por qué.
4. Objetivo general.
5. Instrucciones mínimas para revisar la propuesta.

#### `docs/propuesta.md`
Incluye:
1. Nombre de la práctica.
2. Problema o necesidad que atiende.
3. Objetivo general y 2 a 4 objetivos específicos.
4. Alcance **pequeño** (qué sí incluye / qué no incluye).
5. Requisitos mínimos del entorno (sin dependencias complejas).
6. Plan breve de implementación por fases.

#### `docs/caso_de_uso.md`
Incluye:
1. Tipo de usuario (perfil breve).
2. Escenario principal de uso.
3. Entradas esperadas.
4. Proceso general (pasos).
5. Salidas esperadas.
6. Ejemplo narrado de ejecución.

#### `docs/estructura_repositorio.md`
Incluye:
1. Árbol de carpetas propuesto.
2. Propósito de cada carpeta y archivo.
3. Convenciones de nombres.
4. Estrategia de crecimiento controlado (cómo evitar que el proyecto se vuelva grande).

#### `docs/plan_de_pruebas.md`
Incluye:
1. Lista de casos de prueba funcionales mínimos.
2. Entradas de prueba y salida esperada.
3. Casos límite (errores comunes, entradas vacías, formato inválido).
4. Criterios de aceptación de la práctica.

---

## 4) Estructura recomendada del repositorio
Usa como base la siguiente estructura mínima:

```text
nombre-del-proyecto/
├── README.md
├── docs/
│   ├── propuesta.md
│   ├── caso_de_uso.md
│   ├── estructura_repositorio.md
│   └── plan_de_pruebas.md
├── src/
│   └── main.<ext>
├── scripts/
│   └── run.sh
└── tests/
    └── test_plan.md
```

> `<ext>` depende del lenguaje: `s` (Assembly), `c`, `py` o `sh`.

---

## Reglas de alcance (obligatorias)
Para mantener la práctica viable y evaluable:

- Debe ser un proyecto **pequeño** (MVP académico).
- Evita frameworks grandes.
- No uses APIs pagadas.
- No uses bases de datos.
- No uses servicios en la nube.
- No uses contenedores.
- No metas dependencias difíciles de instalar.

Si tu idea requiere algo de lo anterior, **reduce el alcance** hasta que pueda correrse localmente con herramientas básicas.

---

## Criterios de evaluación sugeridos (100%)

1. **Claridad de la propuesta (25%)**  
   La idea está bien definida, entendible y con objetivo concreto.

2. **Justificación técnica (20%)**  
   Explica por qué el lenguaje elegido es adecuado para el problema.

3. **Definición de alcance (20%)**  
   Delimita claramente qué incluye y qué no incluye para mantener el tamaño pequeño.

4. **Estructura de repositorio y documentación (20%)**  
   Organización limpia, consistente y fácil de navegar.

5. **Plan de pruebas (15%)**  
   Casos bien planteados, verificables y alineados con el caso de uso.

---

## Recomendaciones de trabajo

- Escribe primero los documentos en `docs/` y deja el código al final.
- Si agregas código, que sea solo un prototipo mínimo.
- Prioriza ejemplos sencillos y medibles.
- Evita prometer funcionalidades que no podrás validar en el tiempo del curso.

---

## Checklist de entrega
Marca cada punto antes de enviar:

- [ ] Elegí un solo lenguaje principal (Assembly, C, Python o Bash).
- [ ] Mi idea tiene alcance pequeño y realista.
- [ ] Completé `README.md`.
- [ ] Completé `docs/propuesta.md`.
- [ ] Completé `docs/caso_de_uso.md`.
- [ ] Completé `docs/estructura_repositorio.md`.
- [ ] Completé `docs/plan_de_pruebas.md`.
- [ ] Mi estructura del repo coincide con la base solicitada.
- [ ] Mis criterios de prueba son claros y verificables.

---

## Formato de entrega en GitHub Classroom
Entrega tu repositorio con todos los archivos requeridos y documentación completa.  
Esta actividad evalúa principalmente tu capacidad de **diseño, justificación y planeación técnica**.
