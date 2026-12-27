# Описание таблиц и полей базы данных Old_records

---

### 1. `products` — продукты

Карточки товаров.

| Поле | Тип | Ограничения | Описание |
|---|---|---|---|
| `id` | `SERIAL` | `PRIMARY KEY` | Идентификатор товара |
| `sku` | `VARCHAR(20)` | `NOT NULL`, `UNIQUE` | Артикул товара, например `VNL-000001` |
| `title` | `VARCHAR(300)` | `NOT NULL` | Название альбома |
| `category_id` | `INT` | `NOT NULL`, `FK → categories(id)` | Тип носителя |
| `manufacturer_id` | `INT` | `FK → manufacturers(id)` | Лейбл / завод-изготовитель |
| `artist_id` | `INT` | `FK → artists(id)` | Исполнитель |
| `genre_id` | `INT` | `FK → genres(id)` | Жанр |
| `release_year` | `SMALLINT` | `CHECK (1900 … текущий год)` | Год выпуска |
| `condition` | `VARCHAR(20)` | `NOT NULL`, `DEFAULT 'new'`, `CHECK IN ('new','used_mint','used_good','used_poor')` | Состояние экземпляра |
| `description` | `TEXT` | — | Описание товара |
| `stock_quantity` | `INT` | `NOT NULL`, `DEFAULT 0`, `CHECK (>= 0)` | Остаток на складе |
| `created_at` | `TIMESTAMP` | `NOT NULL`, `DEFAULT NOW()` | Когда товар добавлен |

---

### 2. `categories` — категории продуктов

Справочник типов носителей.

| Поле | Тип | Ограничения | Описание |
|---|---|---|---|
| `id` | `SERIAL` | `PRIMARY KEY` | Идентификатор категории |
| `name` | `VARCHAR(100)` | `NOT NULL`, `UNIQUE` | Название категории |
| `description` | `TEXT` | — | Описание категории |

---

### 3. `prices` — цены

История цен товара.

| Поле | Тип | Ограничения | Описание |
|---|---|---|---|
| `id` | `SERIAL` | `PRIMARY KEY` | Идентификатор записи |
| `product_id` | `INT` | `NOT NULL`, `FK → products(id)`, `ON DELETE CASCADE` | Товар |
| `price` | `NUMERIC(10,2)` | `NOT NULL`, `CHECK (>= 0)` | Цена |
| `currency` | `CHAR(3)` | `NOT NULL`, `DEFAULT 'RUB'` | Валюта |
| `valid_from` | `TIMESTAMP` | `NOT NULL`, `DEFAULT NOW()` | С какого момента действует цена |
| `valid_to` | `TIMESTAMP` | `CHECK (NULL или > valid_from)` | По какой момент; `NULL` = текущая цена |
| `created_at` | `TIMESTAMP` | `NOT NULL`, `DEFAULT NOW()` | Когда запись создана |

---

### 4. `suppliers` — поставщики

Оптовые поставщики.

| Поле | Тип | Ограничения | Описание |
|---|---|---|---|
| `id` | `SERIAL` | `PRIMARY KEY` | Идентификатор поставщика |
| `name` | `VARCHAR(200)` | `NOT NULL` | Название поставщика |
| `contact_person` | `VARCHAR(200)` | — | Контактное лицо |
| `phone` | `VARCHAR(30)` | — | Телефон |
| `email` | `VARCHAR(150)` | — | Email |
| `address` | `TEXT` | — | Адрес |
| `created_at` | `TIMESTAMP` | `NOT NULL`, `DEFAULT NOW()` | Когда запись добавлена |

---

### 5. `manufacturers` — производители

Производители носителей.

| Поле | Тип | Ограничения | Описание |
|---|---|---|---|
| `id` | `SERIAL` | `PRIMARY KEY` | Идентификатор производителя |
| `name` | `VARCHAR(200)` | `NOT NULL` | Имя изготовителя (например, лейбл) |
| `country` | `VARCHAR(100)` | — | Страна |
| `website` | `VARCHAR(255)` | — | Сайт |
| `created_at` | `TIMESTAMP` | `NOT NULL`, `DEFAULT NOW()` | Когда запись добавлена |

---

### 6. `customers` — покупатели

Зарегистрированные покупатели магазина.

