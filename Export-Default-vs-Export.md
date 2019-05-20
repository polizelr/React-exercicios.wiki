# Export Default

Quando um componente é exportado usando _export default_, pode-se escolher qualquer nome no momento da importação.

```
   import React from 'react'

   export default () => <h1>Primeiro Componente!</h1>


   //na importação
   import PrimeiroComponente from './componentes/PrimeiroComponente'

   //ou alterando o nome
   import Primeiro from './componentes/PrimeiroComponente'
```

# Export

Quando utiliza-se somente _export_, na importação os componentes devem vir entre {} (operador de desestruturação) e tem-se que usar exatamente os mesmos nomes. No entanto, pode-se utilizar _alias_.

```
   import React from 'react'

   const CompA = props =>
       <h1>Primeiro diz: {props.valor}</h1>

   const CompB = props =>
       <h1>Segundo diz: {props.valor}</h1>
  
   export { CompA, CompB }


   //na importação
   import { CompA, CompB } from './componentes/DoisComponentes'

   //alias
   import { CompA, CompB as B} from './componentes/DoisComponentes'
```