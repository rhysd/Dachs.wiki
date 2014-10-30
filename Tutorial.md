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

You write helloworld.dcs follow code:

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

Haaaahaaa! It is not Hello World. Hello Dachs. It's crazy LOL. Oh, sorry, sorry. It's cool.

## 3. Variable

let's use Dachs variable.
Dachs languages variable initialize like follow code:

    var p := 0

var variable is mutable. p variable type is int.
We don't write type, but Dachs Compiler infer type, because Compiler has simple type inference system.
Ok. We make variable now. next, We write to stdio using print function.

    print(p + "\n")

Wao! Looking there! Dachs Compiler is very powerful. a p type is int. But we can added int and string.

## 4. Function


## 5. 