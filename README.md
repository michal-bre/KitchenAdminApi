# Kitchen Admin API

מערכת Back Office לניהול עסק שמוכר מטבחים מוכנים אונליין.

## תיאור הפרויקט

באמצעות המערכת ניתן:
- לנהל לקוחות (לקוחות פעילים / לא פעילים, פרטי התקשרות).
- לנהל מוצרים (מטבחים, ארונות, כיורים וכו').
- לנהל הזמנות וסטטוס הזמנה.

## ישויות

1. **Customer**
2. **Product**
3. **Order**

## Endpoints עיקריים

### Customers

- GET `/api/customers` – שליפת רשימת לקוחות
- GET `/api/customers/{id}` – שליפת לקוח בודד
- POST `/api/customers` – הוספת לקוח
- PUT `/api/customers/{id}` – עדכון לקוח
- DELETE `/api/customers/{id}` – מחיקת לקוח
- GET `/api/customers/{id}/orders` – שליפת כל ההזמנות של לקוח

### Products

- GET `/api/products`
- GET `/api/products/{id}`
- POST `/api/products`
- PUT `/api/products/{id}`
- DELETE `/api/products/{id}`
- PUT `/api/products/{id}/availability` – עדכון זמינות (במלאי / לא במלאי)

### Orders

- GET `/api/orders`
- GET `/api/orders/{id}`
- POST `/api/orders`
- PUT `/api/orders/{id}`
- DELETE `/api/orders/{id}`
- PUT `/api/orders/{id}/status` – עדכון סטטוס הזמנה
