Welcome to the SnackHub wiki!

# The business requirements

The snack bar is expanding, but it faces chaotic and confusing service issues due to the lack of an order control system. This can lead to delays, mistakes, and customer dissatisfaction. Having an order control system is essential to ensure efficient service and avoid problems such as lost orders and customer dissatisfaction.


- Clients domain
  - Create new clients;
  - Get a registered client by `Id` or by `CPF`;
- Products domain
  - Create, Update and Delete products;
  - Get a product by Id;
  - Get a `list of products` by `Category`;
  - Get a list containing all registered products;
- Order domain
  - Confirm a new order by passing a client identifier and registered products;
  - Cancel a non-accept(non-paid) order;
  - `Checkout/Pay` the order, creating a new `Kitchen Order`;
- Kitchen Order domain
  - Get a `list containing all registered Kitchen orders approved/created`;
  - Update the `Kitchen order state`;
