## Assembly

In 2025, I started to wonder how programing languages works. So I met with **assembly** (for linux because it is easier). I already knew *C* and *C++* at the time but not as deep as now. I quickly learned a few things about assembly like syscalls for linux and that the instructions are all really simple (and it makes sens how could a computer execute my entire compiler in one step ?). I also leared that if I don't comment every register usage or instruction I find myself lost.

So, I wondered, how does *C* compiles down to *assembly* ? It turns out the answer is not simple but rather very long. So I started watching videos and after watching one about **Pratt parsing** I stated to have some ideas.

## The idea

So I started by creating a new project. I decided to call my new language *Steel* because it would have, in my mind, some similarities with *Rust*. In my mind, *Steel* will be the new alloy of programming, as safe as *Rust* while fully compatible with *C* and using more or less the same abstraction level as *C*.

Since I find *Rust* syntax too rusty, I decided that the syntax should be similar to *C* with a few thing borrowed from *Rust* like implementation for structures (Internally renamed StructName_func). Also I found that sometime *Rust* enums are great so I decided to use both types of enum, *Rust* types one would be named enum_struct and the enum of *C* would still remain the same. Finally I find that switch cases of *Rust* are by all means better than the one of *C* allowing for better lisibility, so *Steel* would use almost the same switch cases as *Rust*.

Variable declaration would start with the **type** fellowed by the name of the **variable** like in *C*, but unlike *C*, if the type would not be specified it would throw a **warning** and would try to detemind it, but that would not be how the code should be ever writter because it darkers the **type** of the **variable**. Also dynamic variables can be declared using the type: **dynamic**, even if it is slower and should be used only if needed. *Dynamic variable could not be passed through function calls, function should have parameters of known type a compile-time however dynamic variables could be converted explicitly*.

## First version in *C++*

So with these ideas in mind, I started the project in *C++*. I the last few month of **2025**, I created the *Lexer* and the *Parser*, and I was able to parse some code. However my implementation of the **Parser** had to many limitations, like the fact that the syntax had to be sorted by hand and that it had a bug and I wasn't able to parse comments.

Then at Chrismast I had a book called ***The C programming language***, this book is old but still useful. It gave me some ideas. I learned that most programming languages had whats called a *pre-processor* which remove comments and expand macros before the *parser* parses the token array. So I decided to create a *pre-processor* for *Steel*. However I had a new idea, why not doing it in pure *C* ? It turns out that it is easier than *C++*.

## The current *C* version

So I created a version in pure *C*, with a little *python* to help generate syntaxes faster and better. See the page: [functioning of Forge](https://github.com/coder-lescob/Forge-The-steel-compiler/wiki/The-functioning-of-Forge-%E2%80%90-The-steel-compiler) for more details on the current version of the compiler.