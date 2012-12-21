## Cycle Detection
### Variables

Combination of lazy variable evaluation and last win strategy leads to stack overflow errors on some inputs. As variable can reference any variable accessible in its scope, it is possible to create variable cycles:

    // variables cycle
    @first: @second;
    @second: @first + 1;

Fortunately, expression evaluation in less has no side effects and does not influence the state in any way. If the evaluation algorithm encounters the same variable second time, variables are in cycle and less4j produces an error. 

    ERROR 6:12 Cyclic references among variables: @second (6:12) -> @third (2:10) -> @first (3:9) -> @second (1:9)

If it would be possible to write a to change a value of less variable during the evaluation, variables cycle detection would not be that easy. I think it would be NP-hard, but I have not done formal proof so I may be wrong.

### Mixins

Mixins can lead into cycles too:

    .mixin {
      .mixin();
    }

Detecting mixins cycles is harder then detecting variables cycles. Mixins can and do influence the state, so mixin can call itself without being in cycle:

    .conditional(@a) {
      color: blue;
    }

    // mixin calls itself, but there is no cycle
    .conditional(@a) when (@a > 10) {
      padding: @a;
      .conditional(@a - 1);
    }

    #usePlace {
      .conditional(13);
    }


compiles into: 

    #usePlace {
      padding: 13;
      padding: 12;
      padding: 11;
      color: blue;
    }

However, very similar less would cycle:

    .conditional(@a) {
      color: blue;
    }

    // cycle
    .conditional(@a) when (@a > 10) {
      padding: @a;
      .conditional(@a + 1);
    }

    #usePlace {
      .conditional(13);
    }


In addition, each mixin has access to all variables defined in its caller, so all caller variables act like additional "hidden parameters":

    .button() when (@a>10) {
      .button();
    }

    #maybeCycle {
      @a: 11; // causes stact overflow
      // @a: 2; // uncomment to remove stack overflow
     .button();
    }

It is possible to detect cycles in some special situations e.g. if the cycle repeats the same state multiple times, but detecting them in all cases is most likely NP-hard problem.

Possible solution:
Possible solution would be to detect unusually long mixins chains or measure memory and stop generation prior to stack overflow. We could then make some attempt to detect the cycle and print the most likely candidate.

