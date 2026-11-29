# Prueba de humo: Evoluciones PokeAPI

Script de JMeter que consulta el endpoint `https://pokeapi.co/api/v2/evolution-chain/{id}/` con IDs tomados de un CSV. Por cada ID guarda en un .txt el nombre del pokémon y sus evoluciones. La prueba corre 5 minutos con 3 usuarios a 0.2 TPS.

Necesita JMeter 5.6.3 con el plugin **Custom Thread Groups**, que se instala desde *Options > Plugins Manager*.

## Pasos

1. Abrir `Evoluciones_PokeAPI.jmx` en JMeter.
2. Configurar las User Defined Variables en `CSV Data - IDs evolution`.
3. Cargar el CSV de IDs.
4. Ejecutar la prueba con el botón Start. Dura 5 minutos.
5. Revisar `resultados_prueba_humo.csv` que se genera en el bin de jmeter, `pokemon-evoluciones.txt` generado segun la ruta de la variable y el reporte HTML.

## User Defined Variables

En *Test Plan > User Defined Variables*:

| Variable | Valor |
| --- | --- |
| `host_pokeapi` | `pokeapi.co` |
| `ruta_txt_pokemos_evoluciones` | `C:/Users/thema/Desktop/` (carpeta donde se crea `pokemon-evoluciones.txt` modificar segun la ruta donde uno quiera q se genere el txt , terminar en `/`) |
| `archivo_salida` | `${ruta_txt_pokemos_evoluciones}pokemon-evoluciones.txt` |

## Carga del CSV con los IDs

En el elemento **CSV Data - IDs evolucion**, en el campo *Filename*, poner la ruta de `ids_evolucion.csv`:

El CSV tiene 25 IDs y la cabecera `id_evolucion`, que el endpoint usa como `${id_evolucion}`.

## Dónde se genera resultados_prueba_humo.csv

Se genera en:

```
/apache-jmeter-5.6.3/bin/resultados_prueba_humo.csv
```
