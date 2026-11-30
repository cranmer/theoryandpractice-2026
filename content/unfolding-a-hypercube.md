Title: Unfolding a Hypercube
date: 2026-08-10
Slug: unfolding-a-hypercube
Category: Blog
Tags: math, geometry, Claude, agentic AI
Authors: Kyle Cranmer
Summary: A new interface for the 4D Rubik's cube that lays the puzzle out flat — eight ordinary Rubik's cubes in a solid cross — next to the projection everyone else draws.
Status: draft 

A couple of weeks ago I [ported MagicCube4D to the browser]({filename}/four-dimensional-rubiks-cube.md), a
four-dimensional Rubik's cube that Don Hatch and Melinda Green have been developing since 1988. That
was a port: the interesting mathematics was already there and my job, with [Claude
Code](https://claude.com/claude-code), was mostly to move it somewhere people could reach it.

This is the first part that isn't a port. It's a new way of drawing the puzzle, and as far as I know
nothing else does it.

- **Try it:** [theoryandpractice.org/cube4d/hypercube](https://theoryandpractice.org/cube4d/hypercube/)
- **Source:** [github.com/cranmer/cube4d](https://github.com/cranmer/cube4d)

<figure>
  <a href="https://theoryandpractice.org/cube4d/hypercube/">
  <img src="{static}/images/flattened-hypercube-ui-screenshot.jpg" alt="The same hypercube drawn twice: unfolded into a solid cross on the left, projected from 4D on the right" class="img-responsive center-block">
  </a>
  <figcaption class="text-center text-muted small">The same puzzle, in the same position, drawn two ways at once. Left: unfolded into a solid cross. Right: the projection every other version draws.</figcaption>
</figure>

## A net you can hold

Cut a cardboard box along enough edges and it falls flat into a cross of six squares. That shape is
called a *net*, and it's the reason a cube is easy to think about even though you can only ever see
three of its faces at a time: you can lay the whole thing out and look at all six.

A hypercube has eight cubic cells, and it unfolds the same way — not into a flat cross of squares
but into a *solid* cross of cubes. One in the middle, one on each of its six faces, and the eighth
hanging off the end of one arm, because there's nowhere else to put it. If that shape sounds
familiar it's because Dalí painted it: the cross in *Corpus Hypercubus* is an unfolded hypercube.

Drawn that way, every cell of the puzzle is an ordinary undistorted 3×3×3 Rubik's cube. All eight are
visible at once. Nothing is foreshortened, nothing is hidden, and there is no cube-inside-a-cube
weirdness to squint past. Compare the two panes in the image above: they are the same puzzle in the
same position, and the left one you can just *read*.

## What you give up

There's a catch, and it's a good one, because it's the reason the unfolded view sits next to a
projection instead of replacing it.

A twist of a 4D puzzle is a rotation of four-dimensional space. The net has cut the hypercube along
precisely the connections a twist turns through — that's what unfolding *is* — so a twist tears it.
When you turn a single layer, roughly two thirds of the stickers that move have to jump from one arm
of the cross to another. Turn the whole puzzle and it's closer to three quarters. No rigid motion in
the net can carry them; they have to teleport.

So the net is a beautiful map and a bad film. The projection is the opposite: hard to read at rest,
honest in motion. Putting them side by side, on one puzzle that twists in both at once, gets you both
— and watching the two disagree about where a sticker went is, I think, the clearest look at
four-dimensionality on the whole site.

That's also why the app lets any pane be either. You can have three panes, and each one chooses its
own camera, its own arrangement of the cross, and whether it's projected or unfolded. Press the word
in the corner of a pane to flip it.

## The part that was nearly free

I expected the renderer to be the hard part and it turned out to be almost nothing, for a reason I
like a lot.

The existing pipeline takes a point in 4D, rotates it, and divides through by its distance from a 4D
eye — that division is what makes the projection look the way it does. When you unfold the puzzle,
every cell lands in the same three-dimensional slice of 4D space, which means the fourth coordinate
of every point comes out *exactly zero*. The perspective divide becomes a division by one. The view
rotation, the framing, and even the click-detection pass all carry on working with no special case at
all.

Unfolding the whole puzzle is one boolean and two small arrays of matrices. The same trick, it turns
out, is what already lets the engine run ordinary 3D Rubik's cubes through its four-dimensional
machinery: a 3D puzzle is just a 4D one that is flat in the fourth direction.

## Learning to steer it

The controls took three tries and the first two were worse.

The obvious thing to expose is the arbitrary choices the net makes: *which* cell goes in the middle,
*which* arm gets the extra cube. I built pickers for those. They were accurate and nobody — including
me, five minutes later — could predict what pressing one would do. I tried shrinking them to
cyclers. Still unpredictable, just smaller.

What works is asking the opposite question. Instead of "which cell should be in the middle", the
buttons say **move the middle cube up, down, left, right, front, back**. Six buttons, each moving the
middle cube one slot, with a second group of four that rotate it where it stands. Every one of them
is exactly the whole-puzzle twist that would put it there — so what you press and what you watch are
the same thing, which is the property the pickers never had.

Getting the motion to read took a while too, and the fixes were all of the form *make it move like a
thing rather than like a matrix*. Cells travel on arcs around the middle cube rather than straight
lines, because a straight line between two slots a quarter turn apart visibly cuts the corner. The
one cell that has to cross the whole cross swings out wide and around the back, rather than plowing
through everything in its way.

## Four ways to be wrong

Four bugs stand out, and what strikes me is that they were four *different kinds* of wrong. Every one
of them is written up in the project's [porting
log](https://github.com/cranmer/cube4d/blob/main/docs/porting-log.md), which I've been keeping as we
go.

**Half the arrangements were mirror images.** Cells came out inside-out, which reads as bad lighting
rather than as bad geometry — you know something's off but not what. Three attempted fixes measured
the wrong quantity. The real fix was structural: stop re-deriving each arrangement from scratch and
instead hold a *rotation* applied to one arrangement known to be right. Rotations can't flip
handedness, so the property became true by construction rather than by a check. The lesson I took:
the arrangement doesn't determine the handedness, the *path taken to reach it* does.

**The animation drew shadows instead of cells.** The obvious way to animate a turn is to run the 4D
rotation through the same machinery a twist uses. Unfolded, that's wrong twice over: mid-turn a cell
is half out of the slice the net lives in, so what gets drawn is its shadow — it flattens, passes
through itself, springs back — and it never leaves its slot anyway. Cells are solid cubes in a space
of their own, so they now travel like solid cubes.

**The buttons composed in the wrong frame.** They're named for places in the cross, and the cross
never moves, so a press belongs to the cross's frame — not the puzzle's. Composed the other way it's
right until you press something: after that, each press turns about an axis an earlier press already
carried somewhere else. One press behaved, the second did something strange, and by the third the
whole cross was rolling bodily. All of them are real moves of the puzzle; none of them is the one the
button says.

**Half turns rolled whichever way a sign fell.** A half turn has no shorter way round — both ways are
the same length and end in the same place — so the code settled the tie arbitrarily and got it right
about half the time. Against the arc it's riding, a cube reads as *slipping* rather than turning. The
only thing with an opinion about which way round is the path itself, so that's what decides now.

## What the bugs taught me about testing

Here's the part I'd want to remember on the next project.

I found the last two bugs by eye, in the browser, in about a minute each. The test suite — which is
substantial, over four hundred tests — had missed both. When Claude then wrote a test to catch the
half-turn bug, that test *passed* on the broken code.

The reason was the same in both cases: the test **sampled**. It ran a plausible random sequence of
button presses and checked the result. But whether a given cell makes a half turn depends on where
the cross has got to, and the arrangements that go wrong are a minority of a minority. The random
walk sailed straight past them.

The fix was to stop sampling and start **enumerating**. There are exactly 192 arrangements the buttons
can reach. That's a small number! The test now walks all of them and tries all twelve presses from
each — and it fails on the old code every time. The compass test had a hole of exactly the same
shape: it checked only the *opening* layout, which is the one arrangement where the buggy reasoning
happens to be right.

I think this generalizes well beyond hypercubes. When a state space is small and finite, "generate a
plausible example" is a much weaker test than "generate all of them", and it is very easy to write
the first while believing you've written the second. Being able to say *192* was the whole difference.

## Keeping your place

One small thing I'm disproportionately pleased with. When you flip a pane between projected and
unfolded, it stays looking where it was.

That's harder than it sounds, because the two modes describe an orientation differently: a projection
points all four axes somewhere on your screen, while the net has folded one of them away, and that
one has nowhere to point but straight at you. The camera can't simply carry over. What carries over
is *what the axes are doing*, which is the thing you're actually reading.

There's a compass in the corner of each pane showing where the four axes point. It's now the measure
of the thing as well as the display of it: driving the app automatically and reading the compass
positions before and after a toggle, they move by 0.000 pixels.

## What's next

Two things, both written down rather than built.

The obvious one is **animating the fold itself** — watching the projection open into the cross, and
close back up. Right now the switch is instant. Most of the machinery is already there, and there's a
[plan for it](https://github.com/cranmer/cube4d/blob/main/docs/folding-animation.md) including the
one part I expect to be fiddly and the reason to build it short before polishing it. If it works,
it's the thing that would make "these are the same puzzle" self-evident instead of merely true.

The second is that the unfolded app currently opens the 3×3×3×3 only, which is a scoping decision
rather than a limitation — every hypercube unfolds into the same cross, whatever it's sliced into.

*Everything here is open source, including the [porting
log](https://github.com/cranmer/cube4d/blob/main/docs/porting-log.md) that records the reasoning as
it happened, mistakes included.*
