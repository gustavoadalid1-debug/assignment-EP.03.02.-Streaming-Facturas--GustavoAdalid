# Streaming Facturas (EP.03.02)

Procesamiento de facturas JSON con **Spark Structured Streaming** sobre ficheros. Cada línea de artículo (`InvoiceLineItems`) se convierte en un documento independiente con los datos de su factura.

**Autor:** Gustavo Adalid Catalán Carmen · Matrícula 125052712 · UPQ

## Contenido

| Archivo | Descripción |
|---------|-------------|
| `invoices.ipynb` | Notebook con los 4 ejercicios |
| `datos/` | `Invoice-set1.json`, `Invoice-set2.json`, `Invoice-set3.json` |
| `requirements.txt` | Dependencias de Python |

Ejercicios del notebook:

1. Comparación de modos de salida: append / update / complete
2. Triggers (1 minuto)
3. Programa de facturas en streaming (lectura, transformación, trigger y checkpoint)
4. Checkpoint: tolerancia a fallos

Las carpetas `ENTRADA/`, `DATOS_TMP/`, `SALIDA/` y `chk-point-dir/` las crea el propio notebook al ejecutarse.

## Despliegue en Fedora

### 1. Dependencias del sistema

```bash
sudo dnf install -y git python3 python3-pip java-21-openjdk-headless
java -version
```

PySpark 4.1 funciona con Java 17 o 21 y Python 3.10 a 3.14. No funciona con Java 24 o 25 (error `getSubject is not supported`), que son las versiones por defecto en Fedora reciente: por eso se instala la 21. El notebook detecta `/usr/lib/jvm/java-21-openjdk` (o la 17) y la usa automáticamente, aunque la del sistema sea otra.

### 2. Clonar el repositorio

```bash
git clone https://github.com/gustavoadalid1-debug/assignment-EP.03.02.-Streaming-Facturas--GustavoAdalid.git
cd assignment-EP.03.02.-Streaming-Facturas--GustavoAdalid
```

### 3. Entorno virtual e instalación

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -U -r requirements.txt
```

### 4. Ejecutar el notebook

```bash
jupyter lab
```

Abre `invoices.ipynb` y usa **Run → Run All Cells**. La ejecución completa tarda unos 8 minutos, por los tiempos de espera de los triggers (ejercicio 2 ≈ 3 min, ejercicio 3 ≈ 1 min).

Mientras corre una consulta en streaming, la Spark UI está en <http://localhost:4040> (pestaña **Structured Streaming**).

### Alternativa con Docker/Podman

```bash
podman run -it --rm -p 8888:8888 -p 4040:4040 \
  -v "$(pwd)":/home/jovyan/work/projects/:Z \
  quay.io/jupyter/pyspark-notebook
```

Con Docker, usa `docker` en lugar de `podman`. Dentro del contenedor el notebook está en `work/projects/`.

## Exportar a PDF para la entrega

Con todas las celdas ya ejecutadas (que se vean las salidas):

```bash
pip install "nbconvert[webpdf]"
playwright install chromium
jupyter nbconvert --to webpdf invoices.ipynb
```

Si falla, se puede exportar a HTML y guardarlo como PDF desde el navegador (Imprimir → Guardar como PDF):

```bash
jupyter nbconvert --to html invoices.ipynb
```

## Notas

- Para repetir el ejercicio 3 desde cero basta con volver a ejecutar su primera celda: `preparar_directorios()` restaura `ENTRADA/` y `DATOS_TMP/` desde `datos/`.
- En el ejercicio 3 el trigger es de 10 segundos para pruebas; en producción sería `processingTime="5 minutes"`.
