In this page we describe how you can implement your own MuZero or AlphaZero agent within our framework and how to apply them on new or existing environments.

## Designing new Agents
Creating a new agent consists of two simple steps:
 1. Designing a new neural network architecture.
 2. Defining a your implementation in the pool of architectures in [Agents/__init__.py](https://github.com/kaesve/muzero/blob/master/Agents/__init__.py).

The agents are best designed within classes, which will receive the ```net_args``` content from the **ModelConfig** and a Game instance defined in [Games/__init__.py](https://github.com/kaesve/muzero/blob/master/Games/__init__.py). For AlphaZero, it is important that models receive the game observations as inputs, and output the canonical predictions pi and V. These should be wrapped in a class attribute ```self.Model```, which is a Keras.Model. For MuZero, there exist two input tensors, the observation input and the action input. Furthermore, the MuZero agent must define 5 unique class attributes which are all a Keras.Model. The first three models are the ```self.encoder```, ```self.dynamics```, and ```self.predictor``` network, which represent h, g, en f, from MuZero respectively. Then the other two networks are called ```self.forward``` and ```self.recurrent```, these models wrap the three individual models conveniently within a larger graph. Optionally, you can define a sixth neural network for MuZero ```self.decoder``` which allows the functionality to train a decoder simultaneously with the rest of MuZero. This also allows you to 'leak' gradients from the decoder back to the MuZero model. 

## Designing new Games
To implement a new game, one should override the abstract [Games/Game.py](https://github.com/kaesve/muzero/blob/master/Games/Game.py) class. By adhering to this framework, and looking at the existing child classes, implementing games should be relatively straight-forward. It is important to note that environment states provided by the game class should be memory-less, that is, the full environment can be recovered from a current environment state. Or more concretely, the Game class should not memorize anything, all information must be stored within the environment state. 

After implementing the logic for your own game, two more steps are needed:
 1. Define a (key)-(class reference) pair in the [Games/__init__.py](https://github.com/kaesve/muzero/blob/master/Games/__init__.py)'s Games dictionary.
 2. Define an else-if entry within the ```game_from_name``` function within [Main.py](https://github.com/kaesve/muzero/blob/master/Main.py) in order to call this environment using the ```train``` API.

After that, the framework should be able to run agents on your new environment. 
