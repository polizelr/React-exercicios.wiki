Elementos _html_ possuem propriedades que são utilizadas para personalizar ou passar alguma informação para que sejam renderizados corretamente.

Componentes personalizados também possuem propriedades, que são recebidas através do parâmetro _props_.

**Obs:** Utiliza-se {} para referenciar código JS em um contexto JSX

```
   //componente
   import React from 'react'

   export default (props) => <h1>{props.nome}</h1>


   //index.js
   ReactDOM.render(
    <div>
        <PrimeiroComponente valor='Rita'></PrimeiroComponente>   
    </div>
    , elemento)


```
