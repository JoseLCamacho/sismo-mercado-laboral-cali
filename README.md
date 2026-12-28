# El sismo de 2026 y el mercado laboral de Cali

**Informalidad, reconstrucción y pensiones en un modelo de búsqueda y emparejamiento con generaciones.**

![R](https://img.shields.io/badge/R-base-276DC3?logo=r&logoColor=white)
![Quarto](https://img.shields.io/badge/Quarto-informe-75AADB)
![Datos](https://img.shields.io/badge/datos-DANE%20GEIH-0b5394)
![Licencia](https://img.shields.io/badge/licencia-MIT-green)

### 📄 [Leer el informe completo (PDF)](docs/informe.pdf) · 💻 [Ver el código ejecutado en RPubs](https://rpubs.com/Jose_Camacho_21/1484302)

> **English summary.** Search-and-matching model (Mortensen-Pissarides) with informal
> self-employment, a reconstruction sector, a binding minimum wage and stochastic aging, calibrated
> to Cali, Colombia, before the August 2026 earthquake. The shock is set to match Cali's response
> relative to other cities. On impact the earthquake raises both informality (about +0.5 pp) and
> unemployment (about +0.8 pp); in the medium run the sign depends on reconstruction, which
> formalizes employment but moves workers through unemployment first. Solved nonlinearly in base R,
> with no random numbers and no extra modelling packages.

---

## La pregunta

¿Cuál fue el efecto neto del terremoto del 10 de agosto de 2026 sobre la proporción de ocupados
informales de Cali? El sismo destruye empleo formal, lo que empuja hacia la informalidad, pero
también puede dañar los negocios informales, y la reconstrucción crea empleo formal. Las tres
fuerzas van en direcciones distintas.

## Resultados principales

Efectos en puntos porcentuales frente a la trayectoria sin sismo:

| Tamaño de la reconstrucción | Informalidad, 1.er trimestre | Informalidad, 12 meses | Desempleo, 1.er trimestre | Desempleo, 12 meses |
|---|---:|---:|---:|---:|
| Sin reconstrucción | +0,46 | +0,21 | +0,77 | +0,05 |
| Moderada (escenario central) | +0,19 | −0,33 | +1,09 | +0,09 |
| Media | −0,03 | −0,82 | +1,11 | 0,00 |
| Grande | −0,82 | −2,01 | +2,10 | −0,13 |

- **Al inicio, la informalidad sube porque cae el empleo formal.** Los datos del primer trimestre
  son más compatibles con un daño concentrado en el empleo formal que con un daño a los negocios
  informales.
- **La reconstrucción formaliza, pero pasando por el desempleo.** Los trabajadores se capacitan y
  buscan en la construcción antes de que llegue el auge.
- **El salario mínimo explica el canal de ajuste.** El 49 % de los trabajadores del modelo tiene una
  productividad por debajo de la que exige un empleo formal.
- **Retener empleos es lo más barato; subsidiar la contratación llega más lejos.** Evitar un mes de
  desempleo de una persona cuesta 1,8 millones de pesos con retención y 4,6 con un subsidio a la
  contratación en el sector dañado, pero el subsidio evita casi 13 veces más desempleo que el piloto
  de retención.

![Respuesta del mercado laboral de Cali al sismo según el tamaño de la reconstrucción](docs/img/respuesta_sismo.png)

## Método

| Etapa | Qué se hace |
|---|---|
| Modelo | Búsqueda y emparejamiento (Mortensen y Pissarides, 1994), autoempleo informal (Albrecht, Navarro y Vroman, 2009) y transiciones de edad (Gertler, 1999) |
| Estado estacionario | Punto fijo anidado: valores, masas y libre entrada, en tiempo discreto mensual |
| Calibración | Desempleo (8,6 %), informalidad (47,0 %) y peso de la construcción (6 %) en Cali antes del sismo |
| Choque | Método de Newton sobre el efecto del primer trimestre frente a las demás ciudades: +0,7 p.p. en desempleo y +0,5 en informalidad |
| Transición | Solución no lineal con previsión perfecta a 180 meses |
| Escenarios | Tamaño y duración de la reconstrucción, daño informal, sensibilidad, seis tipos de intervención y salario mínimo de 2027 |
| Verificación | Reducción al modelo básico con solución analítica, unicidad, conservación de la masa y tamaño de la rejilla |

## Datos

No hay microdatos en el repositorio. El modelo usa agregados publicados por el DANE (Gran Encuesta
Integrada de Hogares) y por la Cámara de Comercio de Cali (*Ritmo Laboral*), escritos en el código
como objetivos de calibración. Las fuentes están citadas en el informe.

## Cómo replicarlo

Se necesita R 4.x, [Quarto](https://quarto.org) y los paquetes `knitr` y `rmarkdown`. El modelo usa
solo R base.

```bash
quarto render modelo_sismo_cali.qmd    # unos 30 minutos la primera vez
```

También se puede abrir en RStudio y presionar **Render**. El documento vuelve a crear todas las
tablas de `resultados/` y las figuras de `docs/img/`.

## Estructura

```
├── modelo_sismo_cali.qmd    # modelo, calibración, escenarios y políticas (Quarto)
├── resultados/              # tablas del informe en CSV
└── docs/
    ├── informe.pdf          # trabajo completo
    └── img/                 # figuras del README
```

| Archivo en `resultados/` | Tabla del informe |
|---|---|
| `tabla2_C2_momentos.csv` | 2 y C.2, calibración |
| `tabla3_reconstruccion.csv` | 3, tamaño de la reconstrucción |
| `tabla4_dano_informal.csv` | 4, daño al sector informal |
| `tabla5_persistencia.csv` | 5, duración del auge |
| `tabla6_sensibilidad.csv` | 6, sensibilidad |
| `tabla7_politicas.csv` | 7, alternativas de política |
| `tablaC3_subsidio.csv` | C.3, diseño del subsidio |
| `salario_minimo_2027.csv` | Sección 6.2, salario mínimo de 2027 |

## Límites

- El efecto del sismo en los datos es un orden de magnitud: la diferencia en informalidad está cerca
  del error muestral de la encuesta.
- La reconstrucción todavía no se puede calibrar y se trata como escenario.
- El modelo no incluye migración ni el financiamiento de las políticas.

## Autores

**José Luis Camacho Mazabuel** y **Nestor Eduardo Muñoz**. Trabajo final de Macroeconomía, Maestría en
Economía Aplicada (Universidad del Valle), diciembre de 2026. Profesor: Juan Carlos Zambrano.

[LinkedIn](https://linkedin.com/in/jose-camacho-933141272) · [GitHub](https://github.com/JoseLCamacho)
