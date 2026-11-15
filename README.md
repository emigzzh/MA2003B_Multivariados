# Estadística Multivariada

Actividades y notas de clase en Quarto (`.qmd`) con R.

## Estructura

```
MultivariateStats/
├── activities/      # Actividades entregables (.qmd)
├── notes/           # Notas y apuntes de clase (.qmd)
├── R/               # Funciones auxiliares (krulRutils.R)
├── data/            # Datos (.csv)
├── images/          # Imágenes usadas en los documentos
├── output/          # PDFs renderizados (output/activities/, output/notes/)
├── _quarto.yml      # Config de Quarto: PDFs a output/, pdf por defecto
├── renv/            # Ambiente virtual de R (renv)
├── renv.lock        # Versiones exactas de los paquetes
└── MultivariateStats.Rproj
```

Las rutas dentro de los `.qmd` usan `here::here()`, que siempre parte de la raíz
del proyecto, así que funcionan igual al renderizar que al correr chunks en RStudio.

## Renderizar

```powershell
quarto render activities/Actividad_1_5.qmd   # un archivo -> output/activities/
quarto render                                # todo (activities/ y notes/, sin Formulario2)
```

Para el PDF se usa TinyTeX (`%APPDATA%\TinyTeX`); Quarto lo detecta solo.

## Ambiente (renv)

- R **4.6.2**
- Paquetes fijados en `renv.lock`

### Primera vez en una máquina nueva

```r
install.packages("renv")
renv::restore()
```

### Uso diario

| Acción | Comando (en R) |
|---|---|
| Instalar un paquete nuevo | `renv::install("paquete")` |
| Guardar el estado en el lockfile | `renv::snapshot()` |
| Ver si hay diferencias | `renv::status()` |
| Reinstalar todo desde el lockfile | `renv::restore()` |

### Desde la terminal

```powershell
Rscript -e "renv::status()"
Rscript -e "renv::install('paquete')"
```
