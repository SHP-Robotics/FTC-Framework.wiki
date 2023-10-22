\*\*in progress\*\*

SHP-AI is a subsystem included in FTC-Framework. **The idea of SHP-AI is to remove (or minimize) all human error** during the autonomous period of an FTC match, and/or during any macros that can be instantiated during the tele-op phase.

This is achieved using (you guessed it) AI. The artificial intelligence uses four camera inputs, two of which are a live-feed from the two cameras mounted on the robot, and the other two cameras are pre-captured screenshots of certain positions on the field. The AI is trained using supervised reinforcement learning (the data is randomly generated, but there is always a best answer that can be derived mathematically). The AI is used to predict the X, Y, and rotational offset between the images. **You can imagine each set of two cameras, live-feed and pre-captured, are a position on the playing field, and the AI needs to find the offset.**

We cannot actually understand how the AI processes the data into offsets in its hidden layers, but assuming that it predicts the positions of the two cameras, and then performs some subtraction makes this a lot easier to comprehend.

The AI is trained in Unity, using the MLAgents plugin, and the AI is rewarded for how close it's predicted offset is to the real offset. The perfect reward is 0, and so far we have reached -2.5! We are currently running hyperparameter searches, where a computer runs the AI training process on bunch of different parameters for the model, and the learning, and the hyperparameter that has the greatest reward (closest to 0 error) is used to train the AI.

~ William S.