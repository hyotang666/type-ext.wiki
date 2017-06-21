# MAYBE
## Description:

Short hand for (or null ...)

```lisp
#?(typep nil '(maybe string))
=> T
```

```lisp
#?(typep "" '(maybe string))
=> T
```

```lisp
#?(typep T '(maybe string))
=> NIL
```

## Compound Type Specifier Kind:

Specializing.

## Compound Type Specifier Syntax:

(maybe &optional type)

When type is not specified, it represents T.

```lisp
#?(typep nil '(maybe))
=> T
```

## Compound Type Specifier Arguments:

type := type-specifier

## Compound Type Specifier Description:

