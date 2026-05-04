# 🏦 Bank Marketing Dataset

> Dataset público para investigación sobre campañas de marketing directo bancario.

---

## 📌 ¿De qué trata este dataset?

Este dataset contiene información de campañas de **marketing directo** realizadas por una institución bancaria portuguesa. Las campañas se basaron en llamadas telefónicas a clientes, con el objetivo de que suscribieran un **depósito a término** (un producto financiero en el que el cliente deposita dinero por un plazo fijo a cambio de intereses).

En muchos casos fue necesario contactar al mismo cliente más de una vez para saber si adquiriría o no el producto.

---

## 📂 Archivos disponibles

| Archivo | Registros | Descripción |
|---|---|---|
| `bank-full.csv` | 45.211 | Dataset completo, ordenado por fecha (Mayo 2008 – Nov 2010) |
| `bank.csv` | 4.521 | 10% aleatorio del anterior, útil para algoritmos más exigentes (ej. SVM) |

---

## 🎯 Objetivo del modelo

**Predecir si un cliente suscribirá o no un depósito a término** → variable `y` (Sí / No).

---

## 📋 Variables del dataset

### 👤 Datos del cliente

| # | Variable | Tipo | Descripción |
|---|---|---|---|
| 1 | `age` | Numérica | Edad del cliente |
| 2 | `job` | Categórica | Tipo de trabajo: *admin, unemployed, management, housemaid, entrepreneur, student, blue-collar, self-employed, retired, technician, services, unknown* |
| 3 | `marital` | Categórica | Estado civil: *married, divorced (incluye viudos), single* |
| 4 | `education` | Categórica | Nivel educativo: *primary, secondary, tertiary, unknown* |
| 5 | `default` | Binaria | ¿Tiene crédito en mora? *yes / no* |
| 6 | `balance` | Numérica | Saldo promedio anual en euros |
| 7 | `housing` | Binaria | ¿Tiene crédito hipotecario? *yes / no* |
| 8 | `loan` | Binaria | ¿Tiene crédito personal? *yes / no* |

### 📞 Datos del último contacto

| # | Variable | Tipo | Descripción |
|---|---|---|---|
| 9 | `contact` | Categórica | Tipo de comunicación: *telephone, cellular, unknown* |
| 10 | `day` | Numérica | Día del mes del último contacto |
| 11 | `month` | Categórica | Mes del último contacto: *jan, feb, mar, ..., dec* |
| 12 | `duration` | Numérica | Duración del último contacto en **segundos** |

### 📊 Otros atributos de campaña

| # | Variable | Tipo | Descripción |
|---|---|---|---|
| 13 | `campaign` | Numérica | Número de contactos realizados durante esta campaña para este cliente |
| 14 | `pdays` | Numérica | Días transcurridos desde el último contacto de una campaña anterior (`-1` = nunca fue contactado antes) |
| 15 | `previous` | Numérica | Número de contactos realizados antes de esta campaña |
| 16 | `poutcome` | Categórica | Resultado de la campaña anterior: *success, failure, other, unknown* |

### 🏷️ Variable objetivo (lo que queremos predecir)

| # | Variable | Tipo | Descripción |
|---|---|---|---|
| 17 | `y` | Binaria | ¿El cliente suscribió un depósito a término? **yes / no** |

---

## 🔍 Conclusiones del análisis exploratorio

### Distribución de los datos
- Las variables `balance`, `duration`, `campaign`, `pdays` y `previous` presentan **fuertes sesgos**, lo que indica que la mayoría de los clientes tienen valores bajos en estas variables, con pocos casos extremos que jalan la distribución.

### Correlaciones entre variables
- Las variables numéricas **no presentan correlaciones fuertes entre sí**, lo que es positivo porque evita problemas de **multicolinealidad** en los modelos.
- Existe una correlación media (**0.46**) entre `pdays` y `previous`: a más días transcurridos desde el último contacto, mayor tiende a ser el número de contactos previos a esta campaña.

### Variables poco relevantes
- El tipo de trabajo (`job`), el estado civil (`marital`), el nivel educativo (`education`) y el canal de contacto (`contact`) **no resultaron significativos** para predecir si un cliente adquiere o no el depósito.

### Desbalance de clases ⚠️
- La variable objetivo `y` está **fuertemente desbalanceada**:
  - **88.3%** → No suscribió el depósito
  - **11.7%** → Sí suscribió el depósito
- Esto debe tenerse en cuenta al entrenar modelos (técnicas como oversampling, undersampling o ajuste de pesos de clase).

### Transformaciones recomendadas
Para mejorar el desempeño de los modelos de machine learning, se recomienda **transformar** (normalizar o aplicar log) las variables:
`balance`, `duration`, `campaign`, `pdays` y `previous`.

---

## 📚 Citación

Si usas este dataset en tu investigación, por favor incluye la siguiente referencia:

> S. Moro, R. Laureano and P. Cortez. *Using Data Mining for Bank Direct Marketing: An Application of the CRISP-DM Methodology.*
> In P. Novais et al. (Eds.), Proceedings of the European Simulation and Modelling Conference - ESM'2011, pp. 117-121, Guimarães, Portugal, October, 2011. EUROSIS.

🔗 [Ver paper (PDF)](http://hdl.handle.net/1822/14838)

---

## ℹ️ Información general

| Campo | Detalle |
|---|---|
| **Creado por** | Paulo Cortez (Univ. Minho) & Sérgio Moro (ISCTE-IUL) |
| **Año** | 2012 |
| **Instancias totales** | 45.211 |
| **Número de atributos** | 16 variables de entrada + 1 variable objetivo |
| **Valores faltantes** | Ninguno ✅ |