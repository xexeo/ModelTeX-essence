![ModelTeX-essence](logo.svg)

# ModelTeX-essence

Alphas, state graphs, work products, activities, practices and printable state cards. Part of [ModelTeX](https://github.com/xexeo/ModelTeX).

**Status:** v0.1.0 — initial implementation, not a full conformance claim.
**Reference:** [Essence 1.2, section 9.7](https://www.omg.org/spec/Essence/1.2).

## Two integrated languages

Use the concise modeling commands, or the underlying TikZ styles (`essence node`, `essence edge` and the specific styles defined in the source). Placement is explicit; routing and arrow labels use the shared core.

```latex
\usepackage{modeltex-essence}
\begin{essencediagram}
  \EssenceAlpha[at={(0,0)}]{req}{Requirements}
  \EssenceWorkProduct[right=18mm of req]{spec}{Specification}
  \EssenceContains{req}{spec}{1..*}
  \EssenceState[below=12mm of req]{a}{Conceived}
  \EssenceState[right=12mm of a]{b}{Bounded}
  \EssenceSuccessor{a}{b}
\end{essencediagram}

\EssenceStateCard{Requirements}{Bounded}{2/6}{
 \EssenceCheckpoint{Scope agreed}
 \EssenceCheckpoint{Stakeholders identified}}
```

## Build and install

Install [base-magic](https://github.com/xexeo/ModelTeX-base) first.
Run `pdflatex modeltex-essence.ins` to generate the package.
Compile the manual using `pdflatex modeltex-essence.dtx` or `lualatex modeltex-essence.dtx`. Run the example from the package root with `pdflatex examples/demo.tex`.

## Scope and roadmap

Compact labelled symbols are used for work product, kernel, activity, competency, pattern and method; full symbol fidelity, kernel catalogue, interchange, and advanced card layouts remain planned.

## Declaration of AI use

Initial implementation generated with ChatGPT on 19 December 2026; human review pending.

License: LPPL 1.3c or later.
