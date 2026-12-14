# Power Fx (PowerFx)

Minotaur grammar for Microsoft Power Fx canvas-app formulas (the expression
language used in .pa.yaml property values such as OnSelect, OnVisible,
Items); lexing surface engine-verified (Conformance.txt + Examples.txt pin,
GreedyLongestMatch).

## Syntax sketch

```
Set(counter, counter + 1);
If(IsBlank(txtName.Text), Notify("Name required", NotificationType.Error), SubmitForm(frmMain));
Collect(colItems, Filter(Products, Category = "Tools" && Price < 100))
```

## Coverage

- Behavior chains: statements separated by ';' (optional trailing ';')
- Operators by precedence: '||' > '&&' > comparison ('=' '<>' '<' '>' '<='
  '>=' 'in' 'exactin') > '&' concat > '+' '-' > '*' '/' > '^' power
  (right-associative) > unary '-' '!'
- Postfix: function calls f(args) and member access a.b; dotted names
  (ThisItem.Name, Color.Red, ScreenTransition.Fade) lex as one greedy
  qualified token; member access after a call uses the '.' token
- Literals: numbers (int/decimal/exponent), "strings" with "" escape,
  'quoted identifiers' with '' escape, true/false
- Records '{ Name: expr, ... }' and table literals '[ expr, ... ]'
- ThisItem / ThisRecord / Parent / Self are plain identifiers

## Deliberate exclusions and limits

- No comments (Power Fx formulas have none); control-property structure and
  app metadata live in the YAML grammar for .pa.yaml, not here
- Long lists (statement chains, argument lists, record/table items) share
  the engine's GLR path budget; very long chained formulas may exceed it,
  so keep app formulas reasonably short (the usual Power Apps guidance)
- Word keywords are separate token rules defined before <identifier> so
  same-length ties resolve to the keyword

Implements issue #318.
