## Sintaxe:

```
   import React, { Component } from 'react'

   export default class NameClass extends Component{
      state={}
      render(){
         return(
         )
      }
   }
   
```

Em um componente funcional, a própria função será utilizada para renderizá-lo. Já no componente de classe, é necessário definir a função _render_. Essa função não recebe nenhum parâmetro, nem mesmo _props_, e retorna o _jsx_ que será utilizado para renderizar o componente.

## Função vs. Classe

Caso o componente não possua estado e retorne apenas um trecho _jsx_, é preferivel que ele seja funcional.

