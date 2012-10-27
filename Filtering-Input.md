Commands only take hashes as input, but those hashes can contain a variety of things: strings, numbers, other hashes, arrays, and other objects.

For instance, given this definition of inputs:

```ruby
class DoImportantStuff < Mutations::Command
  required do
    string :name, min_length: 5
    model :user
  end

  optional do
    integer :amount
  end
end
```