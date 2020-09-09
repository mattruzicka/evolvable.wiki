# The Evolvable String Tutorial

In this example project for the [Evolvable](https://github.com/mattruzicka/evolvable) Ruby gem, we'll walk through a simplified implementation of the [Evolvable Strings](https://evolvable.dev/strings) demo project by following the steps defined in Evolvable's [Getting Started](https://github.com/mattruzicka/evolvable) guide.

The source code for this demo can be found [here](#). To see a more interesting version in action, check out the open-sourced [evolve string](https://github.com/mattruzicka/evolve_string) command-line program.


### Step 1
"Include the Evolvable module in the class for the instances you want to evolve."

We want to build instances that can evolve to match a given string, so `EvolvableString` seems like a fine name.

```ruby
class EvolvableString
  include Evolvable
end
```

The name of your "evolvable" class can be anything; the important thing is that it includes the `Evolvable` module which enables evolutionary behaviors.


### Step 2
"Implement a .gene_space class method, define any gene classes referenced by it, and include the Evolvable::Gene module for each."

In the context of Evolvable, a "Gene" can be thought of as an object that in some way affects the behavior of the instance and which can be (randomly initialized)[], (swapped)[], and (mutated)[]. It is a gene's job to encode how to initialize and access data from a range of possible values.

We'll complete this step in two parts. First, we'll define the `.gene_space` method.


```ruby
class EvolvableString
  # ...

  TARGET_STRING = 'supercalifragilisticexpialidocious'

  def self.gene_space
    { char_genes: { type: 'CharGene', count: TARGET_STRING.length } }
  end
end
```

This configures the types of genes that we want for each evolvable instance. In theory, we're configuring a hyperdimensional mapping of all the possible instance gene values, a hyperdimensional "gene space".

`TARGET_STRING` is hardcoded to be what our evolvable instances to evolve towards.

Often there is no known target when working with evolutionary algorithms, but here we have hardcoded the `TARGET_STRING` for the sake of simplicity.

We've decided to use `CharGene` objects which will each represent one letter in the strings we want to evolve. The number of char genes for each instance is hardcoded to equal the length of our target string. This is one of the simplifications of the [Evolvable Strings](https://evolvable.dev/strings) demo which uses a separate length gene to determine the number of char genes for each instance.

Let's now define the CharGene class.


```ruby
class CharGene
  include Evolvable::Gene

  CHARS = ('a'..'z').to_a

  def to_s
    @to_s ||= CHARS.sample
  end
end
```

Including the `Evolvable::Gene` module enables our CharGene objects to undergo evolutionary operations such as [crossover](#Crossover) and [Mutation](#Mutation) in order to evolve for new generations of evolvable string instances.

In the code above, the `CHARS` array contains lowercase letters of the alphabet from which the `#to_s` method randomly picks a letter when invoked for the first time. It is important that the data for a particular gene never change. Ruby's or-equals operator `||=` is super useful for memoizing gene attributes. In this code, it is used to randomly pick a letter only once and return the same letter for the lifetime of this object.

We can write whatever methods we want to express our genes. The `#to_s` method was chosen since this gene represents a 1-letter string that will be joined with other 1-letter strings to compose the final output.

Now that we've defined our gene space and gene classes, we can implement how we want to evaluate various instances in comparison to each other.

### Step 3
"Implement a #value instance method on the evolvable class you defined in step 1."

```ruby
class EvolvableString
  # ...

  def value
    value = 0
     find_genes(:char_genes).each_with_index do |gene, index|
       value += 1 if gene.to_s == TARGET_STRING[index]
     end
     value
  end
end
```

This method uses the [Evolvable#find_genes](#) helper method to find all the gene objects that were configured under the `char_genes` key in `.gene_space`. It then iterates over each CharGene instance and compares its one-letter string with the target string. The "value" returned by this method equals the number the number of letters that the instance has in common with the target string.

In the next step when we start evolving populations of evolvable string instances, this value is used to select instances whose genes will be used to initialize future generations of instances. The Evolvable gem seeks to give you complete control in how you evaluate instances and populations. See [Evaluation](#Evaluation) for more.


### Final Step
"Initialize a population and start evolving."

Check out the below section on [Populations](#Populations) for details on working with population objects, but here's the simplest way:
```ruby
population = EvolvableString.new_population
population.evolve(goal_value: 34) # Might take a few seconds, but we can speed it up.
```
You can try this for yourself by loading everything previously defined in IRB. Or perhaps more quickly by, by cloning the (evolvable repo)[https://github.com/mattruzicka/evolvable] and running `bin/console` at the command line in the evolvable directory.

The below code should return "supercalifragilisticexpialidocious"
```ruby
population.best_instance.find_genes(:char_genes).join
```

### What's Happenning?
It'd be nice if we could get some better insight into what's happening when we run `population.evolve`. We can do this by defining the [before_evolution](#before_evolution) hook which runs after each generation's [evaluation](#Evaluation) and before each [evolution](#Evolution). We'll output the best instance's string representation, string matches count, and evolutions/generations count.

```ruby
class EvolvableString
  # ...
  def self.before_evolution(population)
    best_instance = population.best_instance
    puts "#{best_instance} | #{best_instance.value} matches | Generation #{population.evolutions_count}"
  end

  # ...

  # We've also extracted the `find_genes(:char_genes).join` code from above
  # so our instance knows how to implicitly cast itself to a string.
  def to_s
    find_genes(:char_genes).join
  end
end
```

Now when initializing a new population and running `#evolve`, you should see the output. Having this information helps with experimenting with gene configurations, evaluation definitions, and other evolvable configurations.

For this particular program, I've found that drastically increasing the probability that a char gene for a particular instance undergoes a single letter [mutation](#Mutation) can speed up the number of generations it takes to hit the target. You can experiment with this setting like so: `population.mutation.probability = 0.8`

This basically says that 80% of the instances from each generation should undergo one mutation on one gene. While this high probability seems to work really well for this simple program, typically 0.8 would be far too big. A more sane probability of 0.03 has been chosen as the default.

### Thanks for following along!

To hear about future blog articles, presentations, and evolvable happenings, sign up for [The Evolvable Newsletter](#).