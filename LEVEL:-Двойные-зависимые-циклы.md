```js
{
  name: Antons test
  description: Задачи на разные алгоритмы и разные сложности
  levels:
  [
    {
      next_levels:
      [
        1
      ]
      description: Двойные зависимые циклы - начало
      number: 0
      generators:
      [
       
        
        #19
        {
          possible_answers:
          [
            Θ(log({{to1}}))
            Θ(√{{to1}})
            Θ(1)
            Θ({{to1}})
            Θ({{to1}}{{pow2}})
          ]
          text:
            '''
            for (var {{loop_var1}} = {{from1}}; {{loop_var1}} < {{to1}}; {{loop_var1}} += {{iter1}})
              for (var {{loop_var2}} = {{from2}}; {{loop_var2}} < {{loop_var1}}; {{loop_var2}} += {{iter2}})
            	  {{any_of [simple_operation1, get_loop_body loop_var2, get_loop_body loop_var1]}}
            '''
          question: Оцени временную сложность данного алгоритма:
          hints: 
          [
            Вспомни арифметическую прогрессию
          ]
          answer: Θ({{to1}}{{pow2}})
          streak: 3
        }
        #25      
        {
          possible_answers:
          [
            Θ({{to1}})
            Θ(log({{to1}}){{multiply}}log(log({{to1}})))
            Θ(1)
            Θ({{sqrt;to1}})
            Θ({{to1}}²)
          ]
          text:
            '''
            for (var {{loop_var1}} = {{from1}}; {{loop_var1}} < {{to1}}; {{loop_var1}} *= {{iter1}})
              for (var {{loop_var2}} = {{from2}}; {{loop_var2}} < {{loop_var1}}; {{loop_var2}} += {{iter1}})
            	  {{any_of [simple_operation1, get_loop_body loop_var2, get_loop_body loop_var1]}}
            '''
          question: Оцени временную сложность данного алгоритма:
          hints: 
          [
            Кажется, что-то связанное с геометрией...
            И с прогрессиями...
            Это же сумма геометрической прогрессии!
          ]
          answer: Θ({{to1}})
          streak: 4
        }
        #26      
        {
          possible_answers:
          [
            Θ(log({{to1}}))
            Θ({{sqrt;to1}})
            Θ(1)
            Θ(log{{pow2}}({{to1}}))
            Θ({{to1}})
            Θ({{to1}}²)
          ]
          text:
            '''
            for (var {{loop_var1}} = {{from1}}; {{loop_var1}} < {{to1}}; {{loop_var1}} *= {{iter1}})
              for (var {{loop_var2}} = {{from2}}; {{loop_var2}} < {{loop_var1}}; {{loop_var2}} *= {{iter1}})
            	  {{any_of [simple_operation1, get_loop_body loop_var2, get_loop_body loop_var1]}}
            '''
          question: Оцени временную сложность данного алгоритма:
          hints: 
          [
            Кажется, что-то связанное с арифметикой...
            И с прогрессиями...
            Это же арифметическая прогрессия!
          ]
          answer: Θ(log{{pow2}}({{to1}}))
          streak: 2
        }
      ]
    }
    {
      next_levels:
      [
      ]
      description: Двойные зависимые циклы - продолжение
      number: 1
      generators:
      [
        #20
        {
          possible_answers:
          [
            Θ(log({{to1}}))
            Θ(√{{to1}})
            Θ(1)
            Θ({{to1}})
            Θ({{to1}} {{multiply}} log({{to1}}))
          ]
          text:
            '''
            for (var {{loop_var1}} = {{from1}}; {{loop_var1}} < {{to1}}; {{loop_var1}} += {{iter1}})
              for (var {{loop_var2}} = {{from2}}; {{loop_var2}} < {{loop_var1}}; {{loop_var2}} *= {{iter2}})
            	  {{any_of [simple_operation1, get_loop_body loop_var2, get_loop_body loop_var1]}}
            '''
          question: Оцени временную сложность данного алгоритма:
          hints: 
          [
            Как можно посчитать логарифм факториала? 
            По формуле Стирлинга :)
          ]
          answer: Θ({{to1}} {{multiply}} log({{to1}}))
          streak: 2
        }
        #18
        {
          possible_answers:
          [
            Θ(log({{to1}}))
            Θ(√{{to1}})
            Θ(1)
            Θ({{to1}})
            Θ(log({{to1}}){{multiply}}log(log({{to1}})))
          ]
          text:
            '''
            for (var {{loop_var1}} = {{from1}}; {{loop_var1}} < {{to1}}; {{loop_var1}} += {{iter1}})
              for (var {{loop_var2}} = {{from2}}; {{loop_var2}} < {{to1}}; {{loop_var2}} *= {{loop_var1}})
            	  {{any_of [simple_operation1, get_loop_body loop_var2, get_loop_body loop_var1]}}
            '''
          question: Оцени временную сложность данного алгоритма:
          hints: ['log({{to1}}) * li({{to1}}) = ?']
          answer: Θ({{to1}})
          streak: 2
        }
        #24      
        {
          possible_answers:
          [
            Θ(log({{to1}}))
            Θ(log({{to1}}){{multiply}}log(log({{to1}})))
            Θ(1)
            Θ({{to1}})
            Θ({{to1}}²)
          ]
          text:
            '''
            for (var {{loop_var1}} = {{from1}}; {{loop_var1}} < {{to1}}; {{loop_var1}} *= {{iter1}})
              for (var {{loop_var2}} = {{from2}}; {{loop_var2}} < {{to1}}; {{loop_var2}} *= {{loop_var1}})
            	  {{any_of [simple_operation1, get_loop_body loop_var2, get_loop_body loop_var1]}}
            '''
          question: Оцени временную сложность данного алгоритма:
          hints: 
          [
            Это же гармонический ряд, не так ли?
            А что если сменить основание логарифма?
          ]
          answer: Θ(log({{to1}}){{multiply}}log(log({{to1}})))
          streak: 2
        }
        #17
        {
          #17
          possible_answers:
          [
            Θ(log({{to1}}))
            Θ(√{{to1}})
            Θ(1)
            Θ({{to1}} {{multiply}} log({{to1}}))
            Θ({{to1}}²)
          ]
          text:
            '''
            for (var {{loop_var1}} = {{from1}}; {{loop_var1}} < {{to1}}; {{loop_var1}} += {{iter1}})
              for (var {{loop_var2}} = {{from2}}; {{loop_var2}} < {{to1}}; {{loop_var2}} += {{loop_var1}})
            	  {{get_loop_body loop_var1}}
            '''
          question: Оцени временную сложность данного алгоритма
          hints: 
          [
            Вспомни гармонический ряд :)
          ]
          answer: Θ({{to1}} {{multiply}} log({{to1}}))
          streak: 2
        }
        #23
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
            for (var {{loop_var1}} = {{from1}}; {{loop_var1}} < {{to1}}; {{loop_var1}} *= {{iter1}})
              for (var {{loop_var2}} = {{from2}}; {{loop_var2}} < {{to1}}; {{loop_var2}} += {{loop_var1}})
            	  {{any_of [simple_operation1, get_loop_body loop_var2, get_loop_body loop_var1]}}
            '''
          question: Оцени временную сложность данного алгоритма:
          hints: 
          [
            Похоже на прогрессию...
            На геометрическую!
          ]
          answer: Θ({{to1}})
          streak: 3
        }
      ]
    }
  ]
}
```