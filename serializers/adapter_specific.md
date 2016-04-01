[Back to Guides](../README.md)

# Adapter Spec
<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Adapter Spec](#adapter-spec)
	- [JSONAPI](#jsonapi)
		- [`::type`](#type)
		- [`::link`](#link)
	- [JSON](#json)
		- [`#root`](#root)
			- [`#links`](#links)
			- [`#json_key`](#jsonkey)

<!-- /TOC -->

## JSONAPI

### `::type`

The `::type` method defines the JSONAPI [type](http://jsonapi.org/format/#document-resource-object-identification) that will be rendered for this serializer. It either takes a `String` or `Symbol` as parameter.

Note: This method is useful only when using the `:json_api` adapter.

Examples:

```ruby
class UserProfileSerializer < ActiveModel::Serializer
  type 'profile'
end
class AuthorProfileSerializer < ActiveModel::Serializer
  type :profile
end
```

With the `:json_api` adapter, the previous serializers would be rendered as:

```json
{
  "data": {
    "id": "1",
    "type": "profile"
  }
}
```

### `::link`

```ruby
link :self do
  href "https://example.com/link_author/#{object.id}"
end
link :author { link_author_url(object) }
link :link_authors { link_authors_url }
link :other, 'https://example.com/resource'
link :posts { link_author_posts_url(object) }
```

## JSON

### `#root`

PR please :)

#### `#links`

PR please :)

#### `#json_key`

PR please :)
