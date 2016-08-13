
#summary Information on how to implement a custom individual for WEvo2 library.
#labels Phase-Implementation

= Introduction =

So, you want to create your own individual in WEvo2. Before proceeding, ask yourself - did you already answered the question: "how do I want to encode a solution to my problem?". 

Let's have a look at an example of [http://code.google.com/p/wevo2/source/browse/trunk/wevo/wevo.core/src/main/java/engine/individuals/Permutation.java Permutation individual]. This individual was mentioned in the IntroductionToEvolutionaryAlgorithms as a good form eof encoding a TSP instance solution.

So, what does it take to implement an individual?

1. You have to create a class representing your individual.
{{{
public class Permutation implements Serializable {
  ...
}
}}}

_Note: if you want to use your individual in distributed algorithm, or store it physically somewhere (a file or database), make your class Serializable. Notes on how to do that correctly can be found in Joshua Bloch's [http://java.sun.com/docs/books/effective/ Effective Java]._

2. Create an internal representation of the solution encoding.
{{{
/** Chromosome of the individual. */
private final int[] values;
}}}
In this case we decided to use integer values to store numbers. Obvious choice, isn't it?

3. Create constructors or factory methods.

4. You should provide accessors for the encoding.
{{{
public int[] getValues() {
  return this.values.clone();
}
}}}
_Note: it's good and safe style to provide only these accessors that are needed for your purposes. It's also a good idea to form immutable individuals, so that you do not modify anything unintetionally.__

5. For your convenience, it would be good to provide `toString` method that will print your individual to the output in some human-readable form. It's not crucial for the individual, but how will you recognize and use your solution after it's already found?

6. Provide a `public int hashCode()` and `public boolean equals(Object object)` methods.
{{{
/** {@inheritDoc} */
@Override
public int hashCode() {
  return Arrays.hashCode(values);
}

/** {@inheritDoc} */
@Override
public boolean equals(final Object object) {
  if (object == null || !(object instanceof Permutation)) {
    return false;
  }

  final Permutation that = (Permutation) object;
  return Arrays.equals(this.values, that.values);
} 
}}}

_Note: this step is mandatory and has to be implemented consciously and carefully. Joshua Blochs http://java.sun.com/docs/books/effective/ Effective Java] covers that problem in every detail.

7. It will also be good to provide a method that creates a random individual of your type, ensuring the contract for it.

That's it, you're ready to use your individual in your evolutionary algorithm!

_Note: we strongly encourage - especially, if your individual is complex - to write unit tests checking that everything works as you desired._

= Details =

  * Full source code for this tutorial is available [http://code.google.com/p/wevo2/source/browse/trunk/wevo/wevo.core/src/main/java/engine/individuals/Permutation.java here].


_-- Is this wiki page useful? Let us know (using our issue tracker or by leaving a comment below), if you have any hints on improvement! --_