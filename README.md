> **English summary.** Exploratory analysis of UEFA Champions League data (2023-24 team totals and 2025-26 match-by-match data) built around one question: *which team dominates both attack and defence, and is that dominance balanced across the two?*
>
> **Main finding:** Manchester City (2023-24) dominated mainly through attack, with a defence that underperformed its xGA, while Arsenal (2025-26) was the most dominant team of the league phase in both attack and defence.
>
> **Caveat:** the two seasons are not like-for-like (2023-24 includes knockout rounds up to the semi-finals, 2025-26 only the 8-match league phase), so the data do not show that Arsenal outperformed City over a full tournament.

---

# Dominancia en Ataque y Defensa: UEFA Champions League 2023-24 vs 2025-26

Análisis exploratorio de datos que compara qué equipo dominó en ataque y en defensa en dos temporadas de la Champions League, usando dos datasets con estructuras y métricas distintas.

## Pregunta principal

**¿Qué equipo domina en ataque y en defensa en la Champions League, y esa dominancia es pareja entre las dos facetas del juego?**

Para responderla, el proyecto compara la temporada 2023-24 (con datos agregados por equipo, incluyendo xG y xGA, que abarcan fase de grupos y eliminatorias) y la temporada 2025-26 (con datos partido a partido de la fase de liga, incluyendo posesión, precisión de tiro y % de paradas). Esa diferencia de cobertura condiciona cómo debe leerse la comparación; ver [Limitaciones](#limitaciones).

## Datasets

| Dataset | Granularidad | Filas | Cobertura | Métricas clave |
|---|---|---|---|---|
| `data/23-24.xlsx` | Resumen por equipo (acumulado del torneo) | 32 equipos | 124 partidos: fase de grupos + octavos, cuartos y semifinales (sin la final) | `GF`, `GA`, `xG`, `xGA`, `Pts`, `MP` |
| `data/2025-26.csv` | Partido a partido | 151 filas (144 partidos tras limpieza) | 144 partidos: solo fase de liga (36 equipos × 8 partidos ÷ 2), del 16-sep-2025 al 28-ene-2026; sin eliminatorias | `score`, posesión, % tiros a puerta, % paradas |

**Fuentes:**

- `data/23-24.xlsx`: [Champions League 23/24](https://www.kaggle.com/datasets/sharvagya/champions-league-2324) (Kaggle, autor `sharvagya`; archivo original `ChampionsLeague.xlsx`, renombrado aquí). Según su descripción, los datos fueron extraídos de [FBref](https://fbref.com/en/comps/8/2023-2024/2023-2024-Champions-League-Stats).
- `data/2025-26.csv`: [Champions League Matches 2025-2026](https://www.kaggle.com/datasets/johntocci/champions-league-matches-2025-2026) (Kaggle, autor `johntocci`; archivo original `champions_league_matches.csv`, renombrado aquí). El dataset se actualiza periódicamente, así que la versión actual en Kaggle puede diferir de la copia incluida en este repositorio.

Los dos datasets tienen estructuras distintas a propósito: no se combinan en una sola tabla forzada, sino que cada uno se analiza con las métricas que realmente tiene disponibles.

## Estructura del repositorio

```
.
├── Proyecto.ipynb
├── README.md
├── requirements.txt
├── data/
│   ├── 23-24.xlsx
│   └── 2025-26.csv
└── images/
    ├── comparacion_city_arsenal.png
    ├── outliers_goles_favor_23_24.png
    └── outliers_goles_favor_25_26.png
```

## Metodología

1. **Limpieza**: verificación de nulos y duplicados en ambos datasets; eliminación de 7 filas completamente vacías en 2025-26 (separadores entre jornadas, sin ningún partido); conservación intencional de nulos en `% de paradas` cuando el rival no tiró a puerta, para no sesgar los promedios.
2. **Auditoría de cobertura**: se verifica qué fases y cuántos partidos contiene cada dataset. En 2023-24, la suma de `MP` / 2 da 124 partidos (96 de grupos + 16 de octavos + 8 de cuartos + 4 de semifinales) y el máximo de partidos por equipo es 12, es decir, no hay partido de la final. En 2025-26 hay 144 partidos, 36 equipos y 8 partidos por equipo, todos de fase de liga.
3. **Construcción de tablas por equipo**: los datos de 2025-26 vienen partido a partido, así que se transforman a una tabla por equipo (goles a favor/en contra, W/D/L, puntos) desdoblando cada partido en dos perspectivas.
4. **Validación cruzada**: la columna de resultado calculada se comparó contra las columnas `result`/`winner` que ya traía el dataset original — coincidencia del 100% (144/144).
5. **Detección de outliers** (IQR) sobre goles a favor/en contra en las dos temporadas — no se encontraron outliers estadísticos en ninguna, lo cual también es un hallazgo válido. En 2023-24 se analizan totales de temporada por equipo (dependen de los partidos jugados, entre 6 y 12) y en 2025-26 goles por equipo y partido.

   ![Goles a favor por equipo en 2023-24 con límites IQR; sin outliers](images/outliers_goles_favor_23_24.png)

   ![Goles a favor por equipo y partido en 2025-26 con límites IQR; sin outliers](images/outliers_goles_favor_25_26.png)

6. **Análisis por temporada**, usando en cada una las métricas que sí están disponibles (xG/xGA en 2023-24; precisión de tiro y % de paradas en 2025-26), en vez de forzar una comparación con datos que no existen para ambas.

## Hallazgos principales

**2023-24 — Manchester City**, con 2.60 puntos por partido, fue el equipo más dominante, pero su dominancia no fue pareja: lideró claramente en ataque (2.80 goles/partido y 2.46 xG/partido, ambos primer lugar), pero en defensa su resultado real (1.30 goles recibidos/partido) quedó por debajo de otros equipos del top 5, a pesar de tener el mejor proceso defensivo del torneo según xGA (0.69).

**2023-24 — defensa sin líder único**: Dortmund lideró en goles reales encajados (0.75), Manchester City en xGA (0.69), pero Real Sociedad fue el único caso sin contradicción entre proceso y resultado (0.75 goles recibidos, segundo lugar en xGA con 0.80) — el argumento más sólido para "mejor defensa completa" de la temporada.

**2025-26 — Arsenal** fue el equipo más dominante de la fase de liga (3.00 puntos por partido, 8 victorias en 8 partidos) y, a diferencia de Manchester City una temporada antes, su dominancia fue pareja: mejor ataque (48.24% de precisión de tiro y 23 goles, el máximo del torneo) y mejor defensa (4 goles recibidos, frente a 7 del siguiente, y 2.75 tiros a puerta permitidos por partido, empatado con Manchester City), sin contradicción entre proceso y resultado. Los márgenes en ataque son estrechos (Manchester City fue segundo con 46.74% de precisión; Barcelona y Bayern Munich anotaron 22 goles) y se basan en solo 8 partidos por equipo.

**Matiz sobre la comparación entre temporadas.** Manchester City (10 partidos, que incluyen octavos y cuartos de final) y Arsenal (8 partidos, solo fase de liga) no se comparan en igualdad de condiciones, y el "proceso" se mide con métricas distintas (xG/xGA en 2023-24; precisión de tiro y tiros permitidos en 2025-26, que no miden la calidad de las ocasiones). Lo que los datos sostienen es que Arsenal dominó de forma pareja la fase de liga 2025-26; no sostienen que haya sido más dominante que Manchester City en un torneo completo.

![Comparación de Manchester City 2023-24 y Arsenal 2025-26 en goles anotados, goles recibidos y puntos por partido](images/comparacion_city_arsenal.png)

## Ejecutar el proyecto

```bash
pip install -r requirements.txt
```

Abre `Proyecto.ipynb` con Jupyter, VS Code o Google Colab (subiendo también la carpeta `data/`) y ejecuta las celdas en orden desde la raíz del repositorio, para que las rutas `data/...` e `images/...` resuelvan correctamente. El notebook regenera los gráficos de `images/`.

## Limitaciones

- **Cobertura distinta entre temporadas.** `data/23-24.xlsx` acumula 124 partidos: fase de grupos (6 partidos por equipo) y eliminatorias hasta semifinales para los 16 equipos que avanzaron; la final no está incluida. Según la página de estadísticas de UEFA, la temporada 2023/24 tuvo 125 partidos y 375 goles; el dataset suma 124 partidos y 373 goles, y la diferencia corresponde a la final (los metadatos del `.xlsx` indican que se creó el 23-may-2024, antes de la final del 1-jun-2024). En cambio, `data/2025-26.csv` contiene únicamente los 144 partidos de la fase de liga del nuevo formato (36 equipos × 8 partidos ÷ 2), sin fase eliminatoria.
- **Efecto sobre la conclusión de Arsenal.** Los promedios por partido de Manchester City (23-24, 10 partidos con eliminatorias contra rivales de alto nivel) y de Arsenal (25-26, 8 partidos de fase de liga) provienen de muestras distintas. Como los datos de 2023-24 vienen agregados por equipo, no es posible aislar su fase de grupos para una comparación equivalente. La conclusión se limita a que Arsenal dominó de forma pareja la fase de liga 2025-26.
- **Muestra pequeña.** Con 8 partidos por equipo, diferencias como 23 frente a 22 goles o 48.24% frente a 46.74% de precisión de tiro son márgenes estrechos que podrían cambiar con pocos partidos más.
- **Dominancia por puntos por partido.** En 2023-24 no se ajusta por la dificultad creciente de los rivales en las rondas de eliminación ni por la diferencia de partidos jugados entre equipos (6 a 12), así que es una aproximación, no una medida perfecta de dominancia.
- **Proceso medido con métricas distintas.** Las métricas de proceso no son las mismas en las dos temporadas: xG/xGA en 2023-24 (calidad de las ocasiones) y precisión de tiro, tiros a puerta permitidos y % de paradas en 2025-26. La comparación directa entre temporadas se limita a goles, puntos y resultado, no a calidad de proceso.
- **Outliers.** El análisis IQR de 2023-24 usa totales de temporada (que dependen de los partidos jugados), mientras que el de 2025-26 usa goles por partido; los resultados no son directamente comparables.
- **Dataset 2025-26 en actualización.** La copia incluida llega hasta la jornada 8 de la fase de liga (28-ene-2026); la versión en Kaggle puede haberse ampliado después.

## Autor

Santiago — estudiante de Ingeniería de Datos e IA, Universidad Autónoma de Occidente (UAO).
