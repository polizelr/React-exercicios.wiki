# Props

Elementos _html_ possuem propriedades que são utilizadas para personalizá-los ou para passar alguma informação para que sejam renderizados corretamente.

Também é possível ter propriedades dentro de componentes personalizados, que são recebidas através do parâmetro **_props_**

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