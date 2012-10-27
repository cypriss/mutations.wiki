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

  def execute
    # do important work with self.inputs
  end
end
```

This input hash would be valid:

```ruby
{name: "Bobby", user: User.find(params[:id]), amount: 9}
```

Note that the input hash can contain extra fields -- they're just filtered out.