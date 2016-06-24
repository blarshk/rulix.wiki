`default` - Use to set default values in a dataset.
```ruby
data = {}
rules = { email: [default: 'test@test.com'] }

Rulix::Mutator.run data, rules
#=> { email: 'test@test.com' }
```

`replace` - Use to gsub a pattern or string in a dataset.

```ruby
data = { name: 'Johnson & Johnson' }
rules = { name: [replace: ['&', 'and']] }

Rulix::Mutator.run data, rules
#=> { name: 'Johnson and Johnson' }
```

`squeeze_spaces` - Use to remove extra spaces from a string.

```ruby
data = { name: 'Johnson    and    Johnson' }
rules = { name: :squeeze_spaces }

Rulix::Mutator.run data, rules
#=> { name: 'Johnson and Johnson' }
```

`strip` - Remove leading and trailing whitespace from a string (as the `String#strip` function does), also strips out patterns or substrings specified with `gsub`.

```ruby
data = { name: 'The Great Don Juan   ', phone_number: '111-111-1111' }
rules = { name: :strip, phone_number: { strip: '-' } }

Rulix::Mutator.run data, rules
#=> { name: 'The Great Don Juan', phone_number: '1111111111' }
```

`truncate` - Trims a string to a specified maximum length.

```ruby
data = { zip_code: '11111-1111' }
rules = { zip_code: { truncate: 5 } }

Rulix::Mutator.run data, rules
#=> { zip_code: '11111' }
```