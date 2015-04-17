
#### Наследование и полиморфизм

###### Переопределение методов предка

Очень часто, и особенно в более-менее крупных омпрьютерных программах, возникает ситуация, когда объекты предметной области естественным образом организуются в некие категории, причем объекты каждой категории могут иметь подкатегории и т.д., образуя таким образом, **иерархию типов объектов**.

 С точки зрения структур данных, расположенных в памяти, наследование преставляет собой добавление новых полей данных к ранее описанному классу.
```ruby
Pi = 3.14159265

class Shape
    def area
        0
    end
end

class Circle
    attr_accessor :radius, :center
    def area
        Pi * self.radius * self.radius
    end
end

class Square
    attr_accessor :side_length
    def area
        self.side_length * self.side_length
    end
end
 
s = Square.new
s.side_length = 10
puts s.area
# => 100

c = Circle.new
c.radius = 1
puts c.area
# => 3.14159265
```

В приведенном примере `Shape` является **родительским** или **базовым** классом, а `Square` и `Circle` - **унаследованными** или **потомком** классом. Таким образом наследование служит для перехода от общего к частному, или говоря инчае, уточнению свойств подкласса.

Ключево слов `protected` позволяет сделать часть *базового* класса невидимой для всех, кроме *потомков*. При наследовании можно использовать `public` и `protected` методы класса-предка, а также переопределить (`override`) все или некоторые из них. 

###### Super

Иногда бывает необходимо выполнить закрытый потомком метод предка. Конечно, нет смысла перезаписывать метод, чтобы тут же в нем вызывать «оригинальную» версию. Зато бывает полезно выполнить какие-то действия, а затем передать управление старой реализации метода (или наоборот, выполнить что-то после).

Для этого внутри метода вызывается ключевое слово super. Это означает «вызови одноименный метод, который определен выше в цепочке наследования» (а также передать этому методу все аргументы текущего метода). Если в найденном методе тоже есть super, Ruby будет подыматься еще выше в своем поиске. Может оказаться, что методов с таким именем уже нет, это равносильно вызову несуществующего метода.

```ruby
class Animal
  def move
    "I can move"
  end
end

class Bird < Animal
  def move
    super + " by flying"
  end
end

puts Animal.new.move
puts Bird.new.move
```

##### Полиморфизм

Polymorphism is the concept of writing code that can work with objects of multiple types and classes at once. 

```ruby
class Animal
  attr_accessor :name
  def initialize(name)
    @name = name
  end
end

class Cat < Animal
  def talk
    "Meaow!" 
  end
end

class Dog < Animal
  def talk
    "Woof!"
  end
end

animals = [Cat.new("Flossie"), Dog.new("Fido"), Cat.new("Tinkle")]
animals.each do |animal|
  puts animal.talk
end
```

###### Object and BasicObject

В языке ruby, все классы (если это не исключается специальными способами) прямо или косвенно наследуются от класса `Object`, который в свою очередь наследуется от `BasicObject`.

Послать сообщение объекту можено с помощью метода `send`, определенного в `Object`:
```ruby
class Klass
  def hello(*args)
    "Hello " + args.join(' ')
  end
end
k = Klass.new
k.send :hello, "gentle", "readers"   #=> "Hello gentle readers"
```

##### Модули (Modules, Namespaces, and Mix-Ins)

Modules provide a structure to collect Ruby classes, methods, and constants into a single, separately named and defined unit. This is useful so you can avoid clashes with existing classes, methods, and constants, and also so that you can add (mix in) the functionality of modules into your classes. 

###### Namespaces
```ruby
# first file
def random
  rand(1000000)
end

# other file
def random
  (rand(26) + 65).chr
end

# main file
require 'number_stuff'
require 'letter_stuff'
puts random
```
.... situation is known as a *name conflict*.

Modules help to solve these conflicts by providing namespaces that can contain any number of classes, methods, and constants, and allow you to address them directly. For example:

```ruby
module NumberStuff
  def NumberStuff.random
    rand(1000000)
  end
end

module LetterStuff
  def LetterStuff.random
    (rand(26) + 65).chr
  end
end

puts NumberStuff.random
puts LetterStuff.random
```

##### Mix-ins

You discovered that Ruby doesn’t support multiple inheritance, the ability to inherit from multiple classes at the same time. Instead, Ruby’s inheritance functionality only lets you create simple trees of classes, avoiding the confusion inherent with multiple inheritance systems.

Модуль представляет собой именованную группу -- контейнер для методов и констант. Если в ней разместить методы, их можно будет «подмешать» к методам любого класса.

Сила модулей в том, что он может одновременно входить в состав различных классов, а в один класс к тому же можно «подмешивать» различные модули, за счет чего достигается сумасшедшее количество комбинаций функциональных возможностей объекта без дублирования кода.

Модули в Ruby тоже являются объектами, однако, в отличие от классов, как объекты используются редко. Основное предназначение модуля — быть поставщиком методов для классов и отдельных объектов.
```ruby
module Cappuccinator
  def create_foam
    prepare_milk
    push_foam
  end

  private

  def prepare_milk
    puts "Отбираем и кипятим молоко"
  end

  def push_foam
    puts "Выпускаем молочную пенку в чашку"
  end
end
```
Теперь надо включить этот модуль в «Капучинщик», удалив его старые методы:
```ruby
class CappuccinoMachine < CoffeeMachine
  include Cappuccinator
end
```
Обратите внимание, что методы модуля располагаются над методами экземпляра класса, к которому подключается этот модуль. Это означает, что задав одноименный метод модуля в классе, мы его перекроем.

Но инженеры уже задницей чувствуют, что завтра может поступить команда включить латте-арт еще в какую-то модель! Наверное, лучше вынести его в отдельный модуль:
```ruby
module LatteArt
  private

  def push_foam
    puts "Красивыми узорами выкладываем пену в чашку."
  end
end
```
Тогда CapsuleCappuccino, очевидно, можно переписать:
```ruby
class CapsuleCappuccino < CapsuleMachine
  include Cappuccinator
  include LatteArt
end
```
Порядок подключения модулей имеет значение, потому что модуль, включенный в класс первым, оказывается над модулем, «подмешанным» после него (точно, как они записаны в объявлении класса). Следовательно, методы последнего будут перекрывать методы все остальных модулей (но все равно не смогут перекрыть методы экземпляра класса).

###### Enumerable

In previous chapters you’ve performed the process of iteration, like so:
```ruby
[1,2,3,4,5].each { |number| puts number }
```

The each iterator gives you a lot of power, as it allows you to go through all the elements of an array or a hash and use the data you retrieve to work out, for example, the mean aver- age of an array of numbers, or the length of the longest string in an array, like so:
```ruby
my_array = %w{this is a test of the longest word check}
longest_word = ''
my_array.each do |word|
  longest_word = word if longest_word.length < word.length
end
puts longest_word
```

However, the Array class (for one) has preincluded the methods provided by the *Enumerable* module, a module that supplies about 20 useful counting- and iteration- related methods, including `collect, detect, find, find_all, include?, max, min, select, sort, and to_a`. All of these use Array’s each method to do their jobs, and if your class can imple- ment an `each` method, you can `include Enumerable`, and get all those methods for freein your own class!

First, some examples of the methods provided by Enumerable:
```ruby
[1,2,3,4].collect { |i| i.to_s + "x" } # => ["1x", "2x", "3x", "4x"]
[1,2,3,4].detect { |i| i.between?(2,3) } # => 2
[1,2,3,4].select { |i| i.between?(2,3) } # => [2,3]
[4,1,3,2].sort # => [1,2,3,4]
[1,2,3,4].max # => 4
[1,2,3,4].min # => 1

# max_by {|obj| block } -> obj
a = %w(albatross dog horse)
a.max_by { |x| x.length }   #=> "albatross"

# partition { |obj| block } -> [ true_array, false_array ]
# Returns two arrays, the first containing the elements of enum for which the block evaluates to true, the second containing the rest.
(1..6).partition { |v| v.even? }  #=> [[2, 4, 6], [1, 3, 5]]

(1..10).find_all { |i|  i % 3 == 0 }   #=> [3, 6, 9]
(1..100).find_index { |i| i % 5 == 0 and i % 7 == 0 }  #=> 34

%w[foo bar baz].first(2)  #=> ["foo", "bar"]

(1..100).grep 38..44   #=> [38, 39, 40, 41, 42, 43, 44]
('AAA'..'ZZZ').grep /A+(B|C)Z/ # => ["ABZ", "ACZ"] 

# group_by => Groups the collection by result of the block. Returns a hash where the keys are the evaluated result from the block and the values are arrays of elements in the collection that correspond to the key.
(1..6).group_by { |i| i%3 }   #=> { 0=>[3, 6], 1=>[1, 4], 2=>[2, 5] }

# Inject and Reduce - Combines all elements of enum by applying a binary operation, specified by a block or a symbol that names a method or operator.

# Sum some numbers
(5..10).reduce(:+)                             #=> 45
# Same using a block and inject
(5..10).inject { |sum, n| sum + n }            #=> 45
# Multiply some numbers
(5..10).reduce(1, :*)                          #=> 151200
# Same using a block
(5..10).inject(1) { |product, n| product * n } #=> 151200
# find the longest word
longest = %w{ cat sheep bear }.inject do |memo, word|
   memo.length > word.length ? memo : word
end
longest                                        #=> "sheep"
```

###### Пример

```ruby
class AllVowels
  include Enumerable
  
  @@vowels = %w{a e i o u}
  def each
    @@vowels.each { |v| yield v }
  end
end

# now lets try
x = AllVowels.new
x.collect { |i| i + "x" } # => ["ax", "ex", "ix", "ox", "ux"]
x.sort # => ["a", "e", "i", "o", "u"]
```

##### Comparable

The Comparable module provides methods that give other classes comparison operators such as `< (less than), <= (less than or equal to), == (is equal to), >= (greater than or equal to), and > (greater than)`, as well as the `between?` method that returns `true` if the value is between(inclusively) the two parameters supplied (for example, `4.between?(3,10) == true`).

To provide these methods, the Comparable module uses the `<=>` operator on the class that includes it. `<=>` returns `-1` if the supplied parameter is higher than the object’s value, `0` if they are equal, or `1` if the object’s value is higher than the parameter. For example:
```
1 <=> 2
```

###### Пример

```ruby
class Song
  include Comparable
  attr_accessor :length
  def <=>(other)
    @length <=> other.length
  end
  
  def initialize(song_name, length)
    @song_name = song_name
    @length = length
  end
end

a = Song.new('Rock around the clock', 143)
b = Song.new('Bohemian Rhapsody', 544)
c = Song.new('Minute Waltz', 60)

# lets try
a < b # => true
b >= c # => true
```