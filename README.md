# Rentabilidad de departamentos en CABA

Proyecto final del curso de Data Analysis con Python.

**Rol:** consultor externo para un inversor que quiere comprar un departamento en CABA para ponerlo en alquiler.

**Pregunta de investigación:** ¿En qué barrios de CABA conviene comprar un departamento para alquilar, considerando el precio de compra, el alquiler que se puede cobrar y las expensas?

## Dataset

- **Fuente:** "Property Prices in CABA – Zonaprop Data", publicado en Kaggle por Martín Basualdo: https://www.kaggle.com/datasets/martinbasualdo/property-prices-in-caba-zonaprop-data
- **Licencia:** MIT
- **Qué contiene:** avisos de departamentos en venta y en alquiler publicados en Zonaprop para la Ciudad de Buenos Aires.
- **Período:** relevamientos de septiembre 2024, marzo 2025 y julio 2025.
- **Registros:** 57.343 avisos de alquiler y 50.691 de venta.

El dataset original viene en dos archivos `.pkl` (pickle de pandas). Se pasaron a CSV y se quitó la columna `Description` (texto libre del aviso), que no se usa en el análisis y hacía que los archivos superaran el tamaño recomendado para GitHub. La columna `Features` quedó como texto con los elementos separados por ` | `.

| Columna | Descripción |
|---|---|
| `id` | Identificador del aviso en Zonaprop |
| `Price` | Precio publicado, con moneda (`USD` o `$`) |
| `Location` | Barrio / zona |
| `Address` | Dirección aproximada |
| `Features` | Superficie, ambientes, dormitorios, baños, cocheras |
| `Expensas` | Expensas mensuales publicadas |
| `Link` | URL del aviso |
| `scrap_date` | Fecha del relevamiento |
| `type_building` | Tipo de inmueble (departamentos) |
| `type_operation` | Venta o alquiler |

## Decisiones de limpieza

El detalle y el código de cada paso están en la sección 2 del notebook.

1. **Columnas numéricas.** De `Price` se separan la moneda y el monto; de `Features`, la superficie total, los ambientes, los dormitorios, los baños y las cocheras; de `Expensas`, el monto en pesos. De `Location` se toma el barrio, agrupando las sub-zonas en su barrio (por ejemplo, "Palermo Hollywood" queda como Palermo).
2. **Avisos repetidos.** Un mismo aviso aparece en varios relevamientos. Se conserva la publicación más reciente de cada `id`.
3. **Precios en dólares.** Los precios y las expensas en pesos se pasan a dólares con la cotización del dólar blue (venta) de cada fecha de relevamiento. Si el relevamiento cayó en fin de semana, se usa el cierre del viernes anterior.

   | Relevamiento | Cotización usada | Valor ($ por USD) |
   |---|---|---|
   | 2024-09-23 | 23/09/2024 | 1245 |
   | 2024-09-24 | 24/09/2024 | 1245 |
   | 2024-09-29 | 27/09/2024 | 1245 |
   | 2024-09-30 | 30/09/2024 | 1235 |
   | 2025-03-09 | 07/03/2025 | 1215 |
   | 2025-07-12 | 11/07/2025 | 1300 |

   Fuentes: [Rava](https://www.rava.com/cotizaciones/historico/dolar-blue/2024/09/), [dolarhistorico.com](https://dolarhistorico.com/dolar-blue/cotizacion/30-septiembre-2024), [Perfil](https://www.perfil.com/noticias/economia/a-cuanto-cerro-el-dolar-blue-hoy-viernes-7-de-marzo-de-2025.phtml), [Ámbito](https://www.ambito.com/finanzas/dolar-hoy-y-dolar-blue-hoy-minuto-minuto-cuanto-opera-este-viernes-11-julio-n6166033).
4. **Datos faltantes.** Se eliminan los avisos sin precio ("Consultar precio"), sin superficie o sin ambientes. Las cocheras vacías se toman como 0. Los dormitorios y las expensas vacías se dejan sin completar.
5. **Valores extremos.** Se eliminan los avisos con precio o superficie por debajo del percentil 1 o por encima del percentil 99 de cada base. En las expensas no se elimina el aviso: los valores fuera de ese rango se dejan vacíos.

Resultado: 29.541 avisos de alquiler y 34.176 de venta.

## Estructura del repositorio

```
├── README.md
├── notebook.ipynb
├── data/
│   ├── alquiler_departamentos.csv
│   └── venta_departamentos.csv
└── images/          # gráficos generados por el notebook
```

## Cómo correr el notebook

1. Tener Python 3 instalado.
2. Instalar las librerías:
   ```
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Desde la carpeta del proyecto, abrir el notebook:
   ```
   jupyter notebook notebook.ipynb
   ```
4. Ejecutar todas las celdas en orden. Los datos se leen desde la carpeta `data/`.
