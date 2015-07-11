# Adding Links To The Output

As standard, no links will be output unless you tell them to.  Please see [Configuration](Configuration) to see how to change that.  You can for example, always generate "self" links for every member or always generate "pagination" links for every collection.

But, for now, the code below shows how to add links manually in your jbuilder code.

The following example shows a collection being built with pagination links added and the self link.

```ruby
json.json_api_collection @products do
  json.array! @products do |product|
    json.name product.name
    json.price product.price
  end
  json_api_links :self, :pagination
end
```

which should output something like this :-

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
    "meta": {},
    "links": {
      "self": "http://example.com/products.json",
      "first": "http://example.com/products&page=1",
      "last": "http://example.com/products&page=5",
      "next": "http://example.com/products&page=2"
    }
}

```