# Byte code assembler syntax

Byte code assembler supports all byte code command set except **invokedynamic** and **wide** commands. I have no plans to support the **invokedynamic** in the future, but **wide** command will be supported in the next release. Every AsmWriter stream builds exactly one class at the time. To build next class, create new instance of the AsmWriter.

Content of the page:

* [Pseudocommands](https://github.com/chav1961/purelib/wiki/Byte-code-assembler-syntax#pseudocommands)

* [Commands by categories](https://github.com/chav1961/purelib/wiki/Byte-code-assembler-syntax#commands-by-categories)

***

## Pseudocommands

Byte code assembler can contain as byte code commands (according to [Java Virtual Machine Instruction Set](https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-6.html)), so a set of **pseudocommands**. The complete list of this see below.

Content of this part:

* [Global pseudocommands](https://github.com/chav1961/purelib/wiki/Byte-code-assembler-syntax#global-pseudocommands)

* [Class-level pseudocommands](https://github.com/chav1961/purelib/wiki/Byte-code-assembler-syntax#class-level-pseudocommands)

* [Method-level pseudocommands](https://github.com/chav1961/purelib/wiki/Byte-code-assembler-syntax#method-level-pseudocommands)

* [Command-level pseudocommands](https://github.com/chav1961/purelib/wiki/Byte-code-assembler-syntax#command-level-pseudocommands)

### Global pseudocommands

Global pseudocommands are:

* **.package** - describes package name for the given class
* **.import** - import class definitions
* **.include** - include any text from external URL
* **.class** - caption of the class. This pseudocommand need be closed by **.end** pseudocommand
* **.interface** - caption of the interface. This pseudocommand need be closed by **.end** pseudocommand

**.package** pseudocommand is analog of the Java operator 'package' and has similar format:

```Java
        .package	mysite.mypackage
```


**.import** pseudocommand is analog of the Java operator 'import' and has similar format:

```Java
        .import		java.util.List
```


Differ to Java 'import', you can not use wildcard '*' in the operand. When you use import for inner classes, you need use *effective* name of the class, i.e **mypackage.MyClass$MyInnerClass** instead of **mypackage.MyClass.MyInnerClass**. AsmWriter imports java.lang.Object, java.lang.String and java.lang.Throwable classes by default, any other classes need be *exclicitly* imported!

**.include** pseudocommand allow you to include any data in your class description from the external sources:

```Java
        .include	http://myassembler.site.ru/myassembler.asm
```


Any valid url is accepted in this pseudocommand

**.class** pseudocommand is analog of the Java operator 'class' and has similar format:

```Java
MyClass	.class		public extends (java.util.ArrayList) implements (mypackage.Interface1, mypackage.Interface2)
        .  .  .
MyClass	.end        

```
Any valid Java class modifiers can be used. Order of the options is not signigicant. Brackets are mandatory part of syntax. If the class extends java.lang.Object class, **extends(...)** can be optional. If the class not implements any interfaces, **implements(...)** can be optional. **.interface** pseudocommand is similar to class, but *implements* clause is missing, and *extends* clause supports list of interfaces.

The **.class** / **.interface** pseudocommand can be used exactly once in every AmsWriter instance. To define next class, create new AsmWriter instance

### Class-level pseudocommands

Class-level pseudocommands are:

* **.field** - class field description
* **.method** - caption of the method. This pseudocommand need be closed by **.end** pseudocommand

They can be used inside **.class** / **.end** pseudocommand pair only.

**.field** presudocommand is analog of the Java class field descriptor:

```Java
MyField1	.field	double public static
MyField2	.field	mypackage.myClass4Field public transient
            .  .  .
```

The same first option is a field *type* (primitive or referenced). Any class references need be explicitly imported by **.import** pseudocommand. Tail ot the description are any Java modifiers valid to use with the fields.

**.method** pseudocommand is analog of the Java method description:

```Java
MyMethod	.method	java.lang.String public final throws (java.lang.IOException, myPackage.MyException)
            .  .  .
MyMethod	.end            
```

The same first option is a method return type (include **void** type). Any class references need be explicitly imported by **.import** pseudocommand. Tail ot the description are any Java modifiers valid to use with the methods. If the methods throws no exception, **throws** clause can be optional.

### Method-level pseudocommands

Method-level pseudocommands are:

* **.parameter** - describes method parameter
* **.var** - describes local variable of the method
* **.stack** - describes stack size of the method
* **.begin** - begins inner block inside method body. This pseudocommand need be closed by **.end** pseudocommand
* **.try**, **.catch**, **.endtry** - marks try blocks inside the method

They can be used inside **.method** / **.end** pseudocommand pair only.

The first three pseudocommands requires predefined order to use:

```Java
MyMethod	.method	. . .
parm1		.parameter	int final
parm2		.parametes	java.lang.String
var1		.var		int
                .stack		5
            .  .  .
MyMethod	.end            
```            

**.parameter** pseudocommand describes method parameter. If the method has no parameters, it is optional. Format of the **.parameter** pseudocommand is the same as **.field** one, but modifiers list restricted by Java **final** modifier only.

**.var** pseudocommand describes local variable of the method. It's format is similar to **.parameter** pseudocommand.

**.stack** pseudocommand describes size of stack cadre (according to Java class file specifications). This pseudocommand splits method 'header' and method 'body'. No one byte code command can be appeared before **.stack** pseudocommand.

If you describe method in the **.interface**, don't use neither **.stack** pseudocommand nor any data after it.

Other pseudocommands can be used only after **.stack** pseudocommand. Any of them can have **label**. Label, instead of class, fields and method names, need be terminated with colon **(:)**. **.begin** pseudocommand uses in pair to **.end** pseudocommand to describe *local* block inside java byte code:

```Java
        	.begin
localVar1	.var		...        	
localVar2	.var		...        	
            .  .  .
                .end
```                

Dont use **.begin** / **.end** pairs, if you don't need new local variables for the code block. Local variables described are visible inside the **begin** / **.end** block only. **.begin** pseudocommand can be nested.

**.try**, **.catch** and **endtry** pseudocommand are analog of the Java 'try' block:

```Java
                .try
            .  .  .            
                .catch	java.lang.IOException
                .catch	java.lang.SQLException
            .  .  .
                .catch	java.lang.Exception
            .  .  .
                .catch
            .  .  .
                .endtry
```
                
Classes in the catch need be explicitly imported by **.import** pseudocommand. **.catch** without parameters is equal to Java 'finally' block. Sequential catches are equals to Java 'catch(...|...|...)' statement. Assembler **not** produces any logic to guarantee, that you program jumps inside the 'finally' catch and outside it, you need it by your hands :-). Java compiler, for example, supports 'finally' logic by duplication it's code for successful, catched and uncatched results!

### Command-level pseudocommands

Command-level pseudocommands are:

* **.default** - describes default label for **lookupswitch** and **tableswitch** commands

This pseudocommands are used with conjunction of **lookupswitch** and **tableswitch** byte code commands only (see description below).

***

## Commands by categories

Byte code commands mnemonic are the same as in the Java byte code specifications. Any commands can be marked by label, terminated by colon(:). Semantic of the commands see [Java Virtual Machine Instruction Set](https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-6.html).

Content of this part:

* [Commands without parameters](https://github.com/chav1961/purelib/wiki/Byte-code-assembler-syntax#commands-without-parameters)

* [Commands with integer parameter](https://github.com/chav1961/purelib/wiki/Byte-code-assembler-syntax#commands-with-integer-parameter)

* [Commands with class reference](https://github.com/chav1961/purelib/wiki/Byte-code-assembler-syntax#commands-with-class-reference)

* [Commands with field reference](https://github.com/chav1961/purelib/wiki/Byte-code-assembler-syntax#commands-with-field-reference)

* [Jumps](https://github.com/chav1961/purelib/wiki/Byte-code-assembler-syntax#jumps)

* [Invocations](https://github.com/chav1961/purelib/wiki/Byte-code-assembler-syntax#invocations)

* [Commands with two arguments](https://github.com/chav1961/purelib/wiki/Byte-code-assembler-syntax#commands-with-two-arguments)

* [Variable-length commands](https://github.com/chav1961/purelib/wiki/Byte-code-assembler-syntax#variable-length-commands)

### Commands without parameters

The complete list of the commands is:

* aaload
* aastore
* aconst_null
* aload_0
* aload_1
* aload_2
* aload_3
* areturn
* arraylength
* astore_0
* astore_1
* astore_2
* astore_3
* athrow
* baload
* bastore
* caload
* castore
* d2f
* d2i
* d2l
* dadd
* daload
* dastore
* dcmpg
* dcmpl
* dconst_0
* dconst_1
* ddiv
* dload_0
* dload_1
* dload_2
* dload_3
* dmul
* dneg
* drem
* dreturn
* dstore_0
* dstore_1
* dstore_2
* dstore_3
* dsub
* dup
* dup_x1
* dup_x2
* dup2
* dup2_x1
* dup2_x2
* f2d
* f2i
* f2l
* fadd
* faload
* fastore
* fcmpg
* fcmpl
* fconst_0
* fconst_1
* fconst_2
* fdiv
* fload_0
* fload_1
* fload_2
* fload_3
* fmul
* fneg
* frem
* freturn
* fstore_0
* fstore_1
* fstore_2
* fstore_3
* fsub
* i2b
* i2c
* i2d
* i2f
* i2l
* i2s
* iadd
* iaload
* iand
* iastore
* iconst_m1
* iconst_0
* iconst_1
* iconst_2
* iconst_3
* iconst_4
* iconst_5
* idiv
* iload_0
* iload_1
* iload_2
* iload_3
* imul
* ineg
* ior
* irem
* ireturn
* ishl
* ishr
* istore_0
* istore_1
* istore_2
* istore_3
* isub
* iushr
* ixor
* l2d
* l2f
* l2i
* ladd
* laload
* land
* lastore
* lcmp
* lconst_0
* lconst_1
* ldiv
* lload_0
* lload_1
* lload_2
* lload_3
* lmul
* lneg
* lor
* lrem
* lreturn
* lshl
* lshr
* lstore_0
* lstore_1
* lstore_2
* lstore_3
* lsub
* lushr
* lxor
* monitorenter
* monitorexit
* nop
* pop
* pop2
* return
* saload
* sastore
* swap

### Commands with integer parameter

The complete list of the commands is:

* aload
* astore
* bipush
* dload
* dstore
* fload
* fstore
* iload
* istore
* lload
* lstore
* newarray
* ret
* sipush

Commands need have one integer parameter. This can be constant expression, or name of the parameter and/or local variable in the method body:

```Java
    aload	myVar
    bipush	31
```

You also can use primitive type mnemonics (int, double...) for the **newarray** command.

### Commands with class reference

The complete list of the commands is:

* anewarray
* checkcast
* instanceof
* new

Commands need have one class name parameter. Class named need be explicitly imported by **.import** pseudocommand:

```Java
    anewArray	myPackage.MyClass
    checkcast	java.lang.String
```    

### Commands with field reference

The complete list of the commands is:

* getfield
* getstatic
* putfield
* putstatic

Commands need have one qualified field name parameter. Owner class for this field need be explicitly imported by **.import** pseudocommand:

```Java
    getfield	mypackage.myClass.myField1
    putstatic	mypackage.MyClass.muField2
```
Using fields of the class is building now can be typed in the *short* form, i.e **getfield myField**

### Jumps

The complete list of the commands is:

* goto
* goto_w
* if_icmpeq
* if_icmpne
* if_icmplt
* if_icmpge
* if_icmpgt
* if_icmple
* ifeq
* ifne
* iflt
* ifge
* ifgt
* ifle
* ifnonnull
* ifnull
* jsr
* jsr_w

Command need have label name as it's parameter. Note, that Java byte code specification rejects cross-method jumps.

```Java
L1: . . .
    goto	L2
    .  .  .
    ifle	L1
    .  .  .
L2: . . .
```    

### Invocations

The complete list of the commands is:

* invokedynamic - **not** supported and will not be supported
* invokeinterface
* invokespecial
* invokestatic
* invokevirtual

Commands need have one qualified method name parameter with it's signature. Owner class for this field need be explicitly imported by **.import** pseudocommand:

```Java
    invokestatic	mypackage.MyClass.myMethod(I[Ljava/lang/String;)V
    invokespecial	java.lang.IllegalArgumentException.IllegalArgumentException()V
```

Calling constructors make as the second line of this example. Calling methods of the class is building now can be typed in the *short* form, i.e. **invokevirtual myMethod(Ljava/lang/Object;)J**

### Commands with two arguments

The complete list of the commands is:

* multianewarray
* iinc

The first argument of the command need be class name (for the **multianewarray** command) or integer value (name of the parameter or local variable), the second one - integer value or constant expression. Class referenced need be explicitly imported by **.import** pseudocommand

```Java
    multianewrray	java.lang.String,2
    iinc		var1,5
```

### Variable-length commands

The complete list of the commands is:

* llokupswitch
* tableswitch

Both of these commands need variable parameters, so assembler supports a special format for them:

```Java
        lookupswitch
            11, L1
            10, L2
            27, L3
            .default L4
        .end
        .  .  .
        tableswitch
            9,  L5
            28, L6
            19, L7
            .default L8
        .end
```

Every command starts a list of pairs *value*-->*jump*. Value can be any constant expression, jump - any existent label n the method. **.default** pseudocommand is similar to 'default' option in the Java 'switch' operator, but it is **mandatory** in the assembler! Empty pairs list produces an assembler error. Values and labels in the list not require any ordering.






