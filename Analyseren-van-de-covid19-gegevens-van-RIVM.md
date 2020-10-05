Gebruikmakend van de voorbereiding die hier beschreven is: https://github.com/DinkydauSet/DinkydauSet/wiki/Analyzing-covid19-data-with-SQL

Laten we berekeningen doen.

### Sterftepercentage

Sinds ergens begin juni is RIVM overgestapt van dianose op basis van symptomen naar diagnose op basis van PCR-tests. Het is me niet duidelijk wanneer dat precies gebeurd is. Daarom ga ik voor de zekerheid uit van 14 juni. (Moest zijn 12 juni, zie: https://youtu.be/pngCG-8hEII?t=136 .)

Dit laat zien wat het verschil is in stertepercentage vòòr en ná 14 juni 2020:

![image](https://user-images.githubusercontent.com/29734312/94998211-6ca3f700-05b0-11eb-8a07-bf2fdc086599.png)

<details>

<summary>Query</summary>

```sql
with voor28juni as (
	with q as(
		select
			c.agegroup
			,sum(
				case c.deceased
					when 'Yes' then 1
					else 0
				end
			) as deceased
			,count(*) cases
		from
			data.casus_landelijk c
		where
			c.date_statistics < '2020-06-14'
		group by
			c.agegroup
	)
	
	select
		q.*
		,deceased::double precision / cases as mortality
	from
		q
	order by
		q.agegroup
)

,na28juni as (
	with q as(
		select
			c.agegroup
			,sum(
				case c.deceased
					when 'Yes' then 1
					else 0
				end
			) as deceased
			,count(*) cases
		from
			data.casus_landelijk c
		where
			c.date_statistics >= '2020-06-14'
			and c.date_statistics < (c.date_file - interval '4 weeks')
		group by
			c.agegroup
	)
	
	select
		q.*
		,deceased::double precision / cases as mortality
	from
		q
	order by
		q.agegroup
)

select
	v.agegroup
	,v.deceased as deceased_before
	,v.cases as cases_before
	,v.mortality as mortality_before
	,n.deceased as deceased_after
	,n.cases as cases_after
	,n.mortality as mortality_after
	,(
		case
			when v.mortality = 0 then null
			else v.mortality / n.mortality
		end
	) as "× less deadly"
from
	voor28juni v
	full outer join na28juni n on v.agegroup = n.agegroup
where
	v.agegroup not in ('<50', 'Unknown')
```

</details>

Daarbij heb ik gevallen van de afgelopen 4 weken niet meegeteld, omdat het nog niet duidelijk is van die gevallen of er nog meer mensen overlijden. Hoe meer weken je niet meetelt, hoe betrouwbaarder het resultaat, maar hoe minder gegevens er over blijven en dus weer hoe onbetrouwbaarder het resultaat.

### Tijd tussen positieve tests en overlijden

Om een beeld te krijgen hoe veel tijd er zit tussen positieve tests en overlijden, en te kunnen bepalen wat een goed aantal weken is om nog niet mee te tellen:

![image](https://user-images.githubusercontent.com/29734312/94999187-15098980-05b8-11eb-814d-2b2e2de15cc6.png)

<details>

<summary>Query</summary>

```sql
with met_dagen_tot_overlijden as (
	select
		c.*
		,k.date_actual - c.date_statistics as dagen_tot_overlijden
	from
		data.casus_landelijk c
		join hulpdata.kalender k on (
			k.yearweek_iso = c.week_of_death::int
			and (
				case
					when (c."index" / 2) * 2 = c."index" --even index
					then k.day_name = 'Wednesday'
					else k.day_name = 'Thursday'
				end
			)
		)
	where
		c.deceased = 'Yes'
)

select
	m.agegroup
	,count(*) as aantal_overledenen
	,avg(m.dagen_tot_overlijden) as gem_dagen_tot_overlijden
	,percentile_disc(0.90) within group (order by m.dagen_tot_overlijden) as "90pct_max"
from
	met_dagen_tot_overlijden m
where
	m.date_statistics < (m.date_file - interval '4 weeks')
	and m.agegroup not in ('<50', 'Unknown')
group by
	m.agegroup
```

</details>

Deze berekening heb ik geprobeerd met verschillende aantallen weken. De kolom 90pct_max betekent dat 90% van de overledenen binnen dat aantal dagen overleed.

Omdat de datum van overlijden alleen per week wordt vermeldt gebruik ik de woensdag van de week in 50% van de gevallen en de donderdag in de andere 50%. Dit moeilijke gedoe is helaas nodig wegens de onnauwkeurigheid van de gegevens.

Omdat er sinds 14 juni weinig mensen zijn overleden heb ik hier ook gegevens van vòòr 14 juni meegeteld. Anders blijft er te weinig over. Omdat deze berekening alleen gaat over het aantal doden en doden eerst ernstig ziek zijn geweest schat ik in dat het overgrote deel in de gegevens is opgenomen en dat de gegevens daarmee representatief zijn.

### Een kalendertabel

Daarbij komt een kalendertabel van pas. Ik heb de mijne gebaseerd op deze kalendertabel: https://medium.com/@duffn/creating-a-date-dimension-table-in-postgresql-af3f8e2941ac

De kalendertabel die ik gebruik kan worden gegenereerd met:

<details>

<summary>SQL</summary>

```sql
create schema if not exists hulpdata;

set schema 'hulpdata';

DROP TABLE if exists kalender;

CREATE TABLE kalender
(
  date_dim_id              INT NOT NULL,
  date_actual              DATE NOT NULL,
  epoch                    BIGINT NOT NULL,
  day_suffix               Text NOT NULL,
  day_name                 Text NOT NULL,
  day_of_week              INT NOT NULL,
  day_of_month             INT NOT NULL,
  day_of_quarter           INT NOT NULL,
  day_of_year              INT NOT NULL,
  week_of_month            INT NOT NULL,
  week_of_year             INT NOT NULL,
  week_of_year_iso         Text NOT NULL,
  month_actual             INT NOT NULL,
  month_name               Text NOT NULL,
  month_name_abbreviated   Text NOT NULL,
  quarter_actual           INT NOT NULL,
  quarter_name             Text NOT NULL,
  year_actual              INT NOT NULL,
  first_day_of_week        DATE NOT NULL,
  last_day_of_week         DATE NOT NULL,
  first_day_of_month       DATE NOT NULL,
  last_day_of_month        DATE NOT NULL,
  first_day_of_quarter     DATE NOT NULL,
  last_day_of_quarter      DATE NOT NULL,
  first_day_of_year        DATE NOT NULL,
  last_day_of_year         DATE NOT NULL,
  yyyymm                   int NOT NULL,
  yyyymmdd                 int NOT NULL,
  yearweek_iso             int not null,
  weekend_indr             BOOLEAN NOT NULL
);

ALTER TABLE kalender ADD CONSTRAINT d_date_date_dim_id_pk PRIMARY KEY (date_dim_id);

CREATE INDEX d_date_date_actual_idx
  ON kalender(date_actual);

COMMIT;

INSERT INTO kalender
SELECT TO_CHAR(datum, 'yyyymmdd')::INT AS date_dim_id,
       datum AS date_actual,
       EXTRACT(EPOCH FROM datum) AS epoch,
       trim(TO_CHAR(datum, 'fmDDth')) AS day_suffix,
       trim(TO_CHAR(datum, 'Day')) AS day_name,
       EXTRACT(ISODOW FROM datum) AS day_of_week,
       EXTRACT(DAY FROM datum) AS day_of_month,
       datum - DATE_TRUNC('quarter', datum)::DATE + 1 AS day_of_quarter,
       EXTRACT(DOY FROM datum) AS day_of_year,
       TO_CHAR(datum, 'W')::INT AS week_of_month,
       EXTRACT(WEEK FROM datum) AS week_of_year,
       trim(EXTRACT(ISOYEAR FROM datum) || TO_CHAR(datum, '"-W"IW-') || EXTRACT(ISODOW FROM datum)) AS week_of_year_iso,
       EXTRACT(MONTH FROM datum) AS month_actual,
       trim(TO_CHAR(datum, 'Month')) AS month_name,
       trim(TO_CHAR(datum, 'Mon')) AS month_name_abbreviated,
       EXTRACT(QUARTER FROM datum) AS quarter_actual,
       trim(CASE
           WHEN EXTRACT(QUARTER FROM datum) = 1 THEN 'First'
           WHEN EXTRACT(QUARTER FROM datum) = 2 THEN 'Second'
           WHEN EXTRACT(QUARTER FROM datum) = 3 THEN 'Third'
           WHEN EXTRACT(QUARTER FROM datum) = 4 THEN 'Fourth'
       END) AS quarter_name,
       EXTRACT(ISOYEAR FROM datum) AS year_actual,
       datum + (1 - EXTRACT(ISODOW FROM datum))::INT AS first_day_of_week,
       datum + (7 - EXTRACT(ISODOW FROM datum))::INT AS last_day_of_week,
       datum + (1 - EXTRACT(DAY FROM datum))::INT AS first_day_of_month,
       (DATE_TRUNC('MONTH', datum) + INTERVAL '1 MONTH - 1 day')::DATE AS last_day_of_month,
       DATE_TRUNC('quarter', datum)::DATE AS first_day_of_quarter,
       (DATE_TRUNC('quarter', datum) + INTERVAL '3 MONTH - 1 day')::DATE AS last_day_of_quarter,
       TO_DATE(EXTRACT(YEAR FROM datum) || '-01-01', 'YYYY-MM-DD') AS first_day_of_year,
       TO_DATE(EXTRACT(YEAR FROM datum) || '-12-31', 'YYYY-MM-DD') AS last_day_of_year,
       TO_CHAR(datum, 'yyyymm')::int AS yyyymm,
       TO_CHAR(datum, 'yyyymmdd')::int AS yyyymmdd,
	   (EXTRACT(ISOYEAR from datum) || TO_CHAR(datum, 'IW'))::int as yearweek_iso,
       CASE
           WHEN EXTRACT(ISODOW FROM datum) IN (6, 7) THEN TRUE
           ELSE FALSE
           END AS weekend_indr
FROM (SELECT '1970-01-01'::DATE + SEQUENCE.DAY AS datum
      FROM GENERATE_SERIES(0, 29219) AS SEQUENCE (DAY)
      GROUP BY SEQUENCE.DAY) DQ
ORDER BY 1;

COMMIT;
```

</details>

### Leeftijdscategorie van de sterfgevallen vergeleken met griep

Volgens Wikipedia is 90% van de sterfgevallen door griep 65 jaar of ouder. Is dat bij covid19 anders? Nee. Bij covid19 is het 92%.

<details>

<summary>Query</summary>

```sql
select
	--personen boven de 65 / totaal
	(
		count(*) filter (where c.agegroup > '60-69')
		+ (count(*) filter (where c.agegroup = '60-69')) / 2
	)::double precision
	/ count(*)
from
	data.casus_landelijk c
where
	c.deceased = 'Yes'
	and c.agegroup <> 'Unknown'
```

</details>

Omdat de leeftijd er niet precies bij staat ben ik ervan uit gegaan dat 50% van de personen in de leeftijdscategorie 60 - 69 ouder is dan 65 en 50% jonger.

### Verdere vragen

Ik heb nog veel vragen die ik zou willen beantwoorden zoals over de ernst van de ziekte maar met deze gegevens alleen kom ik niet veel verder.