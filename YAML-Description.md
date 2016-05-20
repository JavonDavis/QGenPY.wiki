All the possible tags currently available in a YAML configuration file

```YAML
QuestionTitle:
  title: 'title'
  type: 'type'
  correct_feedback: 'Correct feedback'
  incorrect_feedback: 'Incorrect feedback'
  correct_answer_weight: weight #Defaulted to 0
  incorrect_answer_weight: weight #Defaulted to 0
  params:
    room:
      generator:
        param: value
  body: >
         Question body
  answer:
    - 'answer text'
  distractor:
    - 'distractor_text'
    - 'distractor_text'
```