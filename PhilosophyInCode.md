

# Moral Philosophy of Preconditions

---

Take 3 preconditions for 3 different functions:

- The input list is sorted
- The input list is of size 3 or greater
- The number 3 is somewhere in the list

[//]: # (Vertical slide)

You can do one of two things:
- Exit in error
- Attempt to continue

---

## Deontology 

(the Emanuel Kant one)

[//]: # (Vertical slide)

> Act only according to that maxim whereby you can at the same time will that it should become a universal law.

If everyone was to cheat on a test, they'd all get the same score.
<!-- .element: class="fragment" -->

If everyone took 200 napkins there would be no more napkins
<!-- .element: class="fragment" -->

[//]: # (Vertical slide)

Would I want to live in a world where someone doesn't check their preconditions?
<!-- .element: class="fragment" -->

What would the world be like if no one checks their preconditions?
<!-- .element: class="fragment" -->

So every function should check preconditions! Both for them and those they call.
<!-- .element: class="fragment" -->

[//]: # (Vertical slide)

Notes on optimization and compilation.

---

## Psychological Egoism

Everyone always acts in their own interest

[//]: # (Vertical slide)

Someone only donates to charity to feel good about themselves.

People only have friends to gain favour.
<!-- .element: class="fragment" -->

<sub><sup>No one really thinks like this</sup></sub>
<!-- .element: class="fragment tiny" -->


[//]: # (Vertical slide)


I will only ever assert my own preconditions as others will only ever assert their preconditions.

My function looks out for it's self and expects all others to do the same
<!-- .element: class="fragment" -->

My function does not check the preconditions of functions it calls, that's not on me
<!-- .element: class="fragment" -->

---

## Utilitarianism

Introduce more happiness than was there before

Trolley problem -> surgical problem
<!-- .element: class="fragment" -->

[//]: # (Vertical slide)

For Preconditions:

Will checking this precondition introduce more happiness into the world or less?
<!-- .element: class="fragment" -->

If I threw an exception often would that create joy?
<!-- .element: class="fragment" -->

If I attempt to carry on regardless would that create more joy?
<!-- .element: class="fragment" -->

Should I allow invalid use of an API without complaining to keep people happy?
<!-- .element: class="fragment" -->

---

## Existentialism

(Almost Nihilism)

[//]: # (Vertical slide)

Camus calls these ideas "intellectual suicide":

A leap of faith suspending all logical and rational thought by attempting to find meaning where there is none.
<!-- .element: class="fragment" -->

[//]: # (Vertical slide)

Camus instead believes in "revolt":
<!-- .element: class="fragment" -->

You should become aware of the absurd and irrational and instead of attempting to find meaning in them, embrace meaningless-ness
<!-- .element: class="fragment" -->

[//]: # (Vertical slide)

Or:

There is no meaning in life so you are free to make your own decisions

[//]: # (Vertical slide)

For Preconditions:

Don't pretend the precondition doesn't exist, face it,
<!-- .element: class="fragment" -->

do whatever you want, 
<!-- .element: class="fragment" -->

preconditions don't matter, 
<!-- .element: class="fragment" -->

if there's a bug the caller will deal with it
<!-- .element: class="fragment" -->

---

## What's the point Ray?

Style, 
<!-- .element: class="fragment" -->

consistency
<!-- .element: class="fragment" -->

and bug prevention.
<!-- .element: class="fragment" -->
