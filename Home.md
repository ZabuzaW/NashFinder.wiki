# Getting started
Launch **SolveGame.java** or the **jar-file** of our _release candidates_ and pass your arguments to the program.

![Example Usage (with specific support sets)]( http://i.imgur.com/MAK26g8.jpg)
![Example Usage (without specific support sets)]( http://i.imgur.com/liMfNhn.jpg)

The program outputs nash equilibria for the given game and (optional) for specific support sets. A nash equilibrium specifies for each player which action he should play with what probability and the expected utility he receives in this outcome.

In the above example a resulting line may be `player1: 0.0 {H=0.5, T=0.5}`. It means _player1_ should play both actions with probability _50%_, his expected utility then is _0.0_.<br/>
If the result is `null`, then the program could not compute a nash equilibrium, i.e. the _LCP_ could not be solved.

# Command line arguments
* arg1 - Path to the file of the strategic game as _json-file_
  * arg1 is a _file_
  * _Example_: `examples/matching-pennies.json` 
* arg2 (_optional_) - Support sets for each player to compute solutions for
  * arg1 is an _array of strings_
  * _Example_: `[H,T][T]`, here the first player has access to actions _H_ and _T_, whereas the second player only has the action _T_.
  * If not specified, the program will compute solutions for all possible support sets

# Troubleshooting
If you are unable to built the project or error messages related to solving _LPs/LCPs/ILPs_ occur, make sure you have loaded all libraries correct.

This project uses [LPSolve](http://lpsolve.sourceforge.net) as core for the computation. To be able to interact from _Java_ with _LPSolve_, you also need the **JNI hook** of _LPSolve_.<br/>
The project [JavaILP](http://javailp.sourceforge.net/) provides a nice interface for interacting with _LPSolve_ from _Java_, this is why we also use it.

* The **JNI hook** and **JavaILP** can be found in our folder _lib_. Make sure that both _jar-files_ are in the _build path_. Our **release candidates** usually already ensure this.
* You need to have **LPSolve** installed, i.e. have its _dll_-files in your system library. You can find an installation manual for this at [LPSolve#install](http://lpsolve.sourceforge.net/5.5/Java/README.html#install)
 * We have already packed the correct _dll-files_ for **win64 systems** in our folder _lib/native_. Just copy them into your _Windows/System32_ folder.