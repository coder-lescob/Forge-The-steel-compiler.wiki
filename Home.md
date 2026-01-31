# Welcome to the wiki of *Forge - The steel compiler*

## History of the project

## Assembly

In 2025, I started to wonder how programing languages works. So I met with **assembly** (for linux because it is easier). I already knew *C* and *C++* at the time but not as deep as now. I quickly learned a few things about assembly like syscalls for linux and that the instructions are all really simple (and it makes sens how could a computer execute my entire compiler in one step ?). I also leared that if I don't comment every register usage or instruction I find myself lost.

So, I wondered, how does *C* compiles down to *assembly* ? It turns out the answer is not simple but rather very long. So I started watching videos and after watching one about **Pratt parsing** I stated to have some ideas.

## The idea

So I started by creating a new project. I decided to call my new language *Steel* because it would have, in my mind, some similarities with *Rust*. In my mind, *Steel* will be the new alloy of programming, as safe as *Rust* while fully compatible with *C* and using more or less the same abstraction level as *C*.

Since I find *Rust* syntax too rusty, I decided that the syntax should be similar to *C* with a few thing borrowed from *Rust* like implementation for structures (Internally renamed StructName_func). Also I found that sometime *Rust* enums are great so I decided to use both types of enum, *Rust* types one would be named enum_struct and the enum of *C* would still remain the same. Finally I find that switch cases of *Rust* are by all means better than the one of *C* allowing for better lisibility, so *Steel* would use almost the same switch cases as *Rust*.

Variable declaration would start with the **type** fellowed by the name of the **variable** like in *C*, but unlike *C*, if the type would not be specified it would throw a **warning** and would try to detemind it, but that would not be how the code should be ever writter because it darkers the **type** of the **variable**. Also dynamic variables can be declared using the type: **dynamic**, even if it is slower and should be used only if needed. *Dynamic variable could not be passed through function calls, function should have parameters of known type a compile-time however dynamic variables could be converted explicitly*