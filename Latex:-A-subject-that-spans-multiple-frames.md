**Important!** Never enumerate your frames manually. This is most likely to break upon later editing.

This is how it is done correctly:
````latex
\begin{frame}[allowframebreaks]{Multiple frames on the same thing}

	This is the first part of a lot of stuff\dots
	
\framebreak

	\dots here comes the second part \dots
	
\framebreak

	\dots and here the third one.
	
\end{frame}
````