Ruby 2
======

- Arrays
- Hashes
- Code blocks
- Symbols
- Methods with blocks, with argument list, hash as last argument
- Time
- Extending a Fixnum with cool methods for Time (`Time.now + 5.hours`)
- Fixnum -> Bignum

Examples for methods with blocks:
```ruby
# simple function that puts "Hello" and invoke a block passed to it
def helloBlock(&b)
 puts "Hello"
 yield
end

helloBlock { puts "Yay" }
# => Hello
#    Yay

# lets store a block and invoke it several times
x = lambda {|a,b| puts a+b }

x.call(1,2)
# => 3
x.call("abc","def")
# => abcdef

def sayHelloWithBlock(name, &b)
 5.times do
  yield name
 end
end

sayHelloWithBlock("Mirsaid") {|name| puts "Hello #{name}!" }

# method with *args
def say(*words)
 puts words.join(' ')
end

say "Ruby", "is", "awesome", "!"

# method with hash as last argument
def whatDoYouThinkAbout(hash = {})
 if hash[:pronoun].nil?
  puts "I think that #{hash[:language]} #{hash[:opinion]}.."
 else
  puts "I think that #{hash[:language]} #{hash[:pronoun]} #{hash[:opinion]}.."
 end
end

whatDoYouThinkAbout :language => "PHP", :opinion => "Sucks"
# => I think that PHP - sucks

whatDoYouThinkAbout :language => "C", :pronoun => "is", :opinion => "prolix"
# => I think that C is prolix 

whatDoYouThinkAbout :language => "Ruby", :pronoun => "is", :opinion => "cool"
# => I think that Ruby is cool

x = [1,2,3] + [4,5,6]
x.each { |elem| puts elem.to_s + " is cool!" }

%w{don't you think that ruby is cool?}.each_with_index do |word, index|
 if index == 0
  print "#{word.capitalize} "
 else
  print "#{word} "
 end
end
```

References and Documentation
============================

- About Constructs:
- http://www.tutorialspoint.com/ruby/ruby_if_else.htm
- http://www.tutorialspoint.com/ruby/ruby_loops.htm
- Array: http://ruby-doc.org/core-2.2.1/Array.html
- Hash: http://ruby-doc.org/core-2.2.1/Hash.html
- Time: http://ruby-doc.org/core-2.2.1/Time.html
- Ranage: http://ruby-doc.org/core-2.2.1/Range.html
- Symbol: http://ruby-doc.org/core-2.2.1/Symbol.html
  
About Blocks:
http://www.reactive.io/tips/2008/12/21/understanding-ruby-blocks-procs-and-lambdas/

CamelCase: https://ru.wikipedia.org/wiki/CamelCase