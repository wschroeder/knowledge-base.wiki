I was playing around with optimization in CL... I started with a very simplistic `add` function:

```lisp
(defun add (x y)
  (+ x y))
```

Then:

```lisp
(disassemble 'add)

; disassembly for ADD
; Size: 37 bytes. Origin: #x227C0DAB                          ; ADD
; AB:       498B4510         MOV RAX, [R13+16]                ; thread.binding-stack-pointer
; AF:       488945F8         MOV [RBP-8], RAX
; B3:       488BD6           MOV RDX, RSI
; B6:       488BFB           MOV RDI, RBX
; B9:       FF1425C000B021   CALL QWORD PTR [#x21B000C0]      ; GENERIC-+
; C0:       488B5DE8         MOV RBX, [RBP-24]
; C4:       488B75F0         MOV RSI, [RBP-16]
; C8:       488BE5           MOV RSP, RBP
; CB:       F8               CLC
; CC:       5D               POP RBP
; CD:       C3               RET
; CE:       CC10             INT3 16                          ; Invalid argument count trap
```

So that's neat.

But it's bulky, and we call the generic method `+`. Can we do better? Let's ask Lisp to optimize for speed, setting to highest level 3...

```lisp
(defun add (x y)
  (declare (optimize (speed 3)))
  (+ x y))
```

Disassemble:

```lisp
; disassembly for ADD
; Size: 15 bytes. Origin: #x227C0ECC                          ; ADD
; CC:       FF1425C000B021   CALL QWORD PTR [#x21B000C0]      ; GENERIC-+
; D3:       488BE5           MOV RSP, RBP
; D6:       F8               CLC
; D7:       5D               POP RBP
; D8:       C3               RET
; D9:       CC10             INT3 16                          ; Invalid argument count trap
```

Much better! But what is that invalid argument count trap? That's a test for arguments. Let's not worry about that and remove safety. We can also turn off debugging, but that makes no difference in this assembly:

```lisp
(defun add (x y)
  (declare (optimize (speed 3) (safety 0) (debug 0)))
  (+ x y))
```

Disassemble:

```lisp
; disassembly for ADD
; Size: 13 bytes. Origin: #x227C0F56                          ; ADD
; 56:       FF1425C000B021   CALL QWORD PTR [#x21B000C0]      ; GENERIC-+
; 5D:       488BE5           MOV RSP, RBP
; 60:       F8               CLC
; 61:       5D               POP RBP
; 62:       C3               RET
```

Okay, now, to not be "generic", we need to be specific. Let's assume we'll always be sending in simple 32-bit integers. There are a few ways to declare that, which leave us with the same disassembly. Here is one:

```lisp
(defun add (x y)
  (declare (optimize (speed 3) (safety 0) (debug 0))
           (type (signed-byte 32) x)
           (type (signed-byte 32) y))
  (+ x y))
```

Disassemble:
```lisp
; disassembly for ADD
; Size: 9 bytes. Origin: #x227C0FD6                           ; ADD
; 6:       4801FA           ADD RDX, RDI
; 9:       488BE5           MOV RSP, RBP
; C:       F8               CLC
; D:       5D               POP RBP
; E:       C3               RET
```

Muuuuuuuch better.  We have thin function overhead and the basic add function for parameters sent to the function (stored in RDX and RDI).

Another way is `(type (integer 0 100) x)` or somesuch range that fits within the 32-bit space.

But the function overhead annoys me. Is there a way to inline it? Well, inlining is relative to some other function calling it. Let's write a second function:

```lisp
(defun add-wrapper (a b)
  (add a b))

; disassembly for ADD-WRAPPER
; Size: 31 bytes. Origin: #x227C10E3                          ; ADD-WRAPPER
; 0E3:       498B4510         MOV RAX, [R13+16]               ; thread.binding-stack-pointer
; 0E7:       488945F8         MOV [RBP-8], RAX
; 0EB:       488BD6           MOV RDX, RSI
; 0EE:       488BFB           MOV RDI, RBX
; 0F1:       B904000000       MOV ECX, 4
; 0F6:       FF7508           PUSH QWORD PTR [RBP+8]
; 0F9:       B8A2635020       MOV EAX, #x205063A2             ; #<FDEFN ADD>
; 0FE:       FFE0             JMP RAX
; 100:       CC10             INT3 16                         ; Invalid argument count trap
```

Looks like it has all the safety stuff on, and it ultimately jumps to the add function (which is a nice stack-saving optimization over call). So let's do the basic optimization:

```lisp
(defun add-wrapper (a b)
  (declare (optimize (speed 3) (safety 0) (debug 0)))
  (add a b))

; disassembly for ADD-WRAPPER
; Size: 15 bytes. Origin: #x227C1176                          ; ADD-WRAPPER
; 76:       B904000000       MOV ECX, 4
; 7B:       FF7508           PUSH QWORD PTR [RBP+8]
; 7E:       B8A2635020       MOV EAX, #x205063A2              ; #<FDEFN ADD>
; 83:       FFE0             JMP RAX
```

Okay. Can we do better? You can declare functions that you want to inline:

```lisp
(defun add-wrapper (a b)
  (declare (optimize (speed 3) (safety 0) (debug 0))
           (inline add))
  (add a b))

; disassembly for ADD-WRAPPER
; Size: 9 bytes. Origin: #x227C1876                           ; ADD-WRAPPER
; 6:       4801FA           ADD RDX, RDI
; 9:       488BE5           MOV RSP, RBP
; C:       F8               CLC
; D:       5D               POP RBP
; E:       C3               RET
```

Niiiiice.

If you were wondering how Lisp can achieve C-like or better-than-C performance, it has to do with good compiler hints in performance-critical areas. Get it right first, then optimize.
