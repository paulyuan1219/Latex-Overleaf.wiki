#*1. How to create a very basic hello world document using LaTeX*#

```text
> \documentclass{article}
> \begin{document}
> Hello, World!
> \end{document}
```

```python
s = "Python syntax highlighting"
print s
```
 
```
No language indicated, so no syntax highlighting. 
But let's throw in a <b>tag</b>.
```


2. Including titles in your LaTeX document
```text
\documentclass{article}

\title{Hello world}
\author{VK}
\date{\today}

\begin{document}

\maketitle

Hello, World!
\end{document}
```

3. Including an abstract in your article
```text

\documentclass{article}

\title{Abstracts}
\author{VK}
\date{\today}

\begin{document}

\maketitle

% Here is the abstract.
\begin{abstract}
    Here is where I would say what is in this document.
\end{abstract}
%----

Hello, World!
\end{document}
```              

4. How to create lists (bullet points and enumerations) in LaTeX
```text

\documentclass{article}

\title{Lists}
\author{VK}
\date{\today}

\begin{document}

\maketitle

\begin{itemize}
    \item This is a bullet point.
    \item This is another one.
\end{itemize}

Here is some stuff I really need enumerated:

\begin{enumerate}
    \item This is the 1st item.
    \item This is the second item.
\end{enumerate}

\end{document}

```
5. How to include tables in a LaTeX document
```text
\documentclass{article}

\title{Tables}
\author{VK}
\date{\today}

\begin{document}

\maketitle

\begin{tabular}{|l|c|r|}
    \hline
    Name & Gender & Start Time\\
    \hline
    Angelico & Male & 1100\\
    \hline
    Leanne & Female & 0730\\
    \hline
\end{tabular}


\end{document}
```
6. How to include and display images and graphics
```text
\documentclass{article}

\usepackage{graphicx}

\title{Pictures}
\author{VK}
\date{\today}

\begin{document}

\maketitle

\begin{center}
\includegraphics[width=8cm]{Duck.png}
\end{center}


\end{document}
```
7. How to draw diagrams using the TikZ package
```text
\documentclass{article}

\usepackage{tikz}

\title{Drawing}
\author{VK}
\date{\today}

\begin{document}

\maketitle

\begin{tikzpicture}
    \draw (0,0) -- (0,2);
    \draw (-1, 1) -- (1,1);
    \draw (0,0) -- (1,-1);
    \draw (0,0) -- (-1,-1);
    \draw (0,2.5) circle(.5);
\end{tikzpicture}

\end{document}
              
            
```
8. How to organise and reference sections in LaTeX documents
```text
\documentclass{article}

\title{Sections and referencing}
\author{VK}
\date{\today}

\begin{document}

\maketitle
    
\section{A bigger section}

In Section \ref{introsection}
    
\section{My first section}\label{introsection}
This is my first section.

    \subsection{Another important thing}
    Hi
    \subsection{and another}
    Bye
    
\end{document}
```
9. How to include a bibliography using bibtex
```text
\documentclass{article}

\title{Bibliographies}
\author{VK}
\date{\today}

\begin{document}

\maketitle

A book on game theory is \cite{frakes1992information}.

\newpage
\bibliographystyle{plain}
\bibliography{bibliography.bib}

\end{document}
```
10. Including inline mathematics in LaTeX documents
```text
\documentclass{article}

\title{Inline mathematics}
\author{VK}
\date{\today}

\begin{document}

\maketitle

Mathematics is really easy to include: $x^2$. Or you can also type \((a+b)^2=a^2+2ab+b^2\).
\end{document}
```
11. Including displayed mathematics (equations and formulae)
```text
\documentclass{article}

\title{Displayed mathematics}
\author{VK}
\date{\today}

\begin{document}

\maketitle

Here is an important formula:

\[\sum_{i=1}^{n}i=\frac{n(n+1)}{2}\]
\end{document}
```
12. How to include and reference equations
```text
\documentclass{article}

\title{Equations}
\author{VK}
\date{\today}

\begin{document}

\maketitle

\begin{equation}\label{my_first_eqn}
    e=mc^2
\end{equation}

In (\ref{my_first_eqn}) we have a very well known result.

\end{document}
              
```
13. Including text within equations in LaTeX
```text
\documentclass{article}

\usepackage{amsmath}

\title{Text in mathematics}
\author{VK}
\date{\today}

\begin{document}

\maketitle

$$x^2=1 \text{ implies }x=\pm 1$$ % Use amsmath here
$$x^2=1 \mbox{ implies }x=\pm 1$$

\end{document}
```
14. A list of common algebraic operators in LaTeX
```text
\documentclass{article}

\title{Operators}
\author{VK}
\date{\today}

\begin{document}

\maketitle

\begin{itemize}
    \item $a+b$
    \item $a-b$
    \item $-a$
    \item $a\cdot b$
    \item $a\times b$
    \item $a/b$
    \item ${a\over b}$
    \item $\frac{a}{b}$
\end{itemize}

\end{document}
              
```
15. Writing integrals in LaTeX
```text
    $$\int_{0}^{\pi}x^2\,dx$$

```
16. How to create matrices in LaTeX
In this video, Vince shows how to quickly write out matrices in LaTeX, using the amsmath package and the \pmatrix (for a matrix with curly brackets), \matrix (for a matrix with no brackets), and \vmatrix (used to denote the determinant of a matrix) commands. 

```text
\documentclass{article}


\usepackage{amsmath}

\title{Matrices}
\author{VK}
\date{\today}

\begin{document}

\maketitle

$$
\begin{vmatrix}
a&b\\
c&d\\
e&f\\
\end{vmatrix}
$$

\end{document}
```
17. How to write multi lined equations using the align environment
In large equations or derivations which span multiple lines, we can use the \begin{align} and \end{align} commands to correctly display the aligned mathematics. Here we use the ampersand (&) command to ensure the equations always line up as desired. We also see how to use the \nonumber command to remove the equation number from intermediate steps in the equation if required.

```text
\documentclass{article}


\usepackage{amsmath}

\title{Aligned mathematics}
\author{VK}
\date{\today}

\begin{document}

\maketitle

\begin{align}
    (x+h)^2-x^2 & = x^2+2xh+h^2-x^2 &&\text{(by distributivity)}\nonumber\\
                & = 2xh+h^2 &&\text{(by subtraction)}\\
                & = h(2x+h)
\end{align}

\end{document}
```
18. How to handle mathematical expressions involving case statements
```text
```
19. How to create a basic slideshow presentation in LaTeX with Beamer
```text
```
20. Presentations Part 2: Creating a title page, sections and slide titles
```text
```
21. Getting started with LaTeX and Overleaf (formerly writeLaTeX)
```text
```
22. How to get started writing your thesis in LaTeX
```text
```
23. How to download project files
```text
```
24. How to upload files to a new project
```text
```
25. How to link your ORCID iD to your Overleaf account
```text
```
```text
```
26. What is the full history service?
```text
```
