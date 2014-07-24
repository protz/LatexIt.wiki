### You changed your font color and LaTexIt still uses the default font color.

Not knowing much about LaTex, I would say that LaTex uses transparent background color, and default black font color, which may cause problems if choosing a black background color in Thunderbird.

Looking at the documentation in [LaTex WikiBook (Colors)](http://en.wikibooks.org/wiki/LaTeX/Colors), I've modified the default template as follows:

    \documentclass{article}
    \usepackage[utf8x]{inputenc}
    \usepackage[usenames,dvipsnames,svgnames,table]{xcolor}
    \pagestyle{empty}
    \begin{document}
    {\color{white}
    __REPLACEME__ %this is where your LaTeX expression goes
    }
    \end{document}

The line `\usepackage[usenames,dvipsnames,svgnames,table]{xcolor}` can also be `\usepackage{color}` (as [Jonathan Protzenko](mailto:jonathan.protzenko@gmail.com) expressed concerns about `xcolor` requiring extra stuff to be installed (although it worked for me too).

Use your preferred color instead of `white`. If you want the background color to be fixed, rather than changing with the preferences in Thunderbird, try adding `\pagecolor{black}` after the `\pagestyle{empty}` line (use your preferred color instead of `black`).