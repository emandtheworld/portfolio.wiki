
---

<details>
<summary>🗂 SQL tasks (Sakila Database)</summary>

<br>

<details>
<summary>📽️ 1. list all 'pg' films with rental rate &lt; 3</summary>

`select`<br>
`    title,`<br>
`    rating`<br>
`    rental_rate`<br>
`from sakila.film as f`<br>
`join sakila.film_category as fc on f.film_id = fc.film_id`<br>
`join sakila.category as c on fc.category_id = c.category_id`<br>
`where rating = 'pg' and rental_rate < 3`<br>
`order by title;`

</details>

---

<details>
<summary>👩‍💼 2. staff who handled more than 100 rentals</summary>

`select`<br>
`    first_name,`<br>
`    last_name,`<br>
`    count(r.rental_id) as nr_of_rentals,`<br>
`    s.staff_id`<br>
`from sakila.staff as s`<br>
`join sakila.rental as r on s.staff_id = r.staff_id`<br>
`group by s.staff_id, first_name, last_name`<br>
`having nr_of_rentals > 100;`

</details>

---

<details>
<summary>🎭 3. actors in more than 20 films</summary>

`select`<br>
`    first_name,`<br>
`    last_name,`<br>
`    count(distinct f.film_id) as nr_of_films`<br>
`from sakila.actor as a`<br>
`join sakila.film_actor as fa on a.actor_id = fa.actor_id`<br>
`join sakila.film as f on fa.film_id = f.film_id`<br>
`group by first_name, last_name`<br>
`having nr_of_films > 20`<br>
`order by nr_of_films desc;`

</details>

---

<details>
<summary>🏪 4. active customers by store</summary>

`select`<br>
`    s.store_id,`<br>
`    count(distinct c.customer_id) as nr_active_csts,`<br>
`    a.address`<br>
`from sakila.store as s`<br>
`join sakila.customer as c on s.store_id = c.store_id`<br>
`join sakila.address as a on s.address_id = a.address_id`<br>
`where c.active = 1`<br>
`group by s.store_id, a.address;`

</details>

---

<details>
<summary>🌍 5. payments by country and total spending</summary>

`select`<br>
`    p.payment_id,`<br>
`    cy.country,`<br>
`    p.amount,`<br>
`    (`<br>
`        select sum(amount)`<br>
`        from sakila.payment as pp`<br>
`        join sakila.customer as cc on pp.customer_id = cc.customer_id`<br>
`        join sakila.address as aa on cc.address_id = aa.address_id`<br>
`        join sakila.city as ctt on aa.city_id = ctt.city_id`<br>
`        join sakila.country as cyy on ctt.country_id = cyy.country_id`<br>
`        where cy.country = cyy.country`<br>
`    ) as total_spent_in_country`<br>
`from sakila.payment as p`<br>
`join sakila.customer as c on p.customer_id = c.customer_id`<br>
`join sakila.address as a on c.address_id = a.address_id`<br>
`join sakila.city as ct on a.city_id = ct.city_id`<br>
`join sakila.country as cy on ct.country_id = cy.country_id`<br>
`order by payment_id;`

</details>

---

<details>
<summary>👁️ 6. create a view: film info with rental stats</summary>

`create view sakila.film_info_homework as`<br>
`select`<br>
`    f.title,`<br>
`    c.name as category,`<br>
`    f.rental_rate,`<br>
`    count(distinct r.rental_id) as nr_of_times_rented`<br>
`from sakila.film as f`<br>
`join sakila.film_category as fc on f.film_id = fc.film_id`<br>
`join sakila.category as c on fc.category_id = c.category_id`<br>
`join sakila.inventory as i on f.film_id = i.film_id`<br>
`join sakila.rental as r on i.inventory_id = r.inventory_id`<br>
`group by f.title, c.name, f.rental_rate;`

</details>

</details>
