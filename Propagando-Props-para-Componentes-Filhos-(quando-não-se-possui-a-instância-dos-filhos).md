# Propagando Props para Componentes Filhos

**1. React.cloneElement**

Clona o componente filho recebido e, então, pode-se passar propriedades a ele. O clone gerado que será renderizado na tela.

**Obs:** React.cloneElement só funciona quando apenas um componente filho é recebido

_Familia.jsx_

```
   import React from 'react'

   export default props =>
       <div>       
            {React.cloneElement(props.children, {sobrenome: props.sobrenome})}        
       </div>
```

_index.js_

```
   ReactDOM.render(
       <div>
           <Familia sobrenome="Pereira">
               <Membro nome="Rafaela"></Membro>            
           </Familia>
       </div>
   , elemento)
```

2. React.cloneElement - passando todas as propriedades

Não é passada a referência recebida (props), mas sim um clone.

```
   import React from 'react'

   export default props =>
       <div>       
            {React.cloneElement(props.children, props)}        
       </div>
```

Para isso, cria-se um novo objeto e insere props juntamente com o operador _spread_

```
   import React from 'react'

   export default props =>
       <div>       
            {React.cloneElement(props.children, {...props})}        
       </div>
```
