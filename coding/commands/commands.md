[Command-based Programming](https://docs.wpilib.org/en/stable/docs/software/commandbased/index.html)
* [Commands] (https://docs.wpilib.org/en/stable/docs/software/commandbased/commands.html) 

[DeepWiki wpilibsuite/allwpilib](https://deepwiki.com/wpilibsuite/allwpilib/8.2-command-patterns-and-examples)

[2026](https://github.com/wpilibsuite/allwpilib/tree/2026/wpilibNewCommands/src/main/java/edu/wpi/first/wpilibj2/command)



[Lambdas](https://docs.wpilib.org/en/stable/docs/software/basic-programming/functions-as-data.html#lambda-expressions-in-java)


# Commands
* none()
* idle(Subsystem ... requirements
* runOnce(Runnable action, Subsystem ... requirements)
* run(Runnable action, Subsystem ... requirements)
* startEnd(Runnable start, Runnable end, Subsystem ... requirements)
* runEnd(Runnable run, Runnable end, Subsystem ... requirements)
* startRun(Runnable start, Runnable run, Subsystem ... requirements)
* print(String message)
* waitSeconds(double seconds)
* waitTime(Time time)
* waitUntil(BooleanSupplier condition)
* either(Command onTrue, Command onFalse, BooleanSupplier selector)
* select(Map<K, Command> commands, Supplier <? extends K> selector)
* defer(Supplier<Command> supplier, Set<Subsystem> requirements)
* deferredProxy(Supplier<Command> supplier) mmands)
* sequence(Command ... commands)
* repeatingSequence(Command ... commands)
* parallel(Command ... commands)
* race(Command ... commands)
* deadline(Command deadline, Command ... otherCommands)

# Command 
* void schedule()
* void cancel()
* ParallelRaceGroup withTimeout(double seconds) 
* ParallelRaceGroup withTimeout(Time time) 
* ParallelRaceGroup until(BooleanSupplier condition) 
* ParallelRaceGroup onlyWhile(BooleanSupplier condition)
* SequentialCommandGroup beforeStarting(Runnable toRun, Subsystem ... requirements)
* SequentialCommandGroup beforeStarting(Command before)
* SequentialCommandGroup andThen(Runnable toRun, Subsystem ... requirements)
* SequentialCommandGroup andThen(Command ... next) 
* ParallelDeadlineGroup withDeadline(Command deadline)
* ParallelDeadlineGroup deadlineWith(Commmand ... parallel)
* ParallelDeadlineGroup deadlineFor(Command ... parallel)
* ParallelCommandGroup alongWith(Command ... parallel)
* ParallelRaceGroup raceWith(Command ... parallel)
* RepeatCommand repeatedly()
* ProxyCommand asProxy()
* ConditionalCommand unless(BooleanSupplier condition)
* ConditionalCommand onlyIf(BooleanSupplier condition)
* WrapperCommand ignoringDisable(boolean doesRunWhenDisabled)
* WrapperCommand withInterruptBehavior(InteruptionBehavior interruptBehavior)
* WrapperCommand finallyDo(BooloeanConsumer end)
* WrapperCommand finallyDo(Runnable end)
* WrapperCommand handleInterrupt(Runnable handler)
* WrapperCommand withName(String name)

# Subsystem support Commands
* runOnce(Runnable action)
* run(Runnable action)
* startEnd(Runnable start, Runnable end)
* runEnd(Runnable run, Runnable end)
* startRun(Runnable start, Runnable run)

It will be handy for your subsystems to return commands that can be used to make your subsystems do the things that they are repsonsible for.

```java
public void stop() { // this returns void and takes no parameters so it is a 'Runnable' 
    // code to stop 
} 
public void start(double speed) { // this returns void, but has a non-empty parameter list, so it is NOT a 'Runnable' 
    // code to start 
}  

public Command stopCommand() {
     return this.runOnce(this :: stop); // syntax of a "method reference"
}
    
public Command stopCommand() {
    return this.runOnce(()->stop()); // syntax of a "lambda" or arrow function
}

public Command startCommand startCommand(double speed) { // use a function to make it a 'Runnable'
    return this.runOnce(()->start(speed)); // syntax of a "lambda" or arrow function
}
```

 # sample chain of commands
```java
```
