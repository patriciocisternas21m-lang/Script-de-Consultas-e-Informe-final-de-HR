---

### `README.md` — Consultas Analíticas e Informe de Estructura Organizacional (`HR`)

Este segundo documento organiza las dos consultas de agregación y el informe final ejecutados sobre el esquema `HR` de Oracle Live SQL, explicando los criterios técnicos visibles en cada bloque[cite: 1].

```markdown
# Análisis Salarial y Estructura Organizacional — Esquema HR (Oracle SQL)

Colección de consultas analíticas y reporte organizacional desarrollados sobre el esquema estándar **Human Resources (`HR`)** de Oracle en **Oracle Live SQL**. El proyecto aborda el análisis de indicadores salariales por departamento y la generación de un informe integral de dotación y masa salarial mensual.

## Tecnologías y Esquema Utilizado

* **Entorno:** Oracle Live SQL / Oracle Database
* **Esquema Base:** `HR` (`hr.departments` y `hr.employees`)
* **Técnicas SQL Aplicadas:** `INNER JOIN`, `LEFT JOIN`, funciones de agregación (`AVG`, `MIN`, `COUNT`, `SUM`), filtrado de grupos (`HAVING`), manejo de nulos (`NVL`), formateo numérico (`TO_CHAR`) y ordenamiento multinivel (`ORDER BY`).

---

## Desglose de Consultas e Informe

### 1. Consulta 1: Departamentos con Salario Promedio Alto (`>= 9,000`)
* **Objetivo:** Identificar las áreas organizacionales cuyo salario promedio iguala o supera los `$9,000`.
* **Requerimientos técnicos implementados:**
  * Unión interna (`JOIN`) entre `hr.departments` y `hr.employees` mediante `department_id` para considerar únicamente departamentos con personal asignado.
  * Cálculo del promedio salarial con `AVG(e.salary)` y formateo a dos decimales sin espacios iniciales mediante `TO_CHAR(..., 'FM999990.00')`.
  * Filtrado posterior a la agrupación mediante `HAVING AVG(e.salary) >= 9000`.
  * Ordenamiento descendente por salario promedio (`ORDER BY salario_promedio DESC`).

### 2. Consulta 2: Salario Mínimo por Departamento
* **Objetivo:** Obtener el piso salarial registrado dentro de cada departamento activo de la organización.
* **Requerimientos técnicos implementados:**
  * Unión interna (`JOIN`) entre `hr.departments` y `hr.employees`.
  * Obtención del valor mínimo mediante `MIN(e.salary)` agrupado por código (`department_id`) y nombre de departamento (`department_name`).
  * Ordenamiento ascendente por identificador de departamento (`ORDER BY d.department_id`).

### 3. Informe Final: Estructura Organizacional y Masa Salarial
* **Objetivo:** Consolidar un reporte ejecutivo con la dotación de personal y el gasto salarial mensual de **todos** los departamentos de la empresa, incluyendo aquellos sin empleados asignados.
* **Requerimientos observables implementados:**
  * **Inclusión total de departamentos:** Uso de `LEFT JOIN` desde `hr.departments` hacia `hr.employees` para evitar la pérdida de departamentos sin dotación activa.
  * **Conteo exacto de personal (`cantidad_empleados`):** Uso de `COUNT(e.employee_id)` sobre la clave primaria del empleado para garantizar que los departamentos vacíos reporten `0` empleados.
  * **Cálculo seguro de masa salarial (`masa_salarial_mensual`):** Aplicación de `NVL(SUM(e.salary), 0)` para convertir valores `NULL` en `0` en departamentos sin personal, manteniendo consistencia numérica en el informe.
  * **Ordenamiento jerárquico y alfabético:** Clasificación principal por tamaño de dotación de mayor a menor (`cantidad_empleados DESC`) y desempate alfabético por nombre de departamento (`d.department_name ASC`).

---

## Estructura de Salida por Bloque

| Bloque SQL | Columnas Resultantes (Alias) | Criterio de Filtrado / Orden |
| :--- | :--- | :--- |
| **Consulta 1** | `codigo_departamento`, `nombre_departamento`, `salario_promedio` | `AVG(salary) >= 9000` · Ordenado por `salario_promedio DESC` |
| **Consulta 2** | `codigo_departamento`, `nombre_departamento`, `salario_minimo` | Departamentos con empleados · Ordenado por `codigo_departamento ASC` |
| **Informe** | `codigo_departamento`, `nombre_departamento`, `cantidad_empleados`, `masa_salarial_mensual` | Todos los departamentos (`LEFT JOIN`) · Ordenado por `cantidad_empleados DESC, nombre_departamento ASC` |

---

## Cómo Ejecutar el Script

1. Ingresar a [Oracle Live SQL](https://livesql.oracle.com/) o abrir **Oracle SQL Developer** con acceso al esquema de ejemplo `HR`.
2. Verificar que las tablas `HR.DEPARTMENTS` y `HR.EMPLOYEES` estén disponibles en la sesión.
3. Copiar y ejecutar cada bloque de forma individual o secuencial desde el archivo `HumanResources.txt`.

---

## Autor

* **Patricio Cisternas**
