# Cifrados clásicos (referencia)

Valor histórico y didáctico. Ninguno es seguro hoy, pero cada uno muestra un problema que la criptografía moderna tuvo que resolver.

## Cifrado César

- **Cómo funciona**: desplaza cada letra un número fijo de posiciones. Con desplazamiento 3: `A→D`, `B→E`... `HOLA → KROD`. La clave es el número del desplazamiento.
- **Historia**: Suetonio cuenta que Julio César lo usaba con desplazamiento 3 en su correspondencia, y que Augusto usaba desplazamiento 1. Funcionaba porque casi nadie sabía leer, y menos aún criptoanálisis.
- **Por qué cae**:
  - Solo hay 25 claves posibles, así que se rompe probándolas todas a mano (fuerza bruta).
  - Es **monoalfabético**, así que también cae por **análisis de frecuencias**.
- **Uso moderno**: **ROT13** (desplazamiento 13, que aplicado dos veces vuelve al original). Se usaba en foros para ocultar spoilers. No es seguridad, es ofuscación.
- **Lección**: viola [Kerckhoffs](../knowledge/06_cipher-security-principles.md). Una vez que conoces el algoritmo, el espacio de claves es ridículo.

## Sustitución simple

- **Cómo funciona**: cada letra se reemplaza según un alfabeto desordenado arbitrario (`A→Q`, `B→M`, `C→X`...). La clave es esa permutación.
- **Espacio de claves**: 26! ≈ 4×10²⁶ (~2⁸⁸). Es imposible por fuerza bruta.
- **Por qué cae igual**: es monoalfabético, así que el **análisis de frecuencias** lo rompe en minutos.
- **Cómo se ataca**: se analiza la estadística del idioma por capas, de lo grueso a lo fino.
  1. **Letras**: las más frecuentes del texto cifrado son probablemente `E`, `A`, `O`.
  2. **Bigramas y trigramas** (combinaciones de 2 y 3 letras): en español `DE`, `EN`, `ES`, `QUE`, `LOS`.
  3. **Palabras cortas frecuentes**: `DE`, `LA`, `EL`, `Y`, `A`, `QUE`.
  4. **Letras dobles y patrones de palabra**: `LL`, `RR`, `CC`. Una palabra con el patrón `ABCCA` restringe mucho los candidatos.
  5. Cada letra que se identifica revela más palabras parciales, en un efecto dominó. Con unos cientos de caracteres de texto cifrado es suficiente.
- **Lección**: un espacio de claves enorme es **necesario pero no suficiente**. El cifrado tampoco debe conservar patrones del texto plano.

## Clasificación clásica

| Criterio | Tipo | Idea | Ejemplo |
|---|---|---|---|
| Cómo transforma | **Sustitución** | Cambia los caracteres y mantiene su posición | César |
| | **Transposición** | Mantiene los caracteres y cambia su posición (un anagrama) | Escítala espartana: una tira enrollada en un bastón de cierto grosor |
| Cuántos alfabetos de sustitución | **Monoalfabético** | Una sola tabla fija: `E` siempre se convierte en la misma letra | César |
| | **Polialfabético** | Varias tablas que rotan según la posición y la clave: la misma `E` sale distinta cada vez | Vigenère |

**Monoalfabético y polialfabético NO se refiere al juego de caracteres de la salida**, sino a cuántas tablas de sustitución se usan.

## Análisis de frecuencias

Descrito por **Al-Kindi** (siglo IX). En español la `E` y la `A` son las letras más frecuentes. En un cifrado monoalfabético, la letra que más se repite en el texto cifrado casi seguro es la `E`. La sustitución cambia las letras, pero **conserva el patrón estadístico**.

**Vigenère** (siglo XVI, en realidad de Bellaso), polialfabético, se llamó *"le chiffre indéchiffrable"* porque reparte las frecuencias. Cayó en el siglo XIX: Kasiski (y antes Babbage) descubrieron cómo deducir la longitud de la clave y reducirlo a varios César.

## Conexión con lo moderno

Los cifrados modernos (AES) **combinan sustitución y transposición en muchas rondas**. Es la confusión y difusión de Shannon (ver [cipher-security-principles.md](../knowledge/06_cipher-security-principles.md)), y además operan sobre bits, no sobre letras. La lección del análisis de frecuencias, que el texto cifrado no debe conservar patrones del texto plano, sigue vigente.
