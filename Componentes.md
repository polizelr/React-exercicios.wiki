# Componentes

Arquivos de componentes podem ser _.jsx_ ou _.js_
Caso seja _.jsx_, é necessário importar o _React_

## Tipos

* Função:

* Classe:

**1.** Criar o componente e exportá-lo

```
   import React from 'react'

   function primeiro(){
       return <h1>Primeiro Componente!</h1>
   }

   export default primeiro
```

Usando função anônima

```
   import React from 'react'

   export default function (){
       return <h1>Primeiro Componente!</h1>
   }   
```

Usando _arrow function_

```
   import React from 'react'

   export default () => <h1>Primeiro Componente!</h1>
```

**2.** Importá-lo no _index.js_

```
   import PrimeiroComponente from './componentes/PrimeiroComponente'
   import ReactDOM from 'react-dom'
   import React from 'react'

   const elemento = document.getElementById('root')

   ReactDOM.render(
       <div>
           <PrimeiroComponente></PrimeiroComponente>   
       </div>
       , elemento)
```

