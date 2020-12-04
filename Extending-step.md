*Chapter1: Class extention*

If default classes provided by Cliboa are not enough for you, you can create a new class and use it.
In this part, let us show you how to create a custom step for Cliboa(class extension).

In Cliboa, the module you want to use must be defined as "class".
Also, parent class of all classes must be BaseStep class.
Here, as an example, create a custom class that just outputs the log.

# The first thing you need to is create a class and extends BaseStep.

```
class CustomStep(BaseStep)
```

# Then, override a method "execute" which is actually do something(Also recommend you to override __init__).
```
c1. lass CustomStep(BaseStep)
    def __init__(self):
        super().__init__()
    def execute(self, *args):
```
# Finally, 