In this iteration that kicks-off the Elaboration phase, a potential architecture for the system is devised and prototype software is written with the core functions of the wanted system in order to prove the architecture. Modeling is essential in this iteration as a good architecture must be established (doesn't need to be perfect, problems will be dealt with as time progresses and issues arise). A further iteration will be set up in this phase if there are too many problems or some polishing is required to progress.

# To be done
* Implement the 4 specified use-cases
  * [Connection](https://github.com/sophyelord/GenkidamaDP/issues/2)
  * [Code transmission](https://github.com/sophyelord/GenkidamaDP/issues/3)
  * [Computation kick](https://github.com/sophyelord/GenkidamaDP/issues/4)
  * [Result retrieval](https://github.com/sophyelord/GenkidamaDP/issues/5)
* Provide insight about the iteration

# Insight
* Need to define testing methodologies (JUnit?)
* Need to define exceptions.
* I am doing very good on laying out an architecture (using interfaces and abstract classes as means to abstraction), but not so good at detailing and implementing those abstractions... Gotta get more pragmatic.

# Post-iteration analysis
This iteration didn't end up as expected. Most use-cases where not implemented in the end as time was scarce, however solid architectural grounds have been established for future construction and a further elaboration iteration focusing on implementing the missing use-cases and refining some of the architectural details such as module placement. Also a lot of research into architectural design has gone into this iteration, so even if the progress is not so visible in the project, knowledge has become a lesser risk. For the following iterations testing will without no doubt end up being a required discipline. Although some unit testing has been done with the highest risk use-cases (compilation and packet re-transmission) the system as a whole has not been tested. This should ideally be done at the end of the prototype completion. 

As criticism for carried out activities in the iteration I've gotta say that modeling has to become a "half-discipline" that complements implementation and not a discipline that precedes implementation. Also modeling needen't be paperwork, thought experiments are OK and are sometimes less daunting, so as a COA for the future:
* Thought experiments for lightweight modeling and pre-implementation
* Implementation as means to progression and complementary to thought experiments
* Paperwork modeling to fix ideas and to review architecture