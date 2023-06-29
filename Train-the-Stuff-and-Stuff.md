### Crash Course:

## Get Thing

Clone this repo somewhere, the easiest way is to click the green button that says code on the main repo:
![image](https://github.com/CoffeeVampir3/ez-trainer/assets/48565901/7087f6ed-f2b8-4d11-89c4-6d142429a7bf)

Copy that command to a console and clone the repo somewhere.

## Install Stuff:

Install python on your machine. I'd recommend using <https://chat.openai.com/> if you aren't sure how to do this. Make sure to install python with pip.

run `pip install -r requirements.txt` in the directory you cloned earlier. You will see some stuff about things installing.

## Get model

Go to [huggingface](https://huggingface.co/) and grab a model, for the purpose of this demo lets use [airoboros-1.4)](https://huggingface.co/jondurbin/airoboros-7b-gpt4-1.4)

Click the 3 dots on this page and select clone repo
![image](https://github.com/CoffeeVampir3/ez-trainer/assets/48565901/c694b3fa-d261-4ae3-88bf-d4fffbe9fc21)

You'll see this:
![image](https://github.com/CoffeeVampir3/ez-trainer/assets/48565901/12446908-751a-4959-a61e-c1e07f9bea9a)

If you don't have git lfs installed, follow the instructions on the popup to install git lfs. Once lfs is installed, go to the `models` directory and:
run `git lfs install`
then `git clone https://huggingface.co/jondurbin/airoboros-7b-gpt4-1.4`

This will download the model from huggingface. Once it's done downloading that's it. You did the thing.

## Datasets:

I know nothing about datasets or how they work, gotta do some research lol. Right now I am using some hacky scripts to chunk large chunks of texts into json [chunkifier](https://gist.github.com/CoffeeVampir3/0f482f6681c06721da9fcd9990caf6b7) once I have a better understanding of this I'll write the stuff.
