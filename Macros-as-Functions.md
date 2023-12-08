# A macro can now be used as it it was a function (or method)

Consider a simple little macro:

    [#macro hello name]Hello, ${name}![/#macro]

If you wanted to capture the output of the macro and store it in a variable, you could do something like:

    [#assign hellovar][@hello client.name/][/#assign]

Now, you can write equivalently:

    #var hellovar = hello(client.name)

(Note that the above line uses the newer [[var directive|Strict-Vars]]. It also is somewhat cleaner looking because it uses the newer [[terse syntax|Terse-Syntax]].)

By the way, this bit of syntactic sugar has been available since July 2020 in my local version, i.e. the one use in [Congo development](https://github.com/congo-cc/congo-parser-generator). I implemented this for use in CongoCC (JavaCC 21 at the time) internal development. In any case, I think it corresponds to the [principle of least surprise](https://en.wikipedia.org/wiki/Principle_of_least_astonishment). The attempt to use a macro invocation as if it was a method/function just leads to the macro being invoked and the output being captured. And, generally speaking, it looks preferable to write:

    ${someMethod(hello(someName))}

rather than:    

    [#assign intermediateVar][@hello someName/][/#assign]
    ${someMethod(intermediateVar)}

By the way, note that it is likely preferable to write:

    $\{someMethod(hello(someName))}

because generally speaking, there is the problem of double-escaping. In principle, whatever interpolations contained in the `hello` macro were already escaped (if necessary) and we do not want to double-escape.