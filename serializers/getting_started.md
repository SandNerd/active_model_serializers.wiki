[Back to Guides](../README.md)

# Getting Started

## Creating a Serializer

### Generate a new resource

```bash
$ rails g resource post title:string body:string
```

This will generate a serializer at the same time in `app/serializers/post_serializer.rb` for your new model.

### Generate a serializer for an existing model

Using the serializer generator:

```bash
$ rails g serializer post
```

The generated serializer will contain basic `attributes` and `has_many`, `has_one` and `belongs_to` associations, based on the model. For example:

```ruby
class PostSerializer < ActiveModel::Serializer
  attributes :title, :body

  has_many :comments
  has_one :author
end
```

and

```ruby
class CommentSerializer < ActiveModel::Serializer
  attributes :name, :body

  belongs_to :post_id
end
```

- The attribute names are a **whitelist** of attributes to be serialized.
- If generated associations are left, as per default, then when you serialize a `Post`, you will get its `Comments` as well if they exist.

For more information, see [Serializers](/docs/general/serializers.md).
