# Simple Member Usage

Given an active record model as @product which has name, price and slug (not visible) attributes :-

```ruby
json.json_api_member @product do
  json.name @product.name
  json.price @product.price
end
```

The inner block is just standard jbuilder code, the only thing extra we have added here is the surrounding block :-

```ruby
json.json_api_member @product do
  <<normal jbuilder code>>
end
```

This will output something like this :-

```json
{
    "data": {
        "id": 1,
        "type": "products",
        "attributes": {
            "name": "My Product",
            "price": 5.99
        }
    },
    "errors": [],
    "meta": {}
}

```

This is the json-api format at its simplest.  No links, no associated data etc....