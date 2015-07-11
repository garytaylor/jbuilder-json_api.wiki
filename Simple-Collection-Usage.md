# Simple Collection Usage

Given an active record scope called @products (can also be non active record - see advanced section) which has name, price and slug (not visible) attributes :-

```ruby
json.json_api_collection @products do
  json.array! @products do |product|
    json.json_api_resource product do
      json.name product.name
      json.price product.price
    end
  end
end
```

The inner block is mostly just standard jbuilder code, the only things extra we have added here are:

1. the surrounding block :-

```ruby
json.json_api_collection @products do
  <<normal jbuilder code>>
end
```

2. The inner block around the "resource" to identify it as the resource.

```ruby
json.json_api_resource product do
  <<generate your resource data here>>
end
```

This will output something like this :-

```json
{
    "data": [
        {
            "id": 1,
            "type": "products",
            "attributes": {
                "name": "My Product",
                "price": 5.99
            }
        },
        {
            "id": 2,
            "type": "products",
            "attributes": {
                "name": "My Other Product",
                "price": 5.99
            }
        }
    ],
    "errors": [],
    "meta": {}
}

```

This is the json-api format at its simplest.  No links, no associated data etc....