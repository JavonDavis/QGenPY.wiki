Questions in QGen are generated based on a template file defined using YAML syntax. 

Now take for example we wanted to generate a number of questions asking students to calculate the sum of two numbers. The following could be used to generate such questions. 

```
SimpleAddition:
  title: 'Simple addition question'
  type: 'numerical'
  params:
    a:
      randint:
        start: 1
        end: 100
    b:
      randint:
        start: 1
        end: 100
  body: >
          # What is the value of the following? 
          
          {a} + {b}
  answer:
    - '${a} + {b}$'
```

This example demonstrates how to structure a template file. The first line defines the title for the template file and then the tags to define the various components of the question are defined under it. 

The title tag defines what the title of each question will be when imported into systems such as Moodle and also defines what the output file will be named. 

The type tag defines what type of question this will be, whether multichoice, shortanswer, truefalse or numerical. These types are defined according to Moodle specifications and can be read upon more at https://docs.moodle.org/23/en/Moodle_XML_format

The params tag is used to define the various parameters that can be used to ensure the questions are random. Built in functions are provided to assist in this process but feel free to write your own code to assist. 

The body tag is used to define the body of the question, this is how the question will appear to the user and is defined using Markdown syntax. 

The answer tag then defines what the answer of the question is. 