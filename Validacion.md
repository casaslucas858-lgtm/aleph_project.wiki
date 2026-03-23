# Validación de Respuestas

Cómo funciona el sistema de scoring automático en ALEPH.

---

## 🎯 Objetivo

**Validar demostraciones matemáticas automáticamente es DIFÍCIL.**

**No existe (aún) un sistema que entienda matemáticas como un humano.**

**ALEPH usa un híbrido:**
- ✅ Scoring automático (60-95% precisión)
- ✅ Keywords obligatorias
- ✅ Anti-keywords (rechaza basura)
- ⚠️ Revisión manual en casos ambiguos (beta)

---

## 🧮 Sistema de Scoring

### Normalización

**Antes de comparar, normalizamos ambas respuestas:**
```javascript
normalize(text):
  - Lowercase
  - Quitar acentos (á→a, é→e)
  - Espacios múltiples → espacio simple
  - Trim
```

**Ejemplo:**
```
Input:  "  N = 2A,   entonces   N+M = 2(A+B)  "
Output: "n = 2a, entonces n+m = 2(a+b)"
```

---

### Scoring (0-100%)

**1. Respuesta exacta (100%):**
```javascript
if (userAnswer === correctAnswer) 
  score = 100
```

**2. Contiene respuesta exacta (95%):**
```javascript
if (userAnswer.includes(correctAnswer)) 
  score = 95
```

**3. Keywords obligatorias + fragmentos (60-95%):**
```javascript
keywordScore = (matches / totalKeywords) × 60
requiredScore = (matchedRequired / totalRequired) × 40
score = keywordScore + requiredScore
```

**4. No cumple requisitos (0%):**
```javascript
score = 0
```

---

### Umbral de aprobación

**Score ≥ 60% → CORRECTA**

**Score < 60% → INCORRECTA**

---

## 🔑 Keywords Obligatorias

**Cada problema tiene keywords que DEBEN aparecer.**

### Ejemplo: Problema "Múltiplos de 5"

**Keywords obligatorias:**
```javascript
['10k', '5', '2k']
```

**Respuestas que aprueban:**

✅ `"n=10k=5(2k) o n=10k+5=5(2k+1)"`
- Tiene: 10k ✓, 5 ✓, 2k ✓
- Score: 100%

✅ `"Si termina en 0 entonces n=10k que es 5 por 2k"`
- Tiene: 10k ✓, 5 ✓, 2k ✓
- Score: ~85%

❌ `"Es múltiplo de 5 porque termina en 0 o 5"`
- Tiene: 5 ✓
- Falta: 10k ✗, 2k ✗
- Score: ~30% → RECHAZADA

---

## 🚫 Anti-Keywords

**Palabras que invalidan automáticamente la respuesta.**

**Lista actual:**
```javascript
['no es', 'falso', 'incorrecto', 'placeholder', 
 'hola', 'test', 'banana', 'asdf', 'qwerty']
```

**Ejemplo:**

❌ `"10k=5(2k) NO ES múltiplo placeholder hola"`
- Contiene: "no es", "placeholder", "hola"
- Score: 0% (rechazo automático)

---

## 📋 Keywords por Problema (Beta actual)

| ID | Problema | Keywords obligatorias |
|----|----------|----------------------|
| 1 | Par + Par | `['2a', '2b', 'par']` |
| 2 | Múltiplos de 5 | `['10k', '5', '2k']` |
| 3 | Tres consecutivos | `['3k', 'consecutivos']` |
| 4 | Suma de impares | `['induccion', 'base']` |
| 5 | Raíces enteras | `['4', '-4', '5', '-5']` |
| 6 | Negación lógica | `['existe', 'para todo']` |
| 7 | AM-GM | `['(a-b)', '4ab', 'raiz']` |
| 8 | Diagonales pentágono | `['5', 'diagonal']` |
| 9 | Principio palomar | `['13', '12', 'palomar']` |
| 10 | Infinitos primos | `['euclides', 'producto', 'primo']` |
| 11 | √2 irracional | `['contradiccion', 'irreducible']` |
| 12 | Ángulos triángulo | `['paralela', 'alternos', '180']` |
| 13 | Construcción ℤ | `['(a,b)', 'equivalencia']` |
| 14 | Límite 1/n→0 | `['epsilon', '1/epsilon']` |
| 15 | Cardinalidad ℕ vs pares | `['biyeccion', 'f(n)=2n']` |

