/* Numero utenti per lingua */
SELECT
    country,
    COUNT(DISTINCT user_uuid) AS numero_utenti
FROM
    "Food_data_Final_Project"
GROUP BY
    country;
/* Ricetta preferita per paese */
WITH RecipeCounts AS (
    SELECT
        country,
        recipe_id,
        COUNT(*) AS count,
        ROW_NUMBER() OVER(PARTITION BY country ORDER BY COUNT(*) DESC) AS rn
    FROM
        "Food_data_Final_Project"
    GROUP BY
        country,
        recipe_id
)
SELECT
    country,
    recipe_id AS ricetta_preferita
FROM
    RecipeCounts
WHERE
    rn = 1;
/* Categoria preferita per paese */
WITH CategoryCounts AS (
    SELECT
        country,
        category,
        COUNT(*) AS count,
        ROW_NUMBER() OVER(PARTITION BY country ORDER BY COUNT(*) DESC) AS rn
    FROM
        "Food_data_Final_Project"
    GROUP BY
        country,
        category
)
SELECT
    country,
    category AS categoria_preferita
FROM
    CategoryCounts
WHERE
    rn = 1;
/* Rating medio per paese */
SELECT
    country,
    ROUND(AVG(stars), 2) AS rating_medio
FROM
    "Food_data_Final_Project"
GROUP BY
    country;
/* Categoria con più frequenza */
SELECT
    category,
    COUNT(*) AS frequenza
FROM
    "Food_data_Final_Project"
GROUP BY
    category
ORDER BY
    frequenza DESC;
/* Rating medio di ogni categoria */
SELECT
    category,
    ROUND(AVG(stars), 2) AS rating_medio
FROM
    "Food_data_Final_Project"
GROUP BY
    category
ORDER BY
    rating_medio DESC;
/* Skill level spread delle categorie (%) */
SELECT
    category,
    level,
    COUNT(*) AS conteggio,
    ROUND(COUNT() * 100.0 / SUM(COUNT()) OVER (PARTITION BY category), 2) AS percentuale
FROM
    "Food_data_Final_Project"
GROUP BY
    category,
    level
ORDER BY
    category,
    percentuale DESC;
/* Platform + categoria (%) */
SELECT
    category,
    platform,
    COUNT(*) AS conteggio,
    ROUND(COUNT() * 100.0 / SUM(COUNT()) OVER (PARTITION BY category), 2) AS percentuale
FROM
    "Food_data_Final_Project"
GROUP BY
    category,
    platform
ORDER BY
    category,
    percentuale DESC;
/* Ricetta preferita generale (top 10) */
SELECT
    recipe_id,
    COUNT(*) AS conteggio
FROM
    "Food_data_Final_Project"
GROUP BY
    recipe_id
ORDER BY
    conteggio DESC
LIMIT 10;
/* N.utenti per skill level recipes*/
SELECT
    level AS "Skill Level",
    COUNT(DISTINCT user_uuid) AS "N.Utenti"
FROM
    "Food_data_Final_Project"
GROUP BY
    level
ORDER BY
    "N.Utenti" DESC;
/* Distrubuzione Skill level per categoria */
SELECT
    category,
    level,
    COUNT(*) AS conteggio,
    ROUND(COUNT() * 100.0 / SUM(COUNT()) OVER (PARTITION BY category), 2) AS percentuale
FROM
    "Food_data_Final_Project"
GROUP BY
    category,
    level
ORDER BY
    category,
    percentuale DESC;
/* Distribuzione piattaforma per categoria */
SELECT
    category,
    platform,
    COUNT(*) AS conteggio,
    ROUND(COUNT() * 100.0 / SUM(COUNT()) OVER (PARTITION BY category), 2) AS percentuale
FROM
    "Food_data_Final_Project"
GROUP BY
    category,
    platform
ORDER BY
    category,
    percentuale DESC;
/* Numero di Ricette per Categoria */
SELECT
    category,
    COUNT(*) AS conteggio_ricette
FROM
    "Food_data_Final_Project"
GROUP BY
    category
ORDER BY
    conteggio_ricette DESC;
/* Rating Medio per Categoria */
SELECT
    category,
    ROUND(AVG(stars), 2) AS rating_medio
FROM
    "Food_data_Final_Project"
GROUP BY
    category
ORDER BY
    rating_medio DESC;
/* Distribuzione rating per skill level */
SELECT
    level,
    AVG(stars) AS media,
    PERCENTILE_CONT(0.25) WITHIN GROUP (ORDER BY stars) AS percentile_25,
    PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY stars) AS percentile_75
FROM
    "Food_data_Final_Project"
GROUP BY
    level
ORDER BY
    level;
/* N.ricette per skill level */
SELECT
    level,
    COUNT(*) AS conteggio
FROM
    "Food_data_Final_Project"
GROUP BY
    level
ORDER BY
    conteggio DESC;
/* Rating medio per skill level */
SELECT
    level,
    ROUND(AVG(stars), 2) AS rating_medio
FROM
    "Food_data_Final_Project"
GROUP BY
    level
ORDER BY
    rating_medio DESC;
/* Skill lvl per paese (%) */
SELECT
    level,
    country,
    COUNT(*) AS conteggio,
    ROUND(COUNT() * 100.0 / SUM(COUNT()) OVER (PARTITION BY level), 2) AS percentuale
FROM
    "Food_data_Final_Project"
GROUP BY
    level,
    country
ORDER BY
    level,
    percentuale DESC;
/* Skill lvl per piattaforma */
SELECT
    level,
    platform,
    COUNT(*) AS conteggio,
    ROUND(COUNT() * 100.0 / SUM(COUNT()) OVER (PARTITION BY level), 2) AS percentuale
FROM
    "Food_data_Final_Project"
GROUP BY
    level,
    platform
ORDER BY
    level,
    percentuale DESC;
/* Skill lvl per challenge */
SELECT
    level,
    challenge_id,
    COUNT(*) AS conteggio,
    ROUND(COUNT() * 100.0 / SUM(COUNT()) OVER (PARTITION BY level), 2) AS percentuale
FROM
    "Food_data_Final_Project"
GROUP BY
    level,
    challenge_id
ORDER BY
    level,
    percentuale DESC;
/* Skill lvl per Top chef -
	per ogni chef nella top 10, quale percentuale delle loro ricette
		è di livello "basic", "intermediate" o "advanced".*/
WITH TopChefs AS (
    SELECT
        chef_id
    FROM
        "Food_data_Final_Project"
    GROUP BY
        chef_id
    ORDER BY
        COUNT(*) DESC
    LIMIT 10
)
SELECT
    t1.level,
    t1.chef_id,
    COUNT(*) AS conteggio,
    ROUND(COUNT() * 100.0 / SUM(COUNT()) OVER (PARTITION BY t1.level), 2) AS percentuale
FROM
    "Food_data_Final_Project" t1
JOIN
    TopChefs t2 ON t1.chef_id = t2.chef_id
GROUP BY
    t1.level,
    t1.chef_id
ORDER BY
    t1.level,
    percentuale DESC;
/* Valutazione recensioni */
SELECT
    stars,
    COUNT(*) AS numero_recensioni
FROM
    "Food_data_Final_Project"
GROUP BY
    stars
ORDER BY
    stars;