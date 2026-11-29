# Salida del pipeline: `salida.csv`

[`salida.csv`](salida.csv) es el resultado de la ejecución `4464789c-231e-401c-97c3-ead92123d28e` de `pl_ames_etl` en Azure Data Factory (28/11/2026). El sink `sinkSalida` lo escribe en `out/salida/salida.csv` de la cuenta `ames1`; este archivo es la copia descargada de esa ubicación.

| Rasgo | Valor |
|---|---|
| Filas | 2.930 (una por propiedad) más el encabezado |
| Columnas | 81 |
| Llave | `PID`, sin duplicados; los mismos 2.930 `PID` de `sources/AmesProperty.csv` |
| Separador | `,` |
| Codificación | UTF-8 sin BOM (solo caracteres ASCII) |
| Fin de línea | CRLF |
| Comillas | Ninguna (ningún valor contiene comas) |
| Orden de las filas | El que deja el Data Flow; no está ordenado por `PID` |
| Convención de encabezados | `snake_case`, sin espacios; `PID`, `MS` y `QC` en mayúsculas (`PID`, `MS_sub_class`, `MS_zoning`, `heating_QC`, `pool_QC`) |
| Faltantes | Solo `NA` en campos cualitativos y `0` en numéricos; 0 celdas vacías |

## Validación

El notebook [`../notebooks/validar_salida_ames.ipynb`](../notebooks/validar_salida_ames.ipynb) aprobó las 28 pruebas sobre este archivo, y [`../notebooks/verificacion_complementaria.py`](../notebooks/verificacion_complementaria.py) confirmó 0 diferencias en los 43 campos de copia directa. Entre ambos, los 81 campos se comparan por `PID` con las fuentes. El detalle está en la sección 7 del [reporte](../report.md#7-validación-de-salidacsv).

## Diccionario de campos

Tipo: `id` (llave), `num` (numérico; faltante = `0`) o `texto` (cualitativo; faltante = `NA`). "Directo" significa que el valor se copia sin cambios, salvo el nombre de la columna.

| # | Campo | Tipo | Fuente y campo original | Regla |
|---:|---|---|---|---|
| 1 | `PID` | id | CSV `PID` | Llave de integración |
| 2 | `MS_sub_class` | num | `amesdbtemp."MS SubClass"` | Directo (código numérico) |
| 3 | `MS_zoning` | texto | `amesdbtemp."MS Zoning"` → `mszoning.code` | Búsqueda en catálogo |
| 4 | `lot_frontage` | num | CSV `Lot Frontage` | Vacío → `0` |
| 5 | `lot_area` | num | CSV `Lot Area` | Directo |
| 6 | `street` | texto | CSV `Street` | Directo |
| 7 | `alley` | texto | CSV `Alley` | Directo (`NA` ya viene como texto) |
| 8 | `lot_shape` | texto | CSV `Lot Shape` | Nombre → código (`Reg`, `IR1`, `IR2`, `IR3`) |
| 9 | `land_contour` | texto | CSV `Land Contour` | Directo |
| 10 | `utilities` | texto | CSV `Utilities` | Directo |
| 11 | `lot_config` | texto | CSV `Lot Config` | Directo |
| 12 | `land_slope` | texto | CSV `Land Slope` | Directo |
| 13 | `neighborhood` | texto | CSV `Neighborhood` | Nombre → código (28 códigos) |
| 14 | `condition_1` | texto | CSV `Condition 1` | Nombre → código |
| 15 | `condition_2` | texto | CSV `Condition 2` | Nombre → código |
| 16 | `bldg_type` | texto | CSV `Bldg Type` | Directo |
| 17 | `house_style` | texto | CSV `House Style` | Directo |
| 18 | `overall_qual` | num | CSV `Overall Qual` | Directo |
| 19 | `overall_cond` | num | CSV `Overall Cond` | Directo |
| 20 | `year_built` | num | CSV `Year Built` | Directo |
| 21 | `year_remod_add` | num | CSV `Year Remod/Add` | Vacío → `Year Built` |
| 22 | `roof_style` | texto | `amesdbtemp."Roof Style"` | Directo |
| 23 | `roof_matl` | texto | `amesdbtemp."Roof Matl"` | Directo |
| 24 | `exterior_1st` | texto | `amesdbtemp."Exterior 1st"` | Directo |
| 25 | `exterior_2nd` | texto | `amesdbtemp."Exterior 2nd"` | Directo |
| 26 | `mas_vnr_type` | texto | `amesdbtemp."Mas Vnr Type"` | `NULL` → `NA` |
| 27 | `mas_vnr_area` | num | `amesdbtemp."Mas Vnr Area"` | `NULL` → `0` |
| 28 | `exter_qual` | texto | `amesdbtemp."Exter Qual"` → `typequality.code` | Búsqueda en catálogo |
| 29 | `exter_cond` | texto | `amesdbtemp."Exter Cond"` → `typequality.code` | Búsqueda en catálogo |
| 30 | `foundation` | texto | `amesdbtemp.foundation` | Directo |
| 31 | `bsmt_qual` | texto | MongoDB `bsmt."Bsmt Qual"` | Ausente → `NA` |
| 32 | `bsmt_cond` | texto | MongoDB `bsmt."Bsmt Cond"` | Ausente → `NA` |
| 33 | `bsmt_exposure` | texto | MongoDB `bsmt."Bsmt Exposure"` | Ausente → `NA` |
| 34 | `bsmt_fin_type_1` | texto | MongoDB `bsmt."BsmtFin Type 1"` | Ausente → `NA` |
| 35 | `bsmt_fin_sf_1` | num | MongoDB `bsmt."BsmtFin SF 1"` | Ausente → `0` |
| 36 | `bsmt_fin_type_2` | texto | MongoDB `bsmt."BsmtFin Type 2"` | Ausente → `NA` |
| 37 | `bsmt_fin_sf_2` | num | MongoDB `bsmt."BsmtFin SF 2"` | Ausente → `0` |
| 38 | `bsmt_unf_sf` | num | MongoDB `bsmt."Bsmt Unf SF"` | Ausente → `0` |
| 39 | `total_bsmt_sf` | num | MongoDB `bsmt."Total Bsmt SF"` | Ausente → `0` |
| 40 | `heating` | texto | `amesdbtemp.heating` | Directo |
| 41 | `heating_QC` | texto | `amesdbtemp."Heating QC"` → `typequality.code` | Búsqueda en catálogo |
| 42 | `central_air` | texto | `amesdbtemp."Central Air"` (`boolean`) | `true`/`false` → `Y`/`N` |
| 43 | `electrical` | texto | `amesdbtemp.electrical` | `NULL` → `NA` |
| 44 | `1st_flr_sf` | num | `amesdbtemp."1st Flr SF"` | Directo |
| 45 | `2nd_flr_sf` | num | `amesdbtemp."2nd Flr SF"` | Directo |
| 46 | `low_qual_fin_sf` | num | `amesdbtemp."Low Qual Fin SF"` | Directo |
| 47 | `gr_liv_area` | num | `amesdbtemp`: las tres áreas anteriores | Suma de las tres |
| 48 | `bsmt_full_bath` | num | MongoDB `bsmt."Bsmt Full Bath"` | Ausente → `0` |
| 49 | `bsmt_half_bath` | num | MongoDB `bsmt."Bsmt Half Bath"` | Ausente → `0` |
| 50 | `full_bath` | num | `floordetail."Full Bath"` | Suma por `PID` |
| 51 | `half_bath` | num | `floordetail."Half Bath"` | Suma por `PID` |
| 52 | `bedroom` | num | `floordetail.bedrooms` | Suma por `PID` |
| 53 | `kitchen_abv_gr` | num | `amesdbtemp."Kitchen AbvGr"` | Directo |
| 54 | `kitchen_qual` | texto | `amesdbtemp."Kitchen Qual"` → `typequality.code` | Búsqueda en catálogo |
| 55 | `tot_rms_abv_grd` | num | `amesdbtemp."TotRms AbvGrd"` | Directo |
| 56 | `functional` | texto | `amesdbtemp.functional` | Directo |
| 57 | `fireplaces` | num | `amesdbtemp.fireplaces` | Directo |
| 58 | `fireplace_qu` | texto | `amesdbtemp."Fireplace Qu"` | Directo (`NA` ya viene como texto) |
| 59 | `garage_type` | texto | MongoDB `garage."Garage Type"` | Ausente → `NA` |
| 60 | `garage_yr_blt` | num | MongoDB `garage."Garage Yr Blt"` | Ausente → `0` |
| 61 | `garage_finish` | texto | MongoDB `garage."Garage Finish"` | Ausente → `NA` |
| 62 | `garage_cars` | num | MongoDB `garage."Garage Cars"` | Ausente → `0` |
| 63 | `garage_area` | num | MongoDB `garage."Garage Area"` | Ausente → `0` |
| 64 | `garage_qual` | texto | MongoDB `garage."Garage Qual"` | Ausente → `NA` |
| 65 | `garage_cond` | texto | MongoDB `garage."Garage Cond"` | Ausente → `NA` |
| 66 | `paved_drive` | texto | `amesdbtemp."Paved Drive"` | Directo |
| 67 | `wood_deck_sf` | num | `amesdbtemp."Wood Deck SF"` | Directo |
| 68 | `open_porch_sf` | num | `amesdbtemp."Open Porch SF"` | Directo |
| 69 | `enclosed_porch` | num | `amesdbtemp."Enclosed Porch"` | Directo |
| 70 | `3ssn_porch` | num | `amesdbtemp."3Ssn Porch"` | Directo |
| 71 | `screen_porch` | num | `amesdbtemp."Screen Porch"` | Directo |
| 72 | `pool_area` | num | MongoDB `pool."Pool Area"` | Ausente → `0` |
| 73 | `pool_QC` | texto | MongoDB `pool."Pool QC"` | Ausente → `NA` |
| 74 | `fence` | texto | `amesdbtemp.fence` | Directo (`NA` ya viene como texto) |
| 75 | `misc_feature` | texto | MongoDB `misc."Misc Feature"` | Ausente → `NA` |
| 76 | `misc_val` | num | MongoDB `misc."Misc Val"` | Ausente → `0` |
| 77 | `mo_sold` | num | `saleproperty."Sale Date"` | `month()` |
| 78 | `yr_sold` | num | `saleproperty."Sale Date"` | `year()` |
| 79 | `sale_type` | texto | `saleproperty."Sale Type"` | `trim()` |
| 80 | `sale_condition` | texto | `saleproperty."Sale Condition"` | `trim()` |
| 81 | `sale_price` | num | `saleproperty.saleprice` | Directo |

"Ausente" en los campos de MongoDB cubre dos casos: la propiedad no tiene documento en la colección o el documento no tiene ese campo. Un `0` que ya venía en la fuente se conserva (sección 5.6 del reporte).
