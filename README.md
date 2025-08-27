# Домашнее задание №10 - `Александра Бужор`

<img width="1391" height="986" alt="image" src="https://github.com/user-attachments/assets/0a14f74c-aef9-4fd4-a68c-1789d6f78a95" />
<img width="1385" height="979" alt="image" src="https://github.com/user-attachments/assets/f9bf0aa7-e45a-412a-9841-053a847a5171" />
<img width="1385" height="980" alt="image" src="https://github.com/user-attachments/assets/42c996c2-5d1c-4b2a-aa9b-86a13f209cf9" />
<img width="1384" height="990" alt="image" src="https://github.com/user-attachments/assets/c4871e27-a7ac-4bf3-ac1d-76d034e88b19" />

Предусловие - ремарка: Тела запросов привожу исходя из документации, по факту ответы отличаются, как, например, в запросе по обновлению пользователя в пункте 1 запрос **PUT** `/api/users/<id>`
---

### 1. Эндпоинты для ресурса `Users`

#### **Получить список пользователей (с пагинацией)**
*   **GET** `/api/users?page=<number>`
    *   Пример: `GET /api/users?page=2`
<img width="717" height="899" alt="image" src="https://github.com/user-attachments/assets/eb1f598e-b330-48a7-b556-00ce67da6dc4" />

#### **Получить одного пользователя по ID**
*   **GET** `/api/users/<id>`
    *   Пример (успех): `GET /api/users/2`
    *   Пример (не найдено): `GET /api/users/23`
<img width="724" height="279" alt="image" src="https://github.com/user-attachments/assets/7b38e68d-afd3-40c5-96ba-01f06d5469da" />
<img width="315" height="155" alt="image" src="https://github.com/user-attachments/assets/cf2a0a28-45f5-4d48-975a-08b48d8ed608" />

#### **Создать нового пользователя**
*   **POST** `/api/users`
    *   **Тело запроса (JSON):**
        ```json
        {
            "name": "morpheus",
            "job": "leader"
        }
        ```
<img width="302" height="129" alt="image" src="https://github.com/user-attachments/assets/9654db45-8e9c-4249-8cf1-a2884e11a8c6" />

#### **Обновить пользователя (полное обновление - PUT)**
*   **PUT** `/api/users/<id>`
    *   **Тело запроса (JSON):**
        ```json
        {
            "name": "morpheus",
            "job": "zion resident"
        }
        ```
<img width="733" height="284" alt="image" src="https://github.com/user-attachments/assets/8c20f07a-30a2-4fa5-bbb0-451d9de4a773" />

#### **Обновить пользователя (частичное обновление - PATCH)**
*   **PATCH** `/api/users/<id>`
    *   **Тело запроса (JSON):**
        ```json
        {
            "name": "morpheus",
            "job": "zion resident"
        }
        ```
<img width="720" height="888" alt="image" src="https://github.com/user-attachments/assets/9520ee4a-a539-4b49-8088-fe60af071657" />

#### **Удалить пользователя по ID**
*   **DELETE** `/api/users/<id>`
    *   Пример: `DELETE /api/users/2`
<img width="600" height="189" alt="image" src="https://github.com/user-attachments/assets/5c233acb-cb7f-4147-ba34-cc23ee0850b9" />

---

### 2. Эндпоинты для ресурса `Resources` (другие сущности, например, цвета)

#### **Получить список ресурсов**
*   **GET** `/api/unknown`
    *   Поддерживает пагинацию: `GET /api/unknown?page=2`
<img width="767" height="900" alt="image" src="https://github.com/user-attachments/assets/d67fc6a8-5d9e-47e3-9a56-9b6c10a91e69" />

#### **Получить один ресурс по ID**
*   **GET** `/api/unknown/<id>`
    *   Пример (успех): `GET /api/unknown/2`
    *   Пример (не найдено): `GET /api/unknown/23`
<img width="755" height="298" alt="image" src="https://github.com/user-attachments/assets/8baf765c-345c-499c-ad34-7b5b56af7041" />
<img width="341" height="172" alt="image" src="https://github.com/user-attachments/assets/0b38cd33-c297-4e5a-a8b2-f89d7d7cdfab" />

---

### 3. Эндпоинты для `Register` (Регистрация)

#### **Успешная регистрация**
*   **POST** `/api/register`
    *   **Тело запроса (JSON):**
        ```json
        {
            "email": "eve.holt@reqres.in",
            "password": "pistol"
        }
        ```
<img width="235" height="91" alt="image" src="https://github.com/user-attachments/assets/918d562e-bce6-4e05-9b84-f7afea0fb34e" />

#### **Неуспешная регистрация (с ошибкой)**
*   **POST** `/api/register`
    *   **Тело запроса (JSON, которое вызовет ошибку):**
        ```json
        {
            "email": "sydney@fife"
        }
        ```
<img width="234" height="68" alt="image" src="https://github.com/user-attachments/assets/7827e1c5-a813-4928-a5f3-0114ed61833f" />

---

### 4. Эндпоинты для `Login` (Аутентификация)

#### **Успешный логин**
*   **POST** `/api/login`
    *   **Тело запроса (JSON):**
        ```json
        {
            "email": "eve.holt@reqres.in",
            "password": "pistol"
        }
        ```
<img width="232" height="73" alt="image" src="https://github.com/user-attachments/assets/6bae0e9f-86a2-4efe-8e60-f993b8cab9e8" />

#### **Неуспешный логин (с ошибкой)**
*   **POST** `/api/login`
    *   **Тело запроса (JSON, которое вызовет ошибку):**
        ```json
        {
            "email": "peter@klaven"
        }
        ```
<img width="243" height="77" alt="image" src="https://github.com/user-attachments/assets/d884a6b4-6b83-4f54-b863-8215336b2c1e" />

---

### 5. Эндпоинты с задержкой ответа (Delayed Response)

#### **Получить список пользователей с задержкой**
*   **GET** `/api/users?delay=<seconds>`
    *   Пример (задержка 3 секунды): `GET /api/users?delay=3`
<img width="570" height="648" alt="image" src="https://github.com/user-attachments/assets/9571d4b9-5afc-43f0-bd0b-0a5faad31c78" />
