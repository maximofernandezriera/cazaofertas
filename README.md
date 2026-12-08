# CazaOfertas.py: ¿ganga o gancho?

Práctica de Python para FP: compara precios actuales y anteriores de un catálogo, detecta ofertas reales y genera un informe ordenado con las mejores oportunidades.

- **Entorno principal:** Google Colab (cuaderno autocontenido, no hace falta subir archivos).
- **Opcional:** VS Code en local con Python 3.10+; el nivel mínimo usa solo la biblioteca estándar.

## Contenido

```text
├── enunciado.md                          # qué debe hacer tu programa
├── notebooks/
│   └── cazador_ofertas_alumno.ipynb      # cuaderno de trabajo (Colab)
├── datos/
│   ├── catalogo.csv                      # catálogo de productos (formato español)
│   ├── catalogo_errores.csv              # catálogo con filas defectuosas (ampliación)
│   ├── objetivos.json                    # tus precios objetivo
│   └── tienda_demo.html                  # HTML local de muestra (ampliación/reto)
└── requirements-extra.txt                # solo para pruebas locales o retos opcionales
```

## Uso en Google Colab (recomendado)

1. Abre `notebooks/cazador_ofertas_alumno.ipynb` en Google Colab.
2. Ejecuta la **primera celda de código**: crea automáticamente la carpeta `datos/` con todos los archivos necesarios.
3. Trabaja las tareas en orden. Cada función empieza con `raise NotImplementedError` y sus tests fallan hasta que la implementes.
4. Al terminar el nivel mínimo, ejecuta el test de integración: debe generar `ofertas.csv` e `informe.txt`.

## Uso en VS Code local (opcional)

Clona el repositorio y trabaja sobre el cuaderno o tus propios módulos usando la carpeta `datos/` incluida. El nivel mínimo no necesita instalar nada; `requirements-extra.txt` es únicamente para las ampliaciones y el reto opcional.

## Restricciones

- Sin pandas ni servicios de pago.
- La parte obligatoria funciona sin red y solo con la biblioteca estándar.
- El programa debe calcular las ofertas a partir de los archivos, no escribirlas a mano.
