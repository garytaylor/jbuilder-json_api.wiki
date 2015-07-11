# Simple Member Usage

Given an active record model as @product which has name, price and slug (not visible) attributes :-

```ruby
json.json_api_member @product do
  json.name @product.name
  json.price @product.price
end
```

