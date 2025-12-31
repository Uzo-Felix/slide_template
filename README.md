# HSE University LaTeX Presentation Template

A professional, customizable Beamer presentation template designed for HSE University presentations, featuring custom styling, integrated branding, and support for academic content including code, equations, and figures.

## Features

- **Custom HSE University Branding**: Faculty of Computer Science and Data Science Master Program branding
- **Professional Design**: Navy blue color scheme with clean layout
- **16:9 Aspect Ratio**: Modern widescreen format
- **Flexible Content Areas**: Support for multiple layout types (title, content, two-column)
- **Code Syntax Highlighting**: Built-in support for Python, LaTeX, and other languages
- **Mathematical Typesetting**: Full support for equations, matrices, and mathematical notation
- **Image Integration**: Optimized for background images and embedded graphics
- **Page Numbering**: Automatic slide counting with total slide display
- **Customizable Headers**: Faculty info, course/topic titles, and page numbers

## Project Structure

```
latex_folder/
├── src/
│   ├── presentation.tex              # Main template (default)
│   ├── binaryconnect_presentation.tex
│   ├── industry_40_materials.tex
│   ├── industry_40_materials2.tex
│   └── isolines_presentation.tex
├── images/                           # Image and resource files
│   ├── background.png               # Slide background
│   ├── logo.png                     # HSE University logo
│   ├── logo2.png                    # Alternative logo (closing slide)
│   └── [presentation-specific images]
├── compiled_pdfs/                    # Output PDFs
└── README.md                         # This file
```

##  Quick Start

### Prerequisites
- LaTeX distribution (TeXLive, MiKTeX, or MacTeX)
- Beamer package
- TikZ/PGF for graphics
- Optional: Overleaf (cloud-based LaTeX editor)

### Basic Usage

1. **Clone or copy the template**:
   ```bash
   git clone <repository-url>
   cd latex_folder/src
   ```

2. **Edit the main presentation**:
   ```bash
   # Open in your favorite editor
   nano presentation.tex
   # or use Overleaf: https://www.overleaf.com
   ```

3. **Compile to PDF**:
   ```bash
   pdflatex presentation.tex
   # or use latexmk for automatic compilation
   latexmk -pdf presentation.tex
   ```

4. **View output**:
   ```bash
   # PDF will be generated as presentation.pdf
   open presentation.pdf
   ```

## 🎨 Customization Guide

### Change University/Faculty Info
Edit lines 58-77 in `presentation.tex`:

```latex
% Faculty info
\node[anchor=north west, text=navyblue, font=\tiny, align=left, xshift=3cm, yshift=-1.1cm] at (current page.north west) {
    Faculty of Computer Science\\
    Data Science Master Program
};
```

### Change Color Scheme
Modify color definitions (lines 15-19):

```latex
\definecolor{navyblue}{RGB}{0, 42, 92}    % Main color
\definecolor{codegreen}{RGB}{0,128,0}     % Code comments
\definecolor{codegray}{RGB}{128,128,128}  % Line numbers
\definecolor{codepurple}{RGB}{128,0,128}  % Code strings
```

### Add Background Image
Replace `background.png` in the `images/` folder, or update the path in lines 47, 104:

```latex
\includegraphics[width=\paperwidth,height=\paperheight]{background.png}
```

### Change Header Text
Edit line 127 for content slide headers or line 69 for title page headers:

```latex
% Content slide header
\node[text=navyblue, font=\tiny, align=center, anchor=north, xshift=8cm, yshift=-0.4cm] at (current page.north west) {
    Your Course Title Here
};
```

### Customize Title Page Layout
The title page template spans lines 43-95. Key elements:

```latex
% Title
\node[text=navyblue, font=\bfseries\Large, align=left, anchor=north west, xshift=1.5cm, yshift=-3.5cm] at (current page.north west) {
    Your Title Here
};

% Authors
\node[text=black, font=\tiny, align=left, anchor=north west, xshift=1.5cm, yshift=-6.5cm] at (current page.north west) {
    \textbf{Presented by:} Your Name\\
    \textbf{Based on work by:} Original Authors
};
```

##  Content Formatting

### Creating Slides

#### Title Slide
```latex
\frame{\titlepage}
```

#### Basic Content Slide
```latex
\begin{frame}{Slide Title}
    \begin{itemize}
        \item First point
        \item Second point
        \item Third point
    \end{itemize}
\end{frame}
```

#### Two-Column Layout
```latex
\begin{frame}{Title}
    \begin{columns}
    \column{0.5\textwidth}
        Left column content (images, text)
    \column{0.5\textwidth}
        Right column content
    \end{columns}
\end{frame}
```

#### Code Listings
```latex
\begin{frame}[fragile]{Code Example}
    \begin{lstlisting}[language=Python]
def example_function(x):
    return x ** 2
    \end{lstlisting}
\end{frame}
```

#### Equations and Math
```latex
\begin{frame}{Mathematical Content}
    \begin{block}{Formula}
        \[ y = mx + b \]
    \end{block}
\end{frame}
```

#### Highlighted Blocks
```latex
\begin{frame}{Key Information}
    \begin{block}{Definition}
        Important information goes here
    \end{block}
    
    \begin{alertblock}{Warning}
        Important warning message
    \end{alertblock}
\end{frame}
```

### Including Images

```latex
\begin{frame}{Image Example}
    \includegraphics[width=0.8\textwidth]{images/your_image.png}
\end{frame}
```

##  Common Use Cases

