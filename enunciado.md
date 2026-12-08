# CazaOfertas.py: ¿ganga o gancho?

Llevas semanas mirando un portátil, unas zapatillas o un billete de tren. De repente llegan las rebajas y todas las tiendas anuncian `-20%`, `-30%` o “oferta irresistible”. Pero ¿realmente ha bajado el precio o solo es marketing?

En esta práctica vas a construir un **cazador de ofertas en Python**. Tu programa leerá un catálogo de productos, comparará el precio actual con el precio anterior y lo cruzará con tu lista de productos vigilados. Al final generará un informe ordenado con las mejores oportunidades.

No necesitas internet, cuentas externas ni pagar nada: trabajarás con archivos locales de ejemplo. El cuaderno de Google Colab es autocontenido: su primera celda crea la carpeta `datos/` con todos los archivos necesarios.

## Datos de entrada

Dispones de dos archivos principales.

### `datos/catalogo.csv`

Archivo CSV separado por `;`, codificado en UTF-8:

```csv
id;nombre;tienda;precio_actual;precio_anterior;disponible;url
P01;Portátil Lenovo IdeaPad 5;TechShop;849,99 €;999,99 €;si;local/P01
```

Los precios utilizan formato español: punto para miles y coma para decimales.

### `datos/objetivos.json`

Contiene los productos que te interesan y el precio máximo que estarías dispuesto a pagar:

```json
{
  "P01": 850.0,
  "P02": 110.0,
  "P03": 50.0
}
```

## ¿Cuándo es una oportunidad?

Un producto entra en el informe si:

1. Está disponible.
2. Está en tu archivo de objetivos.
3. Cumple al menos una de estas condiciones:
   - Su precio actual es menor o igual que tu precio objetivo.
   - Su descuento real respecto al precio anterior es igual o superior al 15%.

Además, el programa debe indicar el motivo:

- `"precio"`: ha entrado en tu presupuesto.
- `"descuento"`: ha bajado suficiente, aunque todavía supere tu objetivo.
- `"ambos"`: cumple las dos condiciones.

Si el precio no ha bajado, el descuento será `0`.

## Qué debe hacer tu programa

1. Limpiar precios como `"1.234,56 €"` y convertirlos a números.
2. Leer el catálogo CSV y la lista de objetivos JSON.
3. Detectar productos disponibles que sean oportunidades.
4. Calcular descuento y ahorro.
5. Ordenar las ofertas de mayor a menor ahorro.
6. Guardar el resultado en `ofertas.csv`.
7. Generar un informe legible en `informe.txt`.
8. Tratar errores como archivos inexistentes o precios inválidos sin que el programa termine bruscamente.

La salida CSV tendrá estas columnas:

```text
id;nombre;tienda;precio_actual;precio_anterior;descuento;ahorro;objetivo;motivo;url
```

En `ofertas.csv` los números se escribirán con punto decimal para facilitar su lectura por otros programas.

## Niveles

### Nivel mínimo obligatorio

Debes completar el programa usando los archivos CSV y JSON proporcionados. Puedes utilizar bucles normales; no es obligatorio usar comprensiones.

### Ampliación

Elige al menos dos mejoras:

- Ignorar filas defectuosas y guardar sus errores en `errores.csv`.
- Permitir filtrar por tienda o por precio máximo.
- Reescribir alguna parte usando comprensiones.
- Separar el código en módulos.
- Leer productos desde un archivo HTML local de muestra.
- Generar también un resumen en JSON con el número de ofertas y el ahorro total.

### Reto opcional

- Adaptar el programa para extraer productos de una web real de pruebas, por ejemplo una web diseñada para practicar scraping.
- Utilizar Ollama u otro LLM local para redactar un pequeño resumen de las mejores ofertas.

El reto nunca sustituye al nivel mínimo.

## Restricciones

- No uses pandas ni servicios de pago.
- La parte obligatoria debe funcionar solo con la biblioteca estándar de Python.
- No vale escribir directamente la lista final de ofertas: el programa debe calcularla a partir de los archivos.
- Puedes añadir productos que te interesen, pero no elimines los productos originales porque los tests dependen de ellos.
- La práctica está pensada para trabajar sin red: no hace falta descargar datos ni acceder a tiendas reales.

## Entrega

Debes entregar:

1. El cuaderno o proyecto completado.
2. Los tests superados.
3. Los archivos `ofertas.csv` e `informe.txt` generados por tu programa.
4. Respuesta breve a estas preguntas:
   - ¿Qué oferta comprarías y por qué?
   - ¿Qué limitación tiene mirar solamente el precio anterior?
   - ¿Qué puede fallar si una tienda cambia el formato de sus datos?
