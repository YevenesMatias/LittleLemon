Little Lemon Back-End Capstone Project - API Endpoints para probar en Insomnia:

1. Página principal HTML estática:
GET http://127.0.0.1:8000/restaurant/

2. Registro y Autenticación de Usuarios (Djoser / DRF Token):
POST http://127.0.0.1:8000/auth/users/
POST http://127.0.0.1:8000/auth/token/login/
POST http://127.0.0.1:8000/restaurant/api-token-auth/

3. API de Menú (CRUD):
GET / POST http://127.0.0.1:8000/restaurant/menu/
GET / PUT / DELETE http://127.0.0.1:8000/restaurant/menu/<id>

4. API de Reserva de Mesas (Requiere cabecera Authorization: Token <tu_token>):
GET / POST http://127.0.0.1:8000/restaurant/booking/tables/
GET / PUT / DELETE http://127.0.0.1:8000/restaurant/booking/tables/<id>/
