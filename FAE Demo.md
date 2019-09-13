# FAE Demo
The Fae Demo was implemented to give students an example of how a microservice can be implemented with the framework spring. The context of the demo is a little shop which allows products and orders to be created.

## REST-API
Products can be created with a POST on the URI "api.fae.archi-lab.io/shop-demo/products". A Product consists of a name, description and a price. All CRUD operations for products are implemented twice because one controller implements a level 3 REST-API and the other implements a level 2 API. The level 2 API can be accessed under "api.fae.archi-lab.io/shop-demo/level-2/products".

An order references a list of products and contains a name. The level 3 REST-API for orders is gererated by spring and allows products to be added to an order. Orders can be accessed under "api.fae.archi-lab/shop-demo/orders".

## Eventing
Whenever a product is CREATED, UPDATED or DELETED an event is triggered and sent to kafka as a message broker. The same event is consumed by the shop demo and saved into a repository called ProductEventInformation. A spring controller is automatically generated so that incoming events can be monitored on the REST-API under "api.fae.archi-lab.io/shop-demo/productEventInformations". This API exists only for monitoring purposes and does not implement business logic for the shop.
