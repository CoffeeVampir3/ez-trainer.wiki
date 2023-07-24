More settings are likely to be added.

# Base Model
![image](https://github.com/CoffeeVampir3/ez-trainer/assets/48565901/6b2a67d5-fe95-48e7-b10b-932a78340b75)

This is the base model, if you see nothing in the dropdown you need to put the models into your models folder in the repo directory.

# Lora Rank, Alpha, Dropout
![image](https://github.com/CoffeeVampir3/ez-trainer/assets/48565901/e5718d34-82a9-4757-a4f1-ad7f18e3b4df)

* Lora Rank: The higher this is, the more ceiling their is for the model to learn new things. This also makes training more computationally expensive (more vram required + more time)
* Lora Alpha: The higher this is, the more strongly the LORA will fit to the training data. If you're seeing evidence of overfitting you can lower this to reduce the intensity.
* Lora Dropout: This is standard network dropout, more dropout will potentially make the network more robust. For bigger LORAs you likely want a little bit of dropout (0.01-0.05) 


# Batches
![image](https://github.com/CoffeeVampir3/ez-trainer/assets/48565901/984d67f1-e1c7-44a8-8a89-0ede9716a478)
* Batch Size: Higher batch sizes significantly reduce training time, but consume significantly more vram. If you are running oom you likely want to reduce the batch size. Bigger batches also change the training characteristics dramatically, be warned, parameters that work well at a particular batch size do not necessarily transfer to smaller or larger batches. Larger batches also increase the network accuracy.
* Sub Batch Size: This is also known as gradient accumulation, more gradient accumulation steps will act like a larger batch size in terms of accuracy, but instead of more vram it will take more time.

# Warmup, Epoch
![image](https://github.com/CoffeeVampir3/ez-trainer/assets/48565901/c59b8f03-9e1e-47e5-af3b-fc1ba5567d71)
* Warmup Steps: Warmup is thought to be helpful to ease the network into training
* Epochs: How many epochs to run over your dataset. More epochs is not necessarily better, be cautious of overfitting.

# Learning Rate and Optimizer
![image](https://github.com/CoffeeVampir3/ez-trainer/assets/48565901/d3932c2b-4f12-4c9f-b0a9-f0318c8f20df)
* Learning Rate: This number is strongly tied to the choice of optimizer. This is the hardest parameter to choose and I would recommend investigating other literature to inform your selection of the learning rate. It is extremely important but I cannot make any general recommendations at this time.
* Optimizer: The typical optimizer is AdamW, the varities of adamw are all various spins or optimizations on it. Similar to learning rate, I'd strongly encourage you to seek outside guidance to inform your choice of optimizer.

# Learning Rate Scheduler
![image](https://github.com/CoffeeVampir3/ez-trainer/assets/48565901/9a97381c-2b08-49c3-968d-776950aabb77)
* Scheduler: The scheduler can change the profile of training by adjusting the learning rate based on some dynamic or algorithmic schedule. Selecting the right LR scheduler is similarly an important topic I will defer to outside resources.