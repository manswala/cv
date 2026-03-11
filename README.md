Analyse des abonnés (Subscribers)
1. Nombre total d’abonnés
SELECT COUNT(*) AS total_subscribers
FROM Subscribers;
2. Abonnés actifs
SELECT COUNT(*) 
FROM Subscribers
WHERE status = 'ACTIVE';
3. Abonnés par province
SELECT province, COUNT(*) AS total
FROM Subscribers
GROUP BY province;
4. Nouveaux abonnés par mois
SELECT DATE_TRUNC('month', activation_date) AS month,
COUNT(*) AS new_subscribers
FROM Subscribers
GROUP BY month
ORDER BY month;
5. Abonnés activés aujourd’hui
SELECT *
FROM Subscribers
WHERE activation_date = CURRENT_DATE;
2️⃣ Analyse SIM
6. Nombre de SIM vendues
SELECT COUNT(*) FROM SIM_Cards;
7. SIM non activées
SELECT *
FROM SIM_Cards
WHERE activation_date IS NULL;
8. SIM activées par jour
SELECT activation_date, COUNT(*)
FROM SIM_Cards
GROUP BY activation_date;
9. SIM par province
SELECT s.province, COUNT(sim_id)
FROM SIM_Cards sc
JOIN Subscribers s
ON sc.subscriber_id = s.subscriber_id
GROUP BY s.province;
 Analyse recharge
10. Total recharge
SELECT SUM(recharge_amount)
FROM Recharge;
11. Recharge moyenne
SELECT AVG(recharge_amount)
FROM Recharge;
12. Recharge par mois
SELECT DATE_TRUNC('month', recharge_date),
SUM(recharge_amount)
FROM Recharge
GROUP BY 1;
