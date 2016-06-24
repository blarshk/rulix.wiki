`alpha` - Validate that the string includes only alpha characters.

```ruby
{ first_name: :alpha }
```

`alphanum` - Validate that the string includes only alpha-numeric characters

```ruby
{ street: :alphanum }
```

`email` - Validates that the field is an email address. It uses a very simple regular expression (`/.*@.*/`) for very basic email address validation. If your app requires stricter email address validation, you can override the `:email` function in the Validator registry. You could also simply use a `format` validator with a more complex pattern.

```ruby
# Basic Usage
{ email: :email }

# Overriding in the register
Rulix::Validator.register :email do |email|
  (email && /\A([\w+\-].?)+@[a-z\d\-]+(\.[a-z]+)*\.[a-z]+\z/i === email) || [false, 'is not an email address']
end

# Format validator
{ 
  email: { 
    format: /\A([\w+\-].?)+@[a-z\d\-]+(\.[a-z]+)*\.[a-z]+\z/i
  }
}
```

`length` - Use for validating the length of a string. Accepts `min`, `max`, and `exactly` options.

```ruby
{ name: { length: { min: 1 } } }
{ state: { length: { exactly: 2 } } }
{ body: { length: { min: 50, max: 1500 } } }
```

`one_of` - Use for validating that the value is included in the supplied collection

```ruby
{ bagging_option: { one_of: ['paper', 'plastic'] } }
```

`not_one_of`  - Use for validating that the string is NOT included in the supplied collection

```ruby
{ permissions: { not_one_of: ['sudo', 'superuser'] } }
```

`number` - Use for validating that the argument is a number, whether it's a true number (`Integer`, `Float`, `Bignum`, `Fixnum`, `Decimal`) or a string that's composed entirely of digits (`'123'`)
```ruby
{ order_amount: :number }
```

`required` - Use for validating that the value is not nil. This will not work with values thought to be "empty" like blank strings, empty arrays, etc.

```ruby
{ password: :required }
```