---

## 🔬 Ejemplos detallados

### Problema 1: Par + Par = Par

**Respuesta correcta hardcodeada:**
```
"2a+2b=2(a+b)"
```

**Keywords obligatorias:**
```
['2a', '2b', 'par']
```

---

**Caso 1: Respuesta perfecta**

Input:
```
"Si n=2a y m=2b entonces n+m=2a+2b=2(a+b) que es par"
```

Análisis:
- Contiene respuesta exacta: NO (orden distinto)
- Keywords: 2a ✓, 2b ✓, par ✓ (3/3)
- Fragmentos de respuesta correcta: 2a ✓, 2b ✓, 2(a+b) ✓

Score: ~95% → **CORRECTA** ✅

---

**Caso 2: Respuesta parcial**

Input:
```
"n+m = 2(a+b) es par"
```

Análisis:
- Keywords: par ✓ (1/3)
- Fragmentos: 2(a+b) ✓

Score: ~55% → **INCORRECTA** ❌

---

**Caso 3: Respuesta inválida**

Input:
```
"2a+2b=2(a+b) NO es par, placeholder"
```

Análisis:
- Anti-keyword: "no es" ✓, "placeholder" ✓

Score: 0% (rechazo automático) → **INCORRECTA** ❌

---

## ⚠️ Limitaciones conocidas

### Falsos positivos

**Puede aceptar respuestas que suenan bien pero son incorrectas.**

Ejemplo:
```
"n=2a y m=2b entonces n+m=2(a+b) por lo tanto es 
 múltiplo de 2 y de 3"
```
- Tiene keywords correctas
- Pero afirma algo FALSO (múltiplo de 3)
- Sistema lo acepta igual ❌

**Solución (futuro):** Parser semántico que detecte contradicciones.

---

### Falsos negativos

**Puede rechazar respuestas correctas con notación distinta.**

Ejemplo problema 2 (Múltiplos de 5):
```
"Todo número que termina en 0 se escribe 10·k = 5·(2·k)
 y todo número que termina en 5 se escribe 10·k+5 = 5·(2·k+1)"
```
- Keywords: 10k ✗ (buscaba "10k" sin espacios), 5 ✓, 2k ✗
- Usa `·` en vez de nada
- Score bajo → posible rechazo ❌

**Solución (futuro):** Normalización avanzada (ignorar `·`, `*`, espacios en fórmulas).

---

## 🔮 Roadmap de validación

### Fase 2 (1-2 meses)
- ✅ Normalización mejorada (ignorar `·`, `*`, `×`)
- ✅ Más anti-keywords basados en feedback beta
- ✅ Ajuste de keywords obligatorias por problema

### Fase 3 (3-4 meses)
- ⚠️ Parser matemático básico (detectar expresiones)
- ⚠️ Detección de contradicciones simples

### Fase 4 (6-8 meses)
- 💡 NLP básico (spaCy) para análisis semántico
- 💡 Árbol de inferencia (premisas → conclusión)
- 💡 Sistema de "núcleo lógico" por tipo de problema

### Fase 5 (1+ año)
- 🔮 SymPy integration (validación simbólica)
- 🔮 LLM-assisted validation (Claude/GPT como juez)
- 🔮 Community voting en casos ambiguos

---

## 🛠️ Debugging

**Para ver el scoring en acción:**

**F12 → Console** mientras resolvés problemas.

**Logs que aparecen:**
```
✓ Exacta
Score final: 100% → CORRECTA

Parcial: 2/3 keywords correctas, 3/3 obligatorias → 85%
Score final: 85% → CORRECTA

❌ Rechazado: anti-keyword detectada
Score final: 0% → INCORRECTA
```

---

## 📊 Estadísticas de validación (estimado)

| Tipo de respuesta | Precisión sistema |
|-------------------|-------------------|
| Exacta (textual) | 100% |
| Bien escrita (completa) | 90-95% |
| Parcial (faltan detalles) | 70-80% |
| Notación alternativa | 60-70% |
| Correcta pero MUY distinta | 40-60% ⚠️ |
| Incorrecta | 95-100% |

**Promedio general: ~80% precisión** (beta actual)

---

**Última actualización:** Marzo 22, 2026