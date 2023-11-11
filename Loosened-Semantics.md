In FreeMarker 3, in what is now the default mode of [[strict variable definition|Strict-Vars]] the semantics were tightened up significantly. However, on other fronts, things were actually loosened up somewhat.

Basically I (revusky) finally decided that most any object would be treated as a string in the appropriate context -- simply by calling the `Object.toString()` method on it. In certain cases, such as numbers and dates, when we have locale-specific information, of course, that is used, but if not, we will just fall back to an object's `toString()` method to display it.

Earlier versions of FreeMarker were quite insistent that in a boolean (true/false) context, you really needed to have a boolean, so it disallowed certain typical syntactic sugar, so you had to write:

    [#if myList?size>0]
        something here
    [#else]
        something else
    [/#if]

Now, an empty list, in the above context is just taken to be the same as `false`, so you can just write:

    #if myList
        something here
    #else
        something else
    /#if

So, if `myList` is an empty list or a java null, we take it to be the same as `false`. On a strictly logical level, this is somewhat incorrect, and I agonized over this, but finally, I just had the sense that notational convenience has a lot going for it, so allowing people to write this in the more terse manner above finally, on balance, was a good option.

A zero-length string is taken to be false as well. Again, not quite correct logically, but convenient notationally. Any other scalar (including numbers and dates) is taken to be a true.