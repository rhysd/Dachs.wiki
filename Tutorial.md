# Dachs Tutorial

# 1. Install

Ok. Let's getting start Dachs programming language!

Install is very simple.

Please you git clone, make and make install.

```
$ git clone https://github.com/rhysd/Dachs.git
$ cd Dachs
$ make
$ make install
```

# 2. Hello World

You write helloworld.dcs following code:

```
func main
    print("Hello, Dachs!\n")
end
```

and compile there:

```
$ dachs helloworld.dcs
```

and run:

```
$ helloworld
Hello Dachs!
```

Haaaahaaa! It is not Hello World. Hello Dachs. It's crazy LOL. Oh, sorry, sorry, Hige Sorry. It's cool.

Dachs program start from main function. Function enter `func` keyword and exit `end` keyword.
Dachs program like Ruby program, but function keyword is not `def`. This is check point.

## 3. Variable

Let's use Dachs variable.
Dachs languages variable initialize like following code:

    var p := 0

var variable is mutable. p variable type is int.
We don't write type, but Dachs Compiler infer type, because Compiler has simple type inference system.
Ok. We make variable now. next, We write to stdio using print function.

    print(p + "\n")

Wao! Looking there! Dachs Compiler is very powerful. A type of p is int. But we can added int and string.

## 4. Function


## 5. 

writed by hsk.