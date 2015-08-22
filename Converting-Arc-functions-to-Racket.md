Hubski is in the process of converting from Arc to Racket. Since Arc can call Racket directly, our plan is to convert incrementally, one function at a time, until everything is Racket. So, how do you do this?

## How to convert an Arc function to Racket

1. Rewrite the function in Racket.
  * You must start at the bottom. You can't call Arc from Racket,* so you need to pick a function which only uses library functions and converted Racket functions.
  * The function's input and output must be compatible with Arc. For example, Arc templates (_deftem_) appear to be Racket hashes (_make-hasheq_). You can check compatibility by calling your Racket function in the Arc REPL, and verifying the output matches the Arc function's. (If the input doesn't match, the function won't work at all when you plug it in, of course.)

2. Add your Racket file to `as.scm` immediately above `(require mzscheme)`. For example,
        
        (require "publications.rkt")
        (require mzscheme)
        
3. Change all calls in Arc to use the Racket function.
  * To call a Racket function in Arc, use `$.racket-func`. For example, `(= pub ($.db-load-publication 42)`.
  * Arc doesn't have keyword arguments. To call a Racket function with keyword arguments within Arc, you can use [keyword-apply](http://docs.racket-lang.org/reference/procedures.html#%28def._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._keyword-apply%29%29). For example, `(= db ($.keyword-apply $.sqlite3-connect ($.list '#:database '#:mode) ($.list db-file* 'create) ($.list)))`.
  * Arc symbols can usually be passed directly to Racket. However, if you have issues, you can use [string->symbol](http://docs.racket-lang.org/reference/symbols.html#%28def._%28%28quote._~23~25kernel%29._string-~3esymbol%29%29). For example, `(= partial-pub ($.hasheq ($.string->symbol "id") 42 ($.string->symbol "text") "fubar")`.

4. Test your function by running the Hubski app, and ideally also in the REPL.

5. If you are creating a new Racket file, add the following disclaimer to the top of the file.

  >;; This file has been VERSIONED into the hub repo.  
  >;; DO NOT change it from hub. Change in github.com/hubski/hubski,  
  >;; and update the versioned file. Contributors WILL update this   
  >;; file in hub without checking for changes.   

6. Commit and push your file to both the Arc hub repo, and this repo, github.com/hubski/hubski.


\* It's probably technically possible, but there's really no point in dealing with that.