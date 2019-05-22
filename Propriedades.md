# Props

**Props são somente leitura**

Elementos _html_ possuem propriedades que são utilizadas para personalizar ou passar alguma informação para que sejam renderizados corretamente.

Componentes personalizados também possuem propriedades, que são recebidas através do parâmetro _props_.

**Exemplo:** _PrimeiroComponente.jsx_

```
   import React from 'react'

   export default (props) => <h1>{props.valor}</h1>
```

_index.js_

```
   import PrimeiroComponente from './componentes/PrimeiroComponente'
   import ReactDOM from 'react-dom'
   import React from 'react'

   const elemento = document.getElementById('root')

   ReactDOM.render(
       <div>
           <PrimeiroComponente valor='Rafaela'></PrimeiroComponente>   
       </div>
       , elemento)
```