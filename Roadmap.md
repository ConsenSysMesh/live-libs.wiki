(For now, this is a bit of a brain dump. Hopefully it will become more organized over time.)

> "Make no little plans; they have no magic to stir [our] blood..."
> --Daniel Burnham

## Getting to 1.0

To me, when a project runs on Ethereum, reaching version 1.0 means that its primary contract address is set permanently, and that any future modifications to its behavior will only happen via other smart contracts whose permissions are explicit. So, "getting to 1.0" will mean the live-libs contracts take on some of the characteristics of a [DAO](https://en.wikipedia.org/wiki/Decentralized_autonomous_organization). (Yikes) Also, it seems like the system should/could eat its own dog food, using libraries that it's storing itself.

The live-libs system will be built on 3 pillars:
* Stateless [libraries](https://github.com/ethereum/wiki/wiki/Solidity-Features#libraries-without-inheritance)
* Excellent documentation
* Tests that can be run statically (no gas costs) to verify library behavior

Since this is all being built on Ethereum, a world-wide computer with a built-in currency, there are opportunities for financial incentives for contributions to the live-libs ecosystem.

Initial ideas for how to incentivize behavior to grow the system:
* Library authors "ransom" their code: the community must pay N ether in order for the library to become available (N is set by the author)
* Test authors register their tests during the "ransom" period (on Morden), and these tests are used to determine whether a library will be released
* The authors (library and test) of a released library are granted tokens
* More tests can be registered post-release, and these authors may receive tokens (see: problems)
* Initial excellent documentation will help the author get their ransom (see: problems)
* After a lock-out period, token holders should be able to exchange their tokens for ether
* Someone needs to be incentivized to run the tests continually since libraries can `selfdestruct` or disable themselves
* Are new versions ransomed just like the initial version?

### Problems to solve:
* How to reward ongoing testing
* How to reward ongoing documentation
* Use a different word than "ransom" since it has negative connotations, and could even be triggering to some people

### Crazy ideas:
* Create a protocol to allow distributed test-runners to form consensus per library's tests
  * This allows us to have a test network that can see both morden and live networks (staging => prod)
  * The test-runners earn tokens