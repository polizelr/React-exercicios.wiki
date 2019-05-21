# Export Default

* Apenas um único componente pode ser exportado usando _export default_ 

* Quando um componente é exportado usando _export default_, pode-se escolher qualquer nome no momento da importação

* Quando exporta por padrão, não necessita importar dentro do operador de desestruturação {}

```
   import React from 'react'

   export default () => <h1>Primeiro Componente!</h1>


   //na importação
   import PrimeiroComponente from './componentes/PrimeiroComponente'

   //ou alterando o nome
   import Primeiro from './componentes/PrimeiroComponente'
```

# Export

* Funções anônimas não podem ser exportadas usando _export_

* Quando utiliza-se somente _export_, na importação, os componentes devem vir entre {} (operador de desestruturação) e tem-se que usar exatamente os mesmos nomes. No entanto, pode-se utilizar _alias_.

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

* Os elementos podem ser exportados ao longo ou ao fim do arquivo 

```
   import React from 'react'

   const CompA = props =>
       <h1>Primeiro diz: {props.valor}</h1>

   const CompB = props =>
       <h1>Segundo diz: {props.valor}</h1>
  
   export { CompA, CompB }

```

ou 

```
   import React from 'react'

   export const CompA = props =>
       <h1>Primeiro diz: {props.valor}</h1>

   export const CompB = props =>
       <h1>Segundo diz: {props.valor}</h1>  
   
```

# Export e Export Default

```
   import React from 'react'

   export default props =>
       <h1>Primeiro diz: {props.valor}</h1>

   const CompB = props =>
       <h1>Segundo diz: {props.valor}</h1>
  
   export { CompB }


   //na importação
   import CompA, { CompB } from './componentes/DoisComponentes'

   //alias
   import A, { CompB as B} from './componentes/DoisComponentes'
```