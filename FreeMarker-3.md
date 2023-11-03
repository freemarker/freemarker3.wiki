The long-awaited FreeMarker 3 is in a preview phase. Here is an [instant gratification download link](https://parsers.org/download/freemarker.jar).

By and large, existing templates should work more or less unchanged, except for a few caveats.

First of all, and MOST IMPORTANTLY, by default, templates now use the newer *strict syntax*. As a consequence, existing templates simply will not work unless you put the line:

     [#ftl strict_syntax="false"]

at the top of them. Though, you can also now write this more tersely as:

     #ftl strict_syntax="false"

An alternative, though, is to turn off the strict syntax globally from your Java code, via:

     Configuration.getDefaultConfiguration().setStrictVariableDefinition(false);

Another thing to be aware of is that this preview FreeMarker version is somewhat stripped down. For example, older versions of FreeMarker had support for using FreeMarker in conjunction with some alternative JVM based languages, specifically Jython (Python on Java), Rhino (Javascript on Java), and JRuby (Ruby on Java). There is little sign that any of that was being used. So I decided that it was not a good tradeoff to carry that stuff forward when doing all this massive refactoring work.

The component that was stripped out that might affect the most people is the built-in XML processing support. This may well be put back in at a later point. (Or not.) But do note that the only thing I have to go on is whatever feedback I receive, so if the XML support is important to you, by all means, bring it up!

There is a host of [built-ins](https://freemarker.apache.org/docs/ref_builtins_alphaidx.html) that were added to *Apache FreeMarker* over the last decade. I have no idea how widely used the newer built-ins are. The ones that seem to be generally useful will get added in, most likely. But, for the moment, it is likely that quite a few existing templates will use built-ins that are not present. If you think a built-in should be added, by all means, just bring it up as an [issue](https://github.com/freemarker/freemarker3/issues) here or start a [discussion](https://github.com/freemarker/freemarker3/discussions)
