# Práctica de Hoja de Cálculo: Análisis de Ventas Históricas de Videojuegos

**Archivo de trabajo:** `ventas_historicas_videojuegos.xlsx`  
**Contenidos:** Autofiltros, filtros compuestos, ordenación simple y multinivel, y tablas dinámicas.

---

## Diccionario de datos (Columnas del archivo)

Antes de empezar, revisa el significado de cada campo de la tabla:

* **`Rank`**: Posición en el ranking global según ventas totales.
* **`Title`**: Nombre del videojuego.
* **`Platform`**: Plataforma de lanzamiento (`PS5`, `PS4`, `Switch`, `Wii`, `PC`, `X360`, `GB`, `NES`, etc.).
* **`Console_Gen`**: Generación de la consola (`3ª Generación` a `9ª Generación` o `PC (Multi-gen)`).
* **`Platform_Type`**: Formato del sistema (`Sobremesa`, `Portátil`, `Híbrida`, `PC`).
* **`Year` / `Decade`**: Año y década de lanzamiento.
* **`Genre` / `Publisher`**: Género principal y compañía editora.
* **`NA_Sales_M`, `EU_Sales_M`, `JP_Sales_M`, `Other_Sales_M`**: Ventas por región (en millones de copias).
* **`Global_Sales_M`**: Suma total de ventas en todo el mundo (en millones de copias).
* **`EU_Share_Pct`**: Porcentaje que representan las ventas europeas sobre el total global de ese juego.
* **`Critic_Score`**: Puntuación media de la crítica especializada (escala de 0 a 100).
* **`Sales_Tier`**: Categoría comercial según el volumen de ventas (`Blockbuster`, `Hit`, `Mid-tier`, `Niche`).

---

## Bloque 1: Autofiltros y Filtros Compuestos

### Ejercicio 1.1 — Ejemplo guiado (En clase)
> **Enunciado:** Filtra los juegos de la plataforma `Switch`, cuyo género sea `Racing` y que hayan vendido más de `10` millones de copias globales (`Global_Sales_M > 10`). ¿Qué título cumple estas tres condiciones?

* **Pasos para resolverlo:**
  1. Selecciona cualquier celda dentro de la tabla y activa los filtros (**Datos > Filtro** o `Ctrl + Mayús + L`).
  2. Haz clic en el desplegable de la columna `Platform`, desmarca *Seleccionar todo* y marca únicamente **Switch**.
  3. Ve al desplegable de `Genre` y selecciona **Racing**.
  4. Abre el desplegable de `Global_Sales_M`, entra en **Filtros de número > Mayor que...** y escribe `10`.
* **Resultado esperado:** Aparece una única fila correspondiente a **Mario Kart 8 Deluxe** (61,97 millones de copias).

---

### Ejercicio 1.2 — Práctica autónoma
> **Enunciado:** Muestra únicamente los videojuegos de la `8ª Generación` (`Console_Gen`), cuyo formato sea `Sobremesa` (`Platform_Type`) y que tengan una nota de crítica igual o superior a `90` (`Critic_Score >= 90`).
> * ¿Cuántos videojuegos cumplen las tres condiciones?
> * ¿Cuál es el juego más antiguo de esa lista filtrada?

* **Tu respuesta:**
  * Número de videojuegos: _______________________________________
  * Videojuego más antiguo (Título y año): _______________________

---

### Ejercicio 1.3 — Práctica autónoma
> **Enunciado:** Borra los filtros anteriores. Ahora filtra los títulos editados por `Nintendo` (`Publisher`) que pertenezcan a la categoría `Blockbuster (>=20M)` (`Sales_Tier`) y cuyas ventas en Japón (`JP_Sales_M`) sean superiores a `5` millones de copias.
> * ¿Cuántos títulos aparecen?
> * ¿Cuál de ellos tiene la puntuación de crítica (`Critic_Score`) más baja?

* **Tu respuesta:**
  * Número de títulos: __________________________________________
  * Título con menor nota de crítica: ___________________________

---

## Bloque 2: Ordenaciones (Simple y Multinivel)

*Nota: Antes de realizar cada ejercicio de este bloque, asegúrate de tener **desactivados todos los filtros** para trabajar sobre los 500 registros completos.*

### Ejercicio 2.1 — Ejemplo guiado (En clase)
> **Enunciado:** Ordena toda la tabla utilizando dos criterios simultáneos: primero por `Platform_Type` (alfabéticamente de la A a la Z) y, en segundo lugar, por `Global_Sales_M` (de mayor a menor). Indica el videojuego número 1 de cada tipo de plataforma.

* **Pasos para resolverlo:**
  1. Sitúate dentro de la tabla y abre el cuadro de ordenación avanzada (**Datos > Ordenar**).
  2. En el primer nivel, selecciona **Ordenar por:** `Platform_Type` | **Criterio:** `Valores` | **Orden:** `De A a Z`.
  3. Pulsa **Agregar nivel** y configura: **Luego por:** `Global_Sales_M` | **Criterio:** `Valores` | **Orden:** `De mayor a menor`.
  4. Pulsa **Aceptar** y revisa la primera fila de cada bloque de `Platform_Type`.
* **Resultado esperado:**
  * *Híbrida:* Mario Kart 8 Deluxe (61,97 M)
  * *PC:* Minecraft (33,15 M)
  * *Portátil:* Pokémon Red / Blue (31,38 M)
  * *Sobremesa:* Wii Sports (82,90 M)

---

### Ejercicio 2.2 — Práctica autónoma
> **Enunciado:** Realiza una ordenación multinivel aplicando estos tres criterios en orden:
> 1. `Decade` (de la A a la Z, para ver las décadas en orden cronológico).
> 2. `Genre` (de la A a la Z).
> 3. `Critic_Score` (de mayor a menor).
>
> * Observando la década de los `1990s` y el género `Role-Playing`, ¿qué juego ocupa la primera posición y qué nota obtuvo?

* **Tu respuesta:**
  * Título y plataforma: ________________________________________
  * Nota de crítica (`Critic_Score`): ___________________________

---

### Ejercicio 2.3 — Práctica autónoma (Filtro + Ordenación)
> **Enunciado:** Filtra los juegos que hayan alcanzado al menos `10` millones de ventas globales (`Global_Sales_M >= 10`) y ordénalos de mayor a menor según su cuota de mercado europea (`EU_Share_Pct`).
> * Indica los **3 primeros títulos** del ranking resultante junto con su porcentaje de ventas en Europa.

* **Tu respuesta:**
  1. ______________________________________ (`EU_Share_Pct`: ____ %)
  2. ______________________________________ (`EU_Share_Pct`: ____ %)
  3. ______________________________________ (`EU_Share_Pct`: ____ %)

---

## Bloque 3: Tablas Dinámicas

*Nota: Asegúrate de quitar cualquier filtro activo en la hoja original antes de insertar una nueva Tabla Dinámica (**Insertar > Tabla dinámica**).*

### Ejercicio 3.1 — Ejemplo guiado (En clase)
> **Enunciado:** Crea una tabla dinámica que muestre el total de ventas globales por formato de consola y década. ¿En qué década se alcanzó el mayor volumen total de ventas y qué formato lideró esa década?

* **Pasos para resolverlo:**
  1. Con el cursor dentro de la tabla principal, ve a **Insertar > Tabla dinámica** (en una hoja nueva).
  2. Arrastra el campo `Platform_Type` al área de **Filas**.
  3. Arrastra el campo `Decade` al área de **Columnas**.
  4. Arrastra el campo `Global_Sales_M` al área de **Valores** y comprueba que la operación sea **Suma** (si aparece *Cuenta*, cámbialo en *Configuración de campo de valor*).
* **Resultado esperado:** La década con más ventas es **2010s** (771,33 M en total), liderada por **Sobremesa** con **438,59 M**.

---

### Ejercicio 3.2 — Práctica autónoma (Múltiples métricas en Valores)
> **Enunciado:** Crea una nueva tabla dinámica para analizar el rendimiento de las compañías editoras (`Publisher`):
> * Coloca `Publisher` en **Filas**.
> * Añade **tres métricas** en **Valores**:
>   1. **Cuenta** de `Title` (cantidad de juegos en el catálogo).
>   2. **Suma** de `Global_Sales_M` (ventas totales).
>   3. **Promedio** de `Critic_Score` (nota media, con 2 decimales).
> * Ordena la tabla dinámica de mayor a menor según la **Suma de Global_Sales_M**.
>
> * Completa la tabla con los **3 editores líderes** en ventas:

| Posición | Editor (`Publisher`) | N.º de juegos | Ventas globales (M) | Nota media crítica |
| :---: | :--- | :---: | :---: | :---: |
| **1.º** | | | | |
| **2.º** | | | | |
| **3.º** | | | | |

---

### Ejercicio 3.3 — Práctica autónoma (Agrupación jerárquica y filtros de informe)
> **Enunciado:** Crea una tabla dinámica que permita analizar qué géneros venden más en cada generación de consolas:
> * Coloca `Console_Gen` y debajo `Genre` en **Filas** (jerarquía de dos niveles).
> * Coloca `Sales_Tier` en **Columnas**.
> * Coloca la **Cuenta** de `Title` en **Valores**.
> * Añade `Platform_Type` al área de **Filtros** (filtro de informe superior) y selecciona únicamente **Sobremesa**.
>
> * Responde a las siguientes preguntas:
>   * ¿Cuántos juegos de sobremesa de la `8ª Generación` alcanzaron la categoría `Blockbuster (>=20M)`?
>   * Dentro de la `7ª Generación` (en sobremesa), ¿cuál es el género con mayor número total de títulos en el listado?

* **Tu respuesta:**
  * Blockbusters en 8ª Generación (Sobremesa): ___________________
  * Género con más títulos en 7ª Generación (Sobremesa): _________
