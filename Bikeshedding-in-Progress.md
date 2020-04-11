## Funky Control

1. Pattern matching to compute an explicit environment or abort is currently *p* `:=` *e*.
2. Prioritization is currently `%`: *e1* `%` *e2* gives the value of *e1* without evaluating *e2* unless *e1* `'abort`s, in which case *e2* is evaluated instead. *b* `;` *e1* `%` *e0* is our "if *b* then *e1* else *e0".
3. Effect masking is currently `'`*a* `\` *e*: *e* is evaluated after disabling the most local handler for effect `'`*a*. In particular `('abort \ 'abort() % 'inner) % 'outer` yields `'outer`.

## Magic Effects

4. Failure is currently `'abort`.
5. Accessing inputs is currently done with `'field` for POST data, `'param` for GET data, and `'meta` for metadata coming from `pandoc`.