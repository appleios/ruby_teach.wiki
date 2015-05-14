=Parallel Assignment, Self and scope, Introspection

##### Parallel Assignment

Source: [here](http://ruby-doc.com/docs/ProgrammingRuby/html/tut_expressions.html#UC)

##### Копирование (shallow copy vs. deep copy)

Если нам необоходимо получить копию некоторого объекта, то мы можем использовать метод `clone`:
```ruby
a = [1,"abc",/\d+/]
b = a.clone
```
Такое копирование порождает так называемоую **поверхностную копию** (shallow copy) объекта, т.е. если в объекте имеются ссылки на другие объекты то копируются только сами ссылки, объекты на которые данный объект ссылается не копирюутся. Т.е. в примере выше вновь созданный массив хранит в себе указатели на те же объекты, что хорошо в случае не изменяемых данных (immutable).

В противовес поверхностному копированюи имется такое понятие как **глубокое копирование** (deep copy). Однако ruby не поддерживает глубокое копирование на прямую, но его можно добиться например [так](http://stackoverflow.com/questions/8206523/how-to-create-a-deep-copy-of-an-object-in-ruby):
```ruby
class Object
  def deep_clone
    return @deep_cloning_obj if @deep_cloning
    @deep_cloning_obj = clone
    @deep_cloning_obj.instance_variables.each do |var|
      val = @deep_cloning_obj.instance_variable_get(var)
      begin
        @deep_cloning = true
        val = val.deep_clone
      rescue TypeError
        next
      ensure
        @deep_cloning = false
      end
      @deep_cloning_obj.instance_variable_set(var, val)
    end
    deep_cloning_obj = @deep_cloning_obj
    @deep_cloning_obj = nil
    deep_cloning_obj
  end
end
```

##### What is self?

Source: [here](http://rubylearning.com/satishtalim/ruby_self.html)

#### Интроспеция

Интроспекция (англ. type introspection) в программировании — возможность в некоторых объектно-ориентированных языках определить тип и структуру объекта во время выполнения программы. Эта возможность имеется во всех языках, позволяющих манипулировать типами объектов как объектами первого класса.

##### Интроспекция класса

```ruby
# Имя класса
str = "123"
p str.class.name
# => "String"

# Для определения родительского класса - superclass
String.superclass
# => Object
 
# Для получения списка всех предков класса (классы и модули)
p String.ancestors
# => [String, Comparable, Object, Kernel, BasicObject]
# Здесь классами являются String, Object, BasicObject
# Comparable, Kernel - это модули
 
# Список всех модулей включенных в класс
String.included_modules
# => [Comparable, Kernel] 

# Проверка иерархии класса
String < Comparable
# => true
String < Integer 
#=> nil, т.к. строки не являются Integer
Object < String
#=> false, не все объекты являются строками
 
# Список всех предков, которые являются классом
p String.ancestors.select{|a| a.class==Class}
#  => [String, Object, BasicObject] 

# Список всех методов класса String:
String.methods
# => [:<=>, :==, :===, :eql?, :hash, :casecmp, :+, :*, :%, :[], :[]=, :insert, :length, ...

# Что отличается от String.new.methods:
String.new.methods - String.methods
# => [:casecmp, :+, :*, :%, :[], :[]=, :insert, :length, :size, :bytesize, :empty?, :match, :succ, ...

# Все public методы объекта
p String.public_instance_methods
 
# Все protected методы объекта
p String.protected_instance_methods
 
# Все private методы объекта
p String.private_instance_methods
 
# Все singleton методы объекта
p String.singleton_methods
```

###### Интроспекция типа

```ruby
a = 5
b = "Hello"
 
# Для определения к какому классу принадлежит объект, используем метод class
p "Class of a : #{a.class}, class of b : #{b.class}" 
# =>"Class of a : Fixnum, class of b : String"

# Для проверки, прниадлежит ли объект к заданному классу - Fixnum
a.instance_of? Fixnum
# => true
 
# Для проверки, имеет ли объект в иерархии наследования класс Integer
a.is_a? Integer 
#=> true
 
# или, эквивалентно:
a.kind_of? Integer 
#=> true

# Список всех методв класса
b.methods

# Список всех методв класса, начинающиеся с `to_`
b.methods.grep /to_/

# Для получения списка методов, которые не относятся к Object можно использовать
p b.methods - Object.methods

# Все public методы объекта
p String.public_instance_methods
 
# Все protected методы объекта
p String.protected_instance_methods
 
# Все private методы объекта
p String.private_instance_methods
 
# Все singleton методы объекта
p String.singleton_methods
 
# Все ivar объекта
d = Date.new
p d.instance_variables

# Все class variables
p d.class_variables

# Все public методы объекта
p d.public_methods
 
# Все protected методы объекта
p d.protected_methods
 
# Все private методы объекта
p d.private_methods
 
# Все singleton методы объекта
p d.singleton_methods
```

##### Method missing

Когда некоторому объекту посылается сообщение, которое он не может обработать, ruby выполняет так назывемый callback (объявленный `BasicObject`) с именем `method_missing`, для того, чтобы дать объекту шанс принять какие-то меры в случае необходимости, например:
```ruby
lass Roman
  def roman_to_int(str)
    # ...
  end
  def method_missing(meth, *args)
    str = meth.id2name # вызов метода id2name у метода meth (методы также являются объектами)
    roman_to_int(str)
  end
end

r = Roman.new
r.iv      #=> 4
r.xxiii   #=> 23
r.mm      #=> 2000
```

##### Интрспекция методов

Методы в ruby также являются объектами, о чем свидетельствует:
```ruby
include Test::Unit::Assertions 
#=> Object

m = method(:assert_in_delta)
#=> #<Method: Object(MiniTest::Assertions)#assert_in_delta>

m.methods - Object.methods
#=> [:call, :[], :arity, :to_proc, :receiver, :owner, :unbind, :source_location, :parameters]

m.parameters
#=> [[:req, :exp], [:req, :act], [:opt, :delta], [:opt, :msg]]

m.arity
#=> -3

m.source_location
#=> ["/Users/andrew/.rvm/rubies/ruby-1.9.2-p180/lib/ruby/1.9.1/minitest/unit.rb", 122]
```
