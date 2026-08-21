#Práctica - Lenguaje M: Explorando el Editor Avanzado de Power Query

##Dataset seleccionado

**Rossmann Store Sales - train.csv
Fuente: Kaggle
Enlace de origen: https://www.kaggle.com/competitions/rossmann-store-sales/data

Elegí este dataset porque contiene datos históricos de ventas de tiendas Rossmann y cumple con los requisitos del ejercicio. Tiene más de cinco columnas y combina distintos tipos de datos: texto, números y fechas. 
Además, utiliza nombres técnicos como Store, DayOfWeek y StateHoliday, lo que permite realizar transformaciones reales y justificadas. El campo StateHoliday también resultó útil para detectar un problema real de inferencia de tipos, ya que PowerQuery lo interpretó inicialmente como numérico aunque contiene categorías de texto.

##Transformaciones realizadas

1. Cambio de tipo de dato: la columna Store se cambió de número entero a texto, porque representa un identificador de tienda y no una medida sobre la que se deban realizar cálculos.

2. Filtro lógico: se conservaron únicamente las filas con Sales > 0, para trabajar con registros que representan días con ventas efectivas.

3. Renombrado de columna: StateHoliday se renombró como tipo_feriado, para utilizar un nombre más descriptivo.

##Modificación manual en el Editor Avanzado
El paso creado automáticamente al renombrar la columna fue cambiado manualmente a: 
'#"MiTransformacionManual"'
También se actualizó la referencia final después de 'in'y se agregó un comentario utilizando'//'.

##Código M final

```powerquery
let
    Origen = Csv.Document(
        File.Contents("C:\\Users\\Agos\\Downloads\\train.csv"),
        [Delimiter=",", Columns=9, Encoding=1252, QuoteStyle=QuoteStyle.None]
    ),
    #"Encabezados promovidos" = Table.PromoteHeaders(Origen, [PromoteAllScalars=true]),
    #"Tipo cambiado" = Table.TransformColumnTypes(
        #"Encabezados promovidos",
        {
            {"Store", Int64.Type},
            {"DayOfWeek", Int64.Type},
            {"Date", type date},
            {"Sales", Int64.Type},
            {"Customers", Int64.Type},
            {"Open", Int64.Type},
            {"Promo", Int64.Type},
            {"StateHoliday", type text},
            {"SchoolHoliday", Int64.Type}
        }
    ),
    #"Tipo cambiado1" = Table.TransformColumnTypes(#"Tipo cambiado", {{"Store", type text}}),
    #"Filas filtradas" = Table.SelectRows(#"Tipo cambiado1", each [Sales] > 0),

    // Renombro StateHoliday para que el nombre de la columna sea más descriptivo.
    #"MiTransformacionManual" = Table.RenameColumns(
        #"Filas filtradas",
        {{"StateHoliday", "tipo_feriado"}}
    )
in
    #"MiTransformacionManual"

```

¿Por qué es útil entender la estructura let ... in?

La estructura let ... in permite entender el orden en que Power Query ejecuta las transformaciones. Dentro de let se define cada paso y cada nuevo paso toma como entrada el resultado del anterior. La expresión ubicada después de in indica cuál es el resultado final que devuelve la consulta.

Para un analista de datos, entender esta estructura facilita revisar, modificar y depurar consultas. También permite reutilizar lógica y detectar con mayor rapidez en qué paso se originó un error.

¿Qué significa que el lenguaje M sea Case Sensitive?

Significa que M diferencia entre mayúsculas y minúsculas. Por ejemplo, Table.SelectRows es una función válida, mientras que table.selectrows no representa la misma función y genera un error.

La consecuencia práctica es que los nombres de funciones, variables y pasos deben escribirse respetando exactamente su capitalización. Un cambio de mayúscula o minúscula puede hacer que una referencia deje de existir para Power Query.

Validación Final
Durante la validación se detectó que StateHoliday había sido interpretado inicialmente como número entero, lo que generó 910 errores porque la columna también contiene categorías como a, b y c.
Se corrigió el tipo de dato a texto en el paso original y Power BI completó posteriormente la carga sin esos errores.
La documentación completa con capturas del proceso se encuentra en: 
Documentacion_Lenguaje_M_PowerQuery_CoderHouse.pdf
