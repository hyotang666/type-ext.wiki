# NESTED-CONS-TYPE-SPECIFIER
## Description:

Helper for make nested cons type specifier.

```lisp
#?(nested-cons-type-specifier 'symbol 3)
=> (CONS SYMBOL (CONS SYMBOL (CONS SYMBOL NULL)))
,:test equal
```

### syntax
(NESTED-CONS-TYPE-SPECIFIER type num)
=> result

## Arguments and Values:

type := type specifier.

num := integer, otherwise error.

```lisp
#?(nested-cons-type-specifier 'symbol 1)
=> (CONS SYMBOL NULL)
,:test equal
```

```lisp
#?(nested-cons-type-specifier 'symbol 0)
=> NULL
```

```lisp
#?(nested-cons-type-specifier 'symbol -1)
=> NULL
```

```lisp
#?(nested-cons-type-specifier 'symbol :not-non-negative-integer)
:signals error
```

result := type specifier.

## Affected By:

none

## Side-Effects:

none

## Notes:

## Exceptional-Situations:

