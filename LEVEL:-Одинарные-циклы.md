```
{
  name: @vaspahomov test
  description: Описание: Задачи на разные алгоритмы и разные сложности
  levels:
  [
    {
      next_levels:
      [
      ]
      description: Одинарные циклы
      number: 0
      generators:
      [
        {
          possible_answers:
          [
            Θ(log({{to1}}))
            Θ(√{{to1}})
            Θ(1)
            Θ({{to1}})
            Θ({{to1}}²)
          ]
          text:
            '''
            for (var {{loop_var1}} = {{from1}}; {{loop_var1}} < {{to1}}; {{loop_var1}} += {{iter1}})
                {{get_loop_body loop_var1}}
            '''
          question: Оцени временную сложность данного алгоритма: 
          hints: 
          [
          ]
          answer: Θ({{to1}})
          streak: 3
        }
        {
          possible_answers:
          [
            Θ(log({{to1}}))
            Θ(√{{to1}})
            Θ(1)
            Θ({{to1}})
            Θ({{to1}}²)
          ]
          text:
            '''
            {{dep = any_of [ "a", "b", "c"]}}
            var {{dep}} = 0;
            for (var {{loop_var1}} = {{from1}}; {{loop_var1}} < {{to1}}; {{loop_var1}} *= {{iter1}})
                {{get_loop_body_with_dependent_var loop_var1 dep}}
            '''
          question: Оцени временную сложность данного алгоритма: 
          hints: []
          answer: Θ(log({{to1}}))
          streak: 3
        }
        {
          possible_answers:
          [
            Θ(log({{to1}}))
            Θ(√{{to1}})
            Θ(1)
            Θ({{to1}})
            Θ({{to1}}²)
          ]
          text:
            '''
            for (var {{loop_var1}} = {{from1}}; {{loop_var1}} {{multiply}} {{loop_var1}} < {{to1}}; {{loop_var1}} += {{iter1}})
                {{get_loop_body loop_var1}}
            '''
          question: Оцени временную сложность данного алгоритма: 
          hints: 
          [
            Посмотри на изменение переменной цикла
          ]
          answer: Θ(√{{to1}})
          streak: 2
        }
        {
          possible_answers:
          [
            Θ(log({{to1}}))
            Θ(√{{to1}})
            Θ(1)
            Θ({{to1}})
            Θ({{to1}}²)
          ]
          text:
            '''
            {{dep = any_of [ "a", "b", "c"]}}
            var {{dep}} = 0;
            for (var {{loop_var1}} = {{from1}}; {{loop_var1}} < {{to1}} {{multiply}} {{to1}}; {{loop_var1}} += {{iter1}})
                {{get_loop_body_with_dependent_var loop_var1 dep}}
            '''
          question: Оцени временную сложность данного алгоритма: 
          hints: 
          [
            Посмотри на верхнюю границу цикла
          ]
          answer: Θ({{to1}}²)
          streak: 2
        }
        {
          possible_answers:
          [
            Θ(log({{to1}}))
            Θ(√{{to1}})
            Θ(1)
            Θ({{to1}})
            Θ({{to1}}²)
          ]
          text:
            '''
            {{loop_limit = any_of ["1000", "1000000", "10000000"]}}
            for (var {{loop_var1}} = {{from1}}; {{loop_var1}} < {{loop_limit}}; {{loop_var1}} += {{iter1}})
                {{get_loop_body loop_var1}}
            '''
          question: Оцени временную сложность данного алгоритма: 
          hints: 
          [
            *Асимптотическую* сложность
          ]
          answer: Θ(1)
          streak: 2
        }
      ]
    }
  ]
}
```