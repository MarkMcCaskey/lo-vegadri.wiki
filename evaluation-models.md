# Evaluation models

As part of defining a computational Lojban, we need to define the ways in which Lojban can be evaluated.

The current implementation is using two models, which will be reconciled later.

## Lambda calculus

A common evaluation model for functional languages.  The current Haskell implementation is using a modified/partially implemented simply-typed lambda calculus.

Lambda calculus is useful for expressing passing functions around.  It may not be the best evaluation model for Lojban, but it seems promising so far.

The Lambda calculus model is currently just for mekso.

## Datalog

A Datalog evaluation is also used.  This part is significantly less explored and will need to be changed.  Relationships are expressible in Lambda calculus with non-deterministic evaluation  and these two methods should be unified.

The Datalog model is currently just for selbri.

  
  
## Anaphora

The system of self-reference  (specifically the context (as well as analysis)) needs to formalized.  Comonads may be a good fit here. 

## Illocutionary presuppositions

This is an area that I'm actively looking into.

The lack of formalization of this aspect presents a major challenge to computer implementations of Lojban, especially for more abstract uses.

In order to handle this, we will distinguish between illocutionary and perlocutionary speech acts.  Put more plainly, statements that have *side-effects* need to be handled differently than *pure* statements.  In Haskell effectful computation can be represented monadically.  However the actual requirements needed to perform such computation are expressed very elegantly by the categorical dual to monads, comonads.  This formalization is called [*coffects*](https://www.cl.cam.ac.uk/~dao29/publ/coeffects-icfp14.pdf) or see this [interactive explanation](http://tomasp.net/coeffects/).