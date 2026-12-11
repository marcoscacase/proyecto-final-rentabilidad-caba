# Rentabilidad de departamentos en CABA

Proyecto final del curso de Data Analysis con Python.

**Rol:** consultor externo para un inversor que quiere comprar un departamento en CABA para ponerlo en alquiler.

**Pregunta de investigación:** _(completar)_

## Dataset

- **Fuente:** "Property Prices in CABA – Zonaprop Data", publicado en Kaggle por martinbasualdo. _(agregar link)_
- **Licencia:** _(completar desde la página de Kaggle)_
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

## Estructura del repositorio

```
├── README.md
├── notebook.ipynb
└── data/
    ├── alquiler_departamentos.csv
    └── venta_departamentos.csv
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
