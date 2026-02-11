# Challenge 02: Inteligencia Geo-Temporal y de Redes

**Optimizacion de Activos Criticos - TechLogistics S.A.**

Curso: Analisis de Datos Avanzado - Universidad EAFIT - Periodo 2026-1
Docente: Jorge Ivan Padilla-Buritica
Estudiante: Jose Santiago Molano Perdomo

---

## Descripcion

Analisis multidimensional que integra series de tiempo, procesamiento de senales, analisis geoespacial y teoria de grafos para optimizar los activos criticos de TechLogistics S.A., siguiendo la metodologia CRISP-DM.

## Estructura del Repositorio

```
├── agro_clean.csv                  # Datos agroindustriales (limpios)
├── agro_noise.csv                  # Datos agroindustriales (con ruido AWGN)
├── ener_clean.csv                  # Datos de energia (limpios)
├── ener_noise.csv                  # Datos de energia (con ruido AWGN)
├── Challenge_02_TechLogistics.ipynb # Notebook con todo el analisis
├── Informe_Tecnico_TechLogistics.pdf # Informe ejecutivo con graficas
├── requirements.txt                # Dependencias del proyecto
└── README.md
```

## Instalacion

### Requisitos previos

- Python 3.10 o superior

### Pasos

1. Clonar el repositorio:

```bash
git clone <url-del-repositorio>
cd taller3_fund_ciencia_datos
```

2. (Opcional) Crear un entorno virtual:

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# Linux / macOS
source venv/bin/activate
```

3. Instalar dependencias:

```bash
pip install -r requirements.txt
```

## Uso

### Ejecutar el notebook

Abrir `Challenge_02_TechLogistics.ipynb` en Jupyter Notebook, JupyterLab o VS Code y ejecutar todas las celdas.
