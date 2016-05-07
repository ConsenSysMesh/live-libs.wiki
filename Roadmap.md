(For now this is a bit of a brain dump. Hopefully it will become more organized over time.)

> "Make no little plans; they have no magic to stir [the] blood..."
> --Daniel Burnham

# Getting to 1.0

To me, when a project runs on Ethereum, reaching version 1.0 means that its primary contract address is set permanently, and that any future modifications to its behavior will happen via other smart contracts. So, "getting to 1.0" will mean the live-libs contracts take on some of the characteristics of a [DAO](https://en.wikipedia.org/wiki/Decentralized_autonomous_organization). (Yikes) Also, it seems like the system should eat its own dog food, probably using libraries that it's storing itself.

The live-libs system should be built on 3 pillars:
* Stateless [libraries](https://github.com/ethereum/wiki/wiki/Solidity-Features#libraries-without-inheritance)
* Documentation
* Tests that can be run statically (no gas costs) to verify library behavior

We are going to need a solution for inter-library dependencies.

Since this is all being built on Ethereum, a computer with a built-in currency, there are opportunities for financial incentives for contributors to the live-libs ecosystem.

Initial ideas for how to incentivize behavior to grow the system:
* Library authors "ransom" their code: the community must pay N ether in order for the library to become available (N is set by the author)
* Test authors register their tests during the "ransom" period, and these are used to determine whether a library will be released
* The authors (library and test) of a released library are granted tokens
* More tests can be registered at any time, and these authors may receive tokens
* Need a way to reward documentation ... although it's unlikely that a library will be successfully "ransomed" without great documentation ... but need a way to reward ongoing documentation
* After a lock-out period, token holders should be able to withdraw ether for their tokens
* Someone needs to be incentivized to run the tests continually (libraries can selfdestruct or disable themselves)
* Are new versions ransomed just like the initial version?

Problems to solve:
* How do people write tests against code that's not released? => it is released on morden!
