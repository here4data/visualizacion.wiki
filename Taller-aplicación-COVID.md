# Welcome to the visualizacion wiki!

## Objetivo
Aplicar conocimiento en Power BI para crear una solución end to end.
![](https://static.wixstatic.com/media/7346c6_1b93138612e940408594530f3609403d~mv2.png/v1/fill/w_740,h_515,al_c,q_95/7346c6_1b93138612e940408594530f3609403d~mv2.webp)

## Enfoque
Nuestra "nueva normalidad" ha hecho que tengamos que adaptarnos de una forma eficiente y apoyarnos día a día en los datos con el fin de tomar las mejores decisiones sin tener claro que sucede muchas veces en la calle. En este momento conocer como esta pandemia esta avanzando en diferentes regiones permitirá entender como impacta directamente los indicadores del negocio hasta poder efectuar forecast con diferentes escenarios a partir del entendimiento de estas fuentes de información. Con este fin se realizará una solución que integre datos de Covid y nos permita poderlos usar en nuestra organización como una fuente de datos externos que permite identificar su influencia en los KPI de la organización.

## Datos utilizados

* [Población por país](https://www.worldometers.info/world-population/population-by-country/)
* [Datos oficiales COVID-19](https://covid19.who.int/WHO-COVID-19-global-data.csv)
* [Datos de continentes y paises](https://pkgstore.datahub.io/JohnSnowLabs/country-and-continent-codes-list/country-and-continent-codes-list-csv_csv/data/b7876b7f496677669644f3d1069d3121/country-and-continent-codes-list-csv_csv.csv)


### Paso 1 - Transformación de datos 
1. Población por país 
* Cargamos la información de la tabla 1 
* Se modifica el tipo de dato de la Columna Population (2020) a número entero 
* Se modifican las columnas Fert. Rate y Med. Age a tipo texto  
* Se crea una nueva columna con el nombre pop_per_millon [Population (2020)"]/1000000 
* Se cambia el tipo de dato de pop_per_millon a tipo decimal 
2. Covid 
* Cargamos la información  
* Se realice una combinación (merge) con la tabla población por país a través del campo común Country. Esta será de tipo inner. 
* Se expande el campo pop_per_millon 
* Ahora crearemos nuevas columnas para los siguientes indicadores 
<br />
confirmed_millon: [Cumulative_cases]/[pop_per_millon]
<br />

death_millon: [Cumulative_deaths]/[pop_per_millon]
<br />
death_rate: if [New_cases]=0 then 0 else [New_deaths]/[New_cases]
<br />
% Rate by Million: if [confirmed_millon]=0 then 0 else [death_millon]/[confirmed_millon] 
<br />

### Relaciones de la información  
Revisar que exista relación entre la tabla COVID y Country-continente por el campo country code de dos dígitos. Si tienen algún inconveniente con una relación varios vs varios, es necesario asegurarse que el Country code de dos dígitos de la tabla Country-Continente tenga valores únicos. Esto lo puede hacer seleccionado la columna referente a los dos códigos del país y aplicando eliminar duplicados .
### Cálculos requeridos en DAX 
Los siguientes ejemplos se hacen con base en que la consulta se llama 'WHO-COVID':

* .Confirmed = sum('WHO-COVID'[New_cases]) 
* .Deaths = sum('WHO-COVID'[New_Deaths]) 
* .%Mortality Rate = DIVIDE( [.Deaths],[.Confirmed]) 

* PD Confirmed = CALCULATE(sum('WHO-COVID'[New_cases]),PREVIOUSDAY('WHOCOVID'[Date_reported])) 
* PD Deaths = CALCULATE(sum('WHO-COVID'[New_Deaths]),PREVIOUSDAY('WHO-COVID'[date_reporte]))  
* % Groth Conf. = DIVIDE([.Confirmed]-[PD Confirmed],[PD Confirmed])  
* % Growth Death. = DIVIDE([.Deaths]-[PD Deaths],[PD Deaths]) 
* PD %Mortality Rate = DIVIDE([PD Deaths],[PD Confirmed]) 
* Dif. %Mortality Rate = [.%Mortality Rate] - [PD %Mortality Rate] 

### Visualización
![](https://raw.githubusercontent.com/here4data/visualizacion/main/covid%20dash.png)
1.  Creamos do objetos visuales tipo tarjeta con la información de 
cumulative_confirmed   
2.  Creamos do objetos visuales tipo tarjeta con la información de cumulative_death
3.  Creamos objetos visuales tipo tarjeta para confirmed  
4.  Creamos objetos visuales tipo tarjeta para deaths 
5.  Creamos un objeto tipo filtro con la información de Continente 
6.  Creamos objetos visuales tipo tarjeta para sub-region 
7.  Creamos un objeto visual de mapa , usamos como localización Country, tamaño Confirmed by Million y tool tips Death by Million, %Rate by Million 
8. Creamos un objeto visual tipo dispersión, en la leyenda colocamos el Country, en el eje X Confirmed, en el eje Y Deaths y en tamaño Confirmed by Million 
9. Creamos un objeto de tipo treemap, en Grupo añadimos Country y en valores % Mortality Rate 
10. Creamos un objeto tipo tabla donde incluimos los campos en el siguiente orden Country, Confirmed , % Growth Conf., Deaths % Growth DEadths,  % Mortality Rate, % Growth Mortality  
11. Se arrastra el campo day 
12. Se crea una caja de texto que describa “Cases:” 
13. Se crea una caja de texto que describa “Total Cases:” 
14. Se crea un filtro en toda la página usando el campo date_reported , del tipo Relative date, in the last 1 day  