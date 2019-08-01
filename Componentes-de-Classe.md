## Sintaxe:

```
   import React, { Component } from 'react'

   export default class NameClass extends Component{
      state={}
      render(){
         return(
            <h1>{this.props.valor} || "Padrão"</h1>
         )
      }
   }


   //quando o componente é invocado
   <NameClass valor="Exemplo" /> 
```

Em um componente funcional, a própria função será utilizada para renderizá-lo, uma vez que _react_ espera que o retorno de um componente funcional seja um _jsx_. Já no componente de classe, é necessário definir a função _render_. Essa função não recebe nenhum parâmetro, nem mesmo _props_, e retorna o _jsx_ que será utilizado para renderizar o componente. Para acessar as propriedades, utiliza-se o _this_.

Para referenciar um método da classe, utiliza-se o _this.nomeMetodo_

## Função vs. Classe

Caso o componente não possua estado e retorne apenas um trecho _jsx_, é preferivel que ele seja funcional

Um dos motivos para usar um componente baseado em classe é o acesso ao estado do componente

**Obs:** a partir do _react_ 16.8, componente funcional pode ter estado


