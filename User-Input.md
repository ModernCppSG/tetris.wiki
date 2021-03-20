# What is the User Input

User Input (best version in `user-input-with-class` branch and "easy" version in `user-input` branch) is responsible for capturing every key pressed by the player (the user) and make it available to the part of the software (the Tetris game) that need to consume this information.

# How it is done

User Input is a [Singleton Class](https://www.tutorialspoint.com/Explain-Cplusplus-Singleton-design-pattern), accessible by the `UserInput UserInput::getInstance()` function member and assumes that it is **the only** part of the software that gets information from `stdin` (file descriptor `0`).

It has a `void UserInput::initUserInput()` function member that needs to be called before begins to get pressed keys by the player.

In order to get the keys, the `void UserInput::loopReadInput()` function member is meant to be called from a thread. Let's call it `ui`. And to stop the keypress capturing loop, the `void UserInput::stopLooping()` needs to be called. After that, the thread may be joined: `ui.join()`.

While the `ui` thread is alive, every (wanted) key is stored in a queue and one may get the first Key from that queue calling `Key UserInput::popKey()'. This `popKey()` member function is thread-safe and can be called from a loop, observing if the queue is empty with the `bool UserInput::isEmpty()`.

## Example:

``` c++
int main() {

//...

    // get instance of UserInput
    UserInput& userInput{UserInput::getInstance()};

//...

    // launch thread for UserInput::loopReadInput
    std::thread ui(&UserInput::loopReadInput, &userInput);

//...

    // looping to get pressed keys
    bool keepLooping = true;
    Key key;
    while(keepLooping) {
        if (!ui.isEmpty()) {
            key = ui.popKey();
        }
    }

//...

    // ask UserInput loop to stop
    userInput.stopLoop();

//...

    // joint thread
    if(ui.joinable()) {
        ui.join();
    }

    // make terminal turn to its "normal" behaviour (actually optional)
    userInput.endUserInput();

//...

}
```