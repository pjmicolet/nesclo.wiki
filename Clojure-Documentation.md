# About Clojure #

Clojure is a functional programming orientated LISP dialect developed by Rich Hickey. Like other LISP languages it uses S-Expressions (symbolic expressions) in the shape of:

`(println "hello")`
>hello
>nil

`(+ 1 2 3 4)`
>10

# Documentation/Tutorials #

I find that [Clojure for the Brave and True](http://www.braveclojure.com/) is a good tutorial, unfortunately it sort of pushes you to use [GNU Emacs](https://www.gnu.org/software/emacs/) which might make some people butthurt (you don't have to though).

The [Clojure Core Documentation](http://clojure.github.io/clojure/clojure.core-api.html) is also good for reading about builtin features.

If you've never used a LISP language or Functional Programming some links here may be of interest:
(**none right now**)

## Clojure Programming Guidelines ##
Try to follow [this](https://github.com/bbatsov/clojure-style-guide#naming)

# Tools #

The most important tool I've found, for now, that makes things easy is [Leiningen](http://leiningen.org/), it's a script/environment that makes it easy to run programs by just doing

>lein run app.clj

You can also use it with CIDER in Emacs to have an active [REPL](http://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop) 
