Currently datasets are supported for text completion (more options will be coming soon) they should be formatted like this:

Json Lines Format
```jsonl
{"text": "Data1"}
{"text": "Data2"}
{"text": "Data3"}
```

Json Format
```json
[
    {"text": "Data1"},
    {"text": "Data2"},
    {"text": "Data3"}
]
```

The "text" here is the dataset label, when you go to load the dataset in the trainer it must match the dataset:
![image](https://github.com/CoffeeVampir3/ez-trainer/assets/48565901/8e6331c8-190c-4c8a-8fb0-92632608f7bb)

If this is your dataset, the dataset label must match or the dataset will fail to load:
```jsonl
{"Cars": "Cougar"}
{"Cars": "Mazda"}
{"Cars": "Pinto"}
```
![image](https://github.com/CoffeeVampir3/ez-trainer/assets/48565901/e3da3449-f8c3-4266-8776-e660e208de04)
