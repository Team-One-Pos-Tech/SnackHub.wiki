
First of all, the system should have a client to be used. It could be an anonymous one if you wish.
Bellow, we have a curl command that will create a user named: `Anonymous Client` with a [valid brazilian CPF generated at](https://www.4devs.com.br/gerador_de_cpf),

### Creating a new user

```shell
curl -X 'POST' \
  'http://localhost:5000/api/Client/v1' \
  -H 'accept: text/plain' \
  -H 'Content-Type: application/json' \
  -d '{
  "name": "Anonymous Client",
  "cpf": "10097159093"
}'
```

As a response, you should have a return similar to this:
```json
{"id":"e46569a7-635b-4d05-b488-fa92d9f9fc41","notifications":[],"isValid":true}
```

### Verifying clients

At this moment, you can verify client by using one of those endpoints bellow:

<details>

#### Get client by Id

```shell
curl -X 'GET' \
  'http://localhost:5000/api/Client/v1/{client-id}' \
  -H 'accept: text/plain'
```

#### Get client by CPF
```shell
curl -X 'GET' \
  'http://localhost:5000/api/Client/v1/{client-cpf}' \
  -H 'accept: text/plain'
```

</details>

### Adding products

To allow the client to submit an `Order`, we need to have products available at the system.<br>
At this moment, we have possibility to enter some product categories, they are:

  - Snack = 0;
  - SupportDish = 1;
  - Drink = 2;
  - Dessert = 3;

We can do that by executing a `POST` request at `api/Product/v1` endpoint. So, supposing a situation to add a snack and a drink, we have to send two requests, like the example bellow:

#### Snack
```shell
curl -X 'POST' \
  'http://localhost:5000/api/Product/v1' \
  -H 'accept: text/plain' \
  -H 'Content-Type: application/json' \
  -d '{
  "name": "X-Tudo",
  "category": 0,
  "price": 14.5,
  "description": "Delicious Brazilian sandwich"
}'
```

#### Drink
