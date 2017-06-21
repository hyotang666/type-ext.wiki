# PROTOTYPE
## Description:

C style function prototype declaration.

```lisp
#?(prototype hoge (list)t)
:expanded-to (DECLAIM (FTYPE (FUNCTION (LIST)(VALUES T &OPTIONAL))
			     HOGE))
```

### syntax
(PROTOTYPE name (&rest param-type\*) return-type)
=> result

## Arguments and Values:

name := symbol which represents function name.

Otherwise error.

Not evaluated.

```lisp
#?(prototype "CAR" (list)t)
:signals type-error
,:lazy t
```

param-type := type-specifier

Otherwise unspecified.

Not evaluated.

```lisp
#?(prototype car (0)T)
=> unspecified
```

return-type := type-specifier

Otherwise unspecified.

Not evaluated.

```lisp
#?(prototype car (list)elt)
=> unspecified
```

result := implementation-dependent

```lisp
#?(prototype hoge (list)t)
=> implementation-dependent
```

## Affected By:

none

## Side-Effects:

none

## Notes:

## Exceptional-Situations:

