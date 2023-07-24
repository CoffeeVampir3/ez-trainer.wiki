If you want to pick up where you left off, copy or move your training checkpoint that you want to pick back up from in the output directory of your training, for example: 

![image](https://github.com/CoffeeVampir3/ez-trainer/assets/48565901/6f1a9c8a-22a4-463e-8d84-eb0f8c3aa586)

Put it in the loras folder (do not rename the folder, by the way):
![image](https://github.com/CoffeeVampir3/ez-trainer/assets/48565901/516661ea-4f0d-43c4-a5d6-08e2057be490)

Start up a training session, return the parameters to what they were when you initiated training (this should be automated eventually, but for now it's manual, soz) Find your lora in the resume dropdown:

![image](https://github.com/CoffeeVampir3/ez-trainer/assets/48565901/1f9fbf9c-7229-438b-8f6d-56a3acab1ae7)

Hit the run button and you're zooming off from where you last were. Note that the epochs are cumulative, so if you trained 2 epochs, and you set it to train 2 total epochs, it just won't do anything. So if you want to train more epochs, set it to something more than the previous training run.