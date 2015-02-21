The provided template already does most of the work for you.

### Basic example
This is a basic example for including code directly in the LaTeX-sources.

**Important!** If a frame contains a listing, it must be set to *fragile*.

**Advice:** Always give your listing a useful caption so it can be referred to by a name.

````latex
\begin{frame}[fragile]{Frame with some code}

	% here comes the code
	\begin{lstlisting}[caption = My code]
	#include <stdio.h>

	int main(){
	    puts("Hello world!");
	    return 0;
	}
	\end{lstlisting}

\end{frame}
````

### Using LaTeX-Commands in the source code
This can be achieved by using an *escape character*.
The default escape character is the **@**.

````latex
 @\textbf{puts}@("Hello World!");
````

You can change this globally in the *course_info.tex* file or individually by passing the option ````escapechar = …```` to the *lstlisting* environment.

### Including source code files
The template defines a macro for that:
````latex
\begin{frame}[fragile]{Frame with some code}

	% here comes the code
	\includecode{main.c}

\end{frame}
````
