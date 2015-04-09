Ruby 1
======
- ruby style => OOP everywhere, e.g. `2 + 2` is a call `Fixnum(2).+(Fixnum(2))`
- `[1,2,3].each {|n| puts n}`
- Simple classes (`Fixnum`, `String`, `Float`)
- Kernel (puts, gets, p)
- Simple expressions ("a" + "b", 1 + 5, etc)
- variables (x = 10)
- Loops ( `1.upto(5) {|i| puts i}`, `5.times do puts "Hey"; end`)
- Cast (`1.to_s`, `2.to_f`, `10.0.to_i`)
- Constants and CamelCase
- String literals and string interpolation: `puts "#{x} + #{y} = #{x+y}"`
- String substitution
```ruby
puts "foo bar".sub('foo', 'bar')
```
- Regular Expressions and `scan`
```ruby
"This is a string".scan(/\w/) {|s| puts s}
```
- Matching and capturing

References and Documentation
============================

- Kernel: http://ruby-doc.org/core-2.2.1/Kernel.html
- String: http://ruby-doc.org/core-2.2.1/String.html
- Reg Exp: http://ruby-doc.org/core-2.2.1/Regexp.html
- RegEx editor: http://rubular.com/
- Wiki: http://en.wikipedia.org/wiki/Regular_expression
- Wiki-ru: https://ru.wikipedia.org/wiki/%D0%A0%D0%B5%D0%B3%D1%83%D0%BB%D1%8F%D1%80%D0%BD%D1%8B%D0%B5_%D0%B2%D1%8B%D1%80%D0%B0%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F