### Research Presentation
See `isolines_presentation.tex` for a scientific research presentation example with:
- Complex mathematical notation
- Algorithm pseudocode
- Experimental results visualization
- Comparative analysis tables

### Industry/Manufacturing Focus
See `industry_40_materials.tex` for Industry 4.0 presentations with:
- Process diagrams
- IoT/Smart factory content
- Manufacturing optimization
- Digital twin visualization

### Computer Science Topics
See `binaryconnect_presentation.tex` for neural network and ML presentations with:
- Technical implementation details
- Training curves and performance metrics
- Deep learning concepts

## 🔧 Advanced Features

### Custom TikZ Graphics
The template uses TikZ extensively for backgrounds, headers, and decorative elements (lines 44-139):

```latex
\begin{tikzpicture}[remember picture,overlay]
    % Your TikZ commands here
\end{tikzpicture}
```

### Syntax Highlighting
Code listings support multiple languages:
- Python: `language=Python`
- LaTeX: `language=[LaTeX]TeX`
- Java: `language=Java`
- C++: `language=C++`

Customize colors in the lstset block (lines 28-37).

### Automatic Date
Slides automatically display current date using `\today`. To set a specific date:

```latex
% Instead of \today:
\textbf{January 10, 2026}
```

## 📊 Template Examples

### presentation.tex (Main Template)
**Content**: TOPSIS-GOA optimization for polymer nanocomposite machining
- Mathematical methodology (TOPSIS, GOA algorithms)
- Implementation results with convergence analysis
- Experimental validation
- ~30 slides

### isolines_presentation.tex
**Content**: Tile-based isoline generation for geospatial data
- Algorithm visualization
- Performance comparisons
- Technical implementation details

### industry_40_materials.tex
**Content**: Manufacturing and Industry 4.0 topics
- Process optimization
- IoT integration
- Digital manufacturing

## 📋 Compiling Options

### Using pdflatex (Command Line)
```bash
cd src
pdflatex presentation.tex
pdflatex presentation.tex  # Run twice to update references
```

### Using latexmk (Recommended)
```bash
latexmk -pdf presentation.tex
# Clean up auxiliary files:
latexmk -c
```

### Using Overleaf (Cloud)
1. Create new Overleaf project
2. Upload all files from `src/` and `images/`
3. Set `presentation.tex` as main file
4. Use Overleaf's compile button

### Using VS Code + LaTeX Workshop Extension
1. Install LaTeX Workshop extension
2. Open `presentation.tex`
3. Use Ctrl+Alt+B to build
4. View PDF preview side-by-side

## 🐛 Troubleshooting

### Images Not Displaying
- Ensure all image files are in the `images/` folder
- Check image paths in `.tex` file use correct relative paths
- Verify image formats (PNG, JPG, PDF recommended)

### Package Not Found Errors
Install missing packages:
```bash
# Ubuntu/Debian
sudo apt-get install texlive-fonts-recommended texlive-latex-extra

# macOS (with MacTeX)
# Already included in MacTeX installation

# Manual installation
tlmgr install <package-name>
```

### Compilation Errors
1. Check for unmatched braces `{}`
2. Verify all frames have `\begin{frame}` and `\end{frame}`
3. Look for special characters that need escaping
4. Review LaTeX log file for detailed error messages

### Layout Issues
- Adjust `xshift` and `yshift` values in TikZ coordinate specifications
- Modify column widths in two-column layouts (e.g., `0.5\textwidth`)
- Adjust font sizes: `\tiny`, `\small`, `\normalsize`, `\Large`, `\Huge`

##  Resources

### LaTeX Documentation
- [Beamer User Guide](https://mirror.ctan.org/macros/latex/contrib/beamer/doc/beameruserguide.pdf)
- [TikZ & PGF Manual](https://mirror.ctan.org/graphics/pgf/base/doc/pgfmanual.pdf)
- [Overleaf Learn LaTeX](https://www.overleaf.com/learn)

### Color Reference
- Navy Blue (template default): RGB(0, 42, 92) / #002A5C
- Code Green: RGB(0, 128, 0) / #008000
- Code Purple: RGB(128, 0, 128) / #800080

### Template Modification Guide
- Frame backgrounds: Lines 98-140
- Title page: Lines 43-95
- Frame titles: Lines 142-150
- Color definitions: Lines 15-19

## 📄 License

This template is based on HSE University standards and is provided for educational and professional use within the HSE community.

## ✨ Tips & Best Practices

1. **Keep Slides Simple**: Limit text to 3-5 bullet points per slide
2. **Use Visuals**: Include images, diagrams, or code examples
3. **Consistent Formatting**: Use template blocks and styles consistently
4. **Practice Timing**: Aim for ~1 minute per slide
5. **Mobile-Friendly**: Export PDFs with good resolution for online sharing
6. **Version Control**: Keep backups of important presentations
7. **Test Compilation**: Run compilation before final presentation
8. **Font Sizes**: Use readable sizes (minimum 18pt for body text in presentations)

##  Contributing

To improve this template:
1. Create variations for different departments
2. Add new color schemes
3. Develop themed versions
4. Share examples of effective use

##  Support
contact me @uonekvelu@edu.hse.ru

For LaTeX/Beamer questions:
- Overleaf Community: https://www.overleaf.com/learn
- TeX Stack Exchange: https://tex.stackexchange.com/

---

**Template Version**: 2.0  
**Last Updated**: January 2026  
**Built and Maintained by**: Uzochukwu Felix Onyekwelu  
