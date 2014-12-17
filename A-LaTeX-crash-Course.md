Aja team was searching for a way to document its research work somewhere some way for free, with less effort to maintain and distribute. That is when we have come across [OpenNN](http://opennn.cimne.com/) which uses LaTex for its documentation. Yes your guess is correct Ctrl + C and Ctrl + v, we are done!  

For those who are interested to create your own technical documentation in an easy way with hassles way, we guess this is the best way.  
We will cover some of the basics that needs to be known to start off.  
**Assumptions: You are using Ubuntu and followed our setup**

## Basic Rules
Basic LaTeX is just text with typesetting commands. Typesetting commands are usually preceded by `\`,
and any arguments are usually placed inside curly braces `{}`.  
LaTeX wraps text in adjacent lines as if they were part of the same paragraph. To start a new paragraph,
insert an extra “return”:  

LaTeX source:  
This is one paragraph.  

This is another.  

To get a newline without starting a new paragraph, use `\\`.
To get a comment, use the percent sign `%` at the beginning of a line. The rest of that particular line will be
commented out.  

## Starting a new document
The most basic (empty) document has only three parts:
`\documentclass{article}`  
`\begin{document}`  
`\end{document}`  

## Compiling  
`latex <your_file_name.tex>`  

Once it successfully compiles, you will get a file named your_file_name.dvi. Typically we convert this either
into a Postscript or PDF file, which may be done by the programs `dvips your_file_name.dvi` and `dvipdf
your_file_name.dvi`. Sometimes dvips requires an extra option: -o output-file-name specifying the output
file.

## Organization
One important thing to do is to organize our document well.

### Sectioning  
There are two sectioning commands that will be useful for us: 
`\section{Name of section}` and  
`\subsection{Name of subsection}`.  
Use these to separate different problems or subproblems in the assignment.

### Tables
You can put stuff into tables by using the tabular environment. 

LaTeX source:
`\begin{tabular}{r|cl}`
`1st column & 2nd column & 3rd column\\`
`\hline`
`a & b & c`
`\end{tabular}`

Note that the command is called tabular and not table.  
Important points:
- The “{r|cl}” after the tabular \begin{tabular} indicate the alignment of the three columns: right,
center, and left. This is mandatory as it specifies the layout of the table. For more columns, type more
alignment commands, e.g. for a table with 5 columns all aligned to the right, you would use rrrrr.
- The vertical bar | between the r and c indicates that a vertical line should be drawn between those
columns.’
- The & separates the columns in the body of the table.
- A \\ signifies the end of each line of the table.
- The command \hline means that a horizontal line should be inserted.