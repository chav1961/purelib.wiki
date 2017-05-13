# Pure Library Home 
Pure Library project is a set fo useful classes I use in my own projects. To avoid duplication of JavaDoc, Wiki contains only most important descriptions of Pure lubrary content.

## Java byte code assembler

Java byte code assembler is a **chav1961.purelib.streams.char2byte.AsmWriter** class. It extends standard **java.io.Writer** class functionality and can be used as usual Writer stream:

````Java
try(final ByteArrayOutputStream baos = new ByteArrayOutputStream();
    final Writer wr = new AsmWriter(baos);) {
		
    wr.write(" 		 .package myPackage\n");
    wr.write(" 		 .import myclasses.Class1\n");
    wr.write("MyNewClass .class public extends (myclasses.Class1)\n");
    . . .    
    wr.write("MyNewClass .end\n");
    wr.flush();
}

````

After writing all the class description to the AsmWriter, target byte stream will contain a Java class according to Java 1.7 specifications. You can pass content of the output stream into the **ClassLoader.defineClass** method directly. This ability allow you to use Java byte code assembler anywhere in your programs without using specific libraries and learning specific software. Available byte code assembly instructions and preudocommands are described [here](https://github.com/chav1961/purelib/wiki/Byte-code-assembler-syntax).

Avoid using of java.io.PrintWriter and java.io.PrintStream with chav1961.purelib.streams.char2byte.AsmWriter, because both of these classes **suppress** I/O errors and you can loose any syntax exceptions in your assembler code (syntax exceptions in this byte code assembler are children of the java.io.IOException).
