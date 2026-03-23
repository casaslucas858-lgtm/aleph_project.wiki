# Sistema ELO

ELO en ALEPH mide habilidad relativa en matemáticas y algoritmos **solo en nivel ℵ**.

---

## 🎯 ¿Qué es ELO?

**ELO** es un sistema de rating usado en ajedrez, esports, y competencias.

**Principio básico:**
- Ganarle a alguien mejor que vos → **+muchos puntos**
- Ganarle a alguien peor que vos → **+pocos puntos**
- Perder contra alguien mejor → **-pocos puntos**
- Perder contra alguien peor → **-muchos puntos**

---

## 📊 ELO en ALEPH

### Dual ELO System

**Math ELO:**
- Problemas matemáticos puros
- Demostraciones, lógica, cardinalidad
- Inicial: 1500

**Algo ELO:**
- Problemas de programación (CODEX)
- Algoritmos, estructuras de datos
- Inicial: 1500

**Ambos ratings son completamente independientes.**

---

## ✅ ¿Cuándo se gana/pierde ELO?

### **SÍ afecta ELO:**

**Math ELO:**
- ✅ Resolver problemas matemáticos individuales (nivel ℵ)
- ✅ Problema de la semana (matemática)

**Algo ELO:**
- ✅ Resolver problemas de CODEX
- ✅ Algoritmos de la semana

### **NO afecta ELO:**

- ❌ DUEL (solo Win/Loss stats)
- ❌ BUNNY (solo puntos)
- ❌ TEAMS (colaborativo)
- ❌ Torneos (premios separados)
- ❌ Problemas de niveles π o e

---

## 🧮 Fórmula ELO

**Fórmula estándar (simplificada):**
```
Cambio ELO = K × (Resultado - Probabilidad esperada)
```

**Donde:**
- **K** = factor de cambio (32 para nuevos, 16 para experimentados)
- **Resultado** = 1 (correcto), 0 (incorrecto)
- **Probabilidad esperada** = dificultad del problema

---

### Ejemplo

**Usuario:** Math ELO 1600

**Problema:** Dificultad 1700 (difícil para el usuario)

**Probabilidad esperada de resolver:** ~35%

**Si resuelve correctamente:**
```
Cambio = 16 × (1 - 0.35) = +10.4 puntos
Nuevo ELO = 1610
```

**Si falla:**
```
Cambio = 16 × (0 - 0.35) = -5.6 puntos
Nuevo ELO = 1594
```

---

## 📈 Dificultad de problemas

**Cada problema tiene rating estimado:**

| Rating | Dificultad | Ejemplo |
|--------|------------|---------|
| 1300-1500 | Entry ℵ | Infinitos primos (con hint) |
| 1500-1700 | ℵ₀ | Construcción de ℤ desde ℕ |
| 1700-1900 | ℵ₁ | Teorema de Cantor (diagonal) |
| 1900-2100 | ℵ₂ | Gödel incompletitud (sketch) |
| 2100-2300 | ℵ₃ | Continuum hypothesis |
| 2300+ | ℵ₄+ | Research-level |

**El rating del problema se ajusta según performance:**
- Si muchos lo resuelven fácil → baja rating
- Si nadie lo resuelve → sube rating

---

## 🏅 Brackets (informativos)

**Los brackets NO afectan nada, son solo etiquetas visuales.**

### Math ELO Brackets

| Bracket | Rango | Población estimada (ARG) |
|---------|-------|--------------------------|
| ℵ₀ | 1500-1700 | ~10 personas |
| ℵ₁ | 1700-1900 | ~5 personas |
| ℵ₂ | 1900-2100 | ~2-3 personas |
| ℵ₃ | 2100-2300 | ~1 persona |
| ℵ₄+ | 2300+ | ~0 personas (aún) |

### Algo ELO Brackets

| Bracket | Rango | Equivalente Codeforces |
|---------|-------|------------------------|
| ℵ₀ | 1500-1700 | Specialist |
| ℵ₁ | 1700-1900 | Expert |
| ℵ₂ | 1900-2100 | Candidate Master |
| ℵ₃ | 2100-2300 | Master |
| ℵ₄+ | 2300+ | International Master+ |

---

## 🎯 Características del sistema

### Protecciones

**Floor protection:**
- ELO nunca baja de 1200
- Primer mes: ELO no baja (solo sube)

**Provisional rating:**
- Primeros 10 problemas: K=32 (cambios grandes)
- Después de 10: K=16 (cambios moderados)
- Después de 50: K=8 (cambios pequeños)

**Anti-abuse:**
- Resolver mismo problema múltiples veces → no da ELO extra
- Problemas muy fáciles (rating < tu ELO - 300) → ELO mínimo/nulo

---

## 📊 Leaderboards ELO

**Math ELO Leaderboard:**
- Top 100 global
- Top 10 por país
- Top 5 por provincia

**Algo ELO Leaderboard:**
- Top 100 global
- Por lenguaje (Python/C++/Java)

**Dual Leaderboard (Math + Algo):**
- Promedio de ambos ELOs
- Solo si tienes 10+ problemas en cada categoría

---

## 🏆 Títulos por ELO

**Math ELO:**
- 1500+: **Iniciado** ℵ₀
- 1700+: **Competente** ℵ₁
- 1900+: **Experto** ℵ₂
- 2100+: **Maestro** ℵ₃
- 2300+: **Gran Maestro** ℵ₄

**Algo ELO:**
- 1500+: **Coder** ℵ₀
- 1700+: **Algoritmista** ℵ₁
- 1900+: **Optimizador** ℵ₂
- 2100+: **Arquitecto** ℵ₃
- 2300+: **Leyenda** ℵ₄

**Títulos especiales (combinados):**
- |Math - Algo| < 100: ⚖️ **Balanceado**
- Math > Algo + 200: 🧠 **Pensador Puro**
- Algo > Math + 200: 🖥️ **Code Master**

---

## 📉 Decay (degradación)

**NO hay decay en ELO ℵ.**

**Una vez que alcanzás un rating, es permanente.**

**Razón:** ℵ es tan pequeño (~10-20 personas en Argentina) que no tiene sentido competencia agresiva.

---

## 🎓 Comparación con otros sistemas

| Sistema | ALEPH Math ELO | Equivalente |
|---------|----------------|-------------|
| **Codeforces** | - | Algo ELO más comparable |
| **Chess (FIDE)** | 1500 | ~1200 FIDE (ajustado a población) |
| **IMO** | 2100+ | Medalla IMO |
| **OMA** | 1700+ | Nivel Nacional |
| **Putnam** | 2000+ | Top 200 |

---

## 📝 Notas importantes

1. **ELO SOLO en nivel ℵ**
   - Niveles π y e NO tienen ELO
   
2. **Requiere actividad mínima**
   - Al menos 10 problemas para aparecer en leaderboard
   
3. **Ajuste dinámico**
   - Dificultad de problemas se recalibra cada mes
   
4. **Transparencia**
   - Podés ver rating de cada problema antes de intentarlo
   - Podés ver cuánto ELO ganás/perdés por problema

---

**Última actualización:** Marzo 22, 2026