| Поле | Тип | Ограничения | Описание |
|---|---|---|---|
| `id` | `SERIAL` | `PRIMARY KEY` | Идентификатор покупателя |
| `first_name` | `VARCHAR(100)` | `NOT NULL` | Имя |
| `last_name` | `VARCHAR(100)` | `NOT NULL` | Фамилия |
| `email` | `VARCHAR(150)` | `NOT NULL`, `UNIQUE` | Email |
| `phone` | `VARCHAR(30)` | — | Телефон |
| `birth_date` | `DATE` | — | Дата рождения |
| `is_subscribed` | `BOOLEAN` | `NOT NULL`, `DEFAULT FALSE` | Подписан на рассылку |
| `created_at` | `TIMESTAMP` | `NOT NULL`, `DEFAULT NOW()` | Когда зарегистрирован |

---

### 7. `purchases` — покупки

Заказы покупателей.

| Поле | Тип | Ограничения | Описание |
|---|---|---|---|
| `id` | `SERIAL` | `PRIMARY KEY` | Идентификатор покупки |
| `customer_id` | `INT` | `NOT NULL`, `FK → customers(id)` | Покупатель |
| `purchase_date` | `TIMESTAMP` | `NOT NULL`, `DEFAULT NOW()` | Дата и время покупки |
| `status` | `VARCHAR(20)` | `NOT NULL`, `DEFAULT 'new'`, `CHECK IN ('new','paid','shipped','delivered','cancelled')` | Статус заказа |
| `delivery_address` | `TEXT` | — | Адрес доставки |
| `total_amount` | `NUMERIC(12,2)` | `NOT NULL`, `DEFAULT 0`, `CHECK (>= 0)` | Сумма заказа |
| `created_at` | `TIMESTAMP` | `NOT NULL`, `DEFAULT NOW()` | Когда запись создана |

---

### 8. `artists` — исполнители

Справочник исполнителей и групп.

| Поле | Тип | Ограничения | Описание |
|---|---|---|---|
| `id` | `SERIAL` | `PRIMARY KEY` | Идентификатор исполнителя |
| `name` | `VARCHAR(200)` | `NOT NULL` | Имя / название группы |
| `country` | `VARCHAR(100)` | — | Страна |

---

### 9. `genres` — жанры

Справочник музыкальных жанров.

| Поле | Тип | Ограничения | Описание |
|---|---|---|---|
| `id` | `SERIAL` | `PRIMARY KEY` | Идентификатор жанра |
| `name` | `VARCHAR(100)` | `NOT NULL`, `UNIQUE` | Название жанра |

---

### 10. `product_suppliers` — товар-to-поставщик

Закупочные цены и сроки доставки по каждому поставщику.

| Поле | Тип | Ограничения | Описание |
|---|---|---|---|
| `id` | `SERIAL` | `PRIMARY KEY` | Идентификатор записи |
| `product_id` | `INT` | `NOT NULL`, `FK → products(id)`, `ON DELETE CASCADE` | Товар |
| `supplier_id` | `INT` | `NOT NULL`, `FK → suppliers(id)`, `ON DELETE CASCADE` | Поставщик |
| `supplier_price` | `NUMERIC(10,2)` | `NOT NULL`, `CHECK (>= 0)` | Закупочная цена |
| `delivery_days` | `SMALLINT` | `CHECK (>= 0)` | Срок поставки в днях |

---

### 11. `purchase_items` — позиции покупки

Детализация заказа.

| Поле | Тип | Ограничения | Описание |
|---|---|---|---|
| `id` | `SERIAL` | `PRIMARY KEY` | Идентификатор позиции |
| `purchase_id` | `INT` | `NOT NULL`, `FK → purchases(id)`, `ON DELETE CASCADE` | Заказ |
| `product_id` | `INT` | `NOT NULL`, `FK → products(id)` | Товар |
| `quantity` | `INT` | `NOT NULL`, `CHECK (> 0)` | Количество |
| `unit_price` | `NUMERIC(10,2)` | `NOT NULL`, `CHECK (>= 0)` | Цена на момент покупки (снимок) |
| `discount` | `NUMERIC(10,2)` | `NOT NULL`, `DEFAULT 0`, `CHECK (>= 0)` | Скидка на позицию |


## Примеры бизнес-задач, которые решает база

Спроектированная база данных может решать следующие бизнес-задачи:
1. Найти все товары, которые ни разу не продавались. Полезно для определения, какие позиции включить в скидочный лист или снять с продажи.
2. Найти самый продаваемый товар в каждой категории носителей.
3. Выявить поставщиков, у которых закупочная цена выше средней по товару, чтобы со временем перестать закупать товары у них.
4. Рассчитать прибыль по категориям товаров для прогнозирования выручки и издержек в следующем году.
