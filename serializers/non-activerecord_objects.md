[Back to Guides](../README.md)

# Serializing Non-`ActiveRecord` Objects

All serializable resources must pass the
[ActiveModel::Serializer::Lint::Tests](../../lib/active_model/serializer/lint.rb#L17).

See the `ActiveModelSerializers::Model` for a base class that implements the full
API for a plain-old Ruby object (PORO).
