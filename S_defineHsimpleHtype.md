# DEFINE-SIMPLE-TYPE
## Description:

Short hand for defining new type and its predicates.

```lisp
#?(define-simple-type(octet)
    '(unsigned-byte 8))
:expanded-to (EVAL-WHEN(:LOAD-TOPLEVEL :COMPILE-TOPLEVEL :EXECUTE)
	       (DECLAIM(INLINE OCTET-P))
	       (DEFTYPE OCTET()
		 '(UNSIGNED-BYTE 8))
	       (DEFUN OCTET-P(ARG)
		 (TYPEP ARG 'OCTET))
	       '(OCTET OCTET-P))
```

```lisp
#?(define-simple-type(symbols (:element-type symbol)
			      (:element-predicate symbolp)))
:expanded-to (EVAL-WHEN(:LOAD-TOPLEVEL :COMPILE-TOPLEVEL :EXECUTE)
	       (DECLAIM(INLINE SYMBOLS-P))
	       (DEFUN SYMBOLS-P(ARG)
		 (VALUES(IGNORE-ERRORS(EVERY #'SYMBOLP ARG))))
	       (DEFTYPE SYMBOLS(&OPTIONAL ARG)
		 (IF (EQ '* ARG)
		   '(SATISFIES SYMBOLS-P)
		   (NESTED-CONS-TYPE-SPECIFIER 'SYMBOL ARG)))
	       '(SYMBOLS SYMBOLS-P SYMBOLP))
```

### syntax
(DEFINE-SIMPLE-TYPE (name &rest option\*) &body body)
=> result

## Arguments and Values:

name := symbol, otherwise error.

```lisp
#?(define-simple-type("octet")
    '(unsigned-byte 8))
:signals type-error
,:lazy t
```

option* := (option-key option-value)

option-key := (member :predicate :element-type :element-predicate)

option-value := see below

### option-values

#### :predicate option-value := symbol, otherwise error.

```lisp
#?(define-simple-type(octet(:predicate "bad-example"))
    '(unsigned-byte 8))
:signals error
```

:predicate specifies defined predicate name.

```lisp
#?(define-simple-type(octet (:predicate |example|))
    '(unsigned-byte 8))
:expanded-to (EVAL-WHEN(:LOAD-TOPLEVEL :COMPILE-TOPLEVEL :EXECUTE)
	       (DECLAIM(INLINE |example|))
	       (DEFTYPE OCTET()
		 '(UNSIGNED-BYTE 8))
	       (DEFUN |example|(ARG)
		 (TYPEP ARG 'OCTET))
	       '(OCTET |example|))
```

Unless specified, predicate name is made automatically by concatenating specified typename with "-P".

Remember CL:DEFSTRUCT.

#### :element-type option-value := type-specifier, otherwise unspecified.

:element-type specifies list element type.

```lisp
#?(define-simple-type(strings (:element-type string)))
:expanded-to (EVAL-WHEN(:LOAD-TOPLEVEL :COMPILE-TOPLEVEL :EXECUTE)
	       (DECLAIM(INLINE STRINGS-P))
	       (DEFUN STRINGS-P(ARG)
		 (VALUES(IGNORE-ERRORS(EVERY #'STRING-P ARG))))
	       (DEFTYPE STRINGS(&OPTIONAL ARG)
		 (IF (EQ '* ARG)
		   '(SATISFIES STRINGS-P)
		   (NESTED-CONS-TYPE-SPECIFIER 'STRING ARG)))
	       '(STRINGS STRINGS-P STRING-P))
```

#### :element-predicate option-value := function-designator, otherwise unspecified.

```lisp
#?(define-simple-type(strings (:element-predicate :not-function-designator)
			      (:element-type string)))
=> unspecified
```

:element-predicate specifies function designator which tests list element.

```lisp
#?(define-simple-type(strings (:element-type string)
			      (:element-predicate stringp)))
:expanded-to (EVAL-WHEN(:LOAD-TOPLEVEL :COMPILE-TOPLEVEL :EXECUTE)
	       (DECLAIM(INLINE STRINGS-P))
	       (DEFUN STRINGS-P(ARG)
		 (VALUES(IGNORE-ERRORS(EVERY #'STRINGP ARG))))
	       (DEFTYPE STRINGS(&OPTIONAL ARG)
		 (IF (EQ '* ARG)
		   '(SATISFIES STRINGS-P)
		   (NESTED-CONS-TYPE-SPECIFIER 'STRING ARG)))
	       '(STRINGS STRINGS-P STRINGP))
```

body := as CL:DEFTYPE body.

result := list which contains new defined type name and its predicates.

## Affected By:

none

## Side-Effects:

Define new type and functions.

## Notes:

## Exceptional-Situations:

when :element-predicate specified without :element-type, an error is signaled.

```lisp
#?(define-simple-type(strings(:element-predicate stringp)))
:signals error
```

when body is empty without :element-type, an error is signaled.

```lisp
#?(define-simple-type(octet))
:signals error
```

when :element-type is spcified with body, an error is signaled.

```lisp
#?(define-simple-type(strings(:element-type string))
    '(satisfies strings-p))
:signals error
```

