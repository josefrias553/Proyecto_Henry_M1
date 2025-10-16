### 🧩 Ejemplo de la estructura

#### 📝 Preguntas a responder
Texto explicativo de las preguntas.  
Aquí se describe brevemente el contexto, los objetivos y los puntos que deben resolverse.  
Por ejemplo: *"Analizar las ventas por producto y determinar el top 5 con mayor cantidad de unidades vendidas."*

---

#### 💻 Salida esperada
![img.png](img.png)

---

#### 🧠 Breve interpretación
Interpretación de los resultados obtenidos.  
Explica qué representan los datos mostrados en la salida y cuáles son las conclusiones más relevantes.  
Por ejemplo: *"Se observa que el producto A supera ampliamente en ventas al resto, lo que sugiere una fuerte preferencia del mercado."*

---

#### 🧾 Script SQL completo
![img_1.png](img_1.png)


-----------------------------------------------------------------------------------

### 🧩 Productos más vendidos y vendedores destacados

#### 📝 Preguntas a responder
¿Cuáles fueron los 5 productos más vendidos (por cantidad total), y cuál fue el vendedor que más unidades vendió de cada uno?  
Una vez obtenidos los resultados, responde:  
- ¿Hay algún vendedor que aparece más de una vez como el que más vendió un producto?  
- ¿Algunos de estos vendedores representan más del 10% de las ventas de este producto?

---

#### 💻 Salida esperada
![img_2.png](img_2.png)  
![img_5.png](img_5.png)

---

#### 🧠 Breve interpretación
Los **5 productos más vendidos** (por cantidad total) fueron:

| ProductID | Producto                    |
|------------|-----------------------------|
| 47         | Thyme - Lemon; Fresh        |
| 161        | Longos - Chicken Wings      |
| 280        | Onion Powder                |
| 103        | Cream Of Tartar             |
| 179        | Yoghurt Tubes               |

Los **vendedores que más unidades vendieron** de cada uno fueron:

| ProductID | Producto               | SalesPersonID | Vendedor |
|------------|------------------------|----------------|-----------|
| 47         | Thyme - Lemon; Fresh   | 21             | Devon     |
| 161        | Longos - Chicken Wings | 10             | Jean      |
| 280        | Onion Powder           | 21             | Devon     |
| 103        | Cream Of Tartar        | 11             | Sonya     |
| 179        | Yoghurt Tubes          | 9              | Daphne    |

**Conclusiones:**
- ✅ El vendedor **Devon (ID 21)** aparece **dos veces**, siendo el que más unidades vendió de dos productos distintos.  
- ❌ Ningún vendedor representa **más del 10%** de las ventas totales de los productos más vendidos.

---

#### 🧾 Script SQL completo
![img_4.png](img_4.png)


-----------------------------------------------------------------------------------

### 🧩 Distribución de clientes en los productos más vendidos

#### 📝 Preguntas a responder
Entre los 5 productos más vendidos:  
- ¿Cuántos clientes únicos compraron cada uno?  
- ¿Qué proporción representa sobre el total de clientes?  
- ¿El porcentaje sugiere una adopción amplia o una concentración en pocos clientes?  
- ¿Alguno de los productos depende más de un segmento específico de clientes?

---

#### 💻 Salida esperada
![img_3.png](img_3.png)

---

#### 🧠 Breve interpretación
Los resultados muestran la cantidad de **clientes únicos** por cada uno de los **5 productos más vendidos**, junto con la **proporción que representan sobre el total de clientes (98,759)**:

| ProductID | Producto               | Clientes Únicos | % sobre el total |
|------------|------------------------|------------------|------------------|
| 179        | Yoghurt Tubes          | 14,066           | 14.24%           |
| 161        | Longos - Chicken Wings | 14,252           | 14.43%           |
| 47         | Thyme - Lemon; Fresh   | 14,101           | 14.28%           |
| 280        | Onion Powder           | 14,058           | 14.23%           |
| 103        | Cream Of Tartar        | 14,246           | 14.43%           |

**Conclusiones:**
- Los porcentajes son **muy similares** (entre 14.2% y 14.4%), lo que indica una **distribución equilibrada** de clientes entre los productos más vendidos.  
- ✅ Los productos fueron **ampliamente adoptados** por la base de clientes, sin depender de un grupo reducido.  
- ⚖️ No se observa ningún producto que dependa de un **segmento específico** de clientes: la participación es uniforme.

---

#### 🧾 Script SQL completo
![img_6.png](img_6.png)


-----------------------------------------------------------------------------------

### 🧩 Categorías y relevancia de los productos más vendidos

#### 📝 Preguntas a responder
¿A qué categorías pertenecen los 5 productos más vendidos y qué proporción representan dentro del total de unidades vendidas de su categoría?  
Utiliza funciones de ventana para comparar la relevancia de cada producto dentro de su propia categoría.

---

#### 💻 Salida esperada
![img_7.png](img_7.png)

---

#### 🧠 Breve interpretación
Los **5 productos más vendidos** se agrupan en distintas categorías, y la proporción indica **qué porcentaje representan dentro del total de ventas de su categoría**:

| ProductID | Producto               | CategoryID | % dentro de la categoría |
|------------|------------------------|-------------|---------------------------|
| 179        | Yoghurt Tubes          | 6           | 2.85%                     |
| 161        | Longos - Chicken Wings | 10          | 2.77%                     |
| 47         | Thyme - Lemon; Fresh   | 9           | 2.17%                     |
| 280        | Onion Powder           | 5           | 2.68%                     |
| 103        | Cream Of Tartar        | 7           | 2.04%                     |

**Conclusiones:**
- Los productos más vendidos **pertenecen a distintas categorías**, lo que muestra una **diversificación del consumo**.  
- 📊 Ningún producto domina por completo su categoría: todos representan entre **2% y 3%** del total de unidades vendidas en ella.  
- ⚖️ Esto sugiere que las categorías mantienen una **competencia equilibrada** entre productos, sin un líder absoluto.

---

#### 🧾 Script SQL completo
![img_8.png](img_8.png)


-----------------------------------------------------------------------------------

### 🧩 Ranking general y posición dentro de cada categoría

#### 📝 Preguntas a responder
¿Cuáles son los **10 productos con mayor cantidad de unidades vendidas** en todo el catálogo y cuál es su posición dentro de su propia categoría?  
Utiliza funciones de ventana para identificar el **ranking** de cada producto en su categoría. Luego, analiza si estos productos son también  
los líderes dentro de sus categorías o si compiten estrechamente con otros productos de alto rendimiento.  
¿Qué observas sobre la **concentración de ventas** dentro de algunas categorías?

---

#### 💻 Salida esperada
![img_9.png](img_9.png)

---

#### 🧠 Breve interpretación
Los **10 productos con mayor cantidad de unidades vendidas** y su posición dentro de su categoría son los siguientes:

| ProductID | Producto               | CategoryID | Posición en su categoría |
|------------|------------------------|-------------|---------------------------|
| 179        | Yoghurt Tubes          | 6           | 1                         |
| 161        | Longos - Chicken Wings | 10          | 1                         |
| 47         | Thyme - Lemon; Fresh   | 9           | 1                         |
| 280        | Onion Powder           | 5           | 1                         |
| 103        | Cream Of Tartar        | 7           | 1                         |
| 324        | Producto desconocido   | 10          | 2                         |
| 39         | Producto desconocido   | 11          | 1                         |
| 319        | Producto desconocido   | 7           | 2                         |
| 425        | Producto desconocido   | 4           | 1                         |
| 184        | Producto desconocido   | 9           | 2                         |

**Conclusiones:**
- 🏆 Los **principales productos del catálogo** son también **líderes dentro de sus categorías**, ocupando mayormente la **posición 1**.  
- 📊 Se observa una **alta concentración de ventas** en las categorías **Snails (9)** y **Poultry (10)**, ya que **4 de los 10 productos más vendidos** pertenecen a ellas.  
- ⚖️ Esto indica que, dentro de estas categorías, existen **productos altamente dominantes**, lo que puede reflejar **preferencias marcadas del mercado** o **una oferta más competitiva**.

---

#### 🧾 Script SQL completo
![img_10.png](img_10.